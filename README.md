# cloggle
a simple word game for your phone

## Playing

The header holds the next board's size and shortest word (**4×4 · 3+** — tap it to change
either; it's locked during a round), **Friends**, **Stats** and the settings button (theme,
sound, haptics, live-game counts). The board stays face down until you **Shake**. While you
play, the score shows how many of the board's words you've found. On a phone you trace words
with your finger; the keyboard button next to ↻ brings up a box for typing them instead (on a
computer the box is always there).

When a round ends, **Results** slides up by itself, with **Next board**, **Challenge** and
**Play it again** pinned to the bottom.

Themes: letterpress, arcade, chalk, tidepool, ember, phosphor (green-screen CRT), blueprint,
riso, newsprint and bubblegum. Each button in Settings is drawn in its own theme.

## Files

| file | what it is |
| --- | --- |
| `index.html` | the whole game — markup, styles, script, and the bundled ENABLE word list |
| `sw.js` | service worker: precaches the app so it runs with no network |
| `manifest.json` | web app manifest (installs to the home screen, standalone, no browser chrome) |
| `icon-192.png`, `icon-512.png` | manifest icons (`any maskable`) |
| `apple-touch-icon.png` | iOS home-screen icon |
| `vendor/qrcode.min.js` | QR encoder ([qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), MIT) |
| `vendor/firebase.min.js` | Firebase JS SDK (app, auth, database; Apache-2.0), bundled with esbuild; loaded only for online play |
| `database.rules.json` | security rules for the Realtime Database (paste into the console's Rules tab) |
| `vendor/jsqr.min.js` | QR decoder ([jsQR](https://github.com/cozmo/jsQR), Apache-2.0, see `vendor/jsqr.LICENSE`); loaded only when scanning |

## Playing with friends

There's still no server: a game travels as a link. The URL hash carries the board
(`b`, 16 or 25 letters, `Q` meaning Qu), the min-length rule (`m`), a random game id
(`g`), the sender's device id and name (`p`, `n`) and, once they've played, their
words (`w`). Whoever opens it gets that exact board with the tiles face down until they
Shake. Their device re-solves the board and rescores the sender's words, so a link
can't claim points the board doesn't contain.

- **Challenge a friend** appears after every round and sends that board plus your words.
- **Friends → New board for us both** sends an unplayed board so you can both play side by side
  (tap Shake together; each round is its own 3-minute timer).
- When the other person finishes, they tap **Send my result** — the same kind of link.
  Opening a link for a board you've already played merges their result into your log and
  shows the head-to-head (raw score, and classic Boggle score where shared words cancel).
- **Friends** shows your won–lost–tied record per person; logged games against friends
  are tappable in both Friends and Stats.

**Sitting together:** every "send" shows a QR code first (with "Send as a link instead" for
remote friends). The other phone taps **Scan** (after a round) or **Friends → Scan a code**
and reads it with the in-app camera — no network needed. To compare at the end, each of you
shows your result code and scans the other's, so both phones log the full head-to-head.

Every logged game keeps its board. Tap a row in Stats or Friends to see the board, everyone's
words, and the words nobody found; tap a word to light up its path.

**Results** (after any round, or tap any logged game) work for any number of players:
the headline is each player's points (flip to the share of the board's words they found with
the toggle), then a side-by-side table — words, points, score with shared words cancelled, best
word, words only that player found, words in common with you — and every word the board
holds, highest-scoring first (or A–Z), with a ✓ under each player who found it and ★ where
only one did. Tap a word to light up its path. **Next board** (after the round you just
played), **Challenge** and **Play it again** stay pinned to the bottom.

**Pause** (❚❚ next to the clock) stops the timer and hides the letters; the app also pauses
itself when it goes to the background. Paused rounds are marked in results and the leaderboard.

**Stats → Leaderboard** ranks every result on this device (yours and friends') for one
size/min-length; **Stats → Boards** lists each distinct board with its plays and best result.

On iPhone, links open in Safari rather than the installed home-screen app, and the two have
separate `localStorage`. Paste the link into **Friends → Open a link** to keep everything in
the app.

## Online play

Optional, and off until `FIREBASE_CONFIG` near the bottom of `index.html` is filled in with a
Firebase project's web config (free Spark plan: Anonymous sign-in, a Realtime Database, the
GitHub Pages host under Authentication → Settings → Authorized domains, and the contents of
`database.rules.json` pasted into Realtime Database → Rules). Each phone signs in anonymously.

Invites are still the QR code / link (with an extra `o=` flag); the server carries who joined,
the start time, live word counts, and finished words. Everyone's phone rescores every word.

- **Starting a game:** **Play a friend** on the main screen (or Friends → New game) is one sheet:
  *Live, together* or *Any time*, the board size and shortest word, and who. Friends also has a
  one-tap **Play live** next to each person. For someone who isn't listed yet, use *Someone new*
  or *Group* to get a QR code / link.
- **Live, one friend:** a waiting room; the countdown starts the moment they join. The host's phone
  sets a start time five seconds out and every phone counts down on the server's clock, so the
  round starts and ends together. No pausing. Others' live word counts are shown unless you hide
  them (waiting room or Settings).
- **Live, a group:** tick two or more people. Everyone taps **I'm ready**, then it starts.
- **The waiting room says what happened to the invite:** not opened yet, has it, in a round, or said
  no. This needs the `replies` rule in `database.rules.json`; without it the row just says "invited".
- **Getting an invite:** it opens on top of whatever is showing. Closed without an answer, it stays on
  the main screen, in Friends and as a badge. During a solo round it's a message you can tap (which
  pauses the round). Their app has to be open — there are no push notifications. Live invites expire
  after 15 minutes, any-time invites after a week. If you invite each other at once, both phones
  settle on one game.
- **After a game:** **Rematch** invites the same people to a fresh board. **Challenge** after a solo
  round sends that board and your result to someone's app.
- **People:** everyone you've played online. An account id belongs to one browser's storage, so it
  changes between Safari and the home-screen app or when storage is cleared; ids sharing a name
  are treated as one person and invites go to all of them. **⋯** has *Send a board*, *Remove* (they
  can still invite you) and *Block* (the server refuses their invites; undo under the list).
- A live round survives the app being closed: reopening carries on, or posts the result if time is up.
- **Any time:** play whenever you like; you see who has
  played but not what they got until you've posted your own result. That's enforced by the
  database rules, not just hidden in the app.
- Results arrive by themselves and merge into your log; games are followed for a month, and a
  result posted while offline is retried on the next online launch. If the server can't be
  reached, an online invite opens as an ordinary offline board.

Local testing: run `firebase emulators:start --only database,auth --project demo-cloggle` with
this `database.rules.json` and open `index.html?emu`.

## Offline

The game is entirely local — no accounts, no server, no network calls — so once the
service worker has cached it, everything works in airplane mode: the board, the
171k-word dictionary, the solver, and the stats (which live in `localStorage`).

The fetch handler is **network-first** for same-origin requests, falling back to the
cache when the network fails. That keeps you on the freshest deploy whenever you have
a connection, at the cost of re-downloading `index.html` (~1.7 MB) on each online
launch. Requests to other origins are never intercepted, and Firebase/gstatic/
googleapis hosts are additionally bypassed by name.

A small `offline` badge appears in the header when the browser reports no connection.
Nothing in solo play degrades; the badge exists so that anything online (multiplayer,
if it ever lands) can report itself as unavailable instead of throwing. The hook for
that is `window.cloggleNet.reportNetworkFailure()` — call it when a backend connection
fails and the UI drops into its offline state.

Service workers only run over `https://` (or `localhost`). Opening `index.html` as a
`file://` URL still plays fine, it just won't install or cache.

## Deploying

1. Bump `CACHE_VERSION` in [`sw.js`](sw.js) — `"v1"` → `"v2"`, and so on.
2. Push.

**The phone needs one online launch to pick up the new version.** The already-installed
worker serves the old cache until it can reach the network, notice the changed `sw.js`,
install the new cache, and delete the old one. If a device has been offline since before
the deploy, it keeps playing the previous version until it next opens the app with a
connection — and, because the new worker activates immediately on install, it may take
that one launch plus a reload to see the change. Forgetting to bump `CACHE_VERSION` means
the old cache is never cleared and the update can go unnoticed for much longer.
