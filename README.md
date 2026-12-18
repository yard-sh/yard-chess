# Chess

<p align="center">
<a href="https://dash.yard.sh/projects?action=create&repo=https%3A%2F%2Fgithub.com%2Fyard-sh%2Fyard-chess"><img src="https://yard.sh/create-in-yard.png" width="200" alt="Create in Yard" /></a>
</p>

Online chess hosted end to end on Yard: create a match, send the link, play.
Clocks with increment, resign, draw offers, rematch, and a win/loss/draw record
per player. A static frontend, a fetch-handler backend, one realtime room per
match, a per-project SQLite database, and Yard Auth for optional sign-in. There
is no separate server, no auth code, and no build step.

Use the link above, or paste this repository's URL into the Create from GitHub
URL field of the Yard dashboard's Create Project dialog. Chess declares rooms
(realtime state inside a service), which are part of Yard Basic and Pro, so
creating it needs one of those plans. The project itself is free to play: one $0
tier and a public service, so whoever opens a match link plays straight away, as
a guest or signed in.

## Layout

    .yard/
      settings.json       every project setting: service, rooms, landing page, pricing
      migrations/         applied in filename order at deploy, and by yard dev
      landing-page/       the marketing page (board.js draws its static boards)
      dev/                local state written by yard dev; ignored by git
    play/                 the deployable bundle (the services[] entry with dir: play)
      _service.js         the entire backend: chess engine, fetch handler, Game room type
      index.html          app shell
      app.js              routing, the socket, the side panel, the dialogs
      board.js            the board: rendering, drag or click to move
      pieces.js           piece artwork (SVG, drawn for this project)
      styles.css          design tokens and layout

The service entry declares its mount path, access mode, database access, and its
room type:

    "services": [
      { "dir": "play", "name": "play", "url": "/play",
        "access": "public", "database_access": true,
        "rooms": [{ "type": "Game", "binding": "GAMES" }] }
    ]

`yard push` sends that file along with the bundles, so changing how the service
deploys is an edit there followed by a push.

The marketing page is the service at `/`, the first entry on the same list:

      { "dir": ".yard/landing-page", "name": "landing-page", "url": "/" }

The files in that directory are the project's landing page. It has no
`_service.js`, so it is served as static files.

## How it fits together

**The server is the only chess engine.** `_service.js` generates the legal moves
and pushes the side to move a map of them (`{"e2": ["e3","e4"], ...}`). The
frontend knows no rules at all: it highlights what it is given and sends
`from`/`to` back. That is what keeps the project buildless, because there is no
engine to share between two runtimes when there is only one.

**One match is one room.** `_service.js` exports a class called `Game`. Yard
keeps one instance of it per match id, reachable through `env.GAMES`, and every
connection to that match lands on the same instance, so it is the single place
where moves are ordered and validated. The handler forwards the upgrade by id
and nothing else:

    return env.GAMES.get(env.GAMES.idFromName(id)).fetch(request);

**All of a match's state is in `ctx.storage`.** The room hibernates whenever it
is idle and wakes with a fresh constructor, so instance fields do not survive
between events and `this.board = ...` would be a bug. The position travels and is
stored as FEN, which keeps that storage tiny. The clock is enforced with
`ctx.storage.setAlarm`, not a timer, which is why a flag falls even when both
players have closed their laptops.

**The record is derived, never counted.** A finished game inserts one row into
`games` with `ON CONFLICT(id) DO NOTHING`, and a player's record is a `SELECT`
over that table. Nothing increments a counter, so no reconnect, retried alarm or
double resign can make the record drift. If the write fails, `recorded` stays
false and an alarm retries it. Structure that outlives a match (players, display
names, finished games) is in `env.DB`; the live position, clocks and sockets stay
in the room.

**Guests and accounts.** The service is public, so nobody is sent to a sign-in
page. A signed-out visitor asks the edge for a guest id (`POST
__yard/auth/guest`), and from then on every request and socket from that browser
carries `X-Yard-Guest-Id`. A player is keyed by their Yard user id, or by
`guest:<guest id>` while signed out, so guests get seats, a name and a record
like anyone else. Signing in (the link in the lobby and the profile dialog)
comes back to the same page, and the next request that carries both ids moves
the guest's games and name to the account. The guest id is kept, so a seat taken
as a guest in a match still in progress follows the player to their account. A
visitor with neither id, such as a socket opened from another site, can only
watch.

