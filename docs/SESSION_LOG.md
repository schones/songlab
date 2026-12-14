# Session Log

Reverse chronological. Quick capture after each session: what happened, what was decided, what's next.

## 2026-12-14 — Cycle of Shells merge: already done (2026-10-27); checks on dev; STATUS corrected

**Next: the fixes chunk — "Lesson complete" and the follow-up wording in Cycle of Shells, plus the three items under "Flagged for later" below.**

The day's chunk was "merge `cycle-of-shells` into `dev`". The survey
found nothing to merge: the branch was fast-forwarded into `dev` on
2026-10-27 (reflog; the 10-27 entry below), and the 2026-11-16 tutorial
work (`cc4bcf1`, `5ed838e`) was committed straight to `dev`. No
`cycle-of-shells` branch exists on the Mac mini, the MacBook or origin.
`dev` on the mini was at `b8db186`, equal to origin, working tree clean.
The stale "Cycle of Shells merge — parked (2026-11-13)" lines in
STATUS are what made it look unmerged. No code changed today.

### Checked by Dustin (Mac mini, Chrome, Launchkey 49)
- Flask starts clean on 5001 (started by hand in a new `flask` tmux
  session; no tmux server was running).
- Cycle of Shells opens from the Games menu; every script loads.
- A drill round plays over MIDI: notes seen, shells marked, moves on.
- Tutorial Lesson 3 (`?lesson=3`) loads, takes MIDI and advances.
- Player: Listen plays and MIDI notes register.
- Voicing Explorer: loads and plays. It has no MIDI input (never built;
  deferred in the spec), so played keys not lighting there is expected.

### Docs
- STATUS: branch list says `cycle-of-shells` is merged and deleted
  everywhere; the "Cycle of Shells merge" item removed from Parked and
  from the Current Focus paragraph; "Last updated" set to today.

### Flagged for later
- **Background tabs keep answering MIDI.** With a Cycle of Shells tab
  left open behind the player (and then behind /voicings), every
  Launchkey note also sounded a low C. Closing the other tabs stopped
  it. Which tab made the sound, and why a low C rather than the played
  note, was not looked into. Options: ignore MIDI while
  `document.hidden`, or find what plays the low C.
- **Launchkey 49 range.** The game's keyboard is drawn C1–C6; the
  Launchkey 49 covers C2–C6 as the game labels them. Noticed as a
  mismatch only; it did not block any chord today.
- **The player imports a game module.** `static/player/player.js`
  takes `createShellInput` from `static/games/cycle-of-shells-input.js`.
  Hot-plug itself lives once, in `static/shared/midi-input.js`, and the
  wrapper sits on top of it, so there is no duplicate hot-plug code;
  the wrapper is shared in practice and could move to `static/shared/`
  under a neutral name. Not refactored.
- `songlab-up` was not found as a command on the mini (it is described
  in DEV_SETUP as `~/bin/songlab-up`; `~/bin` may not be on PATH, or the
  script may be missing). Not checked.
- STATUS Parked still says the Pi noodle catcher is waiting for the Pi.
  Left as written; Dustin to update.

## 2026-11-20 — Player: the band, sampled drums, "Band slows down for me" as a steadiness score, dev tuning panel, rack regrouped by mode

**Next: tuning run with Weston at the RD-2000. MacBook, /player?dev=1, Run Rudolph Run, 'Band slows down for me' ticked, tempo 100%, count-in 1. Watch the score meter, adjust sliders, then Copy settings and paste into chat.**