**Seats, and playing yourself.** The first two people to open a match link take
white and black; anyone after that watches. A seat belongs to the player, not to
a socket, so reconnecting or opening another tab returns you to your own seat.
"Or play both sides yourself" on the waiting screen gives the empty seat to the
same player, who then moves whichever side is to move, from any tab; there are
no draw offers in such a game, and resigning resigns the side to move. A game
where both seats are the same player is not a real result and is never written
to anyone's record. Snapshots say whether a seat is taken, never who holds it, because a
guest id is all it takes to act as that guest.

Two details worth knowing before editing:

- **Relative URLs only.** The app is mounted at `/yard-chess/play/`, and one
  segment deeper again inside a sandbox, so every request is built from the
  page's own URL, never from a leading slash. The open match is the page's own
  `?game=` parameter, which also survives a sign-in round trip (`return` keeps
  a path and its query); links from older versions used `#/g/<id>` and still
  open. `yard service check` lints fetches and links, not socket URLs.
- **The type name is the identity.** Renaming `Game` in `settings.json` drops
  every match in progress at the next deploy; `yard push` warns before it does.
  Finished games are rows in the database and survive. Change the `binding` if
  only the name in `env` should change.

## Local development

    yard dev

serves the landing page at `http://localhost:9875/yard-chess/` and the app at
`http://localhost:9875/yard-chess/play/`, with the migration applied to a local
database and each match's room stored under `.yard/dev/rooms/play/`. Use
`yard dev --port 4000` if 9875 is taken.

There is no sign-in code in this repo. Yard Auth signs people in (a consent
screen the first time, silent after that) and hands the service trusted
`X-Yard-*` headers; locally a **persona** stands in for it:

| Persona     | Who they are             |
| ----------- | ------------------------ |
| `anonymous` | a signed-out guest       |
| `signed-in` | a signed-in visitor      |
| `user:base` | someone on the Base tier |
| `team`      | you, a team member       |

Pick one up front with `yard dev --as signed-in`, or switch at
`http://localhost:9875/yard-chess/play/__yard/auth/login`.

A persona is a cookie, and so is the guest id, so both are per browser profile:
two tabs in the same window are the same player. To get two players onto one
board, open the match link in a normal window and again in a private window
(two guests, or pick a different persona in the second), or create a match and
click "Or play both sides yourself" to hold both seats at once.

Every save restarts the local runtime, which drops every open socket; the client
reconnects on its own, which is the same path it takes when a hosted session
reaches its 24-hour limit. `yard dev --reset-db` starts from an empty database
and `--reset-rooms` deletes every stored match, and the two are independent: a
game row without its room is just a finished result with no live board.

## Shipping

    yard service check                        validate bundle + lint, no network
    yard status                               what a push would change
    yard push                                 upload service, page, and settings into the draft
    yard releases publish <tag>               publish the draft, which makes it live
    yard service open                         print/open the live app URL
    yard db query "select white_name, black_name, result from games"

Nothing serves a draft release, so pushing is safe to repeat as often as you
like; the app only changes for players at `yard releases publish`. Migrations
apply themselves at deploy; you never run them by hand.

A new project starts in the `draft` launch stage, where its hosted URL and
every sandbox serve the owning team only. To let people outside the team play,
advance the launch stage to `published` in the dashboard, which is forward-only
and irreversible. After that, a public sandbox can show a release to outsiders
before it goes live, and be closed again. A sandbox on the project's channel
can't be public, so give it a channel of its own (a second channel needs Pro):

    yard channels create Preview
    yard sandbox create preview
    yard sandbox channel Preview --sandbox preview
    yard releases publish <tag> --channel Preview
    yard sandbox visibility public --sandbox preview
    yard service open --sandbox preview                    shareable preview URL
    yard channels set-current <tag> --channel Production   go live

Data never moves between the project and its sandboxes: a sandbox has its own
database and its own matches.

## Usage and cost

Rooms are metered: requests, compute time while a message is being handled, and
stored bytes, with a monthly allowance on Basic and Pro and overage past it. An
inbound socket message counts as one twentieth of a request, and a match that is
holding sockets while both players think costs no compute. A hibernating match
with an armed clock alarm costs nothing until the alarm fires. The Usage page in
the dashboard shows the month so far.

Contracts: `/docs/v1/platform/services`, `/docs/v1/platform/services/rooms`,
`/docs/v1/platform/authentication/overview`.