On `dev`, four commits by commit date: `2d67a48` (the band, "Play
repeats"), `4e9f526` (drums), `098c655` ("Band slows down for me", first
version), `a6c737d` (the steadiness score, the dev panel, the rack).
Verified by Node self-tests and the stub-DOM smoke test (19 scenarios,
224 checks, all passing at the end of the day). **No Chrome or RD-2000
check is recorded in the commits or the code for any of it.** Two things
were reported from the page in use and fixed the same day (the guide
volume slider looking broken in Listen; the Band volume row running over
its card's padding); neither fix has been looked at since.

### Landed
- **The accompaniment piece as the band** (`2d67a48`;
  `static/player/player-band.js`, new, 13/13; `player-mixer.js`, new,
  11/11; `player.js`, `player-playalong.js`, `metronome.js`,
  `templates/player.html`). A solo's norm names a second piece:
  `"accompaniment": { "piece": "<slug>", "soloTranspose": 12 }`,
  hand-written; the importer now keeps it across a re-import. The band's
  norm is fetched after the piece and checked against it (`checkBand`: a
  different time signature refuses it; another tempo, bar set or play
  order warns and the solo's is used). With "Play with the band" ticked
  (Band card, shown only for such a piece; off by default,
  `songlab_player_band_on`; Band volume default 60,
  `songlab_player_band_volume`) Listen and play-along schedule the band's
  notes on the same clock, laid on the solo's played sequence by bar
  number, so it follows the form, loops, tempo and pause as the solo
  does. It sounds on a third piano of its own and is never lit, expected
  or logged.
- **Octave shift with the band** (same commit). While the band plays the
  solo moves by `soloTranspose` (12 for Run Rudolph Run): the guide
  sounds there, the on-screen keys light there, the timing log expects
  that pitch and accepts the written one too, and "8va with the band"
  shows over the staff, which is unchanged. Wait-for-me practice never
  shifts.
- **Mixer** (same commit; `player-mixer.js`). Guide, band, click and
  drums levels on one slider-to-gain curve, `(level / 100) ^ 1.5`, each
  remembered under its own key.
- **"Play repeats" checkbox** (same commit) replaces yesterday's "Form:
  with repeats | as written" control; stored under the same key
  (`songlab_player_form`), shown only for a piece with a play order.
- **Sampled drum groove** (`4e9f526`; `static/player/drums.js`, new,
  34/34; `static/audio/drums/` with `CREDITS.txt`). "Click | Drums"
  beside the Metronome checkbox (`songlab_player_metro_sound`, click by
  default). Kick on 1 and 3, snare on 2 and 4, closed hi-hat on every
  eighth, straight; 4/4 only — in any other meter the Drums button is
  disabled, a note says why and the click plays. The hits are clock
  items, so they follow tempo, loops, the form, pause and resume. The
  count-in is stick clicks when Drums is in effect. Four one-shots from
  Karoryfer Samples' Gogodze Phu Vol II (CC0 1.0), mono FLAC; each has a
  synthesized stand-in that plays while the samples load or if a file
  fails.
- **"Band slows down for me", first version** (`098c655`;
  `static/player/player-steady.js`, new). Notches: two bad bars dropped
  the tempo slider 10 points (floor 50 %, four bars between drops), two
  silent bars paused the band at the barline. Replaced the same day; only
  the auto-pause survives as built.
- **"Band slows down for me" as a running steadiness score** (`a6c737d`;
  `player-steady.js` rewritten, 38/38; `player.js`). A score S from 0 to
  1, 1 at every start: each expected note moves it, a hit toward 1 and a
  miss toward 0, as a moving average with a half-life in notes. At each
  barline the band's tempo moves toward what S asks for, as a share of
  the tempo slider's value: 100 % at or above the comfort level, falling
  in a straight line to the floor at the bottom level. It moves by whole
  points, at most 5 slower or 3 faster per bar, eased across the bar, and
  never above the learner's speed. **The band no longer moves the slider
  or its saved value.** A bar with no expected notes, the grace bar after
  a start or resume, and a bar in which no key was pressed all leave the
  tempo alone; the last of these feeds no misses into S either. A stop
  puts the band back at the learner's speed; a pause keeps where it was.
  After the band's own pause a resume lifts S to the comfort level if it
  is below it. `STEADY` defaults: half-life 12 notes, comfort 0.8, bottom
  0.35, floor 0.5, 5 points slower and 3 faster per bar, 2 silent bars,
  1 grace bar.
- **What the learner sees** (same commit; `player-staff.js`,
  `templates/player.html`). A small tempo badge beside the 8va label
  ("85%", only while the band is below the learner's speed); the status
  line "playing at 85% of your speed"; a pill over the staff for the
  moments only — "Easing off" (coral), "Back to your speed" (green
  #4CAF50), "Paused. Press P to carry on". A note not played in
  play-along is drawn in soft coral for the rest of its pass
  (`pl-note--missed`), where it used to stay faint.
- **Log and bus** (same commit). Each tempo change is on the pass as
  `{ type: 'tempo', S, from, to, seq, bar, … }` in `pass.steady` and
  emitted as `band:tempo`; `band:stopped` is kept; `band:slowed` is gone.
  `from` / `to` are percentages of the learner's speed (`fromBpm` /
  `toBpm` alongside).
- **Dev tuning panel** (same commit; `static/player/player-dev.js`, new).
  Fetched only with `?dev=1`; without it nothing is loaded, drawn or read
  from storage. A slider for every `STEADY` value and each drum level,
  written straight into the live objects; a Judge section with a live
  score meter (comfort and bottom levels marked) and a row per barline
  (seq, bar, expected, hit, missed, S, desired tempo, actual tempo);
  Copy settings (JSON) and Reset to defaults. Values under
  `songlab_player_dev`, the panel's place under `songlab_player_dev_ui`.
- **Guide volume locked in Listen** (same commit). While Listen runs or
  is paused the slider is disabled and dimmed with "Listen plays the
  piece at full volume" under it; live again when Listen stops and
  during play-along. Display only: neither mode's sound and nothing
  stored changes.
- **Rack regrouped by mode** (same commit; `templates/player.html` only,
  every control keeps its id, key and default). The Listen card is
  "Listen & play along": Tempo, the Metronome row with Count-in, then a
  "Play along" group (hint, Guide volume, "Band slows down for me"). The
  Mode card has "Practice" (hint, No stress) and "Everywhere" (Play
  repeats, Lines, "Auto-hide controls", which was "Hide controls while
  playing").
- **Band volume row** (same commit): kept inside the Band card's padding
  (it inherited a 10em minimum width meant for the Listen card).
- **Smoke test**: 19 scenarios, 224 checks (≈ 2 min). New since
  2026-11-18: `form`, `form-none`, `band`, `band-none`, `drums`,
  `drums-fallback`, `steady`, `steady-stop`, `dev`, `dev-off`,
  `mode-card` (the last reads the template as text; the harness has no
  real DOM).

### Diagnosed / decided
- **Notches replaced by a score the same day.** The notch version moved
  the tempo slider itself and never came back up. The score version
  keeps the slider as the learner's chosen speed and lets the band
  return to it.
- **A silent bar does not count against the learner.** The first score
  version fed a silent bar's misses into S, so the bar before an
  auto-pause eased the band and S was low on resume: the band kept
  slowing for a bar or two while the learner played cleanly. Now a bar's
  misses are held back until something is played in it, and dropped if
  nothing is.
- **A key that hits the next bar's downbeat a little early** still counts
  as a key down for the auto-pause but not as "something played" in the
  silent bar for the score. Without it, coming back in slightly ahead of
  the beat would release that bar's misses.
- **With the defaults it takes about four misses close together before
  the tempo moves** (two in one bar are absorbed; the first drop is one
  point), and the tempo lags the score both ways: it can drop once more
  in the first clean bar. Arithmetic and self-tests, not ears.
- **`MESSAGE_MS` removed**: the status line now holds for as long as the
  band is below the learner's speed.
- **"Play along" settings moved to the Listen card.** Three sub-headings
  and two hints in the Mode card were estimated to add 135–155 px to a
  column 130–165 px wide inside. Estimated from the CSS, not measured.
- **Guide volume label**: "Guide (play along)" for a few hours (the
  longer "Guide volume (play along)" was estimated not to fit), then back
  to "Guide volume" once it sat under the "Play along" heading.
- **The Listen note is laid over the foot of the slider's box**, out of
  the flow, so the card does not grow and the staff does not move when
  Listen starts. Not seen in a browser.
- **"Auto-hide controls"**: "Hide controls while playing" was estimated
  at about 215 px against a column of 130–165 px.

### Setup for next session
- Working tree clean after `a6c737d` apart from these docs.
- The tuning run needs nothing built: `?dev=1`, then Copy settings gives
  the JSON to paste. Reset to defaults clears `songlab_player_dev`.
- The drum samples are tracked (four FLAC files, about 43 kB together);
  the kit's download is not in the repo, its URL is in `CREDITS.txt`.

### Calibration notes
- Three layout decisions today rest on estimated text widths (the font
  is a web font and no browser was run). They are marked as estimates
  above; one look at the page settles each.
- A smoke check that sampled the score when the barline sounded was
  timing-dependent (the robot's next downbeat could land first). Sampling
  when the barline is scheduled, the judge's own moment, is stable.
- The stub DOM cannot see structure, so "each control under the right
  heading" is checked by reading the template as text.

### Flagged for later
- **Not seen in a browser** (all from `a6c737d`): the tempo badge beside
  the 8va label, and the 8va label on its own still centred; slot height
  unchanged by the badge; the green pill and its border tint
  (`color-mix`); the dev panel's meter and its two marks; how the ease
  sounds going up as well as down; the score meter holding still through
  a silent bar; the Listen note's position under the disabled slider,
  now just above "Band slows down for me", and whether it wraps at
  narrow widths; "Listen & play along" on one line at every width; the
  Listen card's height against the Hands + Mode column; the Mode card at
  the 1180 px and 600 px breakpoints; "Auto-hide controls" on one line;
  the Band volume row inside its padding.
- **Not checked on the RD-2000**: the band and the octave shift, the
  drums against the click, the steadiness score with a real player.
- `STEADY` defaults are first guesses (the tuning run is next).
- Stale comments in `player.js`, found while writing this: the header's
  "Events + controller" paragraph still lists `band:slowed`; the "Form"
  paragraph still says "Form: with repeats | as written" in the Mode
  card; the `TEMPO_KEY` comment says 25–110 step 5 where the constants
  are 25–200 step 1.
- Drums in meters other than 4/4.

### Out of scope / deferred
- Reading the timing log or S for scoring or a coach: nothing consumes
  `band:tempo` yet.
- Giving the Listen note its own line (about 16 px of card height all
  the time) if the overlay does not sit well.

## 2026-11-19 — Player: Listen and play-along follow the form (repeats, D.S. al Coda)

On `dev`, one commit: `5da8d9e` (it also carries the 2026-11-18 docs).
Verified by Node self-tests and the stub-DOM smoke test. **No Chrome or
RD-2000 check is recorded in the commit or the code.**

### Landed
- **`static/player/player-form.js`** (new, pure, 19/19): the played
  sequence of a piece. `playOrderOf(norm)` reads `form.playOrder` (null
  when absent or naming a bar the piece lacks); a position in the played
  order is a `seq`, a 0-based index. Run Rudolph Run has 36 written bars
  and 68 seqs; written bar 9 is seq 8, 32 and 56. Also `playedSequence`,
  `barAtSeq`, `firstSeqOf`, `isJump`, `nextLineAt` / `prevLineAt`,
  `jumpLabel`.
- **The clock runs over a played sequence** (`beat-clock.js`; 66/66 as it
  stands): `configure({ sequence })` and `start({ fromSeq, toSeq,
  startSeq })` beside the written-bar form; every position carries `seq`.
- **Un-looped Listen and play-along follow the play order** (`player.js`,
  `player-listen.js`): from the first time the current bar is played to
  the end of the order. A loop, an explicit `{ from, to }` range and a
  piece with no play order play the written bars as before. Wait-for-me
  practice never follows the form.
- **The two-line view previews the line really played next**, tagged
  "↩ bar 9" or "→ Coda" when that is a jump (`player-staff.js` takes a
  label); at the end of the form the line just played stays on top and
  the last line is active below.
- **Pause and resume by seq**: a pause in the second time through a bar
  resumes the second time through it.
- **Timing log and events carry `seq`** (`player-playalong.js`); a pass
  is one trip through the form. Missed-note colouring is dropped when its
  line is entered again.
- **A Form setting in the Mode card** ("with repeats | as written",
  `songlab_player_form`, shown only for a piece with a play order). It
  became the "Play repeats" checkbox on 2026-11-20.
- Smoke scenarios `form` and `form-none`. `tools/pieces/README.md`: the
  player reads `form.playOrder`.

### Diagnosed / decided
- **Bars stay as written; only the order is followed.** Nothing is
  unrolled in the data, so the follower, its step counter, trouble spots
  and pass recording still walk the written bars.
- **`seq`, not the bar number, names a position in a run**, because the
  same written bar is played more than once.

### Flagged for later
- Chrome checks: the jump tags on the previewed line, the page turning
  back at a repeat and on to the coda under the clock, a pause and
  resume inside a repeat.
- The Chrome items left open on 2026-11-18 are still open.

## 2026-11-18 — Player: two-line view, MusicXML importer, repeats and navigation marks, keyboard minimum

**Next: read-and-report for playback following the form (form.playOrder), then the duet part as the band.**

On `dev`, two commits: `1bcedd2` (two-line view), `7a4ea41` (importer,
marks, keyboard). Verified by Node self-tests, the stub-DOM smoke test,
the importer's fixture test and headless runs of the real `PlayerStaff`
and Verovio 6.3.0. The imported Run Rudolph Run was opened in Chrome
(that is where the tiny keyboard and the missing marks were found);
Chrome results for the marks, the keyboard minimum and the two-line view
are not recorded in this log.

### Landed
- **Two-line view** (`1bcedd2`; `player-staff.js` rewritten, `player.js`,
  `player-staff-model.js`, `templates/player.html`, smoke test + stub).
  The current line on top, the line played next below, shifting up one
  line at a time. `PlayerStaff` owns two slots, each its own SVG; API is
  now `prepare(norm, ranges)` + `show(top, bottom, { active, animate })`.
  `viewFor` / `nextLine` choose the pair; `drawLine` is the single draw
  point for `showLine` and `listenTurnTo`. "Lines 1 | 2" in the Mode card
  (`songlab_player_lines`, default 2). The 30 % slide-and-fade is
  replaced by a 150 ms one-line shift; non-forward moves cut. Smoke test
  gains a `two-lines` scenario (8 scenarios).
- **Uniform staff size** (same commit). Each line is one system justified
  to a fixed page width (`breaks: 'encoded'` + `<sb/>` from `toMEI`'s new
  `systemBreak` option, `minLastJustification: 0`), so a dense line
  tightens instead of shrinking. Every line is engraved once at load and
  every slot gets the same height, top staff lines aligned. Past 65 % of
  natural width a line gets a wider page (drawn smaller) with a warning.
- **MusicXML importer** (`7a4ea41`; `tools/pieces/musicxml_to_norm.py`,
  new, standard library only). Staff 1 → rh, staff 2 → lh whatever the
  part is named; time, key, clefs, lines, tempo, `tempoMarking`, repeats
  and marks from the file with a flag for each; `--bars`, `--play-order`,
  `fingering` per event, re-import keeps hand-written fields unless
  `--fresh`; refusals name the bar. Test:
  `tests/pieces/test_musicxml_to_norm.py` (37/37) over hand-written
  fixtures in `tests/fixtures/musicxml/` (expected files are not named
  `norm-*.json`, so the picker never lists them).
- **Repeats and navigation marks on the staff, display only** (same
  commit; `player-staff-model.js`, 87/87). New optional norm fields
  `repeats: { start, end }` and `marks: { segno, coda, toCoda, dsAlCoda,
  dcAlCoda, dsAlFine, dcAlFine, fine }`, each a bar list. Repeat barlines
  sit on the measure, so they draw at line edges; signs above beat 1,
  text marks right-aligned above the end of the bar; "To Coda" carries a
  small coda sign. Playback is untouched.
- **Keyboard minimum** (same commit; `pieceRange` / `minSpan` in
  `player.js`). Under four octaves → whole octaves C to C, piece near the
  middle. Carol is unchanged (F2–F6, exactly four octaves with the
  margin); Run Rudolph Run C2–C6, the duet part C1–C5.
- **Run Rudolph Run and its duet part imported** (private, gitignored):

  ```sh
  python3 -B tools/pieces/musicxml_to_norm.py ~/songlab-imports/run-rudolph.musicxml --bars 1-36 --piece run-rudolph-run --title "Run Rudolph Run" --key C --tempo 148 --play-order "1-32,9-32,9-16,33-36" --segno 9 --to-coda 16 --ds-al-coda 32 --coda 33 --tempo-marking "Fast Rock 'n' Roll"
  python3 -B tools/pieces/musicxml_to_norm.py ~/songlab-imports/run-rudolph.musicxml --bars 37-72 --piece run-rudolph-run-duet --title "Run Rudolph Run (duet part)" --key C --tempo 148 --play-order "1-32,9-32,9-16,33-36" --segno 9 --to-coda 16 --ds-al-coda 32 --coda 33
  ```
- `tools/pieces/README.md`: the importer, `repeats`, `marks`,
  `fingering`, `tempoMarking`.

### Diagnosed / decided
- **Two slots, not one two-system render.** `state.line` and
  `staff.range` keep meaning the current line, so auto-paging, loops and
  both transports did not change. One Verovio render with a system break
  would have forced changes to `inDrawnRange`, the extent maths and every
  paging decision.
- **Engrave everything at load.** Finding the tallest line needs every
  line engraved anyway, so the new next line is inserted from a cache
  after the shift and no Verovio call runs during play.
- **Real line heights were about twice the estimate** (410–445 px for
  Carol at a 1366 px column, not 200–260). The staff is now drawn at
  about 60 % of its old size so two lines fit; `PAGE_WIDTH` is the one
  constant.
- **Bars are never unrolled.** The importer writes bars as printed and
  the playing order to `form.playOrder`; the player ignores `form` for
  now. Following the form is the next task.
- **The Soundslice export holds two arrangements back to back** (bars
  1–36 with lyrics and fingering, 37–72 the duet part) and **no D.S. al
  Coda at all**: only the barline repeat (9–32). The marks and the play
  order came in by flag. Its lyrics are scrambled across ten lyric lines.
- **Ties inside a bar are merged by the importer.** The staff model does
  not draw a norm start/stop tie inside a bar (it warned 115 times on the
  duet part); merged notes are re-split and tied by the meter, which
  draws the same thing. The README documents within-bar start/stop as
  legal, so this is a staff-model gap, worked around, not fixed.
- **Ottava is not applied on import.** MusicXML pitches are sounding
  pitches; `mxl_to_norm.py` (Audiveris) shifts them and was left alone.
- **`source`, not `provenance`, names the imported file** (name only, no
  path): `provenance` already has a per-bar shape from `apply_votes.py`.
- **Coda sign in "To Coda"** uses a Verovio `<symbol>` at 60 % size: no
  hack and no extra height, but it draws from a font embedded in the
  SVG, which the headless rasteriser could not show.

### Setup for next session
- Working tree clean after `7a4ea41` apart from these two docs.
- The source file stays at `~/songlab-imports/run-rudolph.musicxml`,
  outside the repo; the fixture test runs an optional 72-bar check on it
  when present.
- Re-running either import command is safe (hand-written fields are
  kept).

### Calibration notes
- Estimating pixel sizes from CSS and Verovio options was wrong by a
  factor of two; measuring with the real toolkit in Node took minutes.
- Trying the MEI in Verovio 6.3.0 before writing the plan settled how
  repeats and marks draw at line edges, and whether the coda symbol was
  a hack.
- Running the staff model over a freshly imported piece caught the
  within-bar tie gap that the importer's own validation could not see.
- On this machine `timeout` is absent and `ls` hung inside a pipeline
  once; `perl -e 'alarm N; exec @ARGV'` bounds a Verovio run.

### Flagged for later
- Chrome checks still open: the coda sign beside "To Coda"; tints and the
  bar marker on lines with marks (they take their height from the line's
  contents, and a long text over a narrow bar could widen that bar's
  rectangle); the shift animation under the beat clock; whether two lines
  fit the screens in use; the keyboard minimum.
- Staff model: draw norm start/stop ties inside a bar, or drop that form
  from the README.
- Importer has seen one real file. Untested: MuseScore exports,
  multi-part files, grace notes, mid-bar clef changes (applied from the
  next bar with an `uncertain` note).
- `--repeat-end none` clears the drawn sign but not a play order derived
  from the file's repeats.
- A loop wrap whose first line is already previewed shifts up instead of
  cutting; say if a cut reads better.
- The distance between the two staves can still vary from line to line;
  only the top staff line is pinned.

### Out of scope / deferred
- Playback following `form.playOrder` (next, read-and-report first).
- Drawing fingering, first and second ending brackets, fermatas, lyrics,
  dynamics.
- New bus events for line changes: the two draw points cover it.



## 2026-11-16 — Cycle of Shells: black-key echo fix, two-part questions at both changes, tutorial Stage 1 (Lesson 3)

On `dev`, three commits: `11c142b`, `cc4bcf1`, `5ed838e`. Checked by
Node self-tests and a stub-DOM smoke run; nothing here has been looked
at in a browser or played on the RD-2000 yet.

### Landed
- **Fixed: silent black keys in the MIDI echo** (`11c142b`). Sampler
  calls were given display spellings ("A♯3"); Tone's parser reads those
  as NaN and the note never sounds. New shared `midiToNoteName` in
  `static/shared/voicing-player.js` (ASCII sharps) is the one source of
  sampler names for the Cycle of Shells echo, `/player` and Hear it.
  Self-test added (299/299): every key 21–108 maps to a name Tone
  reads, has a sample within 3 semitones, and the sample files are on
  disk. Closes the Known Issue from 2026-10-30.
- **Two-part played follow-up** (`cc4bcf1`; core + page + template).
  After the I chord: "Play the note in G7 that has to move." then "Now
  play where it goes." then the explanation. Two tries per part (after
  two misses on part 1 the note is named and part 2 follows), the right
  note in another octave accepted with a note, Skip logs every unasked
  part as skipped. Lap summary gained per-part percentages.
- **Questions at both changes** (`5ed838e`). `followUp` now works for
  ii→V as well as V→I and returns `transition`; log entries carry it;
  `summarizeLap` adds `followUpTransitions`. Setting "Voice-leading
  questions: both changes / V→I only / off", default both, replacing
  the checkbox (a stored `followUp: false` migrates to off). Core
  self-test 124/124.
- **Tutorial Stage 1** (`5ed838e`), from the plan
  `docs/find-your-way-home.md` (added in the same commit):
  - `static/games/cycle-of-shells-lessons.js` (new, pure, 37/37):
    lessons as hand-built step lists — per step the target, the chord
    it comes from, input kind, hint level, show flags, prompt, hold,
    ask. `buildLesson`, `stepUpHints`, `supplyBass`,
    `createHoldTracker`, `lessonTag`.
  - Lesson 3 "Find the smallest movement" at `?lesson=3`: C major, 11
    steps in 4 rounds (copy each shape; hold F, move C; hold B, move F;
    connect all three). Root supplied by the game — sounded, shown
    gold, and added under the played notes before `checkAnswer`.
  - Page (`cycle-of-shells.js`, `templates/cycle-of-shells.html`):
    lesson header with "Back to drill", prompt line, round progress,
    end panel with "Try it in F" / "Back to drill", drill-only chrome
    hidden in lessons, `getState()` reports `hints`, `lesson` and the
    question's `transition`.
  - Guide-tones topic "Try it" links to the lesson
    (`voicing-explainer-content.js`, 46/46).

### Diagnosed / decided
- **A lesson is a custom lap.** The page maps the steps' targets to the
  lap and reads everything else off the step, so the checker, hints
  overlay, questions and log are the drill's own. The only new checking
  code is `supplyBass`.
- **"Hold F" cannot span two submissions.** The detector commits when
  all keys are up (and the pedal disarms it), so the hold rounds are
  single steps: target is the destination chord, the tracker confirms
  the common tone never lifted. Unheld right notes are sent back twice
  (no miss, not logged) and then accepted with a note, so nobody gets
  stuck; playing only the origin shape gets a nudge, not a miss.
  On-screen clicks cannot hold, so they skip the check.
- **Hint fading.** Guided arrows were asked for on both hold rounds, so
  rounds 1–3 are guided and the step-down happens inside round 4 (a
  names pass, then a none pass). Two misses on a step raise the help
  one level for that step only; this replaces "Show me" in lessons.
- **Questions in Lesson 3** are asked on the two hold steps and at both
  changes of the last pass (four). The copy round and the names pass
  do not ask.
- "Try it in F" and "Back to drill" switch in place (no reload, audio
  and MIDI stay up); the F / guided override is for that visit only.

### Setup for next session
- Working tree clean at `5ed838e`.
- First: Dustin's Chrome + RD-2000 pass over `?lesson=3` and a drill
  lap with questions at both changes (prompt line and lesson bar
  layout, the supplied root's sound and retrigger, the hold check, the
  black-key echo).
- Then Stage 2 of the tutorial: Lessons 1 and 2 need full-chord input
  in any order (`tones`), which the step shape names but the page does
  not handle yet; then Lessons 4–5 and a picker.

### Calibration notes
- The stub-DOM smoke for the Cycle of Shells page lived in the session
  scratchpad and is gone with it. If the tutorial grows, give it a home
  like `tests/player/smoke.mjs`.

### Flagged for later
- The guide-tones topic is marked verified and gained one "Try it"
  bullet; noted in its notes line.
- STATUS still lists "Cycle of Shells merge — parked (2026-11-13)"
  under Parked, although the game merged 2026-10-27 and was worked on
  today. Left as written; Dustin to say what it refers to.

### Out of scope / deferred
- Lesson picker, lesson progress across visits, and "ready to advance"
  gating — after more than one lesson exists.


## 2026-11-13 — Player 3: shared beat clock, play-along, pause / resume; drift investigation closed; Feel / anchors + Song notes

Guided-practice track, on `dev`. Committed as `ea74c81`. All of it
tested on the RD-2000.

### Landed
- **Shared beat clock** (`static/player/beat-clock.js`, new, 53/53): one
  clock in beats on Tone's AudioContext with a lookahead scheduler. It
  drives Listen, play-along, the metronome (`metronome.click`) and the
  page turns, so the tempo slider is live and everything stays in phase.
  Listen repeats a loop until stopped, or plays from the current bar to
  the end of the piece. Listen is off `VoicingPlayer`
  (`voicing-player.js` unchanged, still serving `/voicings`).
- **Play-along** ("♪ Play along" / P; `player.js`): the score moves with
  the clock and never waits; the whole piece plays underneath as a soft
  guide (Guide volume, default 35, 0 = click only); a note hit within
  250 ms flashes green, one not played stays faint for the rest of the
  pass. No counts.
- **Quiet timing log** (`static/player/player-playalong.js`, new, 35/35):
  per pass, every expected note (hit / missed, `offsetMs` early negative)
  and every played note; extras carry `extra: true`, `offsetMs: null`;
  `getLastPass()` is the newest pass with a played note, `getPasses()`
  the last 10. Each pass also carries `timebase` clock readings.
- **Event bus + `window.songlabPlayer` controller** — the hook for
  scoring and the coach: `listen`, `playAlong`, `stop`, `pause`,
  `resume`, `setTempo`, `setLoop`, `clearLoop`, `on`, `getLastPass`,
  `getPasses`; events `playalong:*`, `listen:*`, `pass:*`, `note:*`.
- **Pause / resume**: Space, P and the strip buttons pause in place
  ("▶ Resume"); resuming starts at the start of the paused bar with the
  count-in first (`beat-clock` `start({ startBar })`). R and any
  navigation end a paused transport.
- **Sustain pedal** (CC64) for "Sound for my notes"; judging stays by
  keys.
- Tempo and metronome-volume sliders at 44 px targets.

Later the same day (`8298794`):
- **Feel / anchors** (piece data + `player.js`, `player-staff.js`;
  fields in `tools/pieces/README.md`): optional `feel` ("strict" /
  "rubato") shown as a FEEL row on the Piece card, and `anchors` —
  "downbeats" (beat 1 of every bar; barlines tinted gold) or a list of
  bars (a gold tick above each one's downbeat). Carol is `feel:
  "rubato"`, `anchors: "downbeats"`. `note:expected` / `note:played` /
  `note:missed` events carry `anchor: true` for a note on an anchor
  downbeat, for later timing analysis. Information only: no change to
  transport, clock, judging or the timing log.
- **Song notes** (`player.html`, `player.js`): per-piece `songNotes`
  sections `{ id, title, body }` in a panel that slides in from the
  right, opened from a "Song notes" button after the piece title or N;
  Close, Esc and N close it; open / closed remembered per piece; a
  transport under way keeps running. The FEEL value links to the "feel"
  section. A legacy `feelNote` is still read as that one section.
  Carol's Feel section covers rubato, the heartbeat pulse, Chopin, and
  the ostinato / *Shchedryk* background.
- **Fixed: count-in 0 lost the first downbeat's expectations.**
  `timing.reset()` ran after `clock.start()` in `startTransport`; with
  no count-in the clock registers the first downbeat's notes inside
  `start()`, so the reset wiped them and a key on that downbeat was
  logged as an extra. The reset now comes first; self-test added
  (`player-playalong.js` 39/39).
- **`tests/player/smoke.mjs`** (new): the real `player.js` under Node
  with a stubbed DOM and a fake audio clock on real time —
  `node tests/player/smoke.mjs`, ≈ 25 s, 6 scenarios (pause / resume,
  the count-in-0 first downbeat, Song notes, feel + anchors). It found
  the count-in-0 bug. Nothing is drawn and nothing sounds, so it does
  not replace the Chrome / RD-2000 check.
- **Fixed: Space hijacked focused buttons** (`player.js`, after
  `8298794`). The page's global shortcuts took Space even when a button
  or link had focus, so Space on a focused Close toggled Listen instead
  of pressing it. Space / Enter on a focused button or link now belong
  to that control (the handler returns without `preventDefault`); N, P,
  R, Esc and the arrows still work from there, and Space anywhere else
  is unchanged. Smoke scenario `shortcuts` added (7 scenarios now); not
  yet checked in Chrome.

### Diagnosed / decided
- **Drift investigation closed — not a bug.** Play-along offsets started
  near the click (≈ −17 ms) and slid earlier ≈ −15 ms per second at 74 %
  (60.68 bpm). Checked: expected notes and clicks are computed from the
  same clock line (identical audio times in simulation); the key-time →
  audio-time mapping is recomputed from a fresh output timestamp at
  every event; and measured in the browser, the output-timestamp and
  `currentTime` rates against `performance.now()` are both ≈ 0. The
  slide was the player rushing at 60 bpm. Nothing in the mapping was
  changed; the self-test (an on-click player reads ≈ 0 for a 30-second
  pass) and the diagnostics (`timebase.drift`, `__player.clockProbe`)
  stay.
- This is the **first real finding for a future timing coach**: the log
  shows a steady rush at slow tempo, readable straight off
  `getLastPass()`.

### Setup for next session
- Next: kids' track content — Carol for Edie; Feel Good Inc. / Run
  Rudolph Run for Weston — then the warm-up screen, then the practice
  log.

### Flagged for later
- **Fact-check the Feel section before sharing beyond family**: the
  Chopin line (left hand as conductor, right hand free) and the
  *Shchedryk* / Leontovych history were written from memory, not
  checked against sources.
- **Song notes placement / integration — to revisit.** The header
  button + slide-in panel is a first placement, not a settled one.
- After N / Esc closes Song notes, focus is back on the Song notes
  button, so the next Space reopens the panel rather than starting
  Listen (a side effect of the shortcut fix above). Watch for it at the
  piano; the simple change is to drop focus on a keyboard close.

### Out of scope / deferred
- Parked: the Cycle of Shells merge, and the Pi noodle catcher (the Pi
  arrives next week, the week of 2026-11-16).
- Idea parked: a **rubato explorer** — tempo map against the pulse,
  anchor weighting in the timing analysis, a follow-me play-along.

## 2026-11-12 — RD-2000 check passes; MIDI hot-plug + late-device fix; audio wake; collapsible rack

Guided-practice track, on `dev`. The RD-2000 check carried from
2026-11-05, two fixes it turned up, and the rack giving the staff the
screen. All committed as `244dd33`.

### Tested (RD-2000)
- Hands, No stress, the MIDI card (device select, connected light),
  Sound for my notes, playing along with the metronome (feel): all pass.
  Closes the check list from 2026-11-05; 1c No stress is now checked on
  the instrument too.

### Landed
- **MIDI hot-plug** (`static/shared/midi-input.js`,
  `static/games/cycle-of-shells-input.js`, `player.js`): `MIDIInput`
  handles MIDIAccess `statechange` and exposes `onDevicesChanged(cb)`,
  fired once per real change (set of connected inputs or the active
  port), not per raw event. The shell wrapper subscribes once from
  `init()`, releases every sounding midi when the active port changes or
  goes away, re-selects the remembered device by name when it returns,
  and emits `status` + `devices`; the player's light, select and strip
  summary follow. Unplug → grey, replug → green, with the handler on one
  port only. Retires the RADAR thread "No MIDI hot-plug event"
  (2026-10-22). Cycle of Shells benefits too: it already listened to
  `status` / `devices`.
- **Device appearing after a load with zero inputs** (same files): a
  hard reload with the RD-2000 unplugged, then plugging it in, judged
  notes but left "(no MIDI inputs)" and a grey light. Fix: on every
  `statechange` the shared module resolves the attachment from the live
  inputs — the preferred device (by id) if present, else the current one
  if still present, else the first non-DAW port, else none — moving the
  handler to the picked port only; `init()` runs the same resolution and
  now sets `MIDIInput.available` (access granted) apart from its
  "connected" return. The wrapper subscribes to hot-plug whenever access
  was granted, and one `sync(reason)` serves load, hot-plug and a manual
  choice; the player's one `syncDevice()` rebuilds the select, light,
  tooltip and summary from `input.deviceName` / `listDevices()`. Self-test
  29/29 (23 + 6: zero inputs at load, device plugged in later, notes
  heard, handler on one port after five plug cycles).
- **Audio wake on any gesture / first MIDI note** (`player.js`
  `startAudio`): Chrome starts the AudioContext suspended and only lets
  it run after a user activation, and MIDI input is not one. `startAudio`
  now loads Tone first (the old one-shot flag skipped the start before
  Tone was there), runs on every pointerdown / keydown (capture), from
  the Sound checkbox, the on-screen keys, Listen, and from a MIDI note
  arriving while suspended; a 400 ms race against a pending
  `Tone.start()`; when Chrome refuses (no activation yet) the MIDI card
  shows "Click anywhere to turn on sound." until the context runs (the
  context's own `statechange` is watched, so a gesture our listener
  misses still clears it). The pianos preload on the first run.
- **Collapsible rack + summary strip** (`player.html`, `player.js`): the
  five-card rack sits in a `.pl-rack-shell` (grid rows 0fr ↔ 1fr +
  opacity, 150 ms, `inert` + visibility when closed, none under
  prefers-reduced-motion). The nav / status strip became the summary
  strip, 58 px on one row: ← Prev | Line n / m · Bar b | Next → |
  settings summary ("100% · metronome off · count-in 1 · both hands [·
  No stress] [· loop bars 2–3] · ● RD-2000" / "no MIDI"; clicking it
  opens the rack) | ⚙ Controls (`aria-expanded`) | ▶ Listen / ■ Stop |
  ↺ Start over | ✕ Clear loop (only while a loop or a first tap is set)
  | status. The three live buttons moved from the rack into the strip
  (same ids; the Listen card is now tempo + the metronome row, Practice
  the repeat toggles, Move on after and the two hints at 13 px). Cards
  padded tighter. Auto-collapse: the first MIDI note or Listen start
  after the rack was opened closes it — once per opening, never while
  focus or a pointer drag is inside it; "Hide controls while playing"
  checkbox in the Mode card (default on). Open / closed
  (`songlab_player_rack_open`) and the checkbox
  (`songlab_player_rack_auto`) remembered; on load closed when auto is
  on, else as remembered. Debug: `__player.setRackOpen`, `setRackAuto`,
  `rack`.

### Diagnosed / decided
- **Root cause of the late-device bug** was in the shared module, not
  the page: `MIDIInput.init()` returns "connected", so with no inputs at
  load it resolved false, and the wrapper read that as "no Web MIDI at
  all" and returned before subscribing to hot-plug. The shared module
  still attached the port itself on `statechange`, so notes flowed with
  no event to the page. Hence the `available` flag.
- **Unplugging the active device with another port present now falls
  back to that port** ("Remembered device X not found; using Y"), per the
  selection order above; before, it went to "no device" until the
  remembered one returned. The remembered device still reclaims the
  selection when it comes back.
- **Auto-collapse listens to MIDI notes and Listen only**, not on-screen
  key clicks: those are mouse work next to the rack.
- **Live buttons moved, not duplicated**: two Listen buttons on screen
  while the rack is open read wrong; the rack is settings, the strip is
  action.

### Setup for next session
- `dev` clean at `244dd33`. Self-tests: `cycle-of-shells-input.js`
  29/29, `metronome.js` 26/26, `player-listen.js` 19/19.
- **Next:** play-along mode with the metronome, including Listen / play
  past the current line (the page turns with the Transport today; the
  follower and the click need the same across lines).

### Flagged for later
- First MIDI note after a load lags slightly: the audio wake runs on it
  (Tone load + `Tone.start`), so the echo / judging of that one note is
  late. Could pre-warm on the first gesture of any kind (the pointerdown
  / keydown hook already fires; the lag is when the first gesture *is*
  the note). → RADAR.
- The collapsed-strip layout and the 150 ms animation were built
  without a browser pass from Claude Code; Dustin's RD-2000 session saw
  the auto-collapse fire on the first note. Keep an eye on wrapping
  under ~1100 px and on any flash of the open rack at load.

### Out of scope / deferred
- Scoping the game's MIDI choice away from the site-wide default
  (RADAR 2026-10-22) stays open; this session only changed when and how
  the port is picked, not where the choice is stored.


## 2026-11-05 — follow-along player 2a.2 control rack; 2b metronome + count-in

Guided-practice track, on `dev`. The rack was the "light version, mockup
A" prompt drafted on 2026-11-03; 2b is the metronome half of the roadmap
chunk "Listen + metronome on one shared tempo slider". Both built read →
report → build; 2a.2 committed as `456bb8e`, 2b in the working tree.

### Landed
- **2a.2 control rack** (`456bb8e`; `player.js`, `player.html`): five
  cards above the staff — Practice, Listen, Hands / Mode, MIDI, Piece.
  The piece title is the page h1 with a SONG picker in the header; header,
  rack, nav strip, hints, staff and keyboard share one 1400 px width. A
  nav / status strip between the rack and the staff; shortcut hints at
  body size. Start over always visible; a Clear loop button (Esc and the
  button share `cancelLoop()`; Esc now also clears an active loop, not
  just a pending tap). Mute in the MIDI card mirrors the site AudioToggle
  (one state, changed through its button). Piece card with Key / Time /
  Tempo plus a derived Italian marking (`TEMPO_MARKINGS` table by
  quarter-note bpm; an optional `tempoMarking` field in piece data
  overrides it — none set yet). Loop toggles renamed Repeat bar(s) /
  Repeat line(s).
- **2b metronome + count-in** (working tree; `static/player/metronome.js`
  new, `player.js`, `player.html`, one hook in
  `static/shared/voicing-player.js`): a lookahead scheduler (25 ms tick,
  150 ms ahead) on Tone's AudioContext, not `Tone.Transport` (VoicingPlayer
  stops and cancels it on every play / stop); accented downbeats from
  `meterLevels` (beat level, bar start accented; 6/8 → two dotted-quarter
  beats); short sines on their own `Tone.Gain`, apart from both samplers;
  AudioToggle mute skips the sound, not the grid. Listen card bottom row:
  Metronome checkbox (off by default), Volume 0–100 (default 70), Count-in
  0 / 1 / 2 bars (default 1, clicks even with the metronome off, once per
  Listen), all in localStorage. Anchoring: `VoicingPlayer.play(schedule,
  { startAt })` takes a time or a function of `now`, evaluated once
  everything is loaded, right before the Transport starts; `listen()`
  counts in from `Tone.now()`, anchors the click to bar 1 and starts the
  Transport `START_DELAY` earlier, so the downbeat click and the first
  note share one audio time and page turns stay on the Transport. Stop /
  Space during the count-in cancels the Transport's future start (no note
  sounds); `finishListen` stops every click, queued ones included. API
  for the play-along mode later: `start(at, bpm, meter, { bars })`,
  `stop({ countIn })`, `setTempo` (re-spaces from the last click
  sounding), `setVolume`, `countIn(bars, bpm, meter, { at })` → bar 1's
  time; no Listen logic inside. Self-test on a fake clock, 26/26.

### Tested
- By ear and mouse in Chrome: rack layout and wrapping, Start over,
  Clear loop, mute mirror, shortcuts, count-in, click sync with the
  notes, live metronome / volume toggles, remembered settings, cancel
  during the count-in. All pass.
- Still to test on the RD-2000: Hands, No stress, the MIDI card (device
  select, connected light, Sound for my notes), playing with the
  metronome.

### Diagnosed / decided
- **Tempo slider applies on the next Listen**, by design: Listen's
  notes are fixed in seconds when it starts, so the click is fixed with
  them (`metronome.setTempo` exists for the play-along mode).
- **Listen plays once** — the loop range or the current line; there is
  no loop wrap for the click to ride through.

### Setup for next session
- `dev`, working tree: `static/player/metronome.js` (new),
  `static/player/player.js`, `static/shared/voicing-player.js`,
  `templates/player.html`, this log and `docs/STATUS.md`. Dustin commits.
- Self-tests: `metronome.js` 26/26, `player-listen.js` 19/19,
  `meter-rules.js` 125/125.
- **Next:** RD-2000 check of the rack + metronome (the list above), then
  play-along mode with the metronome.

### Parked
- Metronome during play-along: `metronome.js` is built to be driven by
  it the same way Listen drives it.
- "Explain why a transition works" idea — to brainstorm Fri 2026-11-06.


## 2026-11-03 (later) — follow-along player 2a: Listen + tempo slider; 2a.1 fixes

Guided-practice track, on `dev` after 1b / 1c the same day. Roadmap
chunk "Player: Listen + metronome on one shared tempo slider", Listen
half only; the metronome and count-in are 2b. Built read → report →
go-ahead → build, with the Node self-test first; 2a committed as
`ef1eac4`, checked in Chrome by Dustin (page turns, interruptions,
judging gate, Space, tempo persistence all passed), then 2a.1 from that
check's findings (working tree).

### Landed
- **2a.1 (after the Chrome check)**, `player.js`, `player-staff.js`,
  `player.html`; `voicing-player.js` still unchanged:
  1. Echo on its own sampler: `loadEchoSampler()` builds a second
     `Tone.Sampler` from the exported `SALAMANDER_URLS` /
     `SALAMANDER_BASE` (−6 dB Volume → destination, as the shared one);
     `ensureSampler()` uses it for the MIDI echo and clicks, `startAudio`
     preloads both it and Listen's. A MIDI release no longer cuts a
     Listen note of the same pitch; Listen's `releaseAll()` no longer
     silences a held echo.
  2. Echo latency: `triggerAttack` / `triggerRelease` /
     `triggerAttackRelease` for live notes take `Tone.immediate()`
     instead of the default (now + `lookAhead` 0.1 s). `lookAhead`
     itself is untouched: Listen's schedule and the page turns rely on
     it.
  3. Playing colour: purple `#6B4FBB` (`--pl-playing`, both CSS
     fallbacks); the pressed Listen button is white on purple.
  4. Range selection across lines: the capture `pointerdown` that cancels
     a pending tap now spares Prev / Next (`keepsPending`); the arrows
     never cancelled. The status line adds "(on line k)" while the
     pending bar is off the drawn line; the dashed pending tint is kept
     by the staff across renders already.
  5. Tempo slider 25–200 % in 1 % steps (`TEMPO_MIN / MAX / STEP`); a
     stored value is clamped by `clampPct`.
  6. With no loop, Listen plays the drawn line (`state.lines[state.line]`),
     not the current bar; the hint reads "Space plays the loop, or the
     drawn line".
  7. Muted: `listen()` returns before touching anything (no banner, page
     unchanged); the banner stays for 'blocked' and 'error'.
- **`static/player/player-listen.js`** (new, pure, 19/19):
  `listenSchedule(norm, { from, to, bpm })` → `{ notes, duration, bars,
  from, to, bpm, secPerQuarter, barQuarters }` in VoicingPlayer's shape
  (seconds from the downbeat of `from`; both hands always; rh →
  'melody', lh → 'bass'). Each note carries `bar / hand / onset / midi`
  and `spans: [{ bar, onset }]` (its attack plus every tie continuation)
  so `player.js` matches `staff.hits` on bar / hand / midi / onset at
  sound time, exactly as `attachIds` does. Ties extend instead of
  re-attacking; a continuation with no attack in the range (a loop from
  bar 11 with the D5 tied in from bar 10) sounds as a fresh attack at
  its own onset (Listen only; `buildSteps` unchanged); rests and graces
  skipped; every note cut at the range end; nothing starts before
  `from`. Bar length from `meterLevels(norm.time, norm.beatsPerBar).bar`.
  `pieceBpm(norm)` → `{ bpm, assumed }` (90 when the norm has no tempo),
  `tempoLabel(pct, bpm)` → "60% · 49 bpm". Self-test cases: seconds at a
  bpm, two bars at 82, tie merge across the bar line (spans), clip at the
  range end, continuation at the range start, both hands / roles, rests
  and graces skipped, 3/4 and 4/4 bar durations, a 3-bar tie chain
  (start → both → stop).
- **`static/player/player-staff.js`**: `'playing'` note state
  (`pl-note--playing`, gold `--pl-playing` #D4A03C); `render(norm, bar,
  { to, animate: false })` skips the slide (a hard cut, as with
  prefers-reduced-motion) for Listen's page turns and its restore.
- **`templates/player.html`**: `--pl-playing` token; `pl-key--playing`
  in the key cascade (held < playing < expected < correct < wrong);
  a Listen row under the Loop row: "▶ Listen" button (`aria-pressed`
  while playing), tempo range 25–110 step 5 with the readout, hint
  "Space plays the loop, or the current bar". 2b's metronome toggle,
  volume and count-in go on this row.
- **`static/player/player.js`**: `state.listen` + `state.tempoPct`
  (`songlab_player_tempo_pct`, default 100, same try/catch pattern;
  slider `input` updates the readout and storage, read at `play()` time
  so a change applies on the next Listen). `listen()`: range = the loop
  or `state.bar`; schedule at `pieceBpm × pct`; banner when the tempo is
  assumed; clears the follower's paint (states, dim, marker, expected
  keys; held keys stay), builds `hitIndex` from `staff.hits`, plays on
  one module-level `VoicingPlayer`. `onNote` lights / clears every
  drawn id of the note's spans and `pl-key--playing` with a per-midi
  refcount (doubled pitches). `judge()` returns at once while
  `state.listen.active`, so MIDI and clicks still sound per the existing
  rules but nothing is judged, counted, recorded or clocked.
  `scheduleTurns`: for each bar whose line differs from the one that
  will be drawn, `Tone.Transport.scheduleOnce` at `bar.time −
  TURN_LEAD` (0.15 s; VoicingPlayer plays 80 ms after the schedule
  time) → `Tone.Draw` → `listenTurnTo(line)`: `staff.render(…, {
  animate: false })` directly (not `showLine`: state.line / state.bar /
  follower untouched), re-index, re-light sounding notes (a tied D5 lights
  in bar 11 as the page arrives). A turn already due runs at once. The
  player's own `Transport.cancel(0)` on stop / end clears the turns.
  `stopListen()` → `VoicingPlayer.stop()` → `onEnd` (synchronous) →
  `finishListen()`: active false, token bumped (late callbacks dropped),
  gold cleared, button reset, `showLine(state.line, { bar: state.bar,
  keep: true, animate: false })` when the page was turned else
  `paintStates()`. A `play()` that returns `{ played: false }` runs the
  same restore, with banners for muted / blocked / error. A stop while
  `play()` is still loading restores at once and stops the playback as
  soon as `play()` reports it started, with no page turns scheduled.
  `stopListen()` is the first statement of `stepLine`, `stepBar`,
  `restart`, `setLoop` (Repeat bar / line, second tap, "Loop these"),
  `clearLoop`, `onBarTap`, the hands change, `setNoStress`, `load` and
  `unload`. Space in the page keydown (same input / select / textarea
  filter as the arrows; `preventDefault` so a focused button does not
  click as well). Header comment and `window.__player` (`listen`,
  `stopListen`, `tempo` get / set, `listenPlayer`) updated.
- `voicing-player.js` unchanged.

### Diagnosed / decided
- **Page turns on the Transport, not from note callbacks.**
  VoicingPlayer only calls back per note; turning on the first note of a
  new line would show the line after Verovio's render, late by the render
  time. Scheduling on the running Transport (started from 0 by `play()`)
  with a small lead gets the line up before its first note in the common
  case, and `relightSounding()` after the render makes correctness
  independent of the lead.
- **Ids at sound time, not precomputed.** `staff.hits` only covers the
  drawn line, so the schedule carries `spans` and the page keeps a
  per-render index keyed by bar / hand / midi / onset; checked against
  Carol bars 9–12: every span of every note resolves, the tied D5 to
  `pl-b10-1-3` + `pl-b11-1-0`.
- **A tie continuation at the range start plays** (fresh attack at its
  onset) in Listen only; the follower still makes no step for it.
  Decided with Dustin after the report flagged the silence a loop from
  bar 11 would otherwise have.
- **Shared sampler.** `VoicingPlayer.stop()` / end call `releaseAll()`
  on the same Tone.Sampler the MIDI echo used, and the echo's
  `triggerRelease` stopped every active source of that pitch, Listen's
  included. Accepted for 2a; fixed in 2a.1 with a second sampler instead
  of touching `voicing-player.js`.
- **No MIDI-stop bug.** The Chrome check first looked like a MIDI note
  stopped Listen; a read-only trace found no path from `noteOn` to the
  restore, and Dustin confirmed: with no loop, Listen played one bar and
  simply ended while he was playing. Hence 2a.1's "the drawn line"
  default.
- **Echo latency** was the `lookAhead`: every un-timed `triggerAttack`
  lands 100 ms after the gesture. `Tone.immediate()` for live notes
  only.
- **2b must not use Tone.Transport**: `play()` and `stop()` stop and
  cancel it. The metronome gets its own clock.

### Setup for next session
- `dev`, working tree: `static/player/player-listen.js` (new),
  `static/player/player-staff.js`, `static/player/player.js`,
  `templates/player.html`, this log and `docs/STATUS.md`. Dustin commits.
- Self-tests: `player-listen.js` 19/19, `player-follow.js` 89/89,
  `player-trouble.js` 30/30, `player-staff-model.js` 77/77,
  `meter-rules.js` 125/125.
- 2a and 2a.1 checked in Chrome with the RD-2000 (2026-11-03): echo latency,
  held note vs the same Listen pitch, held note through Stop, purple, cross-line
  tap, 25–200 % slider, line by default, quiet mute. All pass.
- **Next:** the control rack prompt (light version, mockup A: Practice / Listen /
  Hands / Mode / MIDI modules, Start over always visible, shortcut hints at body
  size, mute in the rack, slots for 2b), drafted in chat. Then 2b metronome +
  count-in.

- The original 2a steps, for reference:
  1. Repeat line on line 1 (bars 1–4), slider to 60 % (readout "60% ·
     49 bpm"), press ▶ Listen: the button reads ■ Stop, blue / green
     paint and the bar marker go, both hands light gold on the staff
     and the keyboard as they sound, the loop tint stays; after ~14.7 s
     the button resets and the follower is back where it was (status
     line shows the same step and the same "pass N").
  2. Tap bar 3, then bar 6 (loop 3–6), Listen: the staff cuts to line 2
     (no slide) just before bar 5, the gold continues, and afterwards
     line 1 is back with bar 3's colours. Then Prev / Next, Shift+→, R,
     Repeat bar, a hands change and No stress mid-playback: each stops
     the playback first and then does its usual thing.
  3. With "Sound for MIDI notes" on, play keys on the RD-2000 during
     Listen: they sound and show grey (held) but no blue / green / red,
     `wrong:` does not change, and `__player.practice.playedMs` is the
     same before and after.
  4. Space toggles Listen / Stop from the page (not while the slider or
     a select has focus); Esc still cancels a pending tap.
  5. Reload: the slider keeps its percentage
     (`localStorage.songlab_player_tempo_pct`).
  6. Mute via the header speaker icon, press Listen: banner "Sound is
     muted …", page restored at once.
- RD-2000 check still owed for 1b and 1c; trouble thresholds want tuning
  from real `console.table` rows.

### Flagged for later
- `TURN_LEAD` 0.15 s is a guess at Verovio's render time for a 4-bar
  line on the Mac mini; if the first chord of a new line lights late,
  raise it (the turn cannot be earlier than the previous line's last
  bar in practice, so there is room).
- A `Transport.seconds` read guards against scheduling a turn in the
  past; if Tone ever reports a turn that never fires, that is the place
  to look.
- The Listen row's hint duplicates what the keydown filter implies; drop
  it when 2b fills the row.
- The second sampler decodes the Salamander mp3s twice (~2 MB each
  way); fine on the mini, worth remembering if a third consumer appears.

### Out of scope / deferred
- Metronome, count-in, volume and a mute control in the controls row
  (next prompt). Listen for the selected hand only (decided: both hands
  always). Playing the whole piece — one more button when wanted.

## 2026-11-03 — follow-along player loop chunk 1b + 1c: trouble spots, per-hand loop counts, "No stress" mode

Guided-practice track, on `dev` after 1a (`7c96992`, loops) earlier the
same day. 1b landed as `396ba72`; 1c is in the working tree for Dustin
to commit (five files, below). Built in the read → plan → build → docs
shape, each step with Node self-tests; the page was driven from console
snippets, not the RD-2000.

### Landed
- **1b — per-hand loop counts** (`player-follow.js`): `setLoop(from, to,
  { exitAfter, resume })` takes a `resume: { pass, cleanStreak }` seed
  for a new loop on a fresh follower; `createLoopCounts()` keeps
  { pass, cleanStreak } for lh / rh / both for one range. `player.js`
  saves the active hand's counts in `syncLoop` and passes the incoming
  hand's back on a hands change, so LH → RH → LH resumes LH's count. A
  new range, clearing the loop and R reset all three. Status shows the
  hand while looping LH / RH.
- **1b — trouble spots** (`static/player/player-trouble.js`, new, pure;
  30/30): `createPassRecorder` (per step misses, anticipations, ms from
  becoming current to completion; first step of a pass and first step
  after a line change unmeasured), `scorePass` (median step time;
  stumble = ≥ 1 miss, slow = ≥ `HESITATION_FACTOR` 3 × median and ≥
  `HESITATION_MIN_MS` 1000; problems / steps ≥ `BAR_THRESHOLD` 0.34
  flags a bar; neighbours merge; `TOP_N` 3 by misses + slow steps),
  `troubleLabel`, `createPassHistory` + `passKey(piece, hands, from,
  to)`, `shouldSuggest` (from pass `MIN_PASS_TO_SUGGEST` 2), `passRows`
  for `console.table`. `player.js`: a pass is recorded from the moment
  the follower sits at the first step of its range (`syncPass`: load,
  restart, loop set / wrap, navigation to the start) and ends on done /
  wrap / exit (`endPass`); any other jump cancels it. Trouble row under
  the loop controls with one "Loop these" per range (calls the 1a
  `setLoop`), third staff tint `trouble` (coral), cleared when a loop
  starts or the piece changes; "Clean pass!" when nothing is flagged.
- **1b fixes:** the module-level `history` constant shadowed
  `window.history`, so `load()` threw at `replaceState` into its catch
  ("Could not load …" banner on every load) — renamed `passHistory`,
  cleared on piece load, kept across R. `syncPass` logs recording
  starts and cancels so a lost pass is visible in the console.
- **1c — forgiving follower** (`player-follow.js`, 89/89):
  `createFollower(steps, { mode: 'strict' | 'forgiving', lookahead = 3
  })`, `setMode`, `mode`, `skippedNotes(step)`. Strict is the old code
  path moved into a shared `finish` helper (all earlier tests
  unchanged). Forgiving: (1) a current-step note counts there first;
  (2) otherwise the next steps are searched — the whole window after a
  partial chord, only the next step from nothing pressed, never past a
  loop's last bar; (3) found → the passed-over steps are skipped (their
  unpressed notes remembered, plain on the page) and the note counts at
  the new step; not found → `stray`, never advances, never dirties a
  loop. Forgiving loops wrap but never count clean and ignore
  `exitAfter`.
- **1c — page:** "Mode · No stress" checkbox between Hands and Sound
  (`songlab_player_no_stress`, off by default); `stray` does nothing (no
  red, no count); skipped notes stay plain; status without the wrong
  count; Done = "Nice — you played it through!"; no trouble recording,
  row or tint (and `__player.trouble` cleared so no stale strict
  suggestion is readable); "Move on after" disabled with the hint "No
  stress: loops run until turned off". Toggling keeps the position
  (`setMode` on the live follower) and cancels / re-syncs the trouble
  recording. `__player.setNoStress(bool)`.
- **Practice-log hook:** `practiceEvent(type, detail)` in `player.js`
  is the one funnel (`load`, `pass`, `mode`; console.debug for now) the
  future `createResultLog` will hang off. `state.practice.playedMs` from
  `createPracticeClock` in `player-trouble.js`: gaps between note
  attacks up to `IDLE_GAP_MS` (30 s) count; a longer gap adds nothing
  (not the cap). Same in both modes.
- **Staff fix** (`player-staff.js`): `_measureBox` lifted the measure's
  `pl-bar-*` rects to measure the bare bbox and restored each before its
  saved `nextSibling`; when the marker and a tint sat side by side as
  first children the anchor was itself lifted → NotFoundError in
  `insertBefore` at the end of a looped pass (the trouble tint was the
  first caller to measure such a bar). The anchor is now the first
  following sibling that is not lifted; measures outside the drawn SVG
  are null; `_drawTint` skips them.

### Diagnosed / decided
- Trouble spots are suggestions, not grades: one bar score is problem
  steps / steps, so hunting around on one step is one problem. One
  stumble in a three-step bar (0.33) stays under the 0.34 threshold on
  purpose; two problem steps, or one in a two-step bar, flag it. The
  hesitation floor (1 s) keeps a synchronous console run from flagging
  everything.
- Pass history is keyed by piece, hands and range: a hand's first read
  is also a first read. "Clean pass!" shows on any pass, suggestions
  only from the second.
- The catch-up clause "the next step's pitch set doesn't also match the
  current step" is satisfied by construction: a note is only looked up
  ahead after the current step has declined it (Carol's repeated D6s go
  to the current step). Recorded in the follower header.
- A hands switch mid-pass forgives that pass's misses so far (`dirty`
  not carried); switching back to strict mid-loop continues the same
  pass number.
- The "history resets on restart" report could not be confirmed from
  the code or a Node replay of the snippet (pass 2 → 2); the shadowing
  bug and the recording logs went in instead. If it recurs, the
  `[player] pass recording cancelled at step …` line names the cause.

### Setup for next session
- `dev`: 1b committed (`396ba72`); 1c + the `_measureBox` fix in the
  working tree — `static/player/player-follow.js`, `player-trouble.js`,
  `player-staff.js`, `player.js`, `templates/player.html` — plus this
  log and `docs/STATUS.md`.
- Self-tests: `player-follow.js` 89/89, `player-trouble.js` 30/30,
  `player-staff-model.js` 77/77, `meter-rules.js` 125/125.
- RD-2000 check still owed for 1b and 1c, and the trouble thresholds
  want tuning from real `console.table` rows (every pass logs them).
- Strict snippet (Carol loaded, hands Both; two passes with a miss per
  step in bars 6–7, then "Loop these"):
  ```js
  await (async () => {
    const P = window.__player, sleep = ms => new Promise(r => setTimeout(r, ms));
    const BAD = new Set([6, 7]);
    const run = async label => {
      P.restart(); await sleep(400);
      while (P.follower && !P.follower.done()) {
        const s = P.follower.current();
        if (BAD.has(s.bar)) { const nx = P.steps[s.index + 1]; let w = [...s.expected][0] + 1; while (s.expected.has(w) || (nx && nx.expected.has(w))) w++; P.noteOn(w); P.noteOff(w); await sleep(300); }
        for (const m of s.expected) { P.noteOn(m); await sleep(50); P.noteOff(m); }
        await sleep(120);
      }
      const t = P.trouble;
      console.log(`${label}: wrong ${P.state.wrong} · ${t && t.suggested ? 'suggested: ' + t.score.ranges.map(r => `bars ${r.from}–${r.to}`).join(', ') : 'no suggestion yet (pass ' + (t ? t.number : '?') + ')'}`);
    };
    await run('pass 1'); await run('pass 2');
    document.querySelector('#pl-trouble button').click(); console.log('loop:', P.state.loop);
  })();
  ```
- No-stress snippet (one dropped note and one stray key per bar; expect
  done true, wrong 0, the cheer in the status line):
  ```js
  await (async () => {
    const P = window.__player, sleep = ms => new Promise(r => setTimeout(r, ms));
    P.setNoStress(true); P.restart(); await sleep(400);
    const steps = P.steps, seen = new Set(); let drops = 0, strays = 0, rescues = 0;
    const nearby = (i, k) => steps.slice(i, i + 4).some(s => s.expected.has(k));
    while (P.follower && !P.follower.done()) {
      const s = P.follower.current(), first = !seen.has(s.bar); seen.add(s.bar);
      if (first) { let k; do k = 36 + Math.floor(Math.random() * 48); while (nearby(s.index, k)); P.noteOn(k); P.noteOff(k); strays++; await sleep(80); }
      const notes = [...s.expected];
      for (let i = 0; i < notes.length; i++) { if (first && i === 0) { drops++; continue; } P.noteOn(notes[i]); await sleep(50); P.noteOff(notes[i]); }
      await sleep(100);
      if (P.follower.current() === s) { const nx = steps[s.index + 1]; if (!nx) { P.noteOn(notes[0]); P.noteOff(notes[0]); rescues++; } else for (const m of nx.expected) { P.noteOn(m); await sleep(50); P.noteOff(m); } }
    }
    console.log(`done ${P.follower.done()} · drops ${drops} · strays ${strays} · rescues ${rescues} · wrong counted ${P.state.wrong} · status "${document.getElementById('pl-status').textContent}" · playedMs ${P.practice.playedMs}`);
  })();
  ```
- Practice-clock check: note `__player.practice.playedMs`, wait 31 s,
  play one note — it must not grow.

### Calibration notes
- Two scoring fixtures were wrong before the code was: a one-stumble
  bar scored 0.33 against a 0.34 threshold. Checking the arithmetic of
  a synthetic fixture before writing the assert would have saved a run.
- A browser error report with a plausible theory ("history resets on
  restart") deserved the Node replay before any fix; the replay said
  no, and the real defect nearby (the `history` shadow) was found by
  grepping the name, not by following the theory.
- The `_measureBox` crash only reproduced with a fake-DOM simulation of
  the lift / restore; worth keeping that pattern for DOM-order bugs the
  self-tests cannot reach.

### Flagged for later
- `MAX_RANGE_BARS` for trouble ranges if a whole-piece first read flags
  bars 1–16 on the RD-2000.
- Anticipation looks only at the next step in score order, not at the
  loop start after a wrap.
- `meter-rules.js` still wants its Python mirror
  (`tools/pieces/meter_rules.py`) over the shared case file.

### Out of scope / deferred
- MIDI control of loops, Listen and metronome (steps 2–3), timed
  play-along scoring — per the 1b / 1c briefs.


## 2026-10-30 — follow-along MIDI player: first piece recorded, midi_to_norm, /player Milestone 1

Guided-practice track. The first piece was recorded in Logic from the
RD-2000 and turned into norm by a new MIDI reader; a new `/player` page
plays it back in wait-for-me mode on a grand staff with an on-screen
keyboard. Built in steps from a read-and-report (`/tmp/player-report.md`),
each with Node self-tests; Milestone 1 checked in Chrome with the
RD-2000 at the end of the day. All on `dev`.

### Landed
- First piece: Carol of the Bells (George Winston, easy piano,
  Musicnotes), lines 1–2 = 16 bars, G minor (two flats — the earlier
  notes saying B♭ minor were wrong), 3/4. Private data, gitignored:
  `static/private/pieces/prelude-winston-first-16.mid` and
  `.norm.json`.
- `tools/pieces/midi_to_norm.py` (new, standard-library SMF reader, no
  mido in the pipeline): MIDI tracks RH / LH → norm. Flags `--key` (the
  file's key meta is ignored), `--grid`, `--min-rest` (gaps shorter
  than this extend the note instead of becoming rests), `--title`,
  `--clef HAND:CLEF@BAR`. Minor keys spell the raised 6th / 7th with
  sharps. New optional norm fields `tempo`, `title`, `clefs` documented
  in `tools/pieces/README.md`. Command used for the prelude:
  `--key "G minor" --grid 0.25 --min-rest 0.5 --clef lh:treble@1,bass@9
  --clef rh:treble@1`.
- `/player`: `app.py` routes `/player`, `/player/pieces`,
  `/player/data/<name>`; `templates/player.html`; `static/player/`
  `player-staff-model.js` (norm → MEI, hand-based staves, bar ranges,
  cross-bar ties, clef changes; 34/34), `player-staff.js` (PlayerStaff
  on the shared Verovio toolkit, note states, `setDimmed`),
  `player-follow.js` (steps, `attachIds`, wait-for-me follower; 39/39),
  `player.js` (page glue). `voicing-staff.js` now exports
  `loadToolkit` so the two staves share one WASM instance.
- Milestone 1 behaviour: one bar at a time on a grand staff, MIDI in,
  notes blue / green / red, wait-for-me (a chord = all notes attacked
  since the step began, any order), LH / RH / Both with the other hand
  dimmed, Prev / Next and ← / →, R restart, on-screen keyboard (clicks
  = attack + release, always sound), optional "Sound for MIDI notes"
  echo through the shared Salamander sampler (off by default — the
  RD-2000 sounds itself), status line and Done + Restart.

### Diagnosed / decided
- MIDI input reuses `createShellInput` from Cycle of Shells as-is. It
  has a fixed storage key and no key option, but its `storage`
  dependency is injectable, so the player passes a storage view that
  maps to `songlab_player_midi_device`. No shared-module change.
- Chord semantics in wait-for-me: attacked-since-step, not
  held-together, so a released note never blocks a chord (decided
  before step 4; recorded in `player-follow.js`).
- The player's staff gets its own model (staves by hand, not the
  `/voicings` E4 pitch split) and pages one bar at a time for
  Milestone 1; the model already accepts a bar range.
- The `.mid` is the source of truth; the norm is regenerated from it.
  Recording errors are fixed in Logic's Event List (not by dragging),
  then re-exported under the exact same file name.
- Keyboard states are the player's own classes (`pl-key--*`):
  `vk-key--hit`'s white ring is invisible on white keys.
- `parseNote(midi).name` gives `♯`; Tone's note parser wants `#`. The
  player uses ASCII names. Cycle of Shells passes the `♯` form —
  flagged below.

### Setup for next session
- `dev`, working tree with today's player work (Dustin commits).
  Nothing on other branches.
- Next, in order: tempo + loop; a warm-up screen in the song's key;
  practice logging (`createResultLog` with key
  `songlab_results_player`).

### Calibration notes
- AirPods add ~200 ms of latency in Logic; record wired.
- Logic numbers octaves one lower than SongLab: its C3 = MIDI 60 =
  our C4. Check this before trusting any pitch read off Logic's UI.
- Build-by-numbered-steps with a report file per step and Node
  self-tests on the pure modules worked well again; the browser check
  came once at the end, with the piano.

### Flagged for later
- Move the step-2 route smoke script from the Claude Code scratchpad
  to `tools/check_player_routes.py`.
- Cycle of Shells echo may not sound black keys (passes `♯` note names
  to Tone; `player.js` uses ASCII names). Added to Known Issues.
- `VoicingStaff` should set its Verovio options per render, now that
  it shares the toolkit with `PlayerStaff`.
- Staff splitting is not beat-aware (fine for 3/4; revisit for 4/4
  pieces).
- Multi-bar view (the model already takes a bar range).


## 2026-10-28 — theory-label fixes merged; Levine claims reference; learning-path thesis

Theory-label branch merged into `dev` (Prompts 1, 2, 2.5, 3; branch
deleted). Engine, Theory card and content now agree with Levine on
degree labels, alterations and shapes. A numbered Levine claims
reference was added so content fixes can cite a page. Decided what
SongLab is: a learning path through jazz harmony, with the books as
references.

### Landed
- Engine: chord-type degree labels, -/+ alterations, Δ, 11 new chord
  types, 7alt.
- Theory card: guide tones by pitch, quality-aware shapes named by
  bottom note, Levine major forms, root clause, sus and ♭13-on-ø
  wording.
- Tone pools for alt and ø.
- Content rewrites and verified-topic fixes.
- `docs/reference/levine-claims.md` — numbered Levine claims with page
  refs.

### Diagnosed / decided
- SongLab's thesis is a learning path through jazz harmony: hear,
  explore, practise, find in a real piece. The books are references,
  not the spine.
- Each unit opens with a skip-if-you-know-it check-in.
- Path doc planned for Friday.

### Setup for next session
- Thu: pieces pipeline — generalise `review_page.py` and
  `norm_to_voicing.py`, finish I Got Rhythm.


## 2026-10-27 — cycle-of-shells merged; platform audit; docs truth pass

Housekeeping day, no feature work. The ii_V_I walkthrough got its
missing `concept_specifics` (Dm7 and G7 steps, `4316f8a`), then
`cycle-of-shells` was merged into `dev` and the merged branches
cleaned up. A platform audit was written from a read of the whole
repo, and the docs that misled every session start were brought back
in line with the code.

### Landed
- `cycle-of-shells` merged into `dev` after the ii_V_I
  `concept_specifics` fix; branches `learn-topics`, `voicing-explorer`
  and `cycle-of-shells` deleted (all merged). `dev` remains the only
  active branch.
- `docs/AUDIT-2026-10-27.md` — platform audit: §1 info-pill and
  /learn explainer bugs (the "definitely wrong" set shows on every
  bar), the three content systems that don't know about each other;
  §2 public-pieces pipeline gaps; §3 platform inventory by area,
  duplication, misleading docs, branch state, the before-any-deploy
  hardening list; §4 this week's plan.
- Docs truth pass (`68ce7cc`): STATUS header and current state
  rewritten (branch list, no deploy, local run on port 5001),
  CLAUDE.md reference-doc tiers (current / architecture / parked /
  stale) and rules, README, KNOWN-ISSUES trimmed to a pointer,
  WORKING_STYLE branch name. Two duplicate docs removed:
  `docs/TEST_PLAN.md` and `docs/puzzle-paths-spec.md`.

### Diagnosed / decided
- Roadmap now lives in the audit (§4), not `songlab-build-plan.md`;
  the build plan is marked stale in CLAUDE.md.
- `main` is stale (~138 behind dev) and is not production; fast-forward
  or retire it before any deploy. Railway is gone; nothing is deployed.
- Remaining branch decisions deferred: `cantor` (merge or archive),
  `chord-melody-research` (rename to `archive/`), `archive/skratch-integration`
  (safe to delete).

### Setup for next session
- `dev` at `68ce7cc`, clean. Start from `docs/STATUS.md` and the audit
  §4 for this week's work: the explainer bug fixes first.


## 2026-10-22 — learn-topics merged; Cycle of Shells game, stages 1–4 on branch `cycle-of-shells`

`learn-topics` merged into `dev` (`76c50c2`: Phase 1 topics, SOURCES.md,
tools/pieces). Then a new branch `cycle-of-shells` off that merge for a
Learning game: ii–V–I shell voicings round the cycle of fourths, played
on the RD-2000 and checked chord by chord. One read-and-report, then
four build stages (each with sub-rounds), each ending in a STOP with a
report file under /tmp. Nothing merged to dev yet.

### Landed
- Stage 1 — `static/games/cycle-of-shells-core.js` (pure, no DOM, no
  Tone; 97/97 by the end of the day): the 36 hard-coded symbols spelled
  per key (G♭ then B); `buildLap` with two-band placement — every
  phrase fits E♭3–F4 if any octave/form does, else C3–G4 — "smooth
  entry, jump at the seam"; `describeMove` (voiceMotion for steps,
  pitch-class pairing for re-placements); `checkAnswer` (form-strict,
  octave-flexible; TOO_FEW_NOTES → WRONG_ROOT → ROOT_NOT_LOWEST →
  WRONG_QUALITY → MISSING_GUIDE_TONE → EXTRA_NOTE → WRONG_FORM →
  TOO_WIDE, messages from namedVsPlayed, the omitted 5th never an
  error, COMMON_TONE_MOVED coaching); `createSubmitDetector`
  (lift-to-submit: the most recent held set that persisted ≥ 150 ms,
  else the set after the last note-on; optional pedal submit, where a
  CC64 press commits and lifts never do); `followUp`.
- Stage 2 — `cycle-of-shells-input.js` (17/17): wraps `MIDIInput`
  with a fake-MIDIAccess self-test; device remembered by name under
  `cycleOfShells.midiDevice`, channel 10 (Launchkey pads) dropped,
  per-midi channel sets so RD-2000 layered zones give one on/off pair,
  CC64 → pedal, times from performance.now(). Part A found no
  shared-file change needed in midi-input.js (0x80 handled, system
  bytes ignored, CC64 reaches onCC; no timestamps forwarded).
  `VoicingKeyboard` gained `onKeyClick` (additive).
- Stage 3 — route, `templates/cycle-of-shells.html`,
  `static/games/cycle-of-shells.js` (Scale Builder conventions:
  base.html, game-shell.css, start overlay → Tone.start, two-script
  URL bootstrap); Games menu + landing card; MIDI → detector → checker
  with the previous accepted right hand for coaching; on-screen staged
  clicks + Check; echo through `loadSampler()` (one piano on the page);
  settings (device, echo per device with RD-2000 off by default, pedal
  submit, lap mode, start key) in localStorage; resume; `?key=&mode=`.
- Stage 3b–3f — readability for the piano bench (page-scoped tokens,
  AA-checked accent shades, 84 px symbol, 32–36 px lines, 28 px
  buttons); C1–C6 keyboard full-width (`minKeyWidth` option); hints
  guided / names / none with the guided SVG overlay (ghosted origins,
  arrows, labels above the keys in the target's spelling, rings for
  held notes); cycle-of-fifths indicator (click-to-jump, aria-label),
  placed beside the buttons at 360 px so everything sits above the fold
  at 1440×900; `phraseRecipe` ("Home B♭: start on B♭ and E♭ (1 and 4)
  · root C") and `moveRule` ("G7's 7th, F, falls to E, the new 3rd · B
  stays, now the 7th"; seams "Cmaj7's 3rd, E, rises to F · its 7th, B,
  falls to B♭") verified over every transition of both laps; dual
  labels `noteLabel` ("C♭ (B)") threaded through the core formatters as
  `opts.dual`; red middle-C label.
- Stage 4 — follow-up "Which note moved from G7 to Cmaj7?" after each
  phrase (guide hidden, one note answers via a minNotes-1 detector or
  one click + Check, two tries then the explanation, Skip, never a
  chord miss); result logging in Polyrhythm's ResultDetail envelope via
  `cycle-of-shells-log.js` (7/7; `songlab_results_cycle_of_shells`, cap
  3000); lap summary from `summarizeLap`; "Why shells?" →
  /learn/guide-tones-and-shells; EXTERNAL `game-cycle-of-shells` + a
  Try-it line in the guide-tones topic (still verified; 45/45);
  walkthrough-sidebar concept entries may be arrays, and the Cycle of
  Shells pill carries the walkthrough's home key (`homeKeyParam`), not
  the step's chord root.
- Commits `52f43bd` … `48cd94c` (the last one includes the walkthrough
  home-key fix).
- Evening: bigger guide labels, middle C marker, grand staff beside
  controls (pure staff module, no shared edits), cycle moved left; RADAR:
  held non-chord tones can show double accidentals on the staff.

### Diagnosed / decided
- Range: a single E♭3–F4 band cannot hold both forms in eight of the
  twelve keys ('both' mode), caught in the Stage 1 read-and-report
  before any code. Decision: two bands, preferred first, outer only
  when the forced form has no preferred placement; jumps only at
  phrase seams; 'both' lap mode default.
- Checking: form-strict, octave-flexible; the bass may be any octave
  as long as it is lowest. A lone MIDI tap of fewer than three notes is
  information, not a miss, and is not logged.
- Submission: lift-to-submit with a 150 ms settle so a stray brush or
  a deliberately lifted wrong note reads as intended; with pedal
  submit on, lifts never submit.
- Game shell: hand-rolled state with everything testable in the pure
  core; `game-flow.js` extraction stays deferred to the platform
  audit (Cycle of Shells is now the third hand-rolled game).
- RD-2000 over USB: one input, 0x80 note-offs with release velocity,
  no active sensing; supported without touching midi-input.js.
- Walkthrough pill: the home key lives on `WALKTHROUGHS.<id>.key`
  (all 18 have one); the pill passes it, Chord Spotter keeps the root.

### Setup for next session
- Branch `cycle-of-shells`, clean, all stages committed; `dev` at
  `76c50c2`. Merge after a play-through on the RD-2000.
- The Flask dev server caches templates unless `FLASK_DEBUG=true`;
  restart it to see template changes. Headless checks ran on a private
  instance (`PORT=5077 python3 app.py`) with a small CDP driver kept in
  the session scratchpad.

### Calibration notes
- The read-and-report stage caught the range contradiction before any
  code; the "report and STOP on disagreement" rule paid for itself.
- Every build stage ended in a STOP with a report; small sub-rounds
  (3b–3f, 4b) for layout and wording were cheap because the core was
  already tested.
- Headless Chrome over CDP with a fake `navigator.requestMIDIAccess`
  exercised the real MIDIInput and wrapper; check computed styles, not
  attributes (a `.btn` display rule beat `[hidden]`), and wait out CSS
  transitions before reading colours.

### Flagged for later
- See today's RADAR entries: clickable keys are mouse/touch only; no
  MIDI hot-plug event; a game device choice becomes the site-wide
  default; held notes labelled with sharps by the shared keyboard;
  game-flow.js extraction; ii_V_I walkthrough steps without
  concept_specifics; the transcription-pipeline pass before Body and
  Soul.

### Out of scope / deferred
- Mic input for this game: chroma detection has no octave or voicing
  information, so it cannot check a shell; MIDI and on-screen only.
- Cross-lap history screen: entries are logged, but only the current
  lap is summarised.
- OMR as a project (synthetic degraded scans via Verovio, review UI
  from igr-review): parked; a timeboxed pipeline pass comes first.


## 2026-10-20 — Instructional content Phase 0: example blocks (pure layer, mounter, /voicings deep links)

Branch `learn-examples` off `dev` (`df0e2fc`). One read-and-report,
then three build-then-STOP parts (A pure layer, B DOM + styles, C deep
links) and this docs pass. Every part ran all suites plus check_export
/ check_midi and a headless-Chrome check over CDP. Nothing committed
yet; Dustin's browser check is next.

### Landed
- `mini-markdown.js`: optional `renderBlock(block, opts)` hook on
  `renderMarkdown`, tried before the built-in dispatch; null falls
  through. 28 → 33 tests; a hook that always falls through gives
  byte-identical output to no hook.
- `static/shared/learn-example.js` (new, pure, 34/34): `EXAMPLES`
  registry — symbol, bass, and either a spelled voicing or a shape
  (`applyShape`); label; optional roll, tempo, key; optional piece /
  bar / event (1-based) / matches / bassSource. `resolveExample(id)`
  derives everything else through the engine (`parseSymbol`,
  `namedVsPlayed`, `shapeKey`) and builds a synthetic one-bar
  progression (key C, 4/4, whole-bar chord, `bassLine` with the bass)
  for `buildBarModel` and `buildPlaybackList`. `exampleBlockHook`
  turns a block that is only `[[example <id>]]` into a placeholder
  div; inline references stay literal; unknown ids render a visible
  notice. `PUBLIC_PIECES` allowlist (maple-leaf-rag, fixture), checked
  against fixtures on disk and their titles. Seeds: `c7-shell-3-below-7`
  (related → rag 12.2), `c7-shell-7-below-3`, `c7-rootless-a-form`
  (shape-built: E3 A3 B♭3 D4 = 3 13 ♭7 9), `eb7-shell-in-the-rag`
  (related → rag 16.2).
- `voicing-explainer-content.js`: `renderTopic` passes the hook;
  self-test checks every body reference resolves, summaries carry
  none, and a synthetic topic exercises block / inline / unknown
  through `renderTopic` (34 → 41). `guide-tones-and-shells` carries
  the two C7 shells with one-sentence lead-ins.
- `voicing-keyboard.js`: `height` and `ariaLabel` options (additive;
  defaults reproduce today's keyboard).
- `static/shared/learn-example-view.js` (new, DOM): `mountExamples(root)`
  → per block: label, keyboard (C at/below the bass … B at/above the
  top, ≥ 2 octaves, 84 px), degree line in role colours, staff, ▶,
  link line. One shared `VoicingPlayer`; `owner` block; take-over
  returns the previous button to idle; states idle / loading /
  playing with hints for muted / blocked / error. Staff renders on
  viewport entry (200 px margin) or first ▶; Tone + Salamander on
  first ▶. Keyboard `setPlaying` and staff `setPlaying` follow
  playback. `templates/learn/topic.html` imports it and mounts after
  `innerHTML`; `learn.css` card styles.
- `static/shared/voicing-url.js` (new, 20/20): `parseVoicingsParams`,
  `resolveRequestedSelection`, `voicingsUrl`; `pieceUrl` in
  learn-example delegates to it. `templates/voicings.html`: one-shot
  `requestedSelection` consumed in `load()`; `syncSelectionUrl()` from
  `select()` and `renderEmpty()` (`replaceState`); `switchPiece` drops
  `bar` / `event`.
- Suites: analysis 64, staff 70, playback 95, explore 89,
  mini-markdown 33, content 41, describe 61, learn-example 34,
  voicing-url 20; check_export 25/25; check_midi 0 mismatches.

### Diagnosed / decided
- Reference-by-id over a fenced block: mini-markdown has no fences,
  its blank-line splitter would break multi-line data, and typed-in
  notes are what the self-test exists to prevent. Block-level only:
  a widget cannot live inside `<p>`.
- Strict links need a real bass: bars 9–17 of the rag have
  `bassSource: inferred`, so `eb7-shell-in-the-rag` (16.2) was
  downgraded to related. The only real-bass E♭7 events (bars 2 and 4,
  E♭7/B♭) put the 5th in the bass with the root above — not a shell.
  `bassSource` is authored on the link (the browser cannot read
  fixtures) and verified against the fixture by the self-test; a
  strict link on an inferred bass throws at resolve time.
- The playback model only lets the bass lead a roll when a `bassLine`
  note flagged `arp` attacks with the chord, so the synthetic bar
  carries a one-note `bassLine` (also the staff's bass voice).
- Shared player: `Tone.Transport` is global and `play()` cancels it,
  so a second `VoicingPlayer` on a page would cancel the first.
- Narrow screens: keyboard keeps 28 px keys and scrolls inside the
  card, pre-scrolled to centre the voicing; scaling makes labels
  unreadable, shrinking the range hides notes. 360 px: document
  scroll width = viewport.
- Staff follow-highlight is free: the playback list and the staff
  come from the same bar model, so piece ids match.
- Deep links: a request applies only to the piece it named (dropped
  when the page falls back to the fixture); no event → the bar's
  max-tension event, then written back to the URL; raw `?piece=` still
  goes to `load()` so an unknown name keeps its banner.

### Setup for next session
- Branch `learn-examples`, uncommitted working tree: mini-markdown.js,
  learn-example.js (new), learn-example-view.js (new), voicing-url.js
  (new), voicing-keyboard.js, voicing-explainer-content.js, learn.css,
  templates/learn/topic.html, templates/voicings.html, these docs.
- CDP check scripts live in the session scratchpad only (not in the
  repo); the shape is the Session 6.5 one (Node's built-in WebSocket).
- Dev server on 5001 was already running (Dustin's); mine refused the
  port and was not needed.

### Calibration notes
- A rag link that "looks right" (16.2 is note-for-note the shell) can
  still be wrong on provenance; the bassSource invariant caught the
  distinction the eye did not.
- The load-order check needed real request logs: a `/tone/i` grep
  matched the page URL ("guide-tones"), not Tone.js.

### Flagged for later
- Public pieces track: I Got Rhythm, Body and Soul, Georgia on My Mind
  (1930, US PD since 2026-01-01). Sources must be original 1930
  sheet-music scans; melody + chords added by analysis; comping
  constructed under a new provenance field `voicingSource:
  "constructed"`. US-only (Carmichael, Green not PD under life + 70).
  Just Friends (1931) eligible 2027-01-01. (RADAR)
- Raw `?piece=` name reaches `load()` unvalidated; pairs with the
  private-data-under-`static/` item before any shared deploy. (RADAR)
- Verovio may load at page load on tall windows (200 px observer
  margin reaches the first block). (RADAR)
- `eb7-shell-in-the-rag` is in the registry but on no topic yet.

### Out of scope / deferred
- Phase 1 theory stubs (next). Tension / named-vs-played lines in the
  block (Phase 0 shows notes, degrees, label only). Treble-only staff
  for high voicings. Git (Dustin's).

## 2026-10-17 → 19 — Voicing Explorer Session 6.5: explainer layer, Theory card, dominant rule, piece picker, rag fixes, P6 close-out

Nine build-then-STOP prompts plus read-only checks (P1–P2 on 10-17,
`db3d6b5`; the rest on 10-19: `a4b19a4` P3, `cf6d5ff` P4–P5,
`5d46699` P5 follow-ups, `e04bb53` dominant rule, `fbc59d0` layout,
`690ead8` piece picker, `47d8b24` bass provenance, then the rag symbol
correction and P6). Each prompt ran its suites and a headless-Chrome
check over CDP; nothing private landed in a committed file.
Merged to dev (`df0e2fc`); instructional-content plan written
(`docs/active-plans/instructional-content.md`).

### Landed
- Explainer layer: registry (`voicing-explainer-content.js`, 25
  topics, constants interpolated), `mini-markdown.js`, `info-pill.js`,
  `/learn` pages, panel pills on /voicings.
- `voicing-describe.js`: `describeVoicing` → shape (catalogue of
  shells and rootless A/B forms incl. dominant versions), guide tones,
  colour tones (rubs, "unusual label" heuristics), omissions
  (routine vs notable), motion vs the voiced neighbour, why-ranked by
  the first differing `rankKey` component; inferred basses worded
  "the lowest note".
- Theory card beside the Explore table (sticky, scrolls inside, stacks
  under 1200px); deduped Read more row; quiet stub links; target
  nudges re-rank an open preview; keyboard scales to its panel; page
  max-width 1800.
- Dominant rule (`DOMINANT_RULE`): every candidate keeps the ♭7, ♯11
  also needs the 3rd; bass counts as sounding; original exempt;
  removals reported in the hint and card. Rag 12.2 keeps 6 of 31.
- Piece picker: `/voicings/pieces` route (disk scan, private first)
  and a header select; deep links and fallback text box kept.
- Rag `SYMBOLS` corrected (15 of 27): slash only when the lowest
  sounding note is not the root; Bdim7 left unslashed. No analysis
  number or ranking moved. Provenance stated in `ly_to_src.py`, the
  JSON notes and a header note on the page; source credit (Mutopia
  edition of the 1899 Stark original) in the header meta.
- Exporter `bassSource` (`voice` / `carried` / `inferred`) in the
  schema and all three JSONs; Selected bar tags an inferred bass.
- P6: "Voicings" nav link (base + explorer); Salamander CC BY 3.0
  credit app-wide (base footer, explorer status bar, playback topic).

### Diagnosed / decided
- Sections carry one `kind`; omissions are a separate heuristic
  section, and item-level `kind` marks a heuristic remark inside a
  fact section.
- By ear on rag 12.2: 9+3 without the ♭7 is not dominant, 9+♭7
  without the 3rd is — hence "every candidate keeps the ♭7" rather
  than "needs both guide tones". Decided on one bar; RADAR.
- The rag's symbols were a hand-entered table derived by Claude, not
  computed; the slash slip was systematic (top note of the cluster).
- Bars 9–17 have no left-hand bass voice in the reduction: the
  "bass" there is the lowest chord note (now `bassSource:
  "inferred"`); bars 16–17's real bass dyad on beat 1.5 reaches
  `bassLine` only.
- Playback follow never calls `renderPanels`, so the card does not
  re-render per note; no throttling needed.
- Sticky rarely engages: the card is capped at viewport height and is
  usually the taller column; its internal scroll does the work.

### Setup for next session
- Branch `voicing-explorer`, 29 commits ahead of `dev`; `dev` has not
  moved since the branch point (`57afaa9`). Session 7 = merge.
- `static/private/dont-be-sad.json` regenerated (adds `bassSource`
  only; backup kept outside the repo during the session). The dev
  server on 5001 runs with `FLASK_DEBUG=true` and reloads itself.

### Calibration notes
- Headless Chrome over the DevTools protocol (Node's built-in
  WebSocket, no extra dependencies) made every UI change checkable
  without a browser tool; keep the scripts' shape for Session 7.
- "Build, then STOP" with a before/after list per prompt kept the
  rag symbol fix and the bass-provenance change honest: both changed
  no number, and the comparison scripts proved it.

### Flagged for later
- Private piece data under `static/` answers HTTP 200 directly; move
  before any shared deploy (RADAR).
- Two-voice dominants over a root bass can never carry ♯11 under the
  rule; more listening needed (RADAR).
- Tonnetz and staff do not scale on wide screens; tablet layout;
  favicon 404 (RADAR).

### Out of scope / deferred
- Merging or rebasing (Dustin's). Moving private data out of
  `static/`. Explore register-by-degree factor, 0.5 ranking cliffs,
  piece ceiling (all still open in RADAR).

## 2026-10-16 — Voicing Explorer Session 6: Explore first slice (candidates, shapes, ranking, panel), event-scope bass onset

One read-and-report, then three build parts (core, harvested shapes,
page) with one follow-up round and one playback amendment, each
build-then-STOP. Three commits (`ad44437` parts 1–2, `7ccd8fb` part 3
+ follow-ups, `ea7d7ff` event-scope bass). For a selected event the
page now generates alternative comp voicings, ranks them against a
tension target, previews and auditions them, and swaps one in.

### Landed
- `static/shared/voicing-explore.js` (new, pure, Node-testable):
  `chordTones`, `voicedNeighbours` (nearest events WITH a voicing,
  before and after, on the engine's `barNeighbours`), `eventContext`,
  `generateCandidates` (symbol source + harvested shapes, constraints
  below, `range.fallback`, `skipped` with reasons), `scoreCandidate`
  (reuses `intervalTension`, `melodyTension`, `voiceMotion`,
  `namedVsPlayed`; motion in and out), `rankCandidates`,
  `harvestShapes` / `mergeShapes` / `applyShape`, `pieceCeiling`,
  `expandOverrides` / `applyOverrides` (non-mutating, bar source
  `user`, tie propagation). `selfTest()` 76/76 — every event of the
  fixture, the rag and the private piece scored as itself reproduces
  the engine's total and named-vs-played with melody on and off.
- `static/shared/voicing-analysis.js`: `barNeighbours(progression)`
  exported (predecessor and successor by first occurrence in
  `playOrder`); `_predecessors` delegates to it. 64/64 unchanged.
- `templates/voicings.html`: Explore panel between the detail row and
  the keyboard — target (− / + by 0.5, default the original event's
  total), voices original / ±1, source all / symbol / shapes, ranked
  table of 12 (bass + voicing chips, tension with delta, motion
  in · out, omitted / added, source tags, ● original / ◆ kept), ▶ per
  row (preview + play the event; Shift = the bar; ▶ on the playing row
  stops), Keep / Revert bar / Reset all / Copy JSON (textarea fallback
  when the clipboard is unavailable). Preview renders detail, staff,
  keyboard and Tonnetz from a trial progression without touching the
  selection; Esc, a second click on the row, or any new selection
  restores. Everything reads `state.effective`
  (`applyOverrides(progression, overrides)`); the loaded piece is never
  written. Keys `[` `]` step the preview, `K` keeps, `-` `=` nudge the
  target (skipped in inputs). Detail tag reads `preview` while
  previewing, `user` after Keep. `window.__voicings.explore`.
- `static/shared/voicing-chart.js`: `vc-bar--user` (green 1.5 px
  segment stroke + green bar number; gold when selected), legend entry
  "re-voiced (green outline)". Heights unchanged.
- `static/shared/voicing-playback-model.js`: event scope starts at the
  bass's real onset when the bass was struck earlier in the same bar
  (see below). 95/95.
- Verified in headless Chrome over CDP after each part: preview changes
  all four panels while the selection and chip stay; Play / Shift+Play
  carry the previewed voicing; Keep drops the arranged fade and
  updates the aria tension; Esc and re-click restore; selecting another
  bar clears the preview; bar 43 kept carries into 44 with source
  `user` and the tie drawn; Copy JSON lists 44:0 as propagated; Revert
  43 removes 43 and 44; Reset re-fades 23; ▶ / Shift+▶ / stop; keys
  incl. the in-input skip; rag bar 9's motion reference is bar 4.
  Console clean throughout.

### Diagnosed / decided
- **Explore never re-classifies**: it writes `comp[i].voicing` only,
  never `bass`, `bassLine` or `melody` (module header). Role inference
  is a transcription task (RADAR).
- **Tone pool**: the symbol's named tones (slash bass included) + the
  9th; dominant types (major 3rd + minor 7th, so not 7sus4) also get
  the 13th and ♯11; the natural 9th is skipped when the symbol names an
  altered 9th. Bass pitch class excluded unless `allowBassDouble`.
- **Voice count**: the original's by default, ±1 as an option, bounded
  2–4; an empty original gets 3.
- **Melody rule**: every voicing note below the lowest melody note
  sounding in the event, no unison, seconds allowed and scored. Applies
  with the melody toggle OFF too (generation is toggle-blind; scoring
  follows the toggle). Fallback when no candidate of the wanted count
  fits because the melody dips inside the event: the bound becomes the
  melody note at the event onset, flagged `range.fallback`. Fired 0
  times in bars 21–44 (25 events).
- **Register**: bass + 2 at the bottom (bar 1 has A3 over G3); span
  lowest→highest ≤ 12 (every shape in both pieces fits).
- **Piece ceiling** replaces the fixed C5 for melody-less events: the
  highest comp voicing note in the loaded piece (private G4, rag D♭5).
  Self-limiting by design — Explore never goes above the piece's
  existing comp top there; watch it (RADAR).
- **Harvested shapes**: every comp voicing as degree labels from
  `namedVsPlayed` (written spelling decides) plus its layout above the
  bass, grouped by both. R/3/5/7 drop their accidental at harvest and
  take the target type's version on apply (♭3, ♭5/♯5, ♭7/♭♭7); 9/11/13
  keep theirs and refuse a target that names a different version (a
  9th against ♭9). A degree the target cannot supply (3rd on sus4, 7th
  on a triad) skips the shape with a reason, never substitutes. Shapes
  are exempt from the tone pool and the bass-double rule (the player's
  vocabulary) but not from the melody rule, window, span or voice
  count. Library per piece (private 19 shapes, rag 7), `opts.shapes`
  for a merged one. The three named shapes: "2-3-5 cluster" (9-3-5 over
  2.4.7; bars 1, 5, 9, 13, 14, 33), "pair over slash bass" (7-♯11 over
  6.14; bar 16), "bass–5th–10th shell" (5-3 over 7.16; bar 15). Bar 1's
  cluster applied to Gm7/F reproduces bar 2, to Amaj7 bar 14. Bars
  19–20 (added 11 on Cmaj7, outside the pool) return via their own
  shape. Identical voicings from both sources dedupe into one candidate
  with every tag — bar 1's cluster carries three.
- **Ranking**: target in chart units, default = the pristine event's
  total under the current toggle; distance from target rounded to 0.5,
  then total motion (in + out, to the nearest voiced events — rag bar 9
  looks back past the bare basses of 5–8 to bar 4), then fewer omitted
  named tones. Both numbers shown per row.
- **Persistence**: none this session. Revert (bar), Reset (all), Copy
  JSON (expanded overrides incl. propagated ones, for `score_src.py`).
- **Preview** updates all panels incl. the Tonnetz without changing
  `selectedBar` / `selectedEvent`; Play auditions the preview (bar
  scope by default, with the real lead-in).
- **Tie propagation**: an override on a tied event also applies to the
  next bar's beat-0 event carrying the same original voicing, on down
  the chain (43 → 44); explicit overrides win.
- **`barNeighbours` exported** from the engine rather than duplicated;
  tested from the explore suite so the engine stays at 64. Numbers
  unchanged.
- **Amendment to Session 5 decision 2 (event scope)**: when the
  event's bass was struck earlier in the same bar, playback starts at
  the bass's onset and the chord enters at the event's beat (bar 21:
  F2 on beat 1, chord on beat 2); the pre-event span lights from its
  onset, not as a lead-in. Bass attacking with the chord, and bass
  carried from the previous bar, unchanged. Consequence: in event
  scope a rolled downbeat bass (bar 17) no longer leads the chord's
  roll, matching bar scope.
- Chart `user` bars had no style (they simply lost the arranged fade);
  the green outline was added in the follow-up round.

### Listening — bar 21 (F7 in G major)
- The target dial tracks the ear. Liked: G-D-E♭ (9 13 ♭7), A2-E♭3-F3
  (3 ♭7 R shell), C-A-B♭ (the piece's own 5-3-11). Disliked: A-B-D and
  D-A-B (♯11 without ♭7 — drifts to F Lydian / the home key), E♭-B-D
  (♯11 without the 3rd), B2-G-A (low ♯11 against the root).
- The original ranked #3 at its own target and #12 at target 3.
  Hypotheses recorded in RADAR, to test on other dominant bars before
  encoding.

### Setup for next session
- Tree clean at `ea7d7ff` on `voicing-explorer`, 19 commits ahead of
  dev. Suites: explore 76/76, analysis 64/64, staff 70/70, playback
  95/95, `check_export.py` 25/25, `check_midi.py` 0 mismatches.
- B section (bars 21–44, 25 events) after merging: 1008 candidates,
  90 shape-only, 6 / 29 / 123 per event (min / median / max), 39 shape
  applications skipped with a reason, 15 events with a minor-2nd
  candidate available.
- Next: Session 6.5 explainer layer, then Explore tuning (structured
  listening across bars and pieces), then Session 7 (merge to dev with
  the clean-clone check).

### Calibration notes
- Two expectation slips in part 2 were my guesses, not the data: the
  rag's top comp note is D♭5 (bar 12's second event), not C5; the pair
  shape's key is `7-♯11` because 7ths drop their accidental by design.
  Print the data first.
- A third tag on bar 1's cluster looked like a bug and was the rule
  working: bar 2's minor variant re-voiced on Gmaj7 lands on the same
  notes.
- The ▶ icon never turned to ■ because the table re-rendered before
  playback started and not after; a state-driven re-render needs to
  run after the awaited transition.
- A Python patch script that asserts every anchor before writing
  anything is the right shape; one wrong indentation aborted the
  whole patch and nothing was half-applied.

### Flagged for later
- See RADAR additions dated 2026-10-16 (Explore tuning hypotheses,
  ranking cliffs, piece ceiling, explainer layer).

### Out of scope / deferred
- Persistence of overrides beyond the session.
- Melody instrument on the schema (the melody rule is a piano-solo
  heuristic; RADAR).

## 2026-10-16 — Voicing Explorer Session 5: playback (Tone.js + vendored Salamander), melody toggle, follow highlighting

One read-and-report, then four build parts and three fixes, each in
the build-then-STOP shape. Five commits (`9b548f2`, `cafc6d3`,
`3e9e415`, `8ce3620`, `26be03c`). The page now plays the selected bar
or event on a piano, with the staff and keyboard following.

### Landed
- `static/shared/voicing-playback-model.js` (new, pure, Node-testable):
  `buildPlaybackList(progression, bar, { scope, eventIndex,
  includeMelody })` → `{ tempo, beatsPerBar, scope, bar, predecessor,
  leadInStart, notes, warnings }`, notes `{ midi, name, start,
  duration, role, event, staffId, pieces, leadIn, roll }` in quarters
  from the bar's beat 0. Bar scope is the staff model's voices with
  tied pieces merged (`buildBarModel` supplies the bass merge rule and
  the performance predecessor as `model.prev`; nothing re-implemented),
  tie tails not re-attacked, lead-in from the predecessor. Event scope
  is comp.bass + voicing for the window plus the overlapping melody,
  clipped — what the analysis scores. `toSchedule(playback, {
  arpStepMs })` → seconds with `barStart`, roll offsets, pieces.
  `selfTest()` 89/89: a nine-bar synthetic progression, the fixture,
  the rag, the private piece.
- `static/shared/voicing-player.js` (new): Tone 14.8.49 lazy from the
  app's cdnjs URL (UMD global; shared promise reset on failure, the
  Verovio loader pattern); Salamander sampler lazy from
  `static/vendor/salamander/`; `play(schedule, { onNote, onPiece,
  onEnd })` on `Tone.Transport` + `Tone.Part`, callbacks through
  `Tone.Draw`; `stop()` releases everything. States idle / loading /
  ready / playing / blocked / error; `AudioToggle.isMuted()` respected;
  `Tone.start()` raced against 1.5 s → `blocked` when the activation
  expired during a slow first load.
- `static/vendor/salamander/`: 29 mp3s (2.0 MB) + `README.md` (source,
  commit, author, license quoted verbatim) — `cafc6d3`.
- `templates/voicings.html`: Play button in the chart panel header
  (click = bar, Shift+click = event; "■ Stop" while playing; loading /
  blocked / error / muted hints), `P` / `Shift+P` / `Esc`, any
  selection change stops playback, no auto-play. Melody toggle beside
  it (default off, `&melody=1` in the URL, re-analysis + re-select
  keeping the current event, keyboard melody role, playback). Follow:
  `onNote` → keyboard, `onPiece` → staff, `onEnd` → restore. Keyboard
  sized once per piece (`pieceRange`). `window.__voicings` gains
  `player`, `playSelected`, `setIncludeMelody`.
- `static/shared/voicing-staff.js`: `setPlaying(ids)` lights a set of
  noteheads over the event dim state; `null` restores.
- `static/shared/voicing-keyboard.js`: `setRange(low, high)`,
  `setHighlight` takes one midi or a set, `setPlaying(sounding)` lights
  exactly the sounding keys by role and restores the last `render()`.
- Verified in headless Chrome over CDP after each part: player state
  machine and button text, note counts with melody on / off (bar 16:
  8 / 3), stop on selection change and on toggle, `P` / `Esc`, bar 4
  lights nothing before beat 0 and the carried chord + bass at beat 0,
  bar 17 roll order at ~35 ms, rag bar 2's tied E♭5 lighting each
  notehead in its span, Stop mid-bar restoring the event's colors and
  dim state, keyboard C2–B5 (48 keys) private vs C1–B6 (72) rag and
  back. Console clean throughout. Scripts lived in the session
  scratchpad, not committed.

### Diagnosed / decided
- **Scope (c):** Play = whole bar, Shift+Play / Shift+P = selected
  event; `P` plays, `Esc` stops (Space and Enter belong to the chart's
  focused bars).
- **Lead-in from sounding voices only, capped at one beat
  (`LEAD_IN_MAX_BEATS = 1`).** First cut played from the earliest tied
  onset in the predecessor: bar 4 played all of bar 3. The cap starts
  at `max(earliest tied/held onset, −1 beat)`; predecessor notes still
  sounding there are struck at the lead-in level and held through.
  With melody off, melody ties neither trigger nor extend a lead-in.
  Lead-ins: private 32 of 44 bars with melody on vs 5 off (4, 8, 12,
  20, 44 — the comp/bass tie-ins); rag 5 vs 0 (sixteenth-note melody
  ties, all −0.25).
- **Carried notes light from beat 0, nothing lights before it.** A
  lead-in note sounding into the bar takes the in-bar noteheads of the
  tail it replaces; a carried bass with no notehead in the bar lights
  on the keyboard only; a lead-in note ending before beat 0 never
  lights.
- **Rolls:** bottom to top at `ARP_STEP_MS = 35`, total spread capped
  at 1/3 of the event, every note held to the event end. The bass
  joins the roll only when the bassLine note is flagged arp AND
  attacks with the chord — private bars 17–18 are rolled bass octaves
  on beat 1 under a chord on beat 2, so the bass sounds alone and the
  chord rolls three notes; in event scope the bass is re-struck with
  the chord and leads.
- **Follow:** staff and keyboard show all sounding notes (a voicing
  lights as a chord); selection, detail and Tonnetz untouched;
  selected-event highlight restored on end / Stop.
- **Keyboard range per piece:** extreme written notes rounded out to
  C..B octaves, computed once at load (private C2–B5, rag C1–B6).
- **Melody toggle:** default OFF; OFF removes melody from analysis and
  mutes it in playback, one control; visible "melody on/off" label and
  the Play hint say which; state in the URL, not localStorage. The
  staff always draws melody. The Tonnetz stays comp-only.
- **Salamander, vendored.** Decision 4 was jsDelivr pinned at
  `869b6f8d9cdd`; full GETs of all 29 files returned a 403 "Package
  size exceeded the configured limit of 50 MB" (Tonejs/audio is
  229 MB) plus 404s and truncated bodies on cold paths — my earlier
  HEAD probes had hit cached files. `raw.githubusercontent.com` at the
  full sha served all 29 with CORS and `audio/mpeg` as an interim;
  then vendored (mp3 is already compressed, so the "static files
  served uncompressed" argument against self-hosting Verovio does not
  apply). License from the repo's own `salamander/README` (the
  repository has no license file): "CC-by
  http://creativecommons.org/licenses/by/3.0/ … Author: Alexander
  Holm". The three existing Salamander URL maps are untouched.
- **The page had never passed `includeMelody`** — every number shown
  before today was comp-only. With melody on, totals change in 21 of
  44 private bars (largest: 37 1 → 2.815, 16 2 → 3.556, 28 4.333 →
  5.555) and 4 of 17 rag bars (9 and 13 4 → 4.222, 11 and 15 0 →
  0.292); `maxEvent` changes only in private bar 26 (1 → 0, a tie
  broken toward the earlier event).
- **Correction to the part-1 brief:** the held-bass bars 25–27 are in
  the private piece and write the bass inside each bar; nothing
  carries from a predecessor. No bar in either piece resolves its
  first comp bass through the predecessor; that path is covered by a
  synthetic test only.
- **Node:** 25.8.1 would not launch at session start (Homebrew
  `llhttp` dylib mismatch); Dustin installed v26.12.0.

### Setup for next session
- Tree clean at `26be03c` on `voicing-explorer` apart from this
  close-out's doc edits. Suites: playback 89/89, analysis 64/64, staff
  70/70, `check_export.py` 25/25, `check_midi.py` 0 mismatches.
- Next: Session 6 (Explore, first slice), then Session 7 (merge to dev
  with the clean-clone check).

### Calibration notes
- HEAD requests against a CDN are not evidence of availability; one
  loop of full GETs found what three HEAD probes missed.
- Three test re-runs today came from expectations typed from memory
  (rag tie lengths, same-onset note order, a `const` referenced before
  its line). Print the data first, then write the assertion.
- Monkeypatching `setPlaying` in a CDP session and logging timestamps
  made follow timing checkable without listening.

### Flagged for later
- See RADAR additions dated 2026-10-16.

### Out of scope / deferred
- Scoring melody over a held bass with no chord sounding: computed for
  both pieces, no number would move today (every uncovered pair is a
  non-weighted class). Engine change with re-baselining; deferred.
- CC BY attribution for Salamander app-wide; consolidating the three
  other Salamander copies onto the vendored set.

## 2026-10-15 (evening) — Voicing Explorer Session 4.5 complete: bassLine, bass lookback, staff bass from bassLine, Maple Leaf Rag fixture, engine and page per comp event

Read-and-report for the whole 4.5 session (five goals), then four
commits: steps 1+2 (bass rhythm), step 3 (the public rag fixture
with its converter and MIDI check), step 4a (engine per comp event),
step 4b (the page's selected event). Dustin deleted the staff spike
between 4a and 4b. Session 5 (melody toggle + audio) is next.

### Landed (step 4b — the page's selected event)
- `templates/voicings.html`: `select(bar, eventIndex?)` with
  `state.selectedEvent` (default `maxEvent`), `selectEvent(index)`,
  `stepEvent(delta)` (Shift+←/→, crossing bar boundaries in chart
  order); keyboard and Tonnetz publish the selected event's pitches;
  the staff re-renders only on a bar change and otherwise just
  re-dims.
- `voicing-detail.js` rewritten around `render(bar, eventIndex)`:
  event chips (consecutive identical events collapsed with a count;
  click selects), symbol / bass / voicing / tension of the event,
  motion "into" vs "step" with free voices by written name, rubs
  (comp + melody when present), named-vs-played of the event.
- `voicing-chart.js`: `onStepEvent` option, fired on Shift+←/→.
- `voicing-staff-model.js`: every comp-derived piece carries its
  comp event index (`event`); `voicing-staff.js`: hits carry it,
  `setEvent(index)` dims the other events' comp notes,
  `render(…, { event })`.
- `voicing-analysis.js`: `unmatched[].name` (spelled as written) so
  the page can say "free: B♭3" rather than a sharp-spelled midi.
- Headless at 1400 / 390: private 25–27, rag 9 / 12 / 16; chip,
  staff-note and Shift+arrow selection incl. across 26→27 and 9→10;
  console clean. Self-tests 64/64, 70/70, 25/25, MIDI 0 mismatches.

### Diagnosed / decided (step 4b)
- **Default event = maxEvent** so the chart's stack, the rubs list,
  the keyboard and the Tonnetz agree on arrival; the first-event
  default would have kept bar 26 inconsistent.
- **Dimming scope:** only comp notes of other events dim; `bassLine`
  and melody notes are not per-event and stay bright. Clicking a
  bassLine or melody note rings its key without changing the event.
- **Chips collapse identical runs** (same symbol, bass, voicing) so
  the rag's chord-on-every-eighth bars show one chip ("Bdim7 ×4");
  selecting such a chip selects the run's first event, and
  Shift+arrows still walk the individual events.
- **"n/a (no previous voicing)"** appears where the predecessor's
  last event has an empty voicing (rag bar 8's bare octave basses →
  bar 9), which is correct for the data.

### Landed (step 4a — engine per comp event)
- `voicing-analysis.js`: `analyzeProgression` scores every comp
  event — `events[]` per bar with tension, rubs, melody by time
  overlap, named-vs-played and within-bar motion per event;
  `maxEvent`, `predecessor`, `motionWithin`; each event carries the
  chord `symbol` in effect at its onset and is named-vs-played
  against it (bar 26's second chord against B♭7/F, not the bar's
  first symbol). Per-bar fields kept for
  the page: `total`/`byInterval`/`comp`/`melody` from the max event
  (chart stack = max event), `namedVsPlayed` from the first event,
  `motion` = last event of the performance predecessor → first event
  of this bar. `melodyTension` takes an optional `{beat, dur}`
  window; `_predecessors()` reads `form.playOrder`.
- `voiceMotion`: optimal assignment on mismatched counts (brute
  force over injective pairings, ≤ 5 voices); unmatched voices of
  the larger voicing are free and reported (`unmatched: [{side,
  midi}]`, `matched`).
- `selfTest()` 64/64 with the agreed checks (bar 26 per event and
  with melody, 8 / 1 / 1 motion, fixture bar 5, rag bars 9 and 12,
  single-event regression across all three pieces).

### Diagnosed / decided (step 4a)
- **Max event owns the bar's tension fields; first event owns
  named-vs-played.** The chart stack and the rubs list follow the
  max event; the keyboard and Tonnetz (unchanged until 4b) show the
  first event, so bar 26 is briefly inconsistent on the page (chart
  2 from the B♭7/F chord, detail from the B♭maj9♯5/F chord). 4b's
  selected event resolves it.
- **Melody over a comp rest is unscored.** Overlap scoring stops
  charging melody that sounds before the first comp onset against
  that chord: with-melody bars 17 (5.0 → 4.333), 18 (4.0 → 3.667),
  26 (3.333 → 2.0) and six more B-section bars moved; comp-only
  totals changed only in bar 26 (1.333 → 2, the max rule). A melody
  note over a held `bassLine` note still gets nothing — flagged.
- **Motion by performance predecessor + assignment:** 11 private
  bars gain a motion number that was n/a (counts differed), bar 27
  drops from 10 to 1 (B♭7/F → E♭maj7 is a half-step resolution; the
  old first-to-first pairing compared the wrong chord), bar 37 takes
  bar 28 as predecessor. Unmatched voices are free — the number
  measures how far the voices that continue have to move.
- **Rag bars 9–12 on the engine:** bar 9 four identical dim7 events
  (4 each, within-bar motion 0), bar 10 nothing to rub, bar 11 one
  step of 1 at beat 1 (F♭/C♭ → A♭/C), bar 12 max 2 on the E♭7/D♭
  eighth with within-bar motion 3. Chords every eighth read as
  expected: repeated events, zero motion, one spike where the
  harmony changes.

### Landed (step 3 — Maple Leaf Rag fixture)
- `tests/fixtures/maple-leaf-rag.ly` — Mutopia's source, Public
  Domain, kept so the fixture regenerates.
- `tools/voicings/ly_to_src.py` — limited-subset LilyPond reader
  (relative pitch incl. the chord-first-note rule, Dutch names,
  durations/dots, ties incl. the space-separated `~`, rests, chords,
  `\partial`, volta repeat + alternatives, bar checks; strips
  dynamics, markup, articulations, slurs, clef/stem/change/bar
  commands). Reduces to the score_src grammar: melody = top RH note;
  bass voice = LH single notes and octave dyads; chord voice = the
  rest. Chord symbols are a hand table in the script (ours).
- `tests/fixtures/maple-leaf-rag.src.py` (generated) and
  `tests/fixtures/voicing-maple-leaf-rag.json` (exporter), 17 bars.
- `tools/voicings/export_json.py` — `META` hook: a source module may
  carry title, key, timeSignature, tempo, arrangedFrom, chordSymbols,
  attribution; they override the CLI defaults.
- `tools/voicings/check_midi.py` — stdlib SMF reader + the fixture
  checks (melody/bass onsets and pitches, top/bottom at each onset,
  comp voicing sounding, comp.bass started at or before the chord).
  Downloads Mutopia's MIDI on demand or takes `--midi`. 0 mismatches.
- `tools/voicings/export_json.py` — `build_doc()` entry point,
  `predecessors()` from the play order, octave-doubling exclusion;
  `check_export.py` 25/25 (endings case, four octave cases).
- `tools/voicings/schema.md` — "Public fixture" section with the
  reduction rules; staff-model `selfTest()` rag block (65/65).
- `docs/STATUS.md` updated.

### Diagnosed / decided (step 3)
- **The converter is right where my hand trace was wrong:** the
  pickup chord moves LilyPond's relative reference, so bar 1's LH
  octave is A♭2–A♭3, not A♭1–A♭2. The MIDI settled it in one
  look — exactly what the ground-truth check is for.
- **Two check-design fixes, not fixture fixes:** (1) a looked-back
  `comp.bass` has often stopped sounding by the chord onset (oom-pah),
  so the check now asks whether that bass STARTED at or before the
  chord within the bar, or is sounding; (2) melody ties across bar
  lines (bars 9→10, 10→11, 12→13, 13→14, 14→15) have no MIDI note-on
  at the next downbeat, so the continuation test now carries the
  previous bar's last event.
- **One real artifact, then fixed (Dustin):** bar 17 (second ending)
  took its `comp.bass` E♭2 from written bar 16's last bass, but is
  played after bar 15, where there is no bass voice; the MIDI had no
  E♭2 there (3 mismatches). Rule now: "previous bar" is the
  performance predecessor from `playOrder` everywhere — exporter bass
  lookback (`predecessors()`), staff tie matching
  (`performanceNeighbours()`), and step 4's motion when it lands.
  Rag bar 17's bass is the lowest chord note; MIDI check clean.
- **Octave doublings (Dustin):** an exact octave doubling of the bass
  from the bass voice never joins the comp voicing; non-octave dyads
  still do. Rag bars 5–6 drop F♭3/E♭3 from the voicing; private bar
  17 drops its D4 doubling (tension stays 4, the staff arpeggio spans
  four notes, motion 17→18 becomes computable at three voices). The
  staff self-test re-baselined that one count.
- **Fallback bass vanished from the staff:** with a `bassLine`, the
  model drew the bass voice from it and ignored `comp.bass` — right
  when the bass came from the bass voice, wrong when it was the
  exporter's lowest-chord-note fallback (rag bars 9–15, 17). Fixed:
  a `comp.bass` not matched by the bassLine lookback is drawn as a
  chord note (`bassFromLine()`). The rag crops caught it; the private
  piece never hits the fallback. 70/70.
- **Derived chord symbols (ours, for the PDF check):** 1 A♭ · 2 E♭7/B♭
  · 3 A♭ · 4 E♭7/B♭ · 5 F♭ · 6 F♭, E♭7 at beat 1 · 7–8 A♭ · 9 Bdim7
  · 10 A♭/C · 11 F♭/C♭, A♭/C at 1 · 12 A♭/C, E♭7/D♭ at 0.5, A♭/C at 1
  · 13 Bdim7 · 14 A♭/C · 15 F♭/C♭, A♭/C at 1 · 16 A♭/C, E♭7/D♭ at
  0.5, A♭/C at 1, E♭ at 1.5 · 17 A♭/C, E♭7/D♭ at 0.5, A♭/C at 1.
- **Mutopia's MIDI unfolds the repeat** (`unfold-repeats` in its
  MIDI score block; 144 bars of 2/4), so the check maps each written
  bar to its first occurrence in the fixture's `playOrder` plus the
  half-beat pickup.

### Landed (steps 1–2)
- `tools/voicings/schema.md` — optional per-bar `bassLine[]` (bass
  voice as written: `beat`, `dur`, `note`, optional `tie`/`arp`, one
  note per event); `comp[].bass` redefined by three-way lookback;
  `voicing` definition clarified (chord notes plus any further
  bass-voice notes sounding at the onset); optional document fields
  `chordSymbols: "derived"` and `attribution` for public fixtures.
- `tools/voicings/export_json.py` — `bass_line()` emits the bass
  voice per bar; `bass_for_onset()` implements the lookback (most
  recent bass onset at or before the chord onset in this bar,
  sounding or not; else the previous bar's last bass note when tied
  or reaching the bar line; else the lowest chord note);
  `comp_events` / `convert_bar` / `main` thread the previous bar's
  bass events and beats-per-bar through. Re-export of the private
  piece: comp, melody and symbols byte-identical in all 44 bars;
  only `bassLine` added.
- `tools/voicings/check_export.py` (new) — exporter self-test, 19/19:
  the three lookback branches plus the two no-bass cases, octave
  dyad, chord voice silent, held bass, walk with grace dropped, dyad
  + tie, arp, silent bass; private acceptance for bars 4, 20, 25–27
  and a comp-unchanged diff against the exported JSON.
- `static/shared/voicing-staff-model.js` — bass voice from
  `bassLine` when present (comp events as fallback); bass ties
  matched through the neighbours' `bassLine` (or a neighbour's comp
  bass); arpeggio spans the voicing plus the bass note sounding at
  or most recently before the chord onset; model reports
  `bassFrom`. `selfTest()` 58/58 (eight new cases; one re-baselined:
  bar 26 has 6 comp notes on the staff, not 7, since the bass is one
  held note).
- Verified in headless Chrome on bars 4, 20, 25, 26, 27: walks of
  quarter, quarter, eighth, eighth under the tied-in chord (4, 20);
  dotted-half bass on the downbeat under chords from beat 1 (25–27);
  bar 26 one held F2 under both chords. No tie warnings.
- `docs/STATUS.md` updated.

### Diagnosed / decided
- **"Still sounding from the previous bar"** is implemented as: the
  previous bar's last bass note either carries a tie flag or lasts to
  the bar line. A bass that stopped before the bar line does not
  carry over; the chord's lowest note becomes the bass. The private
  piece never exercises the second or third branch (every chord
  onset has a bass onset at or before it in its own bar), so those
  branches are covered by synthetic cases only.
- **Reductions in `bassLine`, documented not fixed:** grace notes in
  bass walks are dropped (bars 4 and 20 have a grace before the
  eighth-note pair); a bass-voice dyad keeps only its lower note
  (bar 20's opening dyad) while the upper note still reaches the comp
  event's voicing. Both are consequences of the one-note event shape
  shared with `melody`.
- **Rag source decided:** Maple Leaf Rag, Mutopia-2011/11/13-23,
  Public Domain (CC public-domain mark), LilyPond 2.14.2 from a
  reproduction of the 1899 edition, typeset by Chris Sawer. A strain
  (16 bars, written as 17 with the two endings; pickup dropped).
  Conversion through a limited-subset LilyPond reader into the
  score_src grammar so the rag tests the exporter too; the fixture is
  a reduction (melody = top RH note, bass = lower note of octaves, RH
  inner tones dropped), to be stated in `attribution.notes` and the
  schema doc; a mandatory MIDI check against Mutopia's MIDI (every
  fixture note at the same onset and pitch; top and bottom MIDI notes
  at each onset match melody and bass).
- **Analysis per event (step 4) decided:** bar total = max over comp
  events, chart stack from the max event; melody scored per event by
  time overlap (bar 26 with melody becomes 2.0, not 3.333); motion
  last-to-first across bars plus within-bar steps, with optimal
  assignment (brute force over pairings, ≤ 5 voices) when voice
  counts differ instead of n/a.

### Setup for next session
- Tree: Session 4 + tension option B + 4.5 steps 1–2 uncommitted.
  Spike files present, awaiting deletion. Private JSON regenerated
  (gitignored).
- Next: step 3 (rag fixture + `ly_to_src.py` + MIDI check), stop;
  step 4 (analysis per event + page event selection), stop; then
  Session 5.
- Self-tests: `voicing-analysis.js` 64/64, `voicing-staff-model.js`
  70/70, `check_export.py` 25/25, `check_midi.py` 0 mismatches.
- Next: Session 5 — melody toggle and audio.

### Flagged for later
- Keyboard, detail and Tonnetz still show the first comp event; the
  selected-event notion comes with step 4.
- Bass dyads and grace notes in `bassLine` if a piece ever needs
  them (would need `notes[]` or a grace flag on bass events).

## 2026-10-15 — Voicing Explorer Session 4: staff renderer spike, staff panel, two read-only traces

One day, four Claude Code prompts in the read-report-stop-build
shape: a throwaway Verovio-vs-VexFlow spike, the staff panel built
on its findings, then two read-only traces (bars 25–27 through the
pipeline; the zero tension in the same bars) that reshaped the
next sessions. Session 4 is uncommitted in the tree.

### Landed
- Spike at `/voicings/spike-staff` (dev-only route in the
  `if app.debug:` block, `templates/spikes/staff-spike.html`,
  `static/spikes/staff/{spike-staff,to-mei,to-vexflow}.js`):
  Verovio 6.3.0 vs VexFlow 5.0.0 side by side on bars 2, 17, 19,
  one shared bar model, role colors from `ROLE_COLORS`, two voices
  per staff, ties, chord symbols, arpeggio, measured bytes,
  clickable notes, `?split=` and `?tie=` params. Kept for Dustin to
  delete.
- `static/shared/voicing-staff-model.js` — pure bar model + MEI
  converter (`buildBarModel`, `toMEI`, `splitDur`, `SPLIT_MIDI` = 64,
  `selfTest` 46/46). Beyond the spike: triplets as MEI tuplets (bar
  10), all comp events in a bar (bar 26), tie matching against the
  neighbouring bars, accidentals per letter+octave per staff.
- `static/shared/voicing-staff.js` — `VoicingStaff` view: lazy
  `import()` of Verovio's ESM build from jsDelivr (pinned), loading
  / unavailable states, render token so the latest selection wins,
  click → note highlight + `onNoteClick`, tie warnings to console.
- `templates/voicings.html` — Staff panel under "Selected bar";
  `select()` renders the staff; `window.__voicings.staff`.
- `static/shared/voicing-keyboard.js` — `setHighlight(midi)` ring,
  cleared by `render()`. Nine lines.
- `docs/STATUS.md` updated (this entry's companion).
- **Tension option B** in `voicing-analysis.js` (evening, two
  passes): spans reduced mod 12 to a class, `TENSION_WEIGHTS = {1: 3,
  2: 1, 6: 2, 11: 1}` × a per-class octave discount via
  `tensionWeight(span)`; the 13-semitone special case is gone (m9 =
  3 × 2/3 = 2). First pass used one `OCTAVE_DISCOUNT = 2/3` for every
  class, which made major 9ths and 14ths score 0.667 and moved seven
  acceptance numbers. Second pass (Dustin's refinement):
  `OCTAVE_DISCOUNTS = {1: 2/3, 2: 0, 6: 2/3, 11: 0}` — minor 2nds and
  tritones keep rubbing across octaves, major 2nds and 7ths are
  extensions beyond the first octave. Rub labels name compounds (m9,
  m16, TT+8); `voicing-detail.js` spells them out; the chart keeps
  its five buckets (class-1 compounds → `m9`). Documented in
  `tools/voicings/schema.md` "Tension scoring". Self-test 51/51. Under the per-class table only two acceptance
  numbers move from the original exact-span values, both because a
  compound minor 2nd or tritone now counts: private with-melody bar
  16 (2.67 → 3.556, G4 over C♯3 is a tritone + octave) and bar 26
  (2.0 → 3.333, F2–F♯4 is a minor 16th). Fixture bars 1 and 6 and
  private bars 17 and 18 are back at their original values.

### Diagnosed / decided
- **Verovio over VexFlow.** MEI converter 60 lines vs 103 for
  VexFlow's manual staves/formatter/modifiers; per-note color,
  cross-staff arpeggio (`<arpeg plist>`), chord symbols as plain
  `<harm>` text and short tie stubs all come for free. VexFlow's
  partial ties span the whole stave; its cross-staff Stroke needs
  one shared modifier context, which makes VexFlow hide "duplicate"
  rests across staves (bar 2 lost its bass-staff rest, bar 17 its
  treble rest). Cost: 2.15 MB gzipped vs 0.39 MB, loaded lazily on
  the first staff render only. Render time 4–6 ms per bar either way.
- **CDN, not self-hosting.** Flask / gunicorn serve static files
  uncompressed, so self-hosting would ship 7.3 MB instead of 2.1 MB;
  a 7 MB generated file in a public repo runs against the
  binary-artifact rule; Tone.js already loads from a CDN. One
  constant switches it later.
- **Verovio gotchas.** A dangling `@tie` is dropped with a warning;
  `<tie startid tstamp2="0m+4">` and `<tie tstamp="0" endid>` draw
  stubs at the bar lines. The ESM build's factory promise removes
  the classic script's `onRuntimeInitialized` race. SVG fills
  default to black and strokes use `currentColor`, so a dark panel
  needs explicit `color` + `fill: currentColor` on the svg.
- **Tie rule (Dustin).** Outgoing ties draw only when the next bar
  has the same pitch at beat 0; an unmatched flag warns instead of
  drawing; only the last bar draws unmatched. Incoming ties use the
  same matching. Zero warnings across all 44 private bars.
- **Split pitch 64 (E4), not 60.** At 60 bars 2 and 17 left a single
  orphan voicing note on the treble with the arpeggio spanning
  staves; at 64 whole comp chords stay together far more often.
- **Bars 25–27 trace (exporter gap).** Source: bass a dotted half on
  beat 0, chords from beat 1 (bar 26: beats 1 and 2, second symbol
  at 2). JSON: comp events exist only at chord-voice onsets, each
  carrying whatever the bass is sounding, so the bass onset moves
  to beat 1 and takes the chord's duration; bar 26 shows the bass
  as two re-struck quarters. Staff draws the JSON faithfully (rest
  under the downbeat). Same root cause as the dropped walks in bars
  4 and 20: the bass voice has no onsets of its own. Schema v1
  cannot represent a held bass under later chord attacks. Decided:
  Session 4.5 adds an optional per-bar `bassLine[]` (melody-shaped
  events) emitted verbatim from the bass voice; `comp.bass` becomes
  the most recent bass onset at or before the chord onset, sounding
  or not; the staff draws its bass voice from `bassLine`.
- **Tension trace (weight table gap).** `TENSION_WEIGHTS` matches
  exact spans {1, 2, 6, 11, 13} only, so bars 25–27 score 0: bar 25
  (G2 F3 B♭3: m7, m10, P4) genuinely has no weighted class; bar 26's
  F2–F♯4 (25) and bar 27's E♭2–D4 (23) are compound rubs the table
  cannot see; bar 26's second chord (A♭3–D4 tritone) is ignored
  because the analysis reads the first comp event only. Decided:
  option B — reduce the span mod 12 to a class, weights unchanged,
  times an octave discount per extra octave. My claim that one
  2/3 discount "reproduces every acceptance number" was wrong for
  with-melody bars (major 9ths started scoring); the per-class table
  fixed that by design, not by tuning. m9 = 3 × 2/3 = 2 either way;
  bar 26 comp → 1.333, bar 27 stays 0 (E♭2–D4 is a M14, now an
  extension), bar 25 stays 0; bars 6 and 17 comp unchanged.

### Setup for next session
- Tree: Session 4 files uncommitted (two new shared modules, the
  template, the keyboard hook, STATUS, this log). Spike files
  present and untouched, awaiting deletion.
- Order: tension option B (small, separate step) → Session 4.5
  (Joplin rag fixture from an IMSLP edition as public ground truth;
  `bassLine` in schema + exporter; `comp.bass` redefinition;
  analysis over every comp event; staff bass from `bassLine`) →
  Session 5 (melody toggle + audio) → 6 → 7.
- Self-tests: `voicing-analysis.js` 41/41, `voicing-staff-model.js`
  46/46 (both include the private acceptance block when present).

### Calibration notes
- The spike's "cross-staff arpeggio works in VexFlow" was a
  side-effect trap: the screenshot looked right while two rests had
  silently vanished. Probing each event's SVG element caught it.
  Check the DOM, not just the picture.
- Clipped per-bar screenshots over CDP (7 bars × 2 widths in one
  run each) made the visual check cheap enough to repeat after
  every fix.
- Read-only traces after a build are worth their own prompts: two
  short ones today found an exporter gap and a scoring gap that no
  amount of staff polish would have surfaced.

### Flagged for later
- Analysis scores only the first comp event per bar (bar 26's
  second chord never reaches the scorer). Until 4.5 lands.
- Block-chord limit: neither the schema nor `score_src.py` can
  express a held note over a moving inner voice; every comp event
  attacks all its notes together.
- Voice motion is n/a when the voice counts differ between bars
  (`voiceMotion` returns null); a cost-based assignment would fill
  those gaps on the chart's motion row.
- Staff polish: keep each comp chord on one staff instead of
  splitting it by pitch at `SPLIT_MIDI`; beam melody eighths (MEI
  `<beam>`); the "(hold)" marker on carried symbols is plain text.
- `tools/voicings/staff.py` uses print-on-white role colors; the
  page uses the dark-theme tokens. Two palettes for one concept.
- A low-register factor for tension (both notes below ~C3) is a
  separate question from compound intervals; none of bars 6, 17,
  25–27 would be affected.

### Out of scope / deferred
- Self-hosting Verovio: deferred until static files are served
  compressed.
- Audio on note click: Session 5.
- Reverse highlight (keyboard click → staff note): not built.

## 2026-10-14 — Mac mini setup, MIDI multi-port fix, Voicing Explorer Sessions 1–3

Long day, three arcs. Morning: new machine online and two MIDI
fixes. Then a new feature arc, the Voicing Explorer analysis view,
run as three Claude Code sessions in the read-report-stop-build
shape, each gated by a go-ahead. Ended with a working `/voicings`
page verified in a browser, Session 3 uncommitted in the tree.

### Landed

**Setup (Mac mini).** Project venv (Python 3.12, Flask 3.1), Node
25.8, Google Chrome present, no Playwright. macOS AirPlay Receiver
holds port 5000, so `.env` carries `PORT=5001` and `app.py` reads
it; CLAUDE.md's run instruction updated accordingly.

**MIDI (`57afaa9`, on dev).** `midi-input.js` auto-attaches
multi-port devices on init: the Launchkey MK4 enumerates as
separate "MIDI Out" and "DAW Out" ports, and the old
single-input-only branch never attached. Now prefers the port
whose name doesn't contain "DAW".

**Cantor ≤ C4 MIDI regression resolved.** The 2026-05-18 evening
finding (keys at/below MIDI 60 silent on `/cantor`) is cleared;
chromatic check below C4 passes. Not reproducible on a fresh Chrome
profile; probable cause a stale persisted
`localStorage['songlab.cantor.splitPoint']`. Unconfirmed.

**Voicing Explorer Session 1 — read-and-report** (no code).
Grounded the plan in the actual modules:
- `chord-resolver.js` spells sharps-only and requires an exact
  PC-set size, so it cannot name rootless or incomplete voicings
  (Gmaj7 played as G | A–B–D falls to the interval string). Degree
  labels exist only in `keyboard-view.js`'s extension table.
- `keyboard-view.js` places exact octaves only for `source:'user'`
  and never applies `an.color`; role coloring would need a DOM
  overlay keyed on `data-note`.
- HarmonyState has no bass/slash concept; the only octave-faithful
  path is `activeNotes` with `source:'user'`. `toggleNote` clears
  a loaded progression and `setProgression` wipes `activeNotes`,
  so the analysis page must not use `progressionState`.
- Explorer's stage views are a hardcoded switch inside a
  4,263-line template; the reusable contract is the module shape
  (`init`/subscribe/`destroy`), not the template.
- `static/private/` and `tools/voicings/` already existed from
  the morning commit (`1541bff`); the plan's Session 2 housekeeping
  was done.
Build plan updated with a Decisions section (commit `1541bff` for
the plan draft; the Session 1 edits are in the tree).

**Voicing Explorer Session 2 — data model + engine (`0bc91a7`).**
- `tools/voicings/schema.md` (v1). Spelled note names are the
  source of truth; comp is a list of events per bar; the analysis
  uses the first event.
- `tools/voicings/export_json.py`: `score_src.py` → JSON without
  music21. Comp events keyed to chord-voice onsets, including
  bass-voice notes sounding at that moment; bass-voice onsets as
  fallback when the chord voice is silent all bar. Play order
  derived from repeats + endings (matches `build.py`'s 72-bar
  order). `build.py` import path fixed for the moved source.
- `static/shared/voicing-analysis.js`: `parseNote`, `parseSymbol`,
  `intervalTension`, `melodyTension`, `namedVsPlayed`,
  `voiceMotion`, `analyzeProgression`, `toHarmonyNotes`, exported
  `selfTest()`. Intervals from `transforms.js` `CHORD_TYPES`
  (`m9` already exists there as `min9`); seven local types.
  Runner: `node --input-type=module -e "import('./static/shared/voicing-analysis.js').then(m => m.selfTest())"`
  — sidesteps the piped-stdin relative-import problem in RADAR
  because the module resolves imports from its own location.
- `tests/fixtures/voicing-fixture.json`: 12 bars isolating m2,
  M7-vs-m9 by register, slash bass, tritone, duration-weighted
  melody, A7♯11/C♯ → D♯, written B♭ over G → ♭3, motion 6 / null /
  0, hold bar, two-event comp.
- `docs/registry-inventory.md` §9 + coverage-table row.
- 41/41 self-tests; acceptance against the private JSON: bar 2 = 3,
  bar 3 = 1, bar 17 = 4 comp / 5.0 with melody, bar 1 omitted F♯·7
  added A·9.

**Voicing Explorer Session 3 — `/voicings` page (uncommitted).**
- `app.py`: `/voicings` and `/voicings/data/<name>` (name regex
  `^[a-z0-9-]+$`, `static/private/<name>.json` then
  `tests/fixtures/voicing-<name>.json`, `send_from_directory`,
  JSON 404).
- `templates/voicings.html` on the dark tokens, extends base. One
  state object, one `select(bar)` that fans out to chart, detail,
  keyboard, and `HarmonyState.update` with `toHarmonyNotes(...)`.
  No `?piece=` → Don't Be Sad, falling back to the fixture with a
  banner; explicit unknown piece → not-found state.
- `static/shared/voicing-chart.js` (stacked SVG in the five
  interval colors, section brackets, arranged bars faded, motion
  row, `role="button"` bars with aria-labels, roving tabindex,
  ← → stepping scoped to chart focus, horizontal scroll with
  scroll-into-view on phones), `voicing-keyboard.js` (page-owned
  C2–B5, gold/blue/green roles, written spellings as labels),
  `voicing-detail.js` (symbol + tags, bass/voicing chips, rubs
  list, named-vs-played).
- Verified in headless Chrome driven over the DevTools protocol
  (Node's built-in WebSocket + Chrome's `--remote-debugging-port`,
  no Playwright needed). All requested checks passed, plus
  screenshots at 1400px and 390px.

### Diagnosed / decided

- **Placement:** standalone `/voicings` page mounting the shared
  Tonnetz and glow-worm modules. A seventh Explorer stage view
  would hide the Tonnetz while the chart is visible, and Explorer's
  chord-mode machinery (auto-play subscriber, `_suppressAutoPlay`)
  conflicts with bar-by-bar analysis. Departs from the spec's
  "mode within the Explorer"; the composable-panel principle is
  honored at the module level.
- **Spelled names are the source of truth**, midi derived. Degree
  labels come from the written letter (B♭ over G is ♭3, not ♯9);
  strict chord-relative spelling applies only to omitted tones,
  which have no written form.
- **Prototype-vs-engine differences are intentional**, found by a
  44-bar comparison against `dont-be-sad.analysis.json`: motion
  uses sorted upper voices (the prototype compared music21
  chord-voice notes only, so its bar 18→19 = 14 is an artifact;
  engine gives 11); a slash bass counts as a named tone even when
  outside the chord type (B♭maj9♯5/F lists F·5 as present);
  melody-vs-melody intervals are not scored; 0.01 rounding noise
  where the prototype rounded per rub.
- **Tension scoring is exact semitone distance** — only 1, 2, 6,
  11, 13 score. Confirmed from the prototype: 14 and 18 occur in
  the data and were never scored.
- **Keyboard for `/voicings` is page-owned**, not `keyboard-view.js`
  — exact-octave role coloring without a do-not-touch lift.
- **Phone chart squash** was a global stylesheet `max-width` rule
  on SVGs, not a scroll bug; fixed by pinning the chart's width
  inline.

### Setup for next session

- Branch `voicing-explorer`. Committed: `57afaa9` (dev + branch),
  `1541bff`, `0bc91a7`. Uncommitted in the tree: Session 3
  (`app.py`, `templates/voicings.html`, three `voicing-*.js`
  modules), the Session 1 build-plan edits, STATUS, SESSION_LOG,
  CLAUDE.md.
- Private data: `static/private/score_src.py`,
  `dont-be-sad.json` (regenerate with
  `python3 tools/voicings/export_json.py`),
  `dont-be-sad.analysis.json` (the Python prototype's output,
  reference only). None of it is tracked.
- Run: venv active, `python3 app.py`, http://127.0.0.1:5001/voicings.
- Session 4 opens with the Verovio-vs-VexFlow decision for staff
  rendering.

### Calibration notes

- **Reverse-engineer the prototype before building the engine.**
  Reading `dont-be-sad.analysis.json` row by row produced the exact
  scoring rules in an hour and surfaced the chord-voice motion
  artifact before it could be enshrined as "correct".
- **Propose-then-STOP worked three times in a row.** Each session's
  proposal drew one or two corrections (spelled names, comp as
  events, the data route, keyboard navigation) that would have been
  rework after code.
- **"Verify in the browser" means drive it, not curl it.** The SVG
  squash and the scroll-into-view miss were invisible to the
  engine self-test and to route smoke tests; a headless Chrome
  session over CDP caught both in minutes.
- **Spot machine assumptions early.** `python3 app.py` on port 5000
  silently talks to AirPlay on this machine; the 403s looked like a
  Flask problem for one round.

### Flagged for later

- `/voicings` has no nav entry. Decide alongside the
  `/harmonograph` front-door question.
- Exporter v1 drops bass-voice motion under a silent chord voice
  (bars 4 and 20 pickup walks). Session 5 playback will want it —
  a `bassLine` field or per-onset events.
- Base nav stacks tall at phone width on every dark page
  (pre-existing, visible in the 390px screenshot).
- `registry-inventory.md` says `transforms.js` has 18 entries; it
  has 17.
- `SESSION_LOG.md`'s 2026-05-18 heading reads `## ##`.
- Nunito renders ♯ nearly as `#` at heading sizes; cosmetic.
- STATUS "Cantor" block still carries the 2026-05-19 Session 2
  diversion note; untouched today beyond the C4 line.

### Out of scope / deferred

- Melody toggle, staff, audio (Sessions 4–5); Explore mode
  (Session 6); merge to dev and clean-clone check (Session 7).
- Multi-event comp analysis (the schema keeps all events; the
  engine uses the first).
- Folding the engine's suffix table and local chord types into the
  canonical registry — waits for `chord-types.json`.
- `keyboard-view.js` lift for role-aware octave placement and
  `an.color` — not needed now that the page owns its keyboard.

## 2026-05-18 — Documentation cleanup + Session 1 of cantor presentational arc

Two halves: documentation backlog from last week's pivot (five
tasks, four commits across two branches), then Session 1 of the
cantor presentational arc (three commits to a new `cantor` branch).
Ended at a clean stopping point with the validated spike landed
as production-named code under `/cantor`.

### Documentation cleanup

The 2026-05-14 stopping point left a backlog of mechanical writing
that had to land before Session 1 could start. STATUS.md needed to
reflect the pivot, RADAR.md needed updates and one new entry per
deferred thread, the chord/melody build plan needed a pause block,
the new presentational build plan needed to exist at all, and
WORKING_STYLE.md needed the read-and-report convention captured.

Drafted the cantor presentational build plan first as a 5-session
arc: cleanup pass, polish, audio path verification, full audio
interface input, merge to dev. Session 4 was originally collapsed
with Session 3 in an earlier draft; expanded after re-reading the
kickoff prompt that explicitly named full audio interface input as
the immediate next item. Build plan + STATUS landed as the first
commit (`9f41aee`).

The pause addendum to the chord/melody build plan turned out to be
the most consequential piece of writing. Dustin raised mid-drafting
that he wants to keep tinkering with the classification problem in
the background — the production decision (pivot away) and the
personal-interest decision (still interesting) are different. Added
a "research-active disposition" paragraph naming the distinction
explicitly, with production work on Cantor Phase 2 having
scheduling priority when conflicts arise. The chord/melody build
plan now states both clearly. (Commit `67d09be`, on the
audio-onset-analysis branch — which became chord-melody-research
later in the session.)

RADAR.md only existed on audio-onset-analysis, which surfaced an
architectural issue: cross-cutting threads by definition outlive
any single branch and should be visible from dev. Promoted RADAR
to dev as its own commit (`a5919ee`) before any updates landed —
the promotion is a structural move worth marking separately from
the content updates.

RADAR updates and WORKING_STYLE additions then landed together
(commit `faecf6e`). Three new RADAR entries: chord/melody
classification as research-active, polyphonic audio detection as
future infrastructure, and corpus rethink (Dustin corrected my
initial framing here — the corpus belongs to the classifier
framing that paused, so resumption needs a fresh design pass, not
just formalization of prose tests). Plus the sus2/sus4 entry
deprioritized and tempo subsystems entry updated for the arc
pause. WORKING_STYLE got two new sections under Workflow
conventions: the read-and-report-before-builds pattern, and a
parallel section on using Claude Code as a reading tool during
planning. The second one was added after Dustin pointed out that
reading-during-planning earned its own codification separate from
reading-before-builds.

One correction worth marking: my first draft of the polyphonic
audio RADAR entry referenced an `audio-architecture.md` Pro tier
and a CREPE strategy stub that Dustin didn't recognize. I'd pulled
them from past chat memory without verifying the repo carries
them. Rewrote with only verifiable claims. Don't assert specifics
from memory without verification.

**Branch rename: audio-onset-analysis → chord-melody-research.**
The branch's content had drifted from "onset analysis" to
encompass the full classifier arc; the new name reflects what the
branch actually is and matches the research-active disposition
codified earlier. Mechanics straightforward (`git branch -m`,
push new name, push -u for tracking, delete old on origin), but
reference updates carried a real tail — `sed` substitution across
STATUS, RADAR, both build plans, and the design doc for
current-state references; SESSION_LOG entries left verbatim as
historical record. Worth flagging as a pattern: branch renames
carry a documentation-cleanup tail that's bigger than the rename
itself. One sentence on STATUS line 108 was a judgment call —
narrative history embedded in a current-state doc. Dustin's
hand-edit ("a new branch `audio-onset-analysis` that was
subsequently renamed as `chord-melody-research`") preserves both
pieces in one sentence (commit `766aa54`).

Net: six commits across two branches before Session 1 began.

### Session 1 of cantor presentational arc

Build plan called for a hybrid promotion — keep the spike's
substance (validated 2026-05-13 with real music on the Launchkey),
fix its rough edges in one focused cleanup pass before any polish
or feature work, then production-promote. Decided to name the new
branch simply `cantor` (drop the "presentational" qualifier — it's
an implementation detail of how cantor works now, not a permanent
label). Verified that v1 cantor files have substantive history on
chord-melody-research (TempoState integration, AudioInterpreter v0
migration, the 6A/6B 3D torus work), so deleting v1 from dev
doesn't lose anything significant — the evolved v1 lives where it
conceptually belongs.

Session 1 ran as four Claude Code prompts (one read-and-report
plus three build prompts B1/B2/B3) with verification checkpoints
between. The structure worked well — each checkpoint caught a
different class of issue.

**B1 — branch setup (commit `c34305c`).** Created `cantor` off
dev, copied spike files in via
`git checkout cantor-presentational-spike -- <files>`, deleted v1
files, removed v1 `/cantor` route from app.py. Read-and-report
had flagged that a cherry-pick approach would conflict (the spike
commit deletes docs that exist on dev now); manual copy avoided
the noise. Caught my own verification gap in this commit: B1's
commit message claimed the v1 route removal, but the app.py edit
was actually unstaged at commit time. I'd asked for
`git diff --staged --stat` as verification, which only shows
staged changes. Resolved in B2 by including the route removal in
B2's diff and naming it explicitly in the commit message. Honest
about the small gap in B1's history rather than amending.

**B2 — renames + route registration (commit `8c95949`).** Module
rename `cantor-presentational-view.js` → `cantor-view.js`, class
rename `CantorPresentationalView` → `CantorView`, template rename
`cantor-spike.html` → `cantor.html`, register `/cantor` route in
app.py. Used `git mv` for rename detection (both renames showed
99% / 98% similarity). Claude Code correctly surfaced two
class-rename dependents the prompt hadn't called out (constructor
call and a comment in the template); both were consequences of
the explicit rename, not new edits. Worth noting the prompt was
under-specified — class renames imply their dependents.

Route name decision: picked `/cantor` now rather than deferring to
Session 5 (merge). The build plan's deferral was about avoiding
premature commitment, but the name is free (v1 deleted), there's
no alternative product in the running, and deferring out of pure
caution wouldn't surface new information. Runtime verified after
B2 — `python app.py`, `/cantor` renders the renamed template
cleanly.

**B3 — content cleanup (commit `155b435`).** Originally planned
as two separate prompts (main pass + a pause-then-resume on the
RGBA decision), ended up as one bundled commit because Claude
Code's working tree doesn't auto-stage between prompts and the
artificial split didn't represent a meaningful content distinction.

Substance: six `[cantor-spike]` console prefixes renamed to
`[cantor]`; localStorage key, gameId, `window.cantorSpike` dev
hook, page title, and aria-label all stripped of the "spike"
suffix; `_noteNameToMidi`/`_audioNoteToMidi` deduplicated (they
were identical); header doc block rewritten in production tone;
three stale comments removed that referenced "cantor-view.js"
from inside what is now cantor-view.js itself.

The RGBA pattern resolution was the most interesting decision.
Claude Code corrected my faulty premise from the read-and-report
— I'd asserted `_parseRGBA` was called per-frame, but it actually
ran twice at module load. The string constants + parse helper
were vestigial, used only to produce arrays that hot-path
consumers wanted anyway. Replaced with direct array constants,
aligning with `GLYPH_RGB`'s existing array-only pattern. The
read-during-execution loop earned its place here — the right
answer was in the code, not in my head.

Net diff for B3: −21 lines across both files. Content cleanup
should shrink files when it removes dead indirection.

Runtime re-verified after B3. Console shows the expected
environmental noise (Chrome's autoplay restriction warnings,
AudioInput's documented Tone.js fallback message, favicon 404)
plus one "ours" line — `[cantor] No MIDI device detected.` —
which incidentally confirms the prefix substitution worked.

### What's next

Session 2 of the cantor arc: polish pass. Per build plan,
parameter tuning (sparkle density, octave-offset radius,
velocity-to-size curve, color saturation), glyph behavior at
extreme registers, edge cases noticed during live play.
Specifics deferred until the cleanup landed and the view can be
re-exercised in its cleaned-up form. Session 2 starts with
playing through `/cantor` with real music and noting what jars
— a Dustin step before conversational planning kicks in.

Further out: Session 4 (full audio interface input integration)
and the Claude Code review feeding gamification brainstorm. The
review is likely to redirect work substantially, so finishing
cantor cleanly first matters.


### Evening addendum — regression discovered during play

Started re-exercising `/cantor` with the Launchkey for the polish
step. Within minutes: no Tonnetz triangles lighting up, no glyphs
for chords, and the bottom half of the keyboard producing nothing
in the console. Console logs showed `0 notes` heartbeat for every
key below a threshold, `1 notes` above it.

Chromatic-scale diagnostic identified the boundary precisely: C4
(MIDI 60) silent, C#4 (MIDI 61) registers. Same threshold as v1
cantor's `_splitPoint`. Verified the regression by switching to
`cantor-presentational-spike` and serving — low keys work cleanly
on the spike, chords visualize. The gate was introduced somewhere
in Session 1's three commits.

Two calibration notes worth marking:

The end-of-Session-1 verification was insufficient. Page-loads,
lattice-renders, no-console-errors was the bar, and the build
passed all three. None of those exercise the actual functional
behavior — playing a chord and seeing a triangle light up is the
real test. Future cleanup-pass verifications should include
playing through *at least one chord* before declaring the session
done. The cost of catching this tonight vs catching it three
sessions from now would have been very different.

The "the spike was validated against real music two weeks ago"
fact was load-bearing in the diagnosis. It ruled out "the cutoff
is original spike behavior" and pointed straight at Session 1's
diff. Worth being honest that I missed this earlier in the
session — when Dustin first described the symptom, I treated it
as three loosely-coupled symptoms (monophonic detection, no
Tonnetz lit, bottom half silent) before recognizing that one
register-based gate explains all three at once. The chromatic-
scale step was the diagnostic that sharpened it.

Tomorrow: regression fix before any polish work. The bounded
diff (3 commits) and clear symptom (MIDI ≤ 60 gated) make the
find-and-fix small. Resume Session 2 polish work after.

### Setup for tomorrow

Update STATUS.md at session start (Dustin's protocol — STATUS at
the start of next session, not at the end of this one) to
reflect Session 1 complete and the cantor branch state. Then
re-exercise `/cantor` with the Launchkey to surface polish
targets before Session 2 planning.

Consider during Session 2 whether the lattice extraction (Claude
Code's deferred item from the read-and-report) is worth doing.
With v1 deleted, the duplication self-resolved — no immediate
driver to extract, but the question is worth a sentence of
thought before final disposition.


## 2026-05-13 — Cantor arc pivot: from classifier to presentational

### Started
Session 3 of the chord/melody classifier arc on `audio-onset-analysis`.
Plan from `docs/active-plans/chord-melody-build-plan.md`: build the
foundation harness + classifier minimum + comparison logic, get T1.1
(single sustained note) passing. Start-of-session ritual (second time
running it): read yesterday's SESSION_LOG entry, propose STATUS.md
updates from Session 2's landed work, scan RADAR.md for items affected
by Session 2.

STATUS.md edits proposed and accepted (consolidated entry under
"Chord/melody classifier arc — Sessions 1–2 complete"; deferred to
end-of-session commit). RADAR scan complete; the sus2/sus4 entry from
Session 2 closeout was well-placed, no other items changed status,
deliberately did not add a "test convention forming" entry yet (decided
to revisit after a third file wants self-tests).

### Landed before the pivot

**`tools/regenerate-test-json.py` — structured `expected` field**
Extended the parser to convert bulleted Expected blocks in the
chord-melody test corpus into structured intervals
(`{from_ms, to_ms, state, identity, confidence, effective_set}`).
Always-present fields with explicit nulls; identity emitted as
`{root: <PC 0-11>, quality: <string>}`. Hard-classifier-shaped;
future probabilistic interpretation will require a schema rev
(flagged in code comment). Loose-prose and dual-expected-block
tests cleanly produce `expected: null` with `expected_null_reason`
(`'loose_prose'` or `'dual_block'`). Summary print at script
completion groups outcome by category. `--self-test` flag with
~25 assertions across 8 categories.

Classification outcome on the current corpus: 10 structured,
13 loose_prose, 3 dual_block. The illustrative summary in the
Claude Code prompt (22/4) didn't match what the rules-as-written
actually produced — tests with narrative-mixed bullets (T2.7, C.3)
or symbolic times (D.1) demoted to loose_prose, and many tests
were already prose-only.

Committed on `audio-onset-analysis` (commit `f15e67a`, pushed).

### The pivot

After the parser landed, the planned next step was Y prompt 2 of
Session 3's four-prompt structure: build the minimum classifier.
Instead, the session turned.

The trigger was a worry surfaced directly:

> "I had this vision of a cool tool that would allow for a visual
> interpretation of music — with chords of different flavors
> displayed distinctly and melodies living above that. But we've
> spent weeks now and I don't think we're getting closer to this."

That reframed the question from "is our test format elegant?"
(layer 3 of the classifier infrastructure) to "is the classifier
the right answer at all?" (layer 1).

Three observations made the doubt sharp:

1. **Cantor has never really worked.** Last week's iteration had
   notes above C4 silently dropped because they were considered
   "melody" — broken in a different way than what `_splitPoint`
   should have produced.
2. **The harmonograph sparkle was visually cool but didn't represent
   the music.** Pretty, not meaningful.
3. **Multiple weeks of work toward the vision; the vision still not
   reified.**

Walked through what a visual approach could look like without a
classifier. Three sketches surfaced:
- (A) Temporal-density clustering — but still doing some interpretation.
- (B) Pitch-class collapse — just rendering the sounding set.
- (C) "Lit Tonnetz triangles for any all-three-vertex-PCs-sounding
  triangle, plus dynamic glyphs per sounding MIDI note, with no
  chord-vs-melody distinction." Viewer's brain does the work.

(C) felt right. The framing that crystallized it:
**presentational, not interpretive.** The visualization shows the
data; the human ear/eye system does the rest. This has a property
the classifier didn't: it's *correct by construction* — no T3.1
false-positives, no "is this a chord or a fast melodic run" judgment
calls, because the visualization makes no such claim.

A second framing landed simultaneously: **the Tonnetz already encodes
chord shapes geometrically.** A Cmaj7 is *literally* the union of a
C-major triangle and an E-minor triangle's pitch classes. Lighting
both triangles is *more honest* than picking one and labeling it
"the chord." This is also a more elegant home for the kind of harmonic
ambiguity that the probabilistic-interpretation thread (Session 2 RADAR
entry) was reaching for — spatial multi-triangle expression instead of
likelihood lists.

Decision: fork. New approach gets a dedicated branch and a dedicated
build effort. The classifier arc is *paused*, not closed — its
artifacts (TempoState from Session 1, chord-resolver power-chord +
self-tests from Session 2, parser extension from this morning) remain
valid as general infrastructure and may be useful for future SongLab
features. But cantor as a *consumer* of the classifier is being shelved.

### Landed after the pivot

**`cantor-presentational-spike` branch off dev.** Throwaway-by-design,
sized to validate the visual idea in an hour before kids' homecoming.

Used the read-and-report Claude Code pattern (prompt asks Claude Code
to read relevant files, report findings + proposed plan, *stop before
code*). Surfaced before any code landed: the existing cantor's 3D
toroidal lattice (12×4, 96 triangles with `type: 'major'|'minor'`
field), Canvas 2D rendering, MusicalEventStream subscription, lattice
visual center at canvas (width/2, height/2), the entire audio
routing path through chord-detection → HarmonyState (the
interpretation we wanted to skip).

Three new artifacts:
- `static/shared/cantor-presentational-view.js` — `CantorPresentationalView`
  class. Reuses substrate rendering, 3D math, drift+breathing from
  `cantor-view.js`. Adds: `_notes` map driven by MusicalEventStream;
  per-frame lit-triangle pass (set membership of vertex PCs in
  sounding-PC set, back-face attenuation preserved); per-glyph anchor
  (halo + hot core) at the lattice instance closest to canvas center,
  offset radially outward by `(floor(midi/12) - 5) * 18px`; particle
  pool (500 particles, harmonograph-pattern-style) spawning from
  active glyphs.
- `templates/cantor-spike.html` — stripped fork of cantor.html. Full
  viewport, keyboard toggleable, hardware row fixed top-left.
- `/cantor-spike` route in `app.py`.

Iteration during the hour:
- Initial spike used a single warm-white fill for lit triangles
  (`rgba(255, 235, 200, 0.35)`). Recognized in the moment that
  coloring triangles by their *intrinsic lattice geometry* (major
  vs minor) is not classifier work — the type is a static property
  of each triangle, not derived from analyzing the sounding set.
  Added `LIT_TRIANGLE_MAJOR_RGBA` (warm gold) and
  `LIT_TRIANGLE_MINOR_RGBA` (cool blue), branching on `tri.type`.
- First color attempt rendered everything as gray — turned out the
  alphas were too low (0.30-0.35 multiplied by back-face attenuation
  ~0.3-0.5 → effective alpha ~0.10-0.17, invisible). Cranked to
  0.55/0.50.
- Then *all* triangles rendered as the minor (blue) color despite
  the bump. Diagnosis: the spike's `_buildLattice3D` had dropped the
  `type` field when the model copied from cantor-view.js. `tri.type`
  was `undefined`, `undefined === 'major'` was false, every triangle
  fell through to minor. Two-line fix to add `type: 'major'` and
  `type: 'minor'` to the two `triangles.push` sites.
- Full-window canvas requested mid-iteration ("I want more real
  estate badly"). Quick Claude Code change to make `#cantor-stage`
  fill 100vw × 100vh, keyboard toggleable.
- Audio path added late afternoon via the existing AudioInput +
  input-provider abstraction. Monophonic YIN via mic_pitch modality,
  bridged into MusicalEventStream with `source: 'audio'`. Status
  pill: "monophonic — single notes only." Swap-point comment block
  in place above `createInputProvider` for the eventual polyphonic
  detector. **Importantly: bypassed chord-detection.js entirely.**
  The presentational view never imports HarmonyState or chord-detection.
- Feedback on MacBook mic from speaker output → mic loop. Solution
  was environmental (use Scarlett + headphones) rather than
  architectural; deferred sampler-suppression-when-mic-active as a
  later thought.

Spike commit on `cantor-presentational-spike` (commit `eb0d33a`,
not pushed yet).

### Validation

Played through the Launchkey 49 once the colors were right.
Glissando + plunked-chord sequence (D-G-B → D-F-A → D-F#-A) lit
up the lattice cleanly: voice-leading visible as triangles shifting
between adjacent harmonies, the F-to-F# move resolving to D-major
with no awkward chord-identity-update jank. Tested through
"Stressed Out," "Jupiter's Faerie" (Johnny Blue Skies, *Passage Du
Desir*), 12-bar blues. Multi-triangle expression of extended
harmony (Cmaj7 lighting both C-major triangle and E-minor triangle)
read as beautiful, not busy. Major→minor swaps on a fixed root
read clearly via the warm→cool color shift.

The reaction was unprompted and direct: "this is fun."

That was the evaluation. The vision the morning's classifier arc
was supposed to enable is, instead, working *without* the classifier.

### Setup for next session

The day's work needs to continue in a documentation block tomorrow:
- **STATUS.md update** — mark the chord/melody arc paused (not closed),
  note the cantor presentational fork, point at the new docs.
- **RADAR.md update** — revisit the sus2/sus4 entry's priority now
  that no near-term classifier or Voicing Explorer work consumes
  it. Add new threads: polyphonic audio detection as future
  infrastructure problem; possibly the corpus restructuring finding
  (now dropped in priority given the arc is paused).
- **New design doc** — `docs/cantor-presentational-design.md`.
  Captures the vision, the philosophy ("presentational, not
  interpretive"), the core mechanisms, what's out of scope (no
  classifier, no chord-state, no claim that the visualization
  *tells* you what chord is being played), and the relationship to
  the classifier arc (sibling, not successor).
- **New build plan** — `docs/active-plans/cantor-presentational-build-plan.md`.
  Session-by-session sized work to polish the spike into a real
  cantor replacement; eventual merge to dev; polyphonic audio
  as a downstream session.
- **Pause note for the classifier arc** — short addendum to
  `docs/active-plans/chord-melody-build-plan.md` marking the arc
  paused, explaining why, pointing at the new approach.
- **WORKING_STYLE.md addition** — the read-and-report convention
  for non-trivial Claude Code prompts touching existing code
  (text drafted in chat today, ready to drop in).

Open architectural questions to think about over the next day or two:
- **Polyphonic audio detection.** Real future-work problem. CREPE
  Pro tier is named in STATUS.md as the upgrade path; Basic Pitch
  and chroma-features approaches are alternatives. The audio path
  is architected for the swap; the detector behind input-provider's
  mic_pitch is the only swappable piece.
- **Bass Tonnetz layer.** Filtered subset of sounding-PC set driving
  an independent visual layer (notes below some register threshold).
  Cheap to add given the current architecture; design doc will
  capture the *general* mechanism ("filtered subsets drive
  independent layers"), of which bass Tonnetz is one application.
- **Spike-to-production path.** The current spike at `/cantor-spike`
  is throwaway-quality code. Decision needed: does the spike grow
  into the real cantor replacement (replacing `/cantor`'s view), or
  does a clean rebuild happen from the design doc? Probably the
  former, but worth being deliberate about it.

### Calibration notes

- **Pivot question came late.** The "is the classifier the right
  answer?" doubt could have surfaced at the start of Session 3, or
  at the start of the arc, or at the start of the week. It surfaced
  instead halfway through Session 3's parser extension follow-up,
  after Claude had already been driving the conversation toward
  Y prompt 2 of a four-prompt session structure. Calibration on
  Claude's side: when a multi-week arc starts feeling friction-y at
  the detail level (the test corpus's mixed-prose-and-bullets shape
  was friction), that's a signal worth treating as load-bearing,
  not as a quirk to engineer around. Today's friction wasn't really
  about the parser — it was about whether the corpus existed for
  the right reasons. Pushed too hard on parser elegance, not hard
  enough on whether-this-was-worth-doing.
- **Read-and-report Claude Code pattern is now a working convention.**
  Used twice today (cantor spike build, audio path addition). Both
  times the read phase caught structural surprises that would have
  produced wrong-shape code if skipped. To be added to WORKING_STYLE.md
  tomorrow. The pattern is: prompt asks Claude Code to read relevant
  files, report findings + proposed plan, *stop before code*; human
  reviews findings against expectations, sends go-ahead (with
  corrections if needed); code lands. Skip the pattern for fully
  greenfield work, trivial edits, or prompts that fully specify
  structure. For especially load-bearing changes, split into two
  separate prompts (read-only + build) with explicit intervention
  between them.
- **Music recommendation discipline failed twice.** "Shida" should
  have triggered a web search instead of memory-based guessing
  (Shida is a Khruangbin track on *Mordechai*, the album recommended
  to start the session — context I already had). "Jupiter's Faerie"
  attribution slip later (Stewart Copeland reference instead of
  recognizing the Johnny Blue Skies track from *Passage Du Desir*,
  which is in userMemories context). Both were Claude reaching for
  confident-sounding answers from memory rather than searching or
  acknowledging uncertainty. Calibration: from here, music
  references go through search or get an honest "I don't know
  which" before recommendations land.
- **"This is fun" is the right evaluation signal.** Not "does it
  look polished" or "is the alpha right" — the underlying question
  is whether the visualization is doing the thing the vision wants.
  Today's answer was clear and unprompted. That's the gold standard
  for whether to keep building.
- **Splitting work across Claude windows is workflow, not paranoia.**
  Discussed mid-session: new Claude Code window per new task; same
  window when a prompt is *continuing* a paused task (e.g.,
  read-and-report → go-ahead). Today's spike used the same window
  for read-and-report + go-ahead correctly, which is why Claude Code
  could act on its own findings without re-reading.

### Flagged for later

- **Sus2/sus4 cross-template inversion equivalence** (RADAR thread
  from 2026-05-12) is now lower priority. No near-term classifier
  or Voicing Explorer work will consume it. Stays in RADAR active
  threads but priority should be downgraded in tomorrow's RADAR
  pass.
- **Polyphonic audio detection** — new RADAR thread tomorrow. The
  monophonic limitation of YIN is real and the architectural swap
  point is in place; the actual implementation is a real problem
  worth dedicated thought before tackling.
- **Corpus restructuring finding** — the chord/melody test corpus
  is much more prose-heavy than initially estimated (10 structured
  vs 13 loose-prose vs 3 dual-block, not 22/4 as originally guessed).
  Was originally going to push the build plan; now pushes nothing
  because the arc is paused. Worth a note in tomorrow's RADAR pass
  but priority is "future" not "now."
- **RD-2000 USB cable** — small future-self todo. Cantor's
  presentational visualization deserves to be played on the
  RD-2000's weighted action. USB-B-to-USB-A cable is cheap and
  ubiquitous; an afternoon's worth of sourcing.
- **Sampler-suppression-when-mic-active** — when the audio path is
  feeding mic input, the MIDI sampler probably shouldn't *also* be
  playing through speakers (creates feedback loops). Architectural
  question, not urgent.
- **Spike branch's eventual fate** — promote to real cantor
  replacement (merge into dev as the new `/cantor`), or rebuild
  cleanly from the design doc with the spike as reference? Decision
  for the next planning session.

### Out of scope / deferred
- All of the chord/melody arc's remaining sessions (3–8) are
  paused. Their corresponding deliverables (classifier build,
  parameter tuning, cantor-view integration) are not being pursued.
  Branch `audio-onset-analysis` stays alive but unmerged.
- T3.1, T3.2, T3.3 in the test corpus — the known-hard cases the
  classifier wasn't expected to handle — are now moot for cantor
  but remain in the corpus as design exercises if the classifier is
  ever revived.
- The 2026-05-12 chord-resolver self-tests pattern ("test convention
  forming") observation has not produced a third file yet. Decision
  about WORKING_STYLE.md promotion deferred indefinitely; presentational
  cantor's first session may produce a third self-tested file but
  there's no rush.




## 2026-04-29 (morning)


- **CLAUDE.md reference docs section is getting long**  will keep growing as new
  surfaces ship. Worth consolidating into something more navigable
  (grouped by surface? a separate `docs/INDEX.md` with categorized
  links that CLAUDE.md just points to?). Not urgent — current list
  still works — but consolidation will pay off as the doc count
  grows.

** build plan review / consolidiation / codebase review should be done soon.


## 2026-04-28 (afternoon/evening) — Cantor diagnostics and onset architecture planning

**Landed:** Cantor test track infrastructure on dev.
- `tests/generate_cantor_test_track.py` — deterministic synthetic
  audio generator, three diagnostic sections (chord-only, melody-only,
  combined). Mirrors harmonograph generator pattern.
- `tests/cantor-test-track.md` — companion doc with section guide and
  diagnostic decision tree.
- WAV is gitignored (`*.wav`); regenerate from script.

**Diagnosed:** chord-detection.js produces false-positive chord wash
on solo melody notes. Root cause: chroma-template matching can't
distinguish a single note's overtone series from a real chord. A
single sustained G5 has strong chroma energy at {G, D, B} from its
1st/3rd/5th harmonics — exactly G major's pitch classes. Filed full
analysis in chat history.

**Decision:** rather than patch chord-detection.js (the standing
"don't touch" rule was lifted with backup branch + tag in place),
rebuild on onset-driven analysis. Onsets are the right primitive:
chord and melody are both interpretations of the onset stream.
Single sustained notes produce one onset → no chord. Distinct melody
note onsets are visible whether or not they're chord tones.

**Setup for tomorrow:**
- Branch `chord-detection-overtone-fix` exists at dev's HEAD; planned
  rename to `audio-onset-analysis` or similar tomorrow.
- Tag `pre-overtone-fix` anchors current state.
- Phase 0–4 plan in this chat's history (Phase 0: read three files
  + decide replace vs. supplement; Phase 1: build onset-detection.js
  module; Phase 2: wire into chord-detection.js; Phase 3: wire into
  MusicalEventStream / cantor-view; Phase 4: validation).
- Estimated 2–3 sessions total.

**Calibration note (morning):** during 6B acceptance verification I
prematurely concluded "snap target is drifting" when glyphs appeared
in different screen positions across paused snapshots. Correct read
is that glyphs anchor to 3D vertices and ride the rotating torus —
the apparent ~15s "shift cadence" is just 120° of rotation at 1 rev
/ 45s. Lesson: when a snap looks "wrong," first ask "same glyphs at
new screen positions, or different glyphs?" before forming a
hypothesis.

**Flagged for separate session:** build plan review and consolidation.
Cantor and Harmonograph integration into the broader SongLab
educational story (scales, keys, theory) deserves a dedicated
planning session. Output would be: updated STATUS.md across all
surfaces, an integration map document, and a re-prioritized roadmap.
Not urgent but easy to lose sight of.

**Chladni dynamics:** brainstorming deferred to a separate chat for
context cleanliness. Starter handoff prompt drafted in this session.


## 2026-04-28 — Cantor 6B: per-frame drift + breathing

**Landed:** Prompt 6B in `static/shared/cantor-view.js`.

**Changes:**
- Added `_elapsed` (seconds) accumulator, advanced per unpaused RAF tick.
  Pause branch refreshes `_lastFrameMs` only — no time advance, no
  accumulated jump on resume.
- `_render()` now derives per-frame values at the top of the body:
    - `_currentRotY = _rotY + (2π/45) * _elapsed` (1 rev / 45s)
    - `_currentMajorR = params.torusMajorR * (1 + 0.05 * sin(2π/8 * _elapsed))`
      (±5%, 8s sine period)
- Baselines (`_rotY`, `params.torusMajorR`) remain pristine; per-frame
  values are local to the render pass.
- `_uvToXYZ` reads `_currentMajorR`; `_rotate3D` reads `_currentRotY`.
  rotX (30°) and rotZ (0°) untouched.
- `_testSnap` wraps body in `try { ... } finally { _elapsed = saved }`
  with `_elapsed = 0` for the duration — deterministic static-bake pose
  preserved.
- `renderOnce()` does not tick `_elapsed`; repeated calls while paused
  produce identical frames.

**Verification:** all 5 acceptance criteria green.
1. Idle drift (~1 rev / 45s) and breathing (8s, ±5%) both visible.
2. `params.paused = true` freezes both; `false` resumes without jump.
3. Live-play snap end-to-end clean — both `HarmonyState.setTriad` and
   Launchkey E-G-B land on correct 3D vertices and ride the rotation.
4. `_testSnap('E','minor',[4,7,11])` returns `pass: true`.
5. `_elapsed` unchanged across repeated `renderOnce()` calls while
   paused (verified at `577.5749000000071` over ~11s wall time).

**Calibration note:** Mid-session I misread "glyphs in different screen
positions across paused snapshots" as a snap-target bug. The correct
read is that glyphs are anchored to 3D vertices and ride the rotating
torus — which is what they're supposed to do. The ~15s apparent
"shift cadence" is just 120° of rotation at 1 rev / 45s. Recording
this so future-me doesn't re-investigate. Lesson: when a snap looks
"wrong," first ask "same glyphs at new screen positions, or different
glyphs?" before forming a hypothesis.

**Standing items unchanged:**
- 3D math helpers (`_uvToXYZ`, `_rotate3D`, `_projectOrtho`) still
  duplicated from harmonograph; shared-utility extraction still TODO.
- Constellation z-fade vs hard occlusion on back side: still open,
  still deferred.
- Future "musical" breathing (tempo/beat-driven `_elapsed`) is a
  one-line swap from the current wall-clock-driven accumulator.


## 2026-04-28 — Cantor 6A.2: chord-detection Hardware-state gating

**Bug:** chord-detection callback in cantor.html ran regardless of
Hardware (audio input) state. When Hardware was "No audio input,"
playing MIDI on the Launchkey routed Tone.js sampler output through
the analyser, chord-detection fired, and HarmonyState.highlightChord
overrode any manual setTriad. This made live-play verification of the
constellation snap impossible — activeTriads cycled clearAll → set →
clear → set under MIDI input.

**Fix:** Three targeted changes in templates/cantor.html.
- Gated `_startChordDetection()` in the MIDI noteOn handler on
  `AudioInput.isActive` (cantor.html:455-457).
- Added `_stopChordDetection()` helper that tears down detector +
  silence watcher and clears stuck HarmonyState highlight
  (cantor.html:566-585).
- Called `_stopChordDetection()` before each `AudioInput.disconnect`
  / `selectDevice` site (cantor.html:807, 818, 835).

No other files modified. Don't-touch list respected.

**Verified:**
- `cantorView._testSnap('E','minor',[4,7,11])` → pass: true (regression).
- Hardware off, no manual triad, play E-G-B on Launchkey →
  `HarmonyState.get().activeTriads` empty after decay.
- Hardware off, `HarmonyState.setTriad('E','minor')` → wash renders;
  play E-G-B → glyphs snap to wash vertices, activeTriads stays
  Eminor through decay.
- Hardware mic → "No audio input" toggle: chord-detection torn down
  cleanly; manual setTriad holds on subsequent live-play.

**Next:** 6B — per-frame drift (rotY, 1 rev / 45s) + breathing
(±5% torusMajorR, 8s sine).


## 2026-04-27 (continued) — Prompt 5: input model complete

### Landed
Split-point UI overlay, audio chord detection wiring, on-screen
keyboard → MusicalEventStream.

### Architectural notes
- Split-point overlay is a Cantor-specific layer over the keyboard
  (not a keyboard-view modification). MutationObserver handles the
  hidden-panel zero-rect issue.
- Audio chord detection init is gated on first MIDI noteOn — the
  user-gesture moment when Tone.js's audioContext can start producing
  real analyser samples.
- chord-detection routes through HarmonyState.highlightChord so both
  activeTriads (base quality, drives wash + flash diff) and activeChord
  (full extension, drives 7th hue shifts) populate from one path.
- Silence watcher (100ms poll, 500ms threshold) clears state on quiet
  rather than waiting for explicit chord change.

### Verification dance
- Initial confusion: thought constellation wasn't rendering. Actually
  was — visible as warm gold glow blobs in screenshots — but split
  was at MIDI 60 (leftmost C of visible keyboard), so all played
  notes registered as melody and there was no visual contrast between
  "above" and "below" to confirm classification was working.
- Real issue surfaced: default split of MIDI 60 puts the line at the
  far left of this keyboard's range, leaving no accompaniment region.
  Drag-tested → splitPoint persisted correctly (localStorage = '60'),
  classification logic worked, just bad default UX.
- Chord detection observed working: F7, Dmaj7, Dsus4, Cmaj7, G7
  detected and washed correctly.
- window.cantorView wasn't exposed — added a debug-only assignment
  on localhost for future debug rounds.

### Tuning pass at end of session
- Default split changed from MIDI 60 → 72 (C5, mid-keyboard)
- Constellation visual prominence bumped: lit-node radius factor
  1.45 → 1.7, glow halo factor 1.5 → 2.0, velocity floor 0.3 → 0.5,
  decay τ 0.7s → 1.0s, two-pass core+halo rendering
- Goal: glyphs read as clear played-note markers rather than ambient
  shimmer
- window.cantorView exposed on localhost only for dev console access

### Open question raised, deferred
The constellation currently shows un-connected fading glyphs — no
directional or sequence information. Worth a future design doc on
melody trails (faint connecting lines between consecutive notes,
fading with τ) to expose phrase contour spatially. Stepwise vs
leaping motion would become visible. Even more interesting on the
3D torus where the melody trail would wrap around the surface.
Defer the design pass until after prompt 6 lands so trails can be
designed against the final torus geometry.

### Deferred to later (still standing)
- chordChange dispatch on MusicalEventStream — cantor reads HarmonyState
  directly, dispatch is redundant for v1
- activeTriads-clears-mid-phrase anchor snap-back grace period

### Bonus discussion
Spent some time on scales on the Tonnetz: diatonic = 7-node connected
region, relative keys share region (Cmaj/Amin indistinguishable as
shapes), parallel keys pivot (Cmaj→Cmin = 4 of 7 nodes shared, the
others pivoting around the tonic-dominant axis), harmonic minor has
a tendril reaching into parallel-major territory (raised 7th outside
the natural-minor footprint), octatonic tiles the lattice. Not
building, but compelling enough that it earns its own design doc
tomorrow — `docs/scale-regions.md` — as a future Explorer panel or
Theory Hub lesson. "Scales have shapes too" as a follow-on to
"Harmony has a shape."

### Next
Prompt 6: 3D torus rendering with drift + breathing. Open design
questions logged in STATUS.


## 2026-04-24 — Harmonograph audio pipeline debugging (test-track-driven)

Continued the same day after Stage 2 landed. Built deterministic test-track infrastructure to systematically validate audio reactivity, then used it to find and fix seven interrelated bugs across the audio pipeline.

**Test track infrastructure**
- `tests/generate_test_track.py` — Python (numpy/scipy) generator, fixed seed for reproducibility
- `tests/harmonograph-test-track.wav` — 2:55 deterministic audio (gitignored; regenerable from script)
- `tests/harmonograph-test-track.md` — section-by-section timestamp guide with expected behaviors
- Six sections: silence baseline (15 s), pink-noise loudness staircase at -50/-30/-15 dBFS (45 s), note-decay panel with three envelopes on C major (18 s), tempo cycle I-IV-V-I at 60/120/180 BPM (29 s), nine-chord vocabulary on C (45 s), realistic vi-IV-I-V progression with voice leading (12 s)
- Each section diagnoses a different aspect of the pipeline. The test track is now reusable infrastructure for any future audio work.

**Seven audio fixes (all in this session, all driven by test-track diagnostics)**

1. **Top-16 RMS detection** (`harmonograph-view.js`). Replaced single peak-bin RMS with average of top-16 FFT bins (linear-energy domain). Fixes saturation where any musical content read 0.57-0.60 regardless of actual loudness. Also bumped defaults: `rmsDbFloor` -75 → -70, `rmsDbCeiling` -30 → -35.

2. **Spectral flatness gate in pitch detection** (`pitch-detection.js`). Added parallel AnalyserNode (FFT 2048) alongside the existing ScriptProcessorNode. Computes spectral flatness per tick (geometric/arithmetic mean of linear FFT magnitudes, skipping DC bin). Rejects pitch detection when flatness > 0.4 (the categorical noise-vs-tone threshold). Also added `_lastFlatness` module-scoped state and `getCurrentFlatness()` export so downstream consumers can use the same noise signal. Heartbeat console log retained for ongoing diagnostics.

3. **Initial-load device sync** (`harmonograph.html`). Page-load audio init was calling `getUserMedia({audio: true})` with no deviceId, while the dropdown independently rendered Loopback as selected — the two disagreed. Refactored init to populate dropdown first, then call `_switchAudioInputDevice(dropdown.value)`, so the visible selection and the actual MediaStream are guaranteed to agree from the start.

4. **Hotplug listener** (`harmonograph.html`). Added `navigator.mediaDevices.ondevicechange` callback. Re-enumerates devices when audio hardware appears/disappears mid-session. Preserves selection if device still present; falls back to "no input" with a console warning if the selected device disappeared. USB interfaces, Loopback activation, etc. now register without page reload.

5. **Pitch-detection rebuild on device change** (`harmonograph.html`). Pitch-detection was running on a dead MediaStream after the first device switch — `_switchAudioInputDevice` was tearing down `AudioInput` but leaving `_pitchDetector` attached to the old stream. Fix: stop the pitch detector right after `AudioInput.disconnect()`, then the existing reconciler at the end of the function rebuilds it idempotently against the fresh stream.

6. **Chord-detection flatness gate** (`harmonograph.html`). Pink noise was producing phantom chord activations that lit up Tonnetz nodes. Pitch detection's gate was working — but when pitch detection rejected, control fell through to `_detectedChord`, which had no noise rejection. Fix: at the chord-detection callback site, read `PitchDetection.getCurrentFlatness()` and skip publishing when flatness > 0.4. Defensive guard preserves the MIDI/keyboard chord path when pitch-detection isn't running.

7. **Heartbeat instrumentation** (`pitch-detection.js`). Added a 1-Hz console heartbeat that logs flatness + gate decision per tick. Was the diagnostic that confirmed the chord-detection gate was the missing piece (rather than the pitch-detection gate being broken). Kept in for future audio debugging.

**Architecture insights surfaced**
- `pitch-detection.js` and the visualizer's analyser now share one MediaStream via `options.stream`. Earlier suspicion about parallel `getUserMedia` calls was wrong — the bug was that pitch-detection was holding a dead stream across device switches, not grabbing its own independent device.
- Web Audio's autoplay policy means audio analysis can't begin until the first user gesture. Page-load wiring is now correct, but a click is still required before the visualizer animates. Worth considering a "click to begin" affordance in production.
- Chrome's `enumerateDevices()` exposes both a "Default - X" alias and the canonical "X" entry, producing apparent dropdown duplicates. Cosmetic, deferred.

**Deferred (logged, not built)**
- AudioWorklet migration for `pitch-detection.js` (Chrome's ScriptProcessorNode deprecation; tracked in `docs/audio-architecture.md` Open Question 1)
- Multi-axis torus spin (currently only Y is RMS-driven; full design is X/Y/Z mapped to chord-root motion by P5/M3/m3 — Tonnetz-aligned, distinctive, but bigger lift)
- Shimmer overlay for non-tonal content (gold particles, Chladni-pattern motion; spectral flatness drives emission)
- "Music has color, noise is gray" platform-wide design principle (saturation driven by flatness across all visualizations; pairs with shimmer)
- Hardware dropdown dedup (cosmetic; `groupId`-based deduplication of "Default - X" / "X" entries)
- Educational content idea: Chladni patterns (1787 history piece OR standing-wave physics piece; ties into shimmer design)
- Test track v2: replace pink-noise staircase with chord-velocity staircase (more useful RMS calibration in the algorithm's domain of interest — top-16 is biased toward tonal content over broadband noise, which is correct for music but means the noise staircase isn't a great calibration signal)

**Stage 2 acceptance**
Stage 2 (audio-reactive spin + centripetal morph) validated end-to-end through the test track. Real-audio test against Allison Russell "Montreal" still pending.

**Next session**
- Real-audio Harmonograph tuning against "Montreal" — test the opening-minute-to-gospel-chorus arc against now-stable RMS/flatness pipeline
- Phase 2 design conversation: multi-axis spin + shimmer + color-confidence as a unified Harmonograph 2.0 design pass
- Possibly start `docs/multi-axis-spin.md`, `docs/shimmer-design.md`, `docs/color-confidence.md`

---


## 2026-04-24 — Harmonograph Stage 2: audio-reactive spin + centripetal morph

First audio-driven behavior in the 3D harmonograph. Y-axis spin and torus-to-sphere morph are no longer manual sliders — they're driven by live audio/MIDI. Off by default; flipping `audioReactive` on couples the visualization to the performance.

**Signal chain**
- Two signals exposed simultaneously, one selected per frame:
  - `rmsEnergy` — mean of the analyser's FFT bins (dB), eased with exponential smoothing, `tau = 4 s`. Clamped to `dbFloor` per bin to keep silence on a stable floor. Mapped [-60, -10] dB → [0, 1].
  - `onsetDensity` — rolling count of MIDI noteOn events over a 4 s window, divided by the window length to get events/sec. Saturates at 8 ev/s.
- `spinDriver: 'auto'` (default) picks `onset` when `window.MIDIInput.isConnected`, else `rms`. User can override with `'rms'` / `'onset'`. Resolution recomputed every frame so hot-plug works.
- `spinDriverGain` multiplies the normalized signal before clamping, so the mapping can be tightened without editing `spinMin`/`spinMax`.

**Centripetal morph coupling**
- `target_spin = spinMin + (spinMax - spinMin) * clamp(signal * gain, 0, 1)` (deg/sec).
- `target_morph = clamp(morphK² * max(0, current_spin - morphSpinThreshold)², 0, 1)`. Squared response keeps slow songs as pure torus; busy/loud songs morph dramatically. Default `morphK = 0.0056 ≈ 1/180` hits `morph = 1` at `spin = 180` deg/sec above threshold; `morphSpinThreshold = 30` deg/sec.
- All values are eased, not snapped:
  - current spin eases toward target with `tau = 2 s`
  - current morph eases toward target with `tau = 3 s`
- The view now has `_effectiveMorph` — `_uvToXYZ` callers (`_transformedNode`, `_drawTriangles3D`) read that instead of `params.morph`. When `audioReactive` is false, `_effectiveMorph` mirrors `params.morph` so the manual slider is live.

**Per-axis reactivity**
- Only `rotSpeedY` is audio-driven (the natural "donut spinning around its hole" axis). `rotSpeedX` and `rotSpeedZ` always read their manual sliders. Makes it easy to overlay a slow tilt on top of an audio-driven spin.

**MIDI onset hook**
- New public method `HarmonographView.pushOnset()` pushes `Date.now()` onto the ring buffer. Template's `MIDIInput.onNoteOn` callback calls it alongside `_syncHarmonyState`. Keeps Web MIDI out of the view class.

**Synthetic test mode**
- New `syntheticDriver` param with values `'off' | 'slow' | 'medium' | 'fast' | 'sweep'`. When non-off, the view bypasses the analyser and MIDI buffer and populates `_smoothedRMS` and `_onsetTimestamps` from a prescribed pattern. Lets you verify the pipeline without live input. `'sweep'` triangle-waves over 60 s from signal=0.2 (1 ev/s) to 0.9 (10 ev/s) and back.
- RMS in synthetic mode is written in dB-space (`signalVal * 50 - 60`) so the downstream mapping produces the intended signal — no special-case in the real-audio path.

**Debug panel**
- New "Audio Reactivity" section between "3D Geometry" and "Smoothing & Decay". Toggle + two dropdowns (`spinDriver`, `syntheticDriver`) + 9 sliders covering gain, min/max spin, morph threshold/K, and all three smoothing taus.
- Row builder extended to support `kind: 'select'` — dropdown `<select>` bound to `view.setParam(key, value)`. Reuses the existing readout column so the grid layout stays consistent.
- Live-readout block at the top of the panel shows resolved driver, normalized signal, current spin (deg/sec), current morph (0..1). Refreshed every frame via rAF. First usable development feedback loop for audio-reactivity — visible without watching the torus to know whether the pipeline is alive.

**Constraints respected**
- `static/shared/resonance-view.js` untouched (Explorer's Resonance tab).
- Manual mode (`audioReactive=false`) behaves pixel-identically to pre-Stage-2: `_updateGridTransform` early-exits to the old `rotSpeedY` integration path, and `_effectiveMorph` mirrors `params.morph`.
- `mode3D=false` (2D legacy path) ignores audio reactivity entirely.

**Not yet tested with real audio**
- Acceptance test with "Montreal" by Allison Russell pending a live-audio session. Synthetic `'sweep'` covers the plumbing.

### Next session

- Run the Allison Russell acceptance test through headphones (workaround for the known audio-input feedback loop). Tune `spinMin`/`spinMax`/`morphK` against a real musical dynamics curve.
- If the dB mapping [-60, -10] doesn't fit typical program audio through the built-in mic, revisit the normalization — or expose the mapping endpoints as params.
- Then: fold audio-reactivity into the 1.5 multi-torus stack design so each stack member can have its own spin/morph (or share a master).

---

## 2026-04-24 — Rename: Art Lab → Harmonograph (cosmetic)

Cosmetic rename of the `/art` sandbox to `/harmonograph`. The visualization draws curves from coupled pendulums tracing harmonic ratios, echoing the Victorian harmonograph machines and connecting cleanly to the Tonnetz mathematical lineage. No functional changes.

**Changes**
- Route: `/art` → `/harmonograph` (new handler in `app.py`). Backward-compat redirect: `/art` now returns `redirect("/harmonograph")`.
- Template: `templates/art.html` → `templates/harmonograph.html`. Page title "Art Lab — Resonance Sandbox" → "Harmonograph". H1 text likewise.
- JS module: `static/shared/resonance-art-view.js` → `static/shared/harmonograph-view.js`. Class `ResonanceArtView` → `HarmonographView`. Canvas class `sl-resonance-art-canvas` → `sl-harmonograph-canvas`.
- Window global: `window.__artView` → `window.__harmonograph`.
- CSS class prefixes scoped to this view: `art-*` → `hg-*` (page, header, title, subtitle, stage, keyboard, hardware, hw-select/status/dot/badge/toggle). Debug panel prefix `sl-adbg-*` → `sl-hg-dbg-*`.
- Debug panel title "Art Lab Tuning" → "Harmonograph Tuning"; `_buildArtDebugPanel` → `_buildHarmonographDebugPanel`.
- Export filename: `art-presets-YYYY-MM-DD.json` → `harmonograph-presets-YYYY-MM-DD.json`.
- Console tags `[Art Lab]` → `[Harmonograph]`, `[art]` → `[harmonograph]`.

**Retained (intentionally)**
- `localStorage['songlab.art.presets']` — keeps the "super fun" preset (and any others the user saved) readable after the rename. Renaming this key would orphan the saved presets. Documented inline in the template.
- `localStorage['songlab.art.keyboardVisible']` — same reason.

**Not touched**
- `static/shared/resonance-view.js` (Explorer's canonical Resonance tab) — unrelated despite the similar name.
- Prior SESSION_LOG entries — history preserved as-is per "don't rewrite history".

**Acceptance**
- `/art` → 302 → `/harmonograph` ✅
- All UI text reads "Harmonograph" ✅
- `window.__harmonograph` replaces `window.__artView` ✅

---

## 2026-04-22 — Art Lab /art: Stage 1 validated end-to-end with live instruments

Wrapped the day by getting Stage 1 fully working with real instruments — piano through Scarlett 2i2 and voice through the built-in mic. Ghost torus + warm/cool chord overlays + role-colored node glows reads as a "fireworks" aesthetic: barely-there armature when idle, bright colored flashes when playing. Saved as a localStorage preset "super fun" — needs Export for persistence across browser data clears.

**MIDI: Launchkey MK4 multi-port fix (`static/shared/midi-input.js`)**
- Symptom: MK4 auto-attach silently failed; `isConnected` stayed false; `[Art Lab] No MIDI device detected.` in console despite the device being visible to the browser.
- Root cause: auto-attach branch was `inputs.length === 1`. MK4 enumerates as **two** ports ("Launchkey MK4 49 MIDI Out" and "Launchkey MK4 49 DAW Out"), so the condition never fires. Prior Launchkey presumably enumerated as a single port, hence no regression flagged until now.
- Fix: change the guard to `inputs.length >= 1` and pick the non-DAW port via `inputs.find((i) => !/\bDAW\b/i.test(i.name)) || inputs[0]`. DAW port carries transport/mixer CC, not the keys — selecting it would send the wrong MIDI into the sampler.
- Applied in both `init()` (line ~202) and `_handleStateChange()` (line ~155) so hot-plug and cold-start behave identically.

**Debug panel: "3D Geometry" section moved to top (`templates/art.html`)**
- Previously buried below "Smoothing & Decay" and "Grid Motion" — required scrolling inside the 280px panel to find the `mode3D` toggle. Multiple fresh-session moments lost to "where's the toggle".
- Fix: reordered `SLIDER_GROUPS` so "3D Geometry" is the first entry. Toggle now visible immediately on panel open.

**Fireworks tuning (pure slider work, no code)**
- `triangle3DBaseAlpha` → 0.04, `triangle3DStrokeAlpha` → 0.02: ghost-faint scaffold
- `triangleFillAlphaPeak` → 0.47, `triangleIntensityScale` → 496, `triangleGlowBlur` → 37, `triangleStrokeWidth` → 1.5: strong colored bloom on held triads
- `spawnRateMultiplier` → 4, `spawnRateCap` → 2, `particleSizeMax` → 6.4, `glowAlphaInner` → 1.0, `lifeMax` → 0.7: larger, brighter, longer-lived sparkle particles at each sounding node
- Saved as preset "super fun" in `localStorage['songlab.art.presets']`. Not yet exported to a file — volatile.

**Known issue discovered: audio-input feedback loop**
- Symptom: selecting any real audio device in the Hardware dropdown (Scarlett, built-in mic) while MIDI sampler output plays through laptop speakers produces immediate feedback.
- Cause: `AudioInput.selectDevice` appears to connect the input source into a path that routes to the destination (speakers), in addition to the analyser. Mic then picks up sampler output → loop.
- Workarounds: (a) use "No audio input" when testing MIDI only, or (b) use headphones / mute speakers before selecting the audio input.
- Fix deferred: `audio-input.js` should route the source only to the analyser, never to `Tone.Destination`. Refactor candidate for a later session.

**End-to-end validation**
- **Piano through Scarlett:** clean chord recognition. Held C major → 4 gold triangles bloom at the four (C, E, G) positions on the torus. Minor chords render cool blue triangles. Progressions read visually as alternating warm/cool constellations around the surface.
- **Voice through built-in mic:** single sung note lights its 4 PC copies with harmonic-FFT blobs per node. Vocal phrases produce streaming color (gold + occasional coral/blue from pitch-detection role classification).
- Warm/cool major-vs-minor distinction is information-bearing and legible against the neutral grayscale scaffold. The two-layer design (grayscale static + warm/cool reactive) delivered what the earlier all-colored version couldn't.

### Decisions

- Stage 1 declared fully complete. The five deferred items (painter's sort, particles reprojection, multi-torus stack, audio-reactive morph, audio-input refactor) are all Stage 1.5+ work.
- Preset persistence: export `super fun` to `docs/art-presets.json` (or similar) before next major `/art` session so it survives localStorage clears. Not done today.
- No Stage 1.5 work started today — session wrap-up after end-to-end validation.

### Next session

- Export the "super fun" preset to a file for persistence.
- Start Stage 1.5 design pass: three-torus stack for register representation. Open questions (from earlier design conversation): stack spacing, one-master-morph vs per-torus-morph sliders, dynamic spacing as morph rises. Design conversation first, then prompt.
- Later stages queued: audio-input feedback refactor, particle reprojection in 3D, painter's algorithm sort if/when self-occlusion artifacts appear.

---

## 2026-04-22 — Art Lab 3D triangles: grayscale scaffold, colored overlay

Separated 3D triangle scaffold color (grayscale) from audio-reactive overlay color (warm/cool) so held chords pop against a neutral surface. New code-only params `scaffoldMajorColor` / `scaffoldMinorColor` drive the always-visible pass; `majorTriadColor` / `minorTriadColor` are now overlay-only. Scaffold pass caches the per-triangle overlay color so the overlay pass still finds warm/cool tints without recomputing. Back-face `alphaFactor` still applies to both passes; no changes to 2D `_drawTriangles` or to `resonance-view.js`.

---

## 2026-04-22 — Art Lab 3D triangles: audio-reactive overlay pass

**Fix:** `_drawTriangles3D` only rendered the warm/cool scaffold — it never consulted `pcState`, so held triads didn't brighten in 3D mode. Added a second pass inside the same `save/restore` that audio-reactively overlays lit triangles on top of the scaffold.

- Scaffold pass is unchanged in behavior (pixel-identical with no audio). It now also writes per-triangle screen coords, `alphaFactor`, and tint color into a lazily-allocated `_triFrameCache` so the overlay pass doesn't need to re-rotate or re-project.
- Overlay iterates the cache, skips any entry the scaffold skipped (degenerate `|normal| < 1e-8`), and for each triangle whose three vertex PCs are all `active` and above `silentEps` draws a lit fill + shadow bloom. Same math as the 2D `_drawTriangles`:
  - `intensity = min(1, avg(energy) · triangleIntensityScale)`
  - `overlayAlpha = triangleFillAlphaPeak · intensity · alphaFactor`
  - `shadowBlur = triangleGlowBlur`, `shadowColor` matches the overlay alpha
- Back-face `alphaFactor = 0.6 + 0.4 · facing` is reused from the scaffold, so lit triangles on the far side dim consistently with the rest.
- Major triads glow warm (`majorTriadColor`), minor cool (`minorTriadColor`) — same palette as the scaffold; only alpha and bloom differ.
- No new params: `triangleFillAlphaPeak`, `triangleIntensityScale`, `triangleGlowBlur`, `silentEps` (which already had 2D-mode sliders) now also drive 3D mode.
- 2D path untouched. `static/shared/resonance-view.js` untouched.

---

## 2026-04-22 — Art Lab 3D rendering, Stage 1 Prompt 2: triangles on the torus/sphere

**Focus:** Add the always-visible triangle scaffold to the 3D path. 96 triads (12·4·2) tinted warm/cool by major/minor direction with continuous back-face alpha so the far side fades smoothly through the silhouette. The 2D path stays bit-for-bit identical when `mode3D` is off.

### Triangle build (resonance-art-view.js)
- `_build3DGrid` now populates `this.triangles` with 96 entries — every cell of the toroidal 12×4 lattice gets both an upward (major) and a downward (minor) triad. No boundary gaps because the lattice wraps on both axes. Each entry carries `{ a, b, c, type }` where `type ∈ {'major', 'minor'}`.
- Winding chosen so `(p1 − p0) × (p2 − p0)` points outward at morph=0:
  - **Major (upward):** v0 = (col, row), v1 = (col+1 mod 12, (row−1+4) mod 4), v2 = (col+1 mod 12, row)
  - **Minor (downward):** v0 = (col, row), v1 = (col+1 mod 12, row), v2 = (col, (row+1) mod 4)
- Sanity-checked offline: at (col=0, row=0) the major triangle's normal is approximately (+0.69, +0.19, −0.69); dot product with the torus surface normal at the triangle centroid is ≈ 0.94 (strongly outward). Same check for the minor triangle gives ≈ 0.93. Winding is correct on both.

### Render path
- `_drawTriangles` branches at the top: `if (mode3D) return _drawTriangles3D()`. The 2D code path is untouched.
- `_drawTriangles3D` iterates all 96 triangles every frame:
  - Recomputes rotated 3D positions (`_uvToXYZ → _rotate3D`) for the three vertices to derive the per-triangle normal — `_transformedNode` does roughly the same work for the lattice draw, but reusing it would mean projecting then unprojecting; 96 × 3 = 288 extra rotate calls/frame is fine. Cache later if needed.
  - Computes `n = (p1−p0) × (p2−p0)`, normalizes, takes `n.z` as the facing value (orthographic camera looks from +z).
  - Continuous back-face alpha: `alphaFactor = 0.6 + 0.4 · facing`, so far-side ≈ 0.2× base, near-side ≈ 1.0× base, smooth through the silhouette. No hard ring.
  - Color: warm `[220, 165, 90]` for major, cool `[90, 140, 210]` for minor.
  - Single-pass, build order — no painter's-algorithm sort.
- Degenerate triangles (normal magnitude < 1e-8 — happens at the sphere poles when morph→1) are skipped to avoid divide-by-zero.

### Draw order
- 2D mode: `_drawGrid()` then `_drawTriangles()` — preserves the original chord-glow look exactly. Bit-for-bit identical to before.
- 3D mode: `_drawTriangles()` then `_drawGrid()` — the 96-triangle scaffold is filled, so reordering keeps the faint lattice edges + dots visible on top of the triads. Done with a small `if (mode3D)` branch in `_render()`.

### New tunables (DEFAULT_PARAMS + debug panel)
- `triangle3DBaseAlpha` (0.45) — base fill alpha before back-face scaling
- `triangle3DStrokeAlpha` (0.6) — edge stroke alpha (same back-face scaling applied)
- `triangle3DStrokeWidth` (1.2) — edge line width
- `majorTriadColor` `[220, 165, 90]` — code-only, not in debug panel (RGB triple, not a single scalar)
- `minorTriadColor` `[90, 140, 210]` — code-only

Three sliders added to the existing "3D Geometry" debug-panel group. Color params intentionally omitted from the panel — RGB sliders bloat the UI; tune in code for now.

### Self-occlusion / known visual notes
- Single-pass, no depth sort. As the torus rotates the back-face alpha falloff handles most of the visual layering — far-side triangles fade to ~20%. Where the surface curves so two front-facing triangles overlap on the projection, the later-drawn one wins (build order). Hasn't looked bad in initial inspection but if it ever looks chunky, a painter's-algorithm pass (sort by centroid `z`, draw far→near) is the next step. Two-pass back-then-front is also an option. Deferred.
- At morph = 1 (pure sphere), the (u, v) parameterization double-covers the surface (same surface point reached by `(u, v)` and `(u+π, π−v)` after the morph collapses the tube radius). Result is an interleaved front/back pattern of triangles. Known and expected — do not "fix" by changing the sphere equation.

### Explicitly deferred
- Painter's-algorithm sort / two-pass back-then-front rendering.
- RGB tint sliders in debug panel.
- Particles / audio-reactive blobs in 3D mode (still spawn at 3D-projected screen positions — wrong; later stage).
- Multi-torus stacking (Stage 1.5), audio-reactive morph (Stage 2).

### Notes
- `static/shared/resonance-view.js` (Explorer's Resonance tab) untouched.
- 2D triangle build / render path untouched. Existing `triangleFillAlphaPeak`, `triangleStrokeAlpha`, etc. continue to drive the 2D audio-reactive triangles.
- No git activity — Dustin commits.

---

## 2026-04-22 — Art Lab 3D rendering, Stage 1 Prompt 1: torus/sphere lattice (nodes + edges)

**Focus:** Add a 3D rendering path to `/art` behind a `mode3D` feature flag. Lattice projects onto a torus-to-sphere morphable surface with manual rotation and morph sliders; rendered as nodes + edges only. The 2D path stays unchanged when the flag is off (default). Triangles, back-face alpha, particles-in-3D, and audio reactivity are explicitly deferred.

### Geometry & math (resonance-art-view.js)
- New module constants `GRID_COLS_3D = 12` (P5 → u, wraps the big circle) and `GRID_ROWS_3D = 4` (m3 → v, wraps the tube). `(u, v)` parameterization shared by torus and sphere; PC formula unchanged: `(7·col + 3·row) mod 12`. Each PC appears 4× on the surface.
- Parametric surfaces: torus `((R + r·cos v)·cos u, (R + r·cos v)·sin u, r·sin v)` and sphere `(R·cos v·cos u, R·cos v·sin u, R·sin v)`. Linear `morph ∈ [0, 1]` interpolates vertex positions.
- Rotation: three independent angular velocities `rotSpeedX/Y/Z` around world axes, accumulated as radians per frame in `_updateGridTransform`. Euler order XYZ.
- Projection: orthographic via `_projectOrtho`. `_projScale` recomputed in `_resize` to fit `(R + r)` into ~70 % of the smaller canvas dimension; deliberately not recomputed when `morph` / radii sliders move (good enough for Stage 1, revisit if it clips).

### Mode-aware path (no behavior change with mode3D=false)
- `_buildGrid` branches: mode3D off keeps the existing 7×5 layout intact; mode3D on calls `_build3DGrid` which builds 48 nodes carrying `(col, row, u, v, pc)` and toroidally-wrapped edges (every node has all six Tonnetz neighbors). Triangles intentionally `[]` until Prompt 2.
- `_transformedNode` branches the same way: 2D mode keeps its rigid-body rotate-and-sway transform; 3D mode runs `_uvToXYZ → _rotate3D → _projectOrtho` per node per frame. `_drawGrid` (edges + dots) reuses these projected coords without modification.
- `setParam`/`setParams` rebuild the lattice when `mode3D` flips (topology change — node count and neighbors differ). Other 3D params take effect immediately without rebuild.

### Debug panel additions (templates/art.html)
- New SLIDER_GROUPS section "3D Geometry" after "Grid Motion": `mode3D` (checkbox), `morph`, `torusMajorR`, `torusMinorR`, `rotSpeedX/Y/Z`.
- Row builder extended to support `kind: 'toggle'` — checkbox in the slider column, "on"/"off" readout in the value column. Layout matches the existing slider rows (no CSS tweaks needed). `_syncSlidersFromView` updated to handle toggle refs.
- Default `rotSpeedY = 8 deg/s` so flipping mode3D on produces an obviously-3D rotating shape on first render — no need to dial in a speed before it looks alive.

### Explicitly deferred to Prompt 2 / later stages
- Triangle rendering in 3D (Prompt 2).
- Back-face alpha + winding-based occlusion (Prompt 2).
- Particles in 3D (currently spawn at 3D-projected screen positions — functional but visually wrong; later stage).
- Multi-torus stacking (Stage 1.5), audio-reactive morph (Stage 2).

### Notes
- `static/shared/resonance-view.js` (Explorer's Resonance tab) intentionally untouched — Art Lab's fork continues to diverge in `resonance-art-view.js` only.
- No git activity — Dustin commits.

---

## 2026-04-22 — Art Lab audio infrastructure: MIDI, mic, chord + pitch detection

**Focus:** Wire real audio input into `/art` end-to-end so the visualization responds to actual performance (MIDI keyboard, microphone, sustain pedal) — not just on-screen keyboard clicks. Long session; five-plus hours deep in audio plumbing that uncovered two latent bugs neither of which were in today's new code.

### MIDI + Launchkey 49 + sustain pedal
- `MIDIInput` module wired in `templates/art.html` via an IIFE in `_initMIDI`. Launchkey 49 auto-detects, drum channel 10 filtered, `noteOn` / `noteOff` routed through the shared `KeyboardView` sampler proxy.
- Unified held-notes tracker added — four source types merged: on-screen keyboard (via `onNotePlay`/`onNoteRelease` callbacks), MIDI held notes, MIDI sustained notes, detected chord/pitch events. Replaces the prior "append everything, let it sort itself out" pattern.
- `KeyboardView._handleKeyUp` now fires a new `onNoteRelease` callback symmetric to `onNotePlay`. Fixes a stale-highlight bug where on-screen keys glowed after being released.
- Sustain pedal (CC 64) handled with standard piano semantics: pedal down defers `triggerRelease`; pedal up flushes all sustained notes. Hardware gotcha: the sustain pedal's switch needed to be physically flipped from "continuous" to "switch" position to send CC 64 at all.

### On-screen keyboard visibility toggle
- Hidden by default. `Keyboard` button in the Hardware row (right-aligned via `margin-left: auto`) toggles `.art-keyboard--hidden`. Preference in `localStorage['songlab.art.keyboardVisible']`.
- Path A over Path B: `KeyboardView.init()` still runs on page load — the view owns the sampler and analyser chain that feeds the rest of `/art`. Hiding is purely a DOM concern; audio plumbing is untouched.
- Deferred: `/art` owning its own audio chain independent of `KeyboardView` (Path B). Revisit when a concrete feature needs it (e.g., instrument palette).

### Chord + pitch detection wired into `/art`
- Both detectors start together in `_updateAudioInputStatus`'s reconciliation when `AudioInput.isActive && toneRunning`. Stop together on disconnect.
- Parallel, not exclusive. Pitch wins on confident monophonic input (`confidence >= 0.85`); chord takes over when pitch returns `frequency=0` (polyphonic / silence / ambiguous). Handoff is automatic — no UI toggle.
- Chord-detection is edge-triggered (emits on chord *change*), so a silence watcher (100ms poll, 500ms quiet threshold) clears the detected chord when audio stops. Pitch-detection emits continuously so it doesn't need one.
- Root-first entry ordering in `_chordEventToEntries` so `_readHarmonyState`'s order-based role assignment colors root=gold, third=coral, fifth=blue correctly.

### Audio-input routing bug (latent, predates `/art`) — FIXED
- Symptom surfaced late in the session: holding C4 on the RD2000 with the Scarlett 2i2 as input showed `Tone.Analyser.getValue()` peak at `-120 dB` (silence) — while pitch-detection's separate `AudioContext` saw real samples (`maxAbs ~ 0.01`). Meaning: mic audio reached Chrome but never reached the analyser that the rest of `/art` reads from.
- Every chord-detection emission earlier in the session was reading residual MIDI sampler audio (from the initial Launchkey note that armed Tone), not mic input. Hours of "it works" conclusions were wrong.
- Root cause: when `_attachAudioInputToTone` ran post-Tone-start, `AudioInput._sourceNode` was still the stale one from the fallback-context auto-restore. `setAnalyser()` tries to disconnect and reconnect that stale source cross-context; Chrome silently refuses the reconnect; the later `selectDevice`'s fresh source-to-analyser wiring is already broken by the prior failure.
- Fix: explicit `AudioInput.disconnect()` before `setAnalyser` in `/art`'s `_attachAudioInputToTone`. Tears down stale stream + `_sourceNode` from the fallback context; `setAnalyser` becomes a safe no-op (no source to reconnect); `selectDevice` then creates a fresh stream + source in Tone's context and wires it to the already-set analyser cleanly.
- Manual-verification diagnostic (useful for future debug): while holding a note, `__artView.analyser.getValue()` should show peaks in `-30` to `-50` dB range (linear `0.01`–`0.05`). Anything near `-120 dB` means the source isn't wired.
- **Resolves the April 19 "Scarlett 2i2 audio routing needs verification" known issue.**
- Contained to `templates/art.html` only; shared `audio-input.js` untouched. A proper refactor (fixing `setAnalyser`'s stale-source side effect) is deferred — would touch Explorer's audio path too.

### `pitch-detection.js` autoplay-policy fix (shared module)
- Chrome starts programmatically-created `AudioContext` instances in `suspended` state. While suspended, `ScriptProcessorNode.onaudioprocess` does not fire at all — YIN "runs" but gets zero samples, returns `frequency: 0` on every callback, and `_detectedPitch` never populates.
- Why Melody Match hasn't hit this: its detector is created inside a button-click handler (user gesture scope), which exempts the new `AudioContext` from suspension. `/art` creates its detector asynchronously through `_updateAudioInputStatus` reconciliation, well outside any gesture.
- Fix: `await audioContext.resume()` after construction in `start()`. `resume()` is a no-op on already-running contexts, so all existing callers are unaffected.

### Role preservation through decay tails (shared module)
- Previously `_readHarmonyState` in `resonance-art-view.js` reset every PC's role to `'root'` on every HarmonyState update. PCs decay over 2–3 seconds; during decay they rendered in the wrong color (gold) regardless of what role they'd had when active.
- Fix: reset role only for PCs about to be re-assigned this frame. PCs in decay tails keep their last-active color. Preserves the prefer-lowest-index-role logic for same-frame multi-octave cases.

### Triangle visibility + blob duration fix
- `silentEps` default lowered from `0.001` to `0.0001` so quieter notes can cross the activity threshold.
- New `triangleIntensityScale` parameter (default `100`); slider added to the Chord Triangles panel. The intensity formula in `_drawTriangles` multiplies by this scale before `Math.min(1, ...)`.
- Root cause: per-PC energy for a held triad is around `0.003`, but the prior formula was calibrated assuming ~`1.0` energy. `alpha × intensity ≈ 0.003` rendered invisible.

### Hardware setup notes (for future reference)
- RD2000 Output L/Mono → Scarlett 2i2 Input 1 via TRS. Inst **off** (line level), 48V **off** (not needed), Air **off**. Direct Monitor **on** (hardware loopback for headphones, zero latency). Scarlett gain at ~2pm on the dial for a clean line-level signal; halo steady green on held notes.
- macOS does **not** expose an input-volume slider for audio interfaces — the Scarlett exposes hardware gain instead. This is correct pro-audio behavior; the slider's absence is not a bug.
- Distinctive confusion point: `QTR-10` or similar Hosa cables are TS (unbalanced, "instrument") cables, not TRS. A TS cable from the RD's balanced line out will come through ~6 dB quieter than a TRS would. Roland's "Professional Audio Cable" is TRS.

### Workflow / process notes
- Container workflow held up despite the rabbit hole. All work drafted as scoped Claude Code prompts in claude.ai, verified with `node --check` between rounds.
- Eight prompts landed during the session: held-notes tracker, MIDI wiring (two parts), triangle visibility fix, keyboard toggle, first audio-input rewire (incomplete), role preservation, chord detection, pitch detection, `pitch-detection.js` resume fix, audio-input clean-state fix.
- Key debugging step that broke the session open: directly reading `__artView.analyser.getValue()` on the live analyser — peaks at `-120 dB` despite `isActive: true` exposed that the whole session's chord-detection output had been phantom. Lesson: don't trust "it works" visual signals alone when there's an external-audio path; always check the analyser's actual peak level against what your ears are hearing through Direct Monitor.

### Decisions made
- Chord + pitch detection run in parallel (not exclusive). Pitch wins when confident; chord takes over polyphonic / silence. No UI toggle.
- Held-notes tracker is additive across all four sources — MIDI and detected chord/pitch can coexist.
- On-screen keyboard toggle uses Path A (keep `KeyboardView` instantiated, hide DOM only). Path B (separate audio chain) deferred.
- Audio-input rewire fix contained to `templates/art.html`. Shared `audio-input.js` `setAnalyser` refactor deferred — touches Explorer's path too.
- Triads remain the geometric core of the Tonnetz; extension notes (7ths etc.) will be an additive visual layer in future work, not modifying triangle geometry.

### What's next
- **Torus/sphere morph 3D rendering in `/art`** — Dustin's stated top priority; not yet started. Design-doc pass needed first (lattice → (u, v) parameterization, projection math, back-face alpha, triangle orientation on curved surface). Stage 1 is manual `morph` slider; Stage 2 audio-reactive morph driven by harmonic complexity is a separate follow-up.
- SkratchLab polish — "Clear All" button should also reset canvas
- Polyrhythm Trainer → nav + landing
- Linus and Lucy walkthrough
- Business model / monetization spec
- Onset detection wired into Resonance (still deferred)
- AudioWorklet migration for `pitch-detection.js` (ScriptProcessorNode is deprecated; tracked in `docs/audio-architecture.md` Open Question 1)

### Known issues from this session
- None new. Deprecation warning from `ScriptProcessorNode` in `pitch-detection.js` is benign and pre-existing.
- Two known issues resolved: Scarlett 2i2 audio routing verification (from April 19); `/art` visual issues from April 20 testing (the unexplained "visual problems" were the invisible-triangles bug, now fixed).

---

## 2026-04-20 — Resonance Debug Panel, Sparkler Tuning, /art Sandbox

**Focus:** Live-tuning debug panel for Resonance, iterative refinement of particle aesthetic from "starburst" to "sparkler", and a forked `/art` sandbox route with experimental grid motion and chord-triangle merging.

### Resonance debug panel (Explorer)
- URL-gated debug panel: `/explorer?debug=resonance` mounts a fixed-position overlay in the Resonance stage. Production users see nothing.
- Refactored `resonance-view.js` constants → `DEFAULT_PARAMS` instance object with `getParams()` / `setParam()` / `setParams()` methods. Per-frame reads enable live tuning without reload.
- 22 tunable parameters across four collapsible sections: Smoothing & Decay, Particle Spawning, Particle Lifetime & Motion, Render & Glow.
- Save / Export / Reset preset system with `localStorage['songlab.resonance.presets']`. Export downloads dated JSON (`resonance-presets-YYYY-MM-DD.json`).
- Initial implementation used native `window.prompt()` for preset names; replaced with inline name-entry input row after Chrome's narrow URL-bar prompt was easy to miss and easy to dismiss accidentally.
- Panel layout fix mid-session: viewport-fit with `flex-direction: column`, sticky header (preset bar + Save/Export/Reset always visible), internal scroll on the slider list with `min-height: 0` to make flex shrink correctly.

### Bug fixes during tuning
- **Inverted blob fill:** the per-node radial gradient was transparent at center → faint color at edge, making blobs look hollow. Fixed to center-bright → transparent at envelope edge with new `blobFillAlpha` tunable.
- **Wiggle direction:** particle wiggle was applied in global screen X/Y axes regardless of flight direction, causing all particles to drift sideways relative to their trajectories. Fixed with proper perpendicular-to-velocity computation: `perp = (-vy, vx) / speed`, single sin term applied along it.
- **Peak threshold hidden:** `PEAK_MAG_THRESHOLD` was a module constant; promoted to log-scale `peakMagThreshold` slider so the gating threshold for "which harmonics qualify as spawn sites" can be tuned live.

### New defaults baked into Resonance (Explorer-affecting)
Tuned to a "sparkler" aesthetic: short particle lifetimes, low velocity, high spawn rate, deceleration, increased glow.
- New `particleDeceleration` parameter (default `0.95`) — multiplies velocity per frame so particles slow over their lifetime instead of moving in straight lines until they die. Range `0.85`–`1.0`, step `0.005`.
- 12 baseline values updated in `DEFAULT_PARAMS`: `releaseDecay 0.95`, `spawnRateMultiplier 4.0`, `spawnRateCap 2.0`, `speedMin 0.3`, `speedMax 0.7`, `lifeMin 0.25`, `lifeMax 0.5`, `wiggleAmplitude 0.35`, `trailFadeAlpha 0.35`, `envelopeShadowBlur 14`, `glowAlphaInner 0.75`, `glowRadiusMultiplier 7`.
- **Behavior change for end users:** Explorer's Resonance tab now renders sparkler-style by default, not starburst. Original April 19 aesthetic not preserved as a baked-in preset.

### `/art` sandbox route — forked Resonance for experimentation
- New Flask route `/art` rendering `templates/art.html`.
- New `static/shared/resonance-art-view.js` — verbatim fork of `resonance-view.js`. Class renamed to `ResonanceArtView`, canvas class prefix `sl-resonance-art-canvas` to avoid CSS collision. Shares `DEFAULT_PARAMS` shape but will diverge.
- Page layout: title block, dominant canvas, 25-key keyboard for audio input, Hardware audio-source line. Debug panel always visible (no URL gate — entire route is sandbox).
- Independent preset namespace: `localStorage['songlab.art.presets']`. Panel CSS prefix `.sl-adbg-` so it can't collide with Explorer's `.sl-rdbg-`.
- Panel title "Art Lab Tuning" (vs Explorer's "Resonance Tuning") to keep them visually distinct.
- The Explorer's Resonance tab is fully untouched by the fork — `resonance-view.js` and `templates/explorer.html` unchanged in this step.

### Grid motion (`/art` only)
- Three new tunables, all defaulting to `0` so baseline is unchanged until dialed in: `gridRotationSpeed` (deg/s, ±30), `gridSwaySpeed` (Hz, 0–0.5), `gridSwayAmplitude` (px, 0–200).
- Lattice rotates and sways as a single rigid body around canvas center. `_transformedNode()` helper applies the transform per-frame; `_updateGridTransform(dt)` advances rotation and circular-sway accumulators.
- Edges, dots, and blobs all walk through the transform; particles spawn at the transformed center.
- Particles live in screen space — they spawn from moving node positions but don't inherit subsequent grid motion. Produces a comet-trail effect on slow rotation.

### Chord triangle highlights (`/art` only)
- Triangle list built at lattice setup: ~48 triangles in the 7×5 lattice, enumerated as upward (major) and downward (minor) Tonnetz triads using the existing `nodeIdxAt` helper.
- Per frame, for each triangle: if all three vertex PCs are simultaneously active and above `silentEps`, render a flat gold fill + stroked outline with `shadowBlur` glow. Avg vertex energy scales fill/stroke alpha.
- Geometric truth emerges naturally without chord-specific code: held Cmaj triad lights one upward triangle; Cmin lights one downward; Cmaj7 (C-E-G-B) lights two adjacent triangles sharing the E-G edge.
- Drawn under per-node blobs so blobs remain focal and triangles act as halo/scaffold behind them.
- Four tunables: `triangleFillAlphaPeak` (default `0.18`), `triangleStrokeAlpha` (default `0.5`), `triangleStrokeWidth` (default `1.5`), `triangleGlowBlur` (default `12`).

### Workflow / process notes
- Strategic-planning workflow held up well: claude.ai for architecture and prompt drafting, scoped Claude Code prompts for implementation, all verified with `node --check` between rounds.
- Six sequential Claude Code prompts ran cleanly: debug panel; layout fix + bug fixes (blob fill, wiggle, peak threshold); inline preset-name input; deceleration param + sparkler defaults; `/art` baseline fork; `/art` grid motion; `/art` chord triangles.
- The audio-input.js change from a previous session (cross-context `_connectToAnalyser` helper) was sitting uncommitted at session start; committed as its own focused commit before starting Resonance work to keep diffs clean.

### Decisions made
- Resonance's debug panel stays gated behind `?debug=resonance`; production users see nothing. `/art`'s panel is always visible (the route itself is a sandbox).
- Forked rather than parameterized: `resonance-art-view.js` is a separate file, will diverge freely. The Explorer version is the stable canonical.
- Triangle coloring uses the root role (gold) for all triangles regardless of which vertex is the chord root; quality is encoded by triangle direction (up = major, down = minor) per Tonnetz convention.
- New defaults on Resonance affect Explorer end users; original starburst not preserved as a named preset (deferred decision).
- `/art` has no nav link — sandbox-only by design; revisit if it grows into a real destination.

### What's next
- Debug visual issues identified during `/art` testing (deferred for next session — not enumerated this session)
- Polyrhythm Trainer → nav dropdown + landing page
- Linus and Lucy walkthrough (connects from Polyrhythm Trainer)
- Tab-audio capture for YouTube playback test against `/art`
- Decide `/art` front-door: linked from nav, footer, hidden, or remain unlinked sandbox
- Consider preserving original "starburst" Resonance aesthetic as a named baked-in preset
- Onset detection wired into Resonance for staccato burst behavior (deferred from earlier in session)
- Business model / monetization spec (still deferred from April 16)

### Known issues from this session
- `/art` has no nav link (intentional for sandbox, but easy to forget the route exists)
- Resonance defaults changed from starburst to sparkler — behavior change for any users who saw the April 19 release
- Visual issues in `/art` experiments noted by Dustin but not enumerated; carry-over for next session

---

## 2026-04-19 — Resonance Tab, Audio Interface Wiring, Polyrhythm Tweaks

**Focus:** Tonnetz generative art visualization ("Resonance" tab), Scarlett 2i2 audio interface wiring into Explorer, Polyrhythm Trainer visual refinements.

### Resonance tab — new Explorer panel (6th tab)
- `static/shared/resonance-view.js` — new module: `ResonanceView` class with init/setAnalyser/start/stop/destroy
- 7×5 Tonnetz lattice (horizontal=P5, up-right=M3, down-right=m3) as invisible spatial scaffold (~5% alpha dots + edges)
- **Radial spectrum visualization:** each active node renders the FFT spectrum wrapped in a circle — frequency maps to angle, magnitude maps to radius. The same FFT data the Spectrum panel reads linearly, bent into a circle around each Tonnetz node.
- Three rendering layers per node: outer ghost fill (0.05 alpha), inner fill (0.12 alpha), envelope stroke (1.2px with glow), hot center dot with white highlight
- Peak markers: top harmonics get bright dots on the envelope edge — flicker with live FFT
- Particles: spawn from FFT peak positions on the envelope, radiate outward in all directions (starburst), colored by chord function, glow halos on strong peaks. Dynamics matched to Spectrum panel (spawn rate, lifetime 1.2-2s, constant velocity with sinusoidal wiggle, trail fade 0.22)
- **HarmonyState gating:** only nodes whose pitch class is in HarmonyState's activeNotes render. Prevents harmonic bleed from lighting up unplayed notes. HarmonyState controls WHAT lights up, FFT controls HOW it looks.
- **Pure FFT-driven decay:** no synthetic fallback. Blobs bloom with real audio, decay with the instrument's natural release envelope. Removed synthetic harmonic simulation entirely.
- Chord-function coloring: gold (root), coral (third), blue (fifth), green (seventh) — same as Spectrum panel
- Fullscreen toggle button on both Spectrum and Resonance tabs (Fullscreen API)
- Lifecycle managed: start/stop on tab switch, same pattern as Spectrum

### Audio interface wiring (Explorer)
- `audio-input.js` wired into Explorer: Hardware section with device dropdown, connection status, source quality badge (Interface/Mic)
- On device selection: MediaStreamSource feeds shared `Tone.Analyser` via `KeyboardView.getAnalyser()` — Spectrum and Resonance both read live external audio
- Auto-restore from localStorage on page load
- USB plug/unplug detection via `onDeviceChange`
- Tone-context handoff: auto-restored device re-selects into Tone's context after `Tone.start()` so the source node feeds the shared FFT analyser
- Fixed Tone.js node connection error ("value with given key not found") — native Web Audio nodes need `Tone.connect()` or access to the analyser's internal native node

### Polyrhythm Trainer tweaks
- HIT_Y moved from 370 → 280 (1/3 from bottom) — more room for post-hit effects
- Particles spray downward into post-hit zone, combo text spawns below hit line and floats up
- Lane breathing waves + interference wave extend past HIT_Y to canvas bottom with fade-out
- Missed notes continue falling below HIT_Y and fade out
- Audio gain chain: oscillator → layerGain → masterGain → destination. Eliminates overlap on tempo/polyrhythm changes and enables instant muting.

### Iterative design process (Resonance)
- Built 5 prototype iterations in claude.ai visualizer before landing on the radial spectrum concept
- v1: horizontal scrolling beats (rejected — not Guitar Hero enough)
- v2: organic Gaussian blobs (rejected — all shapes looked the same)
- v3: per-node FFT sampling (closer — but simulated FFT was lifeless)
- v4: reactive jittery blobs (better dynamics but too firework-like)
- v5 (shipped): literal spectrum display wrapped radially, HarmonyState gating, Spectrum-matched dynamics
- Key insight: the visualization must be grounded in physics (real FFT data), not artistic interpretation

### Decisions made
- Resonance is the 6th Explorer tab, after Spectrum. May become a standalone `/art` route later.
- HarmonyState gates visibility (which nodes), FFT drives appearance (how they look). Neither alone is sufficient.
- No synthetic fallback — Resonance only visualizes real audio. Dark canvas with faint grid when nothing is playing.
- Fullscreen toggle added to both Spectrum and Resonance for immersive display
- Scarlett 2i2 audio flows through the same analyser as internal sampler — both visualize simultaneously
- Particle dynamics aligned with Spectrum: spawn rate, lifetime, velocity, glow, wiggle all matched

### What's next
- Refine Resonance sparkle particle behavior (density, direction, glow tuning)
- Debug Scarlett 2i2 input in Explorer (browser sees device but audio may not be flowing)
- Business model / monetization spec (deferred from April 16)
- Add Polyrhythm Trainer to nav + landing page
- Brainstorm session outcomes (printed brief available)
- User testing prep

---

## 2026-04-17 — Polyrhythm Trainer v2, Code Review Fixes

**Focus:** Polyrhythm game redesign (Practice/Challenge modes, drum pads, phase-based BPM ramp), Opus 4.7 code review fixes.

### Polyrhythm Trainer v2 redesign
- Replaced the old level system (Listen/Feel it/Split it) with two distinct modes:
  - **Practice Mode:** structured 5-phase training ramp (Listen → Layer A → Layer B → Both → Victory). BPM auto-ramps from start to goal within each phase. Player masters one polyrhythm progressively.
  - **Challenge Mode:** arcade-style adaptive difficulty. Three axes: tempo, polyrhythm complexity, timing tolerance. Endless scoring with leaderboard.
- **Drum pads:** two large HTML pad elements below canvas (Layer A = purple [F], Layer B = gold [J]). Primary tap targets with hit/miss flash animations. Dims inactive pad during single-layer phases.
- Phase indicator drawn on canvas: `Listen → A → B → Both → ✓` with BPM progress bar
- Per-phase results screen with accuracy breakdown, "Try again at {stalled BPM}" button
- Challenge Mode: top-5 leaderboard in localStorage, progression path visualization, session-fail at <30% for 4 bars
- "Skip to Both →" link for experienced players
- Song preset buttons: "Linus & Lucy" (3:2 @ 150), "Oye Como Va" (3:4 @ 120), "Mission Impossible" (5:4 @ 100)

### Polyrhythm visual tweaks
- HIT_Y moved from 370 → 280 (1/3 from bottom). Particles spray downward into post-hit zone. Combo text spawns below hit line and floats up.
- Lane breathing waves + interference wave extend past HIT_Y to canvas bottom with fade-out
- Missed notes continue falling below HIT_Y and fade out
- Audio gain chain: oscillator → layerGain → masterGain → destination. Eliminates audio overlap on tempo/polyrhythm changes and enables instant per-layer muting.

### Opus 4.7 code review fixes (5 critical blockers resolved)
1. **audio-bridge.js** — replaced dead `startPitchDetection`/`stopPitchDetection` imports with `createPitchDetector` from pitch-detection.js. SkratchLab loads again.
2. **rhythm.js + detection.js** — disabled dead `/start_listen`/`/poll_audio`/`/stop_listen` route calls. Added TODO pointing to onset-detection.js migration.
3. **audio-input.js** — fixed cross-AudioContext wiring. Now uses `Tone.getContext().rawContext` instead of creating a separate context. Falls back gracefully if Tone unavailable.
4. **chord-detection.js** — replaced hardcoded `sampleRate = 44100` with runtime `analyser.context?.sampleRate ?? 48000`. Fixes chord detection on 48kHz systems.
5. **Dev routes gated** — 7 test routes wrapped in `if app.debug:`. Hidden in production.
6. **Swing Trainer** — couldn't reproduce 500 locally. Added diagnostic comment and KNOWN-ISSUES entry.
7. **Orphan cleanup** — deleted 5 dead files (old-ch1-sound.js, scrollymess-ch1-sound.js, walkthrough-overlay.js, config.js, config.example.js). Removed unused `scipy.signal` import. Added try/catch to user-profile.js `_save()`.

### Decisions made
- Practice Mode phase progression is the core pedagogical tool; Challenge Mode is the arcade show-off
- Mic onset works for single-layer phases (2 & 3); Phase 4 (Both) requires two inputs (pads/keys/MIDI)
- Temporal onset assignment for two-layer mic was considered and deferred — convergence-point ambiguity too frustrating
- Drum pads are HTML (not canvas) for proper multi-touch and accessibility
- Dark theme confirmed for this game; whether other Performance games follow is deferred

### What's next
- Test both Practice and Challenge modes thoroughly
- Business model discussion (deferred from April 16)
- Add Polyrhythm Trainer to nav dropdown and landing page
- Linus and Lucy walkthrough to connect from the Polyrhythm Trainer
- Consider: dark theme for other Performance games?

---

## 2026-04-16 — Audio Architecture (Phase A++), Polyrhythm Trainer v1, Opus 4.7 Code Review

**Focus:** Client-side audio DSP migration (6 modules), audio.js dead code cleanup, Melody Match fix, Polyrhythm Trainer initial build, comprehensive Opus 4.7 code review.

### Audio architecture audit + decision
- Discovered broken state: `startPitchDetection`/`stopPitchDetection` in audio.js call non-existent Flask routes (`/start_listen`, `/poll_audio`). `autocorrelate()` defined but never called. Melody Match was non-functional in production.
- Server-side DSP (`librosa.pyin` via `/process_audio_chunk`) has ~130-300ms latency — unusable for rhythm games.
- Decision: migrate to client-side DSP. Python backend retained for future offline analysis (Phase E).
- Created `docs/audio-architecture.md` — full spec covering five detection modalities, device selection, migration plan.
- Updated `docs/songlab-build-plan.md` — new Phase A++ inserted with six tasks, dependency graph updated, session budget revised.

### Phase A++ — six modules landed
1. **Dead code cleanup** (audio.js) — deleted `startPitchDetection`, `stopPitchDetection`, `autocorrelate`, related state vars. Fixed Melody Match import with TODO.
2. **`audio-input.js`** — audio interface device selection (Scarlett 2i2 auto-detect), `getUserMedia` with device picker, source quality flag, localStorage persistence. Pairs with `midi-input.js` as "pro hardware" setup.
3. **`onset-detection.js`** — spectral flux onset detector reading from shared `Tone.Analyser`. Adjustable threshold + cooldown. Highest-leverage single module — unlocks 4 rhythm games.
4. **`pitch-detection.js`** — client-side YIN algorithm for monophonic pitch. Strategy pattern: `engine: 'yin'` (free) swappable to `engine: 'crepe'` (Pro tier, Phase E). 15-cent grace window, confidence threshold. **Fixed Melody Match** — first working mic input in unknown amount of time.
5. **`chord-detection.js`** — port of `chord_detector.py` to JS. Chroma vector from FFT → template matching (10 chord types) → bass detection. Interface recommended, mic experimental.
6. **`input-provider.js`** — unified input abstraction. Games declare supported modalities → provider emits uniform events → picker UI shows available options. Polyrhythm Trainer is first consumer.

### Polyrhythm Trainer v1 (B8) — initial build
- Guitar Hero-style falling-note game with dark DAW theme
- Two vertical lanes (purple/gold), ghost-to-solid note fade, receptor rings, particle bursts
- Background: lane breathing waves (Gaussian pulse), interference wave in center gap, scrolling grid
- Web Audio API scheduler (20ms lookahead), raw oscillator sounds (880Hz / 260Hz)
- Three-level system (Listen/Feel it/Split it) with 3-axis adaptive engine
- `input-provider.js` + `onset-detection.js` wired for mic/clap input
- Adaptive engine: tempo, polyrhythm complexity, timing tolerance axes
- Results screen with per-layer accuracy, song connection cards
- Route: `/games/polyrhythm`

### Opus 4.7 code review
- Ran comprehensive overnight review using Claude Code CLI with Opus 4.7 (8 hours, 5 sections)
- Report: `docs/code-review-opus47.md`
- Found 5 critical blockers, 8 warnings, many info items
- Key findings: dead imports breaking SkratchLab, cross-AudioContext wiring invalid, hardcoded sample rate, `_suppressAutoPlay` at 17 sites, triplicated chord-type registries
- Architecture positives: HarmonyState subscriber hygiene clean, no secrets client-side, template inheritance consistent

### Decisions made
- "Mic is universal input" reframed: mic_onset is highest-leverage (4 games), not mic_pitch
- Five detection modalities: click, midi, onset, pitch, chord (not three as originally conceived)
- MIDI + audio interface coupled as "pro hardware" (same user, same USB hub)
- YIN now, CREPE later (Pro tier, Phase E). Strategy pattern locks the API contract.
- Spectrum panel reads live external audio when Scarlett connected
- Server-side Python DSP retained as legacy/future path, not deleted
- `audio-architecture.md` created as canonical spec for all audio/input decisions

### Workflow notes
- Opus 4.7 available on release day (April 16). Used for overnight code review.
- Claude Code CLI installed via `curl -fsSL https://claude.ai/install.sh | bash`
- API key auth worked; browser OAuth had bot-verification issues
- `caffeinate -i &` keeps Mac awake for overnight runs
- `/auto-accept` in Claude Code for autonomous file-reading runs
- 30K input token/min rate limit on API key tier — Pro subscription has higher limits

---

## 2026-04-14 — Spectrum FFT Panel, MIDI Input, Chord Lock-In, Key-Aware Resolution

**Focus:** Real-time FFT visualization, MIDI keyboard integration (Launchkey 49), key-aware chord resolution, chord lock-in for transform exploration, walkthrough improvements.

### Spectrum tab (Harmonic Resonance) — new Explorer panel
- ChromaVerb-inspired FFT particle visualizer: 600-particle pool, log-frequency x-axis, dB y-axis
- Shared `Tone.Analyser` (4096-bin FFT) spliced into `keyboard-view.js` audio chain via `_connectVolumeToOutput()` helper
- Particles spawn from FFT bins above -60dB threshold, colored by harmonic function classification (root=gold, third=coral, fifth=blue, seventh=green)
- Classification: for each FFT bin, check harmonics 1–16 of each chord tone, find closest match via log₂ distance
- Orange spectral envelope with glow, peak-hold decay line (0.995/frame)
- DPR-aware canvas, lifecycle managed (start/stop on tab switch)
- `KeyboardView.getAnalyser()` exposed as public API — all instruments feed spectrum automatically
- Spec: `docs/spectrum-panel-spec.md`

### MIDI input module — new shared module
- `static/shared/midi-input.js`: Web MIDI API, device discovery, auto-connect, localStorage persistence
- Launchkey 49 CC mapping documented (knobs CC 21-28, transport CC 115-118, pads channel 10)
- Graceful degradation when Web MIDI unavailable (iOS Safari)
- Explorer wiring: noteOn → `sampler.triggerAttack()` + `_updateMIDIChordState()`, noteOff → release + state update
- Keyboard size selector (25/49/61/88) with auto-detect from MIDI device name
- Sustain pedal (CC 64) mapped to chord lock toggle

### Key-aware chord resolution
- `resolveChord(pitchClasses, preferredRootPC)` — collects all candidates, prefers diatonic roots
- Builds major scale from key, prefers tonic → dominant → other diatonic → first match
- Fixes: C-E-G# in key of A → E augmented (not C augmented); fully symmetrical chords resolved by key context

### Chord lock-in for transform exploration
- Lock button captures current MIDI-detected chord, centers Tonnetz, enables P/R/L
- Transforms chain through lock: lock Em → P → E major (new lock) → R → C#m (new lock) → ...
- While locked: MIDI notes play audio + highlight keyboard, but Tonnetz stays on locked chord
- Sustain pedal (CC 64) toggles lock; visual badge on Tonnetz header
- All-keys-released doesn't clear state while locked

### Walkthrough improvements
- All 18 walkthroughs tagged with `key` field (tonal center)
- KEY dropdown syncs on walkthrough load (COF index mapping)
- Oh! Darling expanded: 5 steps → 11-step full verse (Eaug → A → E → F#m → D → Bm7 → E → Bm7 → E → A → E)
- Fixed: Bmm7 (chord "Bm" + chordType "min7" → changed to chord "B"), F#m label (ii → vi)
- Walkthrough focus override: `_userOverrodeStage` flag preserves manual tab choice, resets on new song
- Suppressed auto-play on Explorer load (`_suppressAutoPlay` around initial `setTriad`)
- Suppressed double-play on walkthrough key sync (`_suppressAutoPlay` around `dispatchEvent`)

### Bug fixes (many, iterative)
- Quality name mismatch: chord-resolver returns `dim`/`aug`, transforms.js expects `diminished`/`augmented` → mapping tables `TRIAD_QUALITY_MAP` / `CHORD_TYPE_MAP`
- TypeError in `_notesFromTriad(null)` → guard on `resolved.root && resolved.quality`
- Tonnetz crash in `buildNeighborhood` on unrecognized chord types → try/catch with fallback to individual notes
- `kv-key--midi` had no CSS → changed MIDI source to `'user'` for existing highlight styles
- MIDI chord detection doubled audio via HarmonyState subscriber → `_suppressAutoPlay` wrapper
- Keyboard octave jump: `setTriad`/`highlightTriad` overwrites MIDI octaves with hardcoded octave 4 → manual `HarmonyState.update()` with real MIDI note numbers from `MIDIInput.activeNotes`
- Recognized chord path built activeNotes from chord names (deduplicating C4+C5 into one C) → switched to raw MIDI notes

### Decisions made
- Spectrum panel reads from shared analyser (not its own synth) — all instruments automatically visualize
- MIDI path owns full HarmonyState.update (doesn't delegate to setTriad/setChord which have octave/audio side effects)
- Lock-in chains transforms (each P/R/L result becomes new lock) for keyboard-free Tonnetz exploration
- Walkthrough `focus` field is a suggestion, not a mandate — user tab choice overrides
- Key hint uses diatonic scale membership (not just tonic match) for chord resolution

### Workflow notes
- Iterative prompt pattern: plan in Claude.ai → discrete Claude Code prompts → test → fix → commit
- Claude Code prompts worked best as single-file, single-concern tasks (MIDI module → analyser wiring → Explorer integration)
- Multi-file prompts needed more specific line-number guidance to avoid missed changes
- The `_suppressAutoPlay` pattern is becoming load-bearing — may need a more principled audio-trigger architecture

### What's next
- Voicing Explorer: fuzzy chord matching, shape dragging, interval projection
- CC knob mapping for Launchkey 49 → Explorer params
- MIDI play-along feedback for walkthroughs
- game-flow.js + adaptive engine extraction

---

## 2026-04-13 — Extended Chord Support, Beyond Triads Chapter, New Walkthroughs, Global Font Scale

**Focus:** Extended chord type system, project rename, three new walkthroughs (diminished + augmented), Fundamentals Chapter 4 "Beyond Triads," global typography overhaul.

### Project rename: Tonnetz → SongLab
- GitHub repo renamed `schones/tonnetz` → `schones/songlab`; Railway service renamed
- CLAUDE.md rewritten with SongLab branding, updated doc references
- README.md completely rewritten — describes current platform
- Doc files renamed: `tonnetz-content-architecture.md` → `content-architecture.md`, `tonnetz-explorer-spec.md` → `explorer-spec.md`, `tonnetz-keyboard-component.md` → `keyboard-component-spec.md`, `tonnetz-redesign-spec.md` → `redesign-spec.md`
- Cross-references updated across all active docs
- Music theory "Tonnetz" references preserved (correct usage)

### Extended chord support (new feature)
- **transforms.js:** `CHORD_TYPES` dictionary (triads, 7ths, sus, extended), `chordPCs()`, `chordNotes()`, `baseTriad()`, `extensionNotes()`, `chordSymbol()`. All exported. 6 self-tests.
- **harmony-state.js:** `activeChord` field, `setChord()`, `highlightChord()`. `setProgressionIndex()` branches on `chordType`. `setTriad()`/`highlightTriad()` clear `activeChord` to prevent stale labels. 28 tests passing.
- **Design principle:** Triads stay the core; extensions are an additive layer. Tonnetz triangles unchanged; extension notes shown as extra glowing nodes with dashed connectors.
- **Spec doc:** `docs/extended-chords-spec.md`

### Walkthrough data updates
- **Folsom Prison Blues:** all 5 steps → `chordType: "dom7"`, labels updated (I7/IV7/V7)
- **Johnny B. Goode:** dom7 treatment on C/F/G
- **ii-V-I Jazz:** Dm→min7, G→dom7, C→maj7
- **Lean On Me:** Cmaj7 on C-chord steps

### Three new walkthroughs
- **Bridge Over Troubled Water** (musician) — 7 steps, diminished passing chords (F♯°, G♯°), borrowed iv (Fm), gospel ballad 82 BPM
- **Oh! Darling** (student) — 5 steps, E→E+→A augmented passing chord, B7 turnaround, 12/8 doo-wop 58 BPM
- **Life on Mars?** (musician) — 8 steps, three augmented connectors (C+, A+, F♯+), art rock 68 BPM
- All added to song-examples.js; Oh! Darling on Students tab, Bridge/Mars on Musicians tab

### Visual rendering — Explorer
- **Keyboard:** Extension notes render with gold ring highlight (`.kv-key--extension`, #D4A03C), interval labels (♭7, 7, etc.)
- **Tonnetz:** Extension nodes as smaller glowing nodes with dashed connector lines
- **Chord labels:** `activeChord.symbol` preferred ("B7", "Cmaj7") across Explorer + Tonnetz
- **Fixes:** Duplicate chord label on Tonnetz resolved; stale `activeChord` when switching walkthroughs fixed
- **Explorer panel polish:** Sidebar width 300→400px, keyboard keys enlarged, panel flex rebalanced

### Fundamentals Chapter 4: "Beyond Triads" (new)
- **5 interactive sections:** Adding the Seventh (root selector + type toggle with gold extension highlights), The Tritone (step-through demo with coral tritone spotlight and resolution animation, root selector), Diminished & Augmented (four triad types with color-coded highlights), Suspended Chords (sus4/sus2 with resolve animations), Hearing Them in Songs (song card jukebox with animated chord sequences)
- Chapters renumbered: Meet the Tonnetz → Ch5, Transforms → Ch6
- Hub page, app.py routing, chapter navigation, intro-hub.js all updated for 6 chapters
- 3-octave keyboards (C3–B5) sized to fill wider containers without scrolling

### Global typography overhaul
- **design-tokens.css:** Entire font scale increased ~40% (base was 0.92–1.02rem, now 1.10–1.25rem). All pages benefit.
- **Explorer:** Removed scoped 2x font override (no longer needed with larger global scale)
- **Fundamentals:** intro.css widened sections (1000px), interactives (900px), narration (800px). Chapter narration bumped to 1.35–1.5rem. Hub fonts increased.
- **Fundamentals keyboards:** Global key size overrides in intro.css (40px white, 24px black, 130px height) for all chapters

### Bug fixes
- Walkthrough opening chord double-play suppressed
- Stale `activeChord` when switching walkthroughs
- Duplicate Tonnetz chord label
- Keyboard scroll removed (broken), replaced with wider layout + 3-octave range

### Decisions
- Diminished/augmented on Tonnetz: rendered as standard triangles (they ARE triads). Extension nodes only for 4+ note chords.
- Real songs in educational content: chord progressions not copyrightable. Safe for analysis. IP attorney consult still planned before commercializing song packs.
- Oh! Darling as student-level augmented intro; Life on Mars as musician-level. Pedagogical arc: simple → complex.
- Enharmonic sharp/flat toggle for Fundamentals: deferred to backlog. Students don't need it yet; Explorer handles spelling via key context.
- Global font scale fix preferred over per-page overrides for consistency.
- Flexible Explorer panel sizing deferred — default proportions adjusted instead.

### Next priorities
1. Audit remaining walkthroughs for chordType opportunities
2. Verify dim/aug rendering in Bridge Over Troubled Water, Oh! Darling, Life on Mars
3. Enharmonic toggle (backlog — Fundamentals + Explorer preference)
4. Flexible Explorer panel sizing (user-draggable splitters)
5. MIDI input module
6. User testing prep


## 2026-04-12 — Game Audit, Build Plan v4, MIDI & SkratchLab Vision

**Game audit (full platform review)**

- Audited all 8 games one by one: code structure, difficulty mechanics, adaptive implementation, styling consistency
- Classified games into two types:
  - **Performance** (training precision, no Learn mode): Harmony Trainer, Strum Patterns, Swing Trainer, Melody Match, Chord Spotter, Rhythm Lab
  - **Learning** (teaching concepts, stage-based with Intro/Practice/Test): Scale Builder, Relative Key Trainer
- Found two different adaptive algorithms in use: Pattern A (punishing — one miss demotes) in Harmony Trainer/Melody Match/Strum Patterns, Pattern B (better — configurable thresholds) in Chord Spotter only
- Standardized on Pattern B with independent axes per game (e.g., Harmony Trainer: interval pool + pitch tolerance as separate axes that promote/demote independently)
- Designed ResultDetail schema for all games — competency-graph-ready from day one
- Identified per-game adaptive axes and song connection opportunities
- Swing Trainer doesn't extend base.html (standalone HTML file) — needs fix
- Created `docs/game-engine-spec.md` with full per-game detail

**New game designs**

- **Voice Leading Detective**: Find minimal voice movement between chords. Three levels (single P/L/R transform → chained transforms → real progressions). The "so what?" moment for neo-Riemannian theory. Depends on multi-chord glow worm paths. Pro extension: explore alternative voicings for musicality.
- **Polyrhythm Trainer**: Two independent rhythm layers (2:3, 3:4, Linus and Lucy dotted quarter pattern). Three levels (tap one layer → both → real songs at tempo). Inspired by playing Vince Guaraldi.

**Build plan updated to v4**

- Phase A marked fully complete
- New Phase A+: game visual unification (game-shell.css extraction) + MIDI input (pulled forward from Phase F)
- MIDI input as shared `midi-input.js` module (Web MIDI API → HarmonyState, Launchkey 49 target)
- SkratchLab lightweight DAW vision captured: song presets with auto chord loops + rhythm, melody play-over, instrument selection — creative play for kids/casual users
- Fast path to Competency Graph identified: A+ → B → B.5 → E5 (skipping C/D), ~10-16 sessions, ~1 week at current pace
- Voice Leading Detective and Polyrhythm Trainer added to Phase B
- Vienna (Billy Joel) added to walkthrough backlog
- Session budget updated to reflect actual pace
- Dependency graph redrawn

**Decisions**

- Don't build interim session-level feedback system — go straight to Competency Graph via fast path
- Design ResultDetail schema now so all game logging is graph-ready from day one
- Store results in localStorage until B.5, then pipe to Supabase
- Game visual unification has zero dependencies — do it first (Phase A+)
- MIDI input is a single-session win that immediately improves Explorer + SkratchLab
- Chord Spotter is the starting point for game-flow.js extraction (already closest to target pattern)
- Rhythm Lab is a beginner gateway to Strum Patterns, not a standalone game
- Scale Builder is the template for learning game structure in game-flow.js
- Song connections ("Hear it in a song") should be added to all games where song-examples DB has relevant entries

**Doc consolidation**

- `tonnetz-next-build-plan.md` → **`songlab-build-plan.md`** (renamed, updated to v4)
- `game-audit-plan.md` → **`game-engine-spec.md`** (renamed — it's a spec, not an audit)
- `songlab-redesign-plan.md` → **`design-system-reference.md`** (renamed — it's a reference, not a plan)
- `tonnetz-next-phase-plan.md` → **archived** to `docs/archive/` (unique content folded into songlab-build-plan.md: walkthrough scaling, song packs architecture, copyright considerations)
- `game-flow-pattern.md` → kept for now, archive after game-flow.js extraction
- All cross-references updated across STATUS.md, SESSION_LOG.md, build plan, game engine spec

**Next session priorities**

1. MIDI input module
2. SkratchLab lightweight DAW
3. Multi-chord glow worm paths
4. game-flow.js extraction

**Evening implementation sprint (Phase A+.1 / A+.2)**

- Extracted `static/shared/game-shell.css` — shared layout for all games (setup/stats/feedback/results/pills/song tips)
- Migrated all 8 games to game-shell.css: Chord Spotter, Melody Match, Scale Builder, Harmony Trainer, Strum Patterns, Relative Key Trainer, Rhythm Lab, Swing Trainer
- Converted `index.html` to extend base.html — unified nav with dropdowns, single source of truth
- Converted Swing Trainer from standalone HTML to Jinja2 template extending base.html
- ~500 lines of duplicate inline CSS removed
- All legacy color vars replaced with SongLab design tokens
- Swing Trainer production 500 error likely fixed (now uses url_for for assets)
- JS class-name aliases used for Scale Builder and Relative Key Trainer where JS hard-codes selectors — clean up during game-flow.js extraction

---

## 2026-04-10 — Explorer Polish, Rhythm Analysis, Audience Tracks, SkratchLab Rhythm Builder, Tutorial

**Layout & visual polish**

- Renamed Skratch Studio → SkratchLab (user-facing brand + URL paths /skratchlab)
- Added --font-size-2xs design token; replaced all hardcoded pixel font sizes with tokens across Explorer and SkratchLab
- Normalized SkratchLab nav to match Explorer (36px logo, consistent padding/sizing)
- Bumped walkthrough sidebar typography: note text to font-size-base, sidebar width 270→300px, enlarged step badges
- Standardized keyboard to real piano proportions (black/white width 0.468, height 0.633)
- Keyboard white keys now cream (#E8E2D6) with dark labels, white labels on chord highlights
- Tonnetz panel body lightened (#1E1C17), grid edges/nodes more visible
- Bumped dark theme contrast: --daw-text-dim, --daw-text-mute, --daw-text-ghost all brighter
- Removed dead Spotify/Apple Music placeholder links
- Fixed fretboard/keyboard proportions in "Both" view: Tonnetz protected with min-height 280px, fretboard constrained with max-height 220px

**Info pills in Explorer**

- "Learn" pills (gold, labeled) on Tonnetz and Chord Wheel panel headers → /intro/4, /theory/circle-of-fifths
- Compact ⓘ circles (gold) on Transform and Key controls → /intro/5, /theory/tonal-centers
- Tonnetz pill wrapped in flex container with label to prevent floating

**Game deep-linking from walkthroughs**

- CONCEPT_GAME_MAP routes concept_specifics to relevant games with pre-configured URL params
- Walkthrough steps show "Try this" game pills (Chord Walks, Chord Spotter, Scale Builder, Harmony Trainer)
- Games read URLSearchParams on load: tier, transform, root, interval, mode, progression, difficulty
- Pills deep-link with context derived from walkthrough step (root note, transform type, etc.)

**Base.html restyle**

- Replaced old purple color scheme with SongLab warm palette (gold/blue/coral) in base.html
- Restored dropdown navigation: Ear Training (4 items), Rhythm & Play (2 items), Games (2 items), Learn (6 items incl. Fundamentals + Tutorial)
- SkratchLab promoted to top-level nav link alongside Explorer
- Added Nunito 400/500 weights; fixed hardcoded purple hex in harmony.html and relative-key-trainer.html
- All 20+ game/theory/intro pages inherit new look via cascade
- Dark theme dropdown support for Explorer/SkratchLab

**Rhythm analysis — new feature**

- Added 7 rhythm-tagged song entries to song-examples.js (Folsom Prison Blues, Ring of Fire, Mama Tried, Cry Cry Cry, Jackson, Get Rhythm, Superstition)
- New rhythm concept_specifics: train_beat, shuffle, syncopation, odd_meter, backbeat
- Folsom Prison Blues walkthrough: first dual harmony+rhythm walkthrough (I-IV-V + train beat)
- New Rhythm tab in Explorer stage (4th tab alongside Tonnetz/Chord wheel/Fretboard)
- Rhythm tab renders beat pattern from walkthrough data: time sig, BPM, feel label, BOOM/chk/SNAP grid
- Rhythm playback engine: three Tone.js synths (bass, snare, strum), looped Tone.Sequence, playhead animation
- BPM slider with live Tone.Transport update (no sequence restart)
- Bass note follows chord root from HarmonyState as walkthrough advances
- Keyboard plays chords over running rhythm without restarting beat (setRoot method)
- Separate Rhythm and Chords volume sliders in controls bar
- Fixed keyboard same-key replay (plays chord on repeated clicks)
- Backfilled rhythm data on ALL walkthroughs, including 6/8 for Norwegian Wood
- Rhythm renderer handles variable-length patterns (6/8, 4/4, etc.)

**Audience tracks — new feature**

- 4 new walkthroughs: Let It Go, You've Got a Friend in Me (kids), Stand By Me, Lean on Me (students)
- All walkthroughs tagged with audience field (kids/student/musician) and category
- Walkthrough categories backfilled: Voice Leading, Transforms, Jazz Harmony, Modes & Scales, Progressions, Rhythm & Feel
- Landing page redesigned: audience tabs (Kids/Students/Musicians) at top, MIDI pad grid filters by audience
- Category badges on song pad cards (Progression, Rhythm, Transforms, Jazz, etc.)
- Added Melody Match and Strum Patterns to landing page games grid

**SkratchLab rhythm builder — new feature**

- Interactive 4×8 drum machine grid in SkratchLab channel strip (kick/snare/hihat/strum)
- Click cells to toggle beats on/off, instrument-colored cells
- Preset patterns: rock, train beat, disco, hip hop, shuffle, backbeat
- Tone.js playback with playhead animation, BPM slider
- Export to Blockly blocks (play_kick/play_snare/play_hihat at mapped bar:beat:sixteenth times)
- Transport conflict handling: rhythm builder stops when main Run plays, and vice versa
- Rhythm data exports from Explorer → SkratchLab via sessionStorage (pre-loads Rhythm Builder grid and BPM)

**Tutorial page — new**

- New /tutorial route: 10-section scrollable page using Norwegian Wood as example song
- Covers: song picker, walkthrough sidebar, Tonnetz, chord wheel, transforms, game pills (Scale Builder link), rhythm tab, keyboard/sustain, SkratchLab export, and "keep exploring" with song suggestions
- Tutorial link added to landing page below tagline
- Feature callout boxes with gold left border highlighting specific UI elements

**Playback fixes**

- Fixed first chord not playing on walkthrough start: reset _lastRoot/_lastQuality, 200ms delay on explicit playChord
- Added Shift/CapsLock sustain: hold Shift for momentary, CapsLock toggles, playChord skips releaseAll when active
- Reset to piano instrument on walkthrough start

**Decisions**

- All walkthroughs should have rhythm data, even standard 4/4 — "boring" rhythm is still a lesson
- Rhythm tab is a reliable feature, not sometimes-feature
- SkratchLab is the right place for interactive rhythm building; Explorer is for analysis
- Option B (text notation: BOOM-chk-SNAP-chk) for Explorer rhythm display
- Info pills: "Learn" variant on panel headers, compact ⓘ on controls bar
- Real piano key proportions as default in keyboard-view.js; pages scale via CSS overrides
- SkratchLab promoted to top-level nav — earned its own spot
- Railway cold start: warn testers about 15s first load, don't optimize yet

**Next session priorities**

1. Multi-chord glow worm paths on Tonnetz (voice leading — top priority feature)
2. More rhythm walkthroughs: Take Five (5/4), Superstition (syncopation)
3. SkratchLab rhythm building improvements (more presets, strum export)
4. User testing prep (15-20 participants)
5. Swing Trainer production 500 error fix
6. Landing page polish: verify all links, test all walkthroughs end-to-end

---

## 2026-04-09 — Skratch Studio Integration + SongLab/Explorer Redesign

**Skratch Studio integration (merged `feature/skratch-integration` → `dev`)**

- Reviewed and fixed code from `feature/skratch-integration` branch (built by Antigravity agent)
- Deduplicated PLR transform math — Skratch was carrying its own copy; now imports from shared `transforms.js`
- Removed dead `drawCanvasGrid` code
- Fixed MIDI export: BPM header now written, drum tracks correctly skipped with warning instead of crashing
- Refactored Explorer→Skratch bridge from real-time click streaming to a record-and-export pattern: Explorer captures the progression, exports via `sessionStorage`, then `window.open` launches Skratch Studio with the session preloaded (no need to pre-open Skratch)
- Walkthroughs auto-capture progression as they play; free exploration has a record/stop toggle
- Swapped PolySynth → Salamander piano sampler for chord playback (consistency with Explorer)
- Renamed routes: `/skratch` → `/skratch-studio`, `/games/relative-key-trainer` → `/games/chord-walks`
- Sound now defaults to ON across all pages
- Added Skratch Studio card to landing page
- Squash-merged to `dev`

**SongLab redesign (on `dev`)**

- Platform rebrand kickoff: "Music Theory Games" → **SongLab**
- Created `static/css/design-tokens.css` — light/dark theme system, color tokens, fluid typography (single source of truth for the redesign)
- Landing page redesign: MIDI pad song grid layout, warm light theme, SongLab branding
- **Explorer full redesign**:
  - DAW-style dark theme with transport controls and song info bar
  - Walkthrough sidebar replaces the floating overlay bubble
  - Tonnetz animations: pulsing nodes, glow worm paths, ghost trails
  - Chord quality color families: blue=major, green=minor, coral=borrowed
  - Panel tabs (Tonnetz / Chord Wheel / Fretboard) wired and working
  - "Begin" button for audio context activation
  - Harmonic function labels on walkthrough steps
  - Fixed chord wheel visibility behind other panels

**Planning docs added** (`docs/`)

- `design-system-reference.md` — full implementation plan with CSS tokens
- `tonnetz-next-phase-plan.md` — walkthroughs, song packs, copyright, aesthetics (archived April 12 — content folded into `songlab-build-plan.md`)
- `visual-engine-spec.md` — generative art engine driven by Tonnetz geometry (post-launch)

**Decisions**

- Skratch bridge is record-and-export (not live streaming) — simpler, more reliable, and lets users re-export edited progressions
- Explorer is the canonical surface for the new dark DAW aesthetic; light theme stays for landing page and pedagogy surfaces
- SongLab is the platform name going forward — rebrand sweep is its own phase

**Still TODO**

- Explorer prompt 2 fixes: test all walkthroughs end-to-end, verify ghost trails
- Skratch Studio DAW redesign (Phase 4)
- Games + remaining pages: light theme + design tokens (Phase 5)
- SongLab branding sweep across all pages (Phase 6)
- Deploy to Railway as SongLab
- User testing with 15–20 participants
- Visual engine implementation (post-launch)

## 2026-04-07 — Landing Page Redesign, Nav Restructure & Guided Walkthrough System

- Full product rethink session: assessed every feature on the site against target audience (musicians brushing up on skills + teachers as distribution channel)
- North star established: "Help people become better musicians" — not a theory textbook
- Decided: remove the word "theory" from all user-facing UI
- Decided: Explorer is the centerpiece — the Tonnetz externalizes the spatial map that experienced musicians navigate by instinct
- Decided: everything stays, but organized into four categories: Visualize, Ear Training, Rhythm & Creation, Patterns
- Created redesign spec (`docs/redesign-spec.md`) covering landing page, nav, song integration, and guided walkthroughs
- Built new landing page: hero ("Harmony has a shape. Explore it."), rotating song example prompts (8 curated from song-examples.js), Explorer preview, 2×2 category grid, Fundamentals footer link
- Nav restructured: Explorer, Ear Training, Rhythm & Play, Patterns, Fundamentals — replaces Theory/Practice Games/Skratch Studio/Start Here/Tour
- Built Explorer deep-linking: URL params (?root=, ?quality=, ?progression=, ?walkthrough=) so landing page examples load the Explorer in the right state
- Built guided walkthrough system (`static/shared/walkthroughs.js`): floating card overlay in Explorer with step-by-step concept walkthroughs grounded in real songs
  - 8 walkthroughs: Yesterday voice leading, Am/C relationship (Eleanor Rigby), Creep chromatic mediant, ii-V-I jazz, Mixolydian (Norwegian Wood/Get Lucky), Stairway P transform, deceptive cadence (In My Life), twelve-bar blues
  - Each step sets chord state, plays audio, shows conversational explanation
  - Panel focus: individual steps can dim non-relevant panels to direct attention (e.g., focus keyboard for voice leading, focus Tonnetz for transforms)
  - "You'll also hear this in..." line pulls related songs from song-examples.js by matching concept_specifics
  - "seeAlso" links on final steps nudge users toward relevant games (Chord Walks, Strum Patterns, etc.)
  - Next/Back/Exit navigation, step indicator, smooth transitions
- Fixed: Explorer no longer flashes C major before loading walkthrough's first chord
- Wife's idea: walkthroughs should actually show the concept, not just link to the tool. She was right.
- All work on `redesign/landing-page` branch
- Decided: tagline "Harmony has a shape. Explore it." — respects the musician, invites curiosity
- Decided: subtitle frames Tonnetz as "the map of the territory musicians already navigate by instinct"
- Decided: category labels avoid "theory" — Visualize, Ear Training, Rhythm & Play, Patterns
- Decided: intro course repositioned as "Fundamentals" — opt-in, not a gate
- Decided: rotating song prompts use curated questions a musician actually has, grounded in real songs
- Decided: walkthroughs are the Phase 2 evolution — turn "cool visualization" into "I learned something in 30 seconds"
- Known issue: Swing Trainer returning 500 on production — needs fix before deploy
- Next: polish walkthrough card UI, surface song examples contextually in games (Chord Walks, Chord Spotter, Scale Builder), fix Swing Trainer 500, update STATUS.md/SESSION_LOG.md in repo, merge to dev when ready

## 2026-04-06 — Landing Page Redesign & Nav Restructure

- Redesign planning conversation: rethought landing page and information architecture from scratch
- Created redesign spec (`docs/redesign-spec.md`) covering new landing page concept and nav restructure
- Built new landing page: Explorer-centered hero with rotating song examples pulled from song-examples.js — visitors immediately see the tool in action
- Nav restructure: replaced previous groupings with Explorer, Ear Training, Rhythm & Play, Patterns, Fundamentals — organizes content by learning domain rather than feature type
- All work on `redesign/landing-page` branch (3 commits: spec, landing page rebuild, nav restructure)
- Decided: landing page should lead with the Explorer as the product's strongest hook
- Decided: song examples rotate on the landing page to show real musical context
- Decided: nav categories reflect how musicians think about practice, not how the app is built
- Next: wire song example hooks into Explorer (click example → loads in Explorer), wire into Chord Walks, continue showcase page build

## 2026-04-01 evening — Showcase Page

- Designed and planned `/showcase` feature tour page — standalone scrolling page to make the product's features immediately obvious to visitors (especially teachers)
- Explored Google Stitch (Google Labs AI design tool, March 2026 update) as a design workflow tool
- Used Stitch in Thinking mode (Gemini 3.1 Pro) to generate a full-page design comp from a detailed prompt + 6 app screenshots
- Stitch output: section layouts, annotation styles for Explorer panels, game cards grid, glassmorphism labels, scroll pacing — exported as HTML/CSS + DESIGN.md + screen.png
- Decided: showcase uses real screenshots with annotation overlays, not AI-generated mockups or stylized illustrations
- Decided: page lives at `/showcase` within the app (not a separate site)
- Decided: Stitch export used as visual reference/design spec — Claude Code builds the actual Jinja2 template to fit Flask/Jinja2 stack
- Stitch design system ("Harmonic Resonance"): deep indigo background (#111125), lavender/purple interactive elements, amber/orange highlights, glassmorphism panels, Plus Jakarta Sans/Manrope/Inter typography, "no-line" sectioning philosophy, glow borders
- Page structure finalized: Hero → Explorer (annotated 4-panel screenshot + C major→A minor before/after) → Games "Mastery through Play" (Intro→Practice→Test pill + 4 game cards) → Skratch Studio (split layout with real screenshot) → Real Songs You Know (3 progression cards from song-examples.js) → Footer CTA
- Created Claude Code build prompt (`claude-code-prompt-showcase.md`) with full technical spec
- Decided: no explicit "for teachers" pitch section — if the showcase is done right, teachers will naturally want to use it
- Decided: "Real Songs" section pulls from the 67-entry song-examples.js database
- Decided: annotations hide on mobile, game cards responsive (4→2→1 col)
- Stitch export saved to `stitch-export/` in repo (code.html, DESIGN.md, screen.png)
- Next: full component walkthrough tomorrow, capture remaining screenshots (Explorer with A minor selected), run Claude Code build prompt, iterate on result

## 2026-04-01 late night

- Built Swing Trainer game (`static/games/swing-trainer.html`) — Tonnetz's first dedicated rhythm ear-training game
- Core engine: Tone.js swing sequencer, Ab major ostinato, swing ratio stored in ref variable (real-time knob → audio with no transport restart)
- Waveform visualization: Gaussian pulse train showing swing ratio geometrically — upbeat pulse migrates right as ratio increases
- Knob control: SVG rotary dial, 270° travel, vertical drag, three unlabeled detent markers at 50%/67%/75%
- Four-phase game loop: Listen (target groove plays 4 measures) → Match (straight 4/4 starts, knob live) → Lock In → Reveal (waveform overlay + score)
- Practice mode: ghost groove continues under match phase, waveform visible, generous scoring
- Test mode: groove stops after listen, no waveform during match, tight scoring
- Progressive scoring: Locked in / Close / In the pocket / Keep listening — thresholds differ by mode
- Session streak counter (consecutive "Locked in" results), resets on anything below Close
- Added to Tonnetz: Flask route, nav entry, card #8 in Practice Games grid with RHYTHM tag
- Updated song-examples.js to v1.1: added RHYTHM — SWING FEEL section with 6 new entries (bossa_nova_straight, lite_swing_scarborough, medium_swing_st_louis, triplet_swing_guaraldi, hard_bop_minnie, shuffle_blues_rising_sun), added swing_ratio field to demo schema
- Decided: Practice/Test mode toggle locked per session, not per round
- Decided: straight 4/4 starts immediately at 50% in match phase (Practice) or random position (Test)
- Decided: BPM fixed at 80 for now, BPM control to be added next session
- Decided: games page section restructure (Harmony/Rhythm/Explorer) deferred — Swing Trainer added as flat card with RHYTHM tag for now
- Decided: Swing Trainer is standalone for now, not wired to HarmonyState
- Known issues: dial slightly finicky past midpoint (deferred), swing_ratio field in song-examples not yet consumed by game
- Reminders set: (1) add BPM control to swing trainer, (2) consume swing_ratio in game from song-examples, (3) security review + backend proxy check before production push

## 2026-03-31 morning

- Chapter 4 rebuild on Explorer components: Claude Code (Opus) built initial version, but Tonnetz container ID mismatch + Tone.js not loaded caused errors. Opus session hit 0% context — killed and restarted with focused fix prompt on Sonnet.
- Designed and queued full MVP polish sprint (4 prompts total):
  - Post-onboarding routing: preset → destination mapping (beginner→/intro, dabbler→/intro/2, producer→/intro/3, curious_player→/intro/4, deep_diver→/explorer, math_explorer→/explorer)
  - End-of-chapter "What's Next" cards: contextual game/theory links for all 5 chapters, shared component
  - First-visit dismissible banners for Explorer and Skratch Studio (tracked in localStorage profile)
  - Nav cleanup: Games dropdown (all 6 games), Skratch Studio link, active state highlighting
  - Returning user index state: "Continue Chapter N" / "Course complete" replaces "Start Here" card
- All 4 prompts executed (Sonnet). Banners confirmed working. Other items need verification next session.
- Decided: Supabase deferred to post-MVP. localStorage sufficient for initial user testing round.
- Decided: Mobile/responsive deferred to post-MVP.
- Decided: Use Sonnet for Claude Code builds, Opus for planning/design/review.
- Phase A confirmed fully complete (A1–A5 all done as of yesterday, STATUS.md was stale).
- Updated STATUS.md and SESSION_LOG.md.
- Next: verify all polish changes, fretboard polish, end-to-end new-user walkthrough, deploy.

## 2026-03-30 afternoon

- Full docs update: applied 15-issue cross-reference audit from Friday to all md files
- Created voicing-explorer-spec.md v0.3 (was missing from repo)
- Archived old doc versions in docs/archive/
- Removed stale AGENT_GUIDE.md
- Fixed glow worm blur bleeding over Tonnetz node labels (SVG render order + blur reduction)
- Started A4 Session 1: multi-path glow worm progression engine (running in Claude Code)
- Decided: A4 lives at /theory/chord-progressions as lesson page embedding Explorer panels
- Decided: animated playthrough with fading trails (not all-at-once)
- Decided: Song Examples DB integration with dual tabs — "By Pattern" + "By Song"
- Decided: common-tone flash during chord transitions (white/gold pulse, ~500ms)
- Workflow: Sonnet as default Claude Code model, Opus for multi-file architectural prompts
- Tested progression engine, Session 2 (page UI), A3 modes, fretboard panel
- Theory pages are wired into dropdown nav

## 2026-03-29 (Saturday)

- Voicing Explorer MVP build session — shipped Note Mode, glow worm path, ChordResolver, 3-panel sync
- 474 insertions across 5 modified files + 2 new modules (chord-bubble-renderer.js, chord-resolver.js)
- Decided: glow worm over convex hull (encodes voicing order)
- Decided: chord wheel arc re-centers on assembled chord's key as tonic
- Decided: ChordResolver enhanced HarmonyState rather than separate detection
- Ideas captured: multiple simultaneous glow worm paths, chord shapes as Skratch Studio blocks

## 2026-03-27 (Friday evening)

- Full spec cross-reference audit: 15 issues identified across all docs
- Created voicing-explorer-spec.md v0.3 (MVP scope, composable panels, resolved open questions)
- Updated all docs with fixes (orientation, 4→3 panels, phase numbering, Song DB status)
- Decided: "tools teachers find useful" positioning (not teacher dashboard)
- Decided: alternative voicings = killer use case for working musicians
- Decided: fretboard panel as pre-MVP composable panel
- Decided: game-flow.js extraction at Phase B start
- Note: doc updates weren't committed until 2026-03-30 — need to close this loop faster

## 2026-03-27 (Thursday)

- Phase A1 complete: Circle of Fifths page at /theory/circle-of-fifths
- Phase A2 complete: Tonal Centers lesson at /theory/tonal-centers (4-step walkthrough + ear training)
- Debugged: playBtn.disabled state not resetting, audioReady toggle issue
- Backend API proxy confirmed complete and secure
- Decided: defer auth/persistence to Phase B.5 as planned

## 2026-03-23

- Visual layer system built (visual-config.js, visual-layer.js, visual-toggle.js)
- Replaced sprint tracker with MVP tracker
- Updated STATUS.md as source of truth
