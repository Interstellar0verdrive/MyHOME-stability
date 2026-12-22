# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.5.1] - 2026-12-22

### Deprecated

- **This fork is deprecated and no longer maintained, and this is its last release.**
  MyHOME development now happens in the official integration,
  [OpenWebNet-HA/MyHOME](https://github.com/OpenWebNet-HA/MyHOME), where I contribute
  directly. Install the official MyHOME from the Home Assistant Marketplace and follow
  its [migration guide](https://openwebnet-ha.github.io/MyHOME/latest/migration/upgrade-from-094/).
  Do not use "Uninstall" on this fork in the Marketplace while it is in use: it also
  removes the integration's entry, entities and devices.
- No code changes from 0.5.0.

## [Unreleased]

### 0.6.0 (never released)

Never released here: this work continued in the official integration.

The guided calibration moves out of the dialog and onto a page of its own.
**"Profili e tapparelle"** shows every basic cover of a gateway grouped by the profile
it follows, assigning a cover is moving it from one group to another, and **measuring
one is done in the panel too**: every button that used to send the user off to
*Configure* now opens the calibration where they already are. *Configure → "Calibrate a
cover"* is unchanged and stays a complete alternative to everything the panel does — a
calibration held by that dialog is recognised for what it is, and can be closed from
the panel when it is in the way.

### Added

- **A panel, "Profili e tapparelle"**, at `/myhome-calibration`. Admin only, and its
  sidebar entry is **hidden until somebody adds it** from their own user page: the
  sidebar of a house is not an integration's to fill. It shows the basic covers of one
  gateway grouped by the profile they follow, with a last group for those that follow
  none, a chip per cover saying where its numbers come from, the line saying which
  cover each profile was measured on, a search and a room filter. A cover is assigned
  by **dragging** it into another group on a desktop, by a **long press and a tap** on
  a phone, or from the **keyboard** — three complete paths to the same change, and
  none of them writes anything: changes stay pending, can be withdrawn one at a time
  or all at once, and go through a **review** that shows, cover by cover, a before and
  after of the values it would really end up running on, with a form collecting the
  curtain travels nobody has measured yet, because a profile cannot be brought to a
  cover whose travel is unknown. The whole batch is then written **once**, and the
  strip that follows offers **Undo** for seven seconds (the server holds it for five
  minutes, or until the next write). The order covers are in is the panel's own and is
  remembered. Two cards go with it: a **cover card** with every value, who said it and
  what it would fall back to, a hand edit where an empty field means "inherit" rather
  than zero, and a removal that names its destination before it removes anything; and
  a **profile card** with its values, its provenance, its followers and what each of
  them takes from it, an editor with a live preview of the effect on every follower, a
  rename that follows the covers, and a delete that names them. It never moves a
  shutter, never writes `myhome.yaml`, and refuses everything while a guided
  calibration is running on any cover of that gateway — which it says in a banner
  before anything is attempted rather than in a refusal afterwards. The full page is
  [docs/panel.md](docs/panel.md).
- **The order of the covers, and where a profile was measured**, in the calibration
  store (version 1, **minor 2**). One flat list of cover ids per gateway for the order,
  and `measured_on` / `measured_at` per profile — the cover a profile was taken from
  and the date, written by the guided conversation that held the tape. The migration
  adds the empty list and touches nothing else, so a rollback to 0.5.0 still reads the
  file; profiles stored before this version have no provenance and nothing guesses
  one, which is what the screens say in words.
- **A WebSocket API behind the panel** — fourteen commands, every one admin only,
  every answer built from the same resolution the cover entity itself runs, so a screen
  and an attribute cannot disagree about a cover. Four reads (the overview of a
  gateway, one cover in detail, the texts of a language, and a preview of what a change
  *would* come to without making it), nine writes and a subscription that pushes the
  whole picture to every open tab after every write. It is documented for contributors
  in [docs/architecture.md](docs/architecture.md#the-websocket-api); it is internal to
  the panel and carries no compatibility promise.
- **The guided calibration, in the panel.** The measuring conversation of *Configure →
  "Calibrate a cover"* — which is unchanged and goes on being a complete alternative —
  now also runs at `/myhome-calibration`, on the page where the profiles and the covers
  already are, and that is where every button of the panel leads. *"Measure a cover"* on
  the overview and on the first-run card opens it and asks **which shutter**, listing
  the gateway's basic covers with their room, their curtain travel and the chip that
  says where their numbers come from; on a shutter's own card, *"Measure again"* opens
  it at the choice of route and *"Correct…"* opens it on the scope that was pressed —
  times only, times and rolls, or the thorough calibration only — instead of landing in
  a menu where the shutter had to be found again. None of them leaves the panel any
  more, so the *"↗"* that promised a dialog is gone with the sentences that explained
  the detour.

  **The conversation lives on the gateway, not in the window.** One session per gateway,
  with its own identity, an owner that can go away and come back, and the whole picture
  published at every step: closing the tab, locking the phone or losing the connection
  does not end it and does not lose a tape reading, and a panel opened afterwards — on
  another device, or the same one — finds the calibration where it was left. A
  calibration somebody else is driving is shown whole, without its controls, with one
  offer to take it over. The shutter is given back by the same half-hour watchdog the
  dialog has always used, and the address alone never starts anything: what is being
  measured travels inside the page, so a reload or a pasted link never sets a shutter
  moving. The run times, the presses and the fit are the dialog's own arithmetic rather
  than a second copy of it, and a test walks both conversations over the same shutter to
  say that what each route saves is what *Configure* saves in the same case, key for
  key.

  **All three routes, and the thorough calibration.** The full measurement of a shutter
  nobody has measured before; a shutter that is one of a kind already measured — pick
  the profile, read the travel, and optionally send it half way down and hold a tape
  against what the profile predicted; and a shutter that follows a profile and stops in
  the wrong place — its times alone, its times and its coefficients, or the readings
  alone over the times it already runs on. Any of them can end with the thorough
  calibration: four more readings and a check at a position nothing was fitted to, which
  is the accuracy figure the summary names. The check shows what the model predicted,
  what the tape found, the gap between them and, when it is a profile being questioned,
  how thoroughly that profile was itself measured, so that three centimetres can be read
  against something rather than on its own; beyond that threshold the correction is
  offered on the spot, and the travel just measured goes with it.

  **The screens.** Sixty steps, each drawn by one of the eight step layouts the panel
  already had. The words of every measuring step are the dialog's own, already
  translated into seven languages, so the two clients say the same thing; the review,
  the outcomes and the one problem the dialog cannot produce are the panel's, in English
  and Italian. The big button keeps its place from step to step and changes only its
  words, the motor line counts the seconds off the server's clock while the estimated
  position beside it is the shutter's own, the phone buzzes and beeps when the motor
  really starts (a switch on the brief, remembered in the browser), and the ✕ asks
  before it throws a measurement away. **The position model stays behind the flow**: the
  review shows the curtain travel and the two run times, and the roll coefficients, the
  slat time, the values the save would change without measuring them and the
  configuration snippet are all behind *"Show every value"*. It watches the shutter
  while it works — lowering it from the wall switch while the instructions are being
  read is accepted, and a timed run whose starting end stop is no longer known brings the
  shutter back there by itself instead of measuring from a point nobody knows.

  **Saving** writes once, reaches the shutters in place without reloading the
  integration, and hands back the new picture of the gateway. The first route writes the
  profile and assigns the shutter to it — *"Save for this shutter only"* is always
  offered instead — and a correction writes only what it measured.

  **One shutter at a time, per gateway, and the panel says which of three holders has
  it.** A gateway that is already busy answers with a screen naming the holder and what
  can be done about it, never a bare refusal, and the *"Measurement in progress"* banner
  does the same: a calibration of this panel's own, which can be resumed or ended from
  the banner; the *Configure* dialog, which can be opened or closed from here — closing
  it frees the shutter and is asked about first, because the unsaved measurements of
  that dialog are lost; or a run started by the 0.4.2 action, which has no window to
  close and is simply waited out. Every refusal the calibration can make has a sentence
  in English and Italian.

  The full page is [docs/panel.md](docs/panel.md#measuring-a-cover); what the
  conversation itself asks for is unchanged and is
  [docs/guided-calibration.md](docs/guided-calibration.md).
- **Ten more WebSocket commands, a third event, and the contract they were built
  against** — for contributors. The interface between the two halves was written down
  before either was built: the commands, the event on the subscription the panel already
  keeps, and the snapshot they all carry, with states and verbs in the words of the
  published calibration contract and screens and texts under the dialog's own step ids,
  which is how its seven languages of instructions are reused as they are. It is
  [docs/panel-websocket-api.md](docs/panel-websocket-api.md#11-the-calibration-session)
  §11-§14, with one example snapshot per screen and a test holding the Python schemas,
  the TypeScript types, the document and the examples to saying the same thing — the
  examples being what the server really sent, walk by walk. The overview grew a line
  saying which device is holding a shutter, so a panel opening on a calibration already
  under way is told about it at once and then about every step of it; a tab that closes
  stops being told and the calibration goes on. On the browser's side the session is one
  class with no rendering in it: it keeps its own fifteen-second presence signal, which
  no drawing can stop and which never takes ownership away from a phone whose screen has
  gone dark; it answers "Cancel" on every branch, so that a cancellation another device
  refuses, or one the gateway never answers, arrives on the screen with a way out on it
  — take control, try again, end it anyway, or the time at which the shutter is freed by
  itself; and it identifies the tab through a name kept across reloads, so that
  reloading the page is the same device and a second tab is a second one. A screen that
  fails to draw shows what happened with "Try again" and "End the calibration" on it
  instead of an empty page, and the measurement behind it is untouched.
- **Where the calibration has got to, beside every step of it.** The guided calibration
  is four minutes long and, until now, said only which of six phases it was in. It now
  shows the whole of them — **Route · Preparation · Ascent · Descent · Tape readings ·
  Review** — with the ones behind ticked and carrying what they produced ("Ascent ·
  Curtain travel · 195 cm"), the one in hand opened on its own stages with the reader's
  place picked out, and the ones ahead waiting. A route that does not do a phase says so
  rather than hiding it, so a correction of the times shows "Tape readings · not part of
  this route" and the reader still counts to six. On a wide screen it is a column of its
  own to the left, and the column the buttons are in does not move; below about 1150 px
  it is one row above the step that says where the reader is, opens on a tap and is
  remembered open for the rest of the calibration. It is a view and never a way back:
  nothing in it can be pressed and nothing in it takes the keyboard, so the way to repeat
  a reading is the one the step itself offers and there is only ever one of it. The phase
  the header names is now read off the plan of the route being walked, so it no longer
  counts 2, 3, **5**, 4, 5, 6 on the full measurement — the travel of the curtain is read
  at the top of the ascent, and is now named as part of it.

### Changed

- **A calibration written from the panel reaches the covers without reloading the
  integration.** Up to 0.5.0 the only way a stored calibration could reach a cover was
  a rebuild of the config entry — a cover reads its travel model when it is created —
  which is the right price at the end of one guided measurement and the wrong one for
  a page where a profile is given to twelve covers in a row. The covers now re-read
  their model in place: nothing is destroyed, no entity id changes, nothing goes
  unavailable and no history is lost. A movement already under way keeps the numbers it
  was timed with until it ends — half a run planned with one roll and finished with
  another would end where neither model ever put it — while the attributes and the next
  movement change at once. The dialog is unchanged and still rebuilds the entry when it
  is closed.
- **The two run times are called the same thing on every screen.** The hand-edit forms
  of *Profiles and covers* and *Calibrations* said "Opening time (s)" and "Closing time
  (s)" while every screen that measured them said ascent and descent; they now read
  **"Ascent time (s)"** and **"Descent time (s)"**, in all seven languages, which is
  the word the lexicon fixed for the concept and the word the panel prints beside the
  same numbers. The `opening_time:` and `closing_time:` keys of `myhome.yaml`, and the
  `Opening time` / `Closing time` attributes, are unchanged.
- **Home Assistant 2026.9 or newer** (`hacs.json`), raised from 2026.8. The panel is
  built and tested against the frontend of that release, and a floor lower than the
  version anybody tested is a promise nobody made.
- **The count of profiles and covers is a line and not a sentence**: *Profiles: N ·
  Basic covers: N*, on the dialog's own screen and on the panel, where the two now say
  it identically.
- **The hand edits of the panel set the model's parameters apart from the times.** On
  the cover card and in the profile's editor, the slat opening time and the two roll
  coefficients now come after an **"Advanced parameters"** note: they are parameters
  of the position model, to be changed only knowing what they mean, and when in doubt
  taken from the guided calibration, which measures them on the real cover. The note
  sits right in front of the slat time, so the two run times — and a profile's
  reference travel — stay above it and are not made to look dangerous. Every field is
  still editable. English and Italian; the other five languages show the English text
  until the translation pass.
- **A profile name is at most 64 characters**, on top of the letters, digits and
  underscores it already had to be. There was no limit at all before: a name of any
  length was accepted, became a key of the calibration store, and was printed wherever
  a profile is named. One rule for the dialog and the panel alike, and the refusal says
  so in all seven languages.
- **The panel's check of a profile is half the curtain travel, measured going up.**
  Route (B) ends with an optional check, and it used to send the shutter down from the
  top for half its closing time and compare the tape with what the profile predicted
  for that run — a number the user could neither guess nor verify, on a screen that
  said "half the travel" and meant something else. The panel now closes the shutter
  completely and sends it back up to **half the curtain travel**, which is the very
  movement `set_cover_position: 50` will make once the profile is saved, so what the
  tape should read is half the travel: 99 cm of 198, and the screen says the gap
  against that. It is also the more searching of the two checks. Measured on a 198 cm
  shutter that had been given a 110 cm shutter's profile: the descending check reported
  3.5 cm and passed it, while the position people actually use was eight centimetres
  out; the new one reports about nine and offers to measure that shutter on its own.
  *Configure → "Calibrate a cover"* is unchanged and still checks the way it always
  has; the difference is deliberate and is written up in
  [docs/guided-calibration.md](docs/guided-calibration.md).
- **"About N cm are expected" now means the run that was really made.** Under every
  tape field the panel says where the model thinks the bottom edge is. It used to work
  that out from the fraction of the run it had *asked* for — which is a fraction of the
  run times the shutter is configured with — while the model making the prediction
  carries run times of its own, and the screen that follows the reading has always
  judged the tape against the **seconds the motor really spent**. On a shutter whose
  configuration is not the model's the two differed by two or three centimetres, and
  the user met the wrong one on all five readings of the thorough calibration, one
  after the other. The panel now asks the same question in both places, so the line
  under the field and the verdict after it are one number. Nothing that was ever saved
  was affected: the fit and the gap have always worked in motor seconds. *Configure →
  "Calibrate a cover"* is unchanged and goes on predicting the fraction it commanded;
  the difference is deliberate and is written up in
  [docs/guided-calibration.md](docs/guided-calibration.md).

### Fixed

- **The stylesheet of the panel's step layouts really reaches the browser.** It never had:
  the build minifies each `css` block and wrote a tick as `\2713`, which is not a valid
  escape inside the JavaScript template literal the text goes back into, so the tagged
  template's cooked value was `undefined`, the stylesheet came out empty, and every rule
  of the eight layouts was silently absent. Nothing shipped in a release used those
  layouts, so nobody could have seen it; the guided calibration is the first screen that
  does. The build now leaves the character alone and fails by name if a minified block
  ever carries something a template literal cannot hold, and a check reads the text of
  every stylesheet the bundle ships.
- **One mistyped line in the calibration store no longer costs every cover of that
  gateway.** `.storage/myhome.calibration.<entry>` is a file a user is free to open in
  an editor, and a single malformed record in it — a profile that is `null`, a
  calibration that is a string, a run time written in words — was read straight into
  the resolution, which runs inside the cover platform's own setup. The result was
  every shutter of that gateway gone from Home Assistant, with an `AttributeError` in
  the log and nothing naming the line responsible. A record that is not a record is now
  dropped at load with a warning that names it, a value that is not a number reads as a
  key nobody wrote, and the shutters go on running on what is left. Affects anyone who
  hand-edited the file under 0.5.0.
- **The gateway's device page shows its firmware.** The device was registered at
  setup with the firmware the config entry knew — the SSDP description, or nothing at
  all for a gateway added by hand — and was never updated afterwards: a firmware reply
  from the gateway only reached the debug log. The integration now asks the gateway
  once at setup (`*#13**16##`, no polling) and writes the answer onto the device
  whenever a firmware reply arrives with a different version.
- **"Profili e tapparelle" is drawn as designed again.** Found by comparing the panel
  with the design, screen by screen. **"Review and confirm"** had lost its frame when
  the cover and profile cards became panels over the list: it opened as a block at the
  bottom of the page, with no dark backdrop, a bare ✕ and the confirm button wherever
  the page ended. It is a panel from the right again on a desktop and a sheet from the
  bottom on a phone, with a round ✕ and a fixed footer holding "Back to the overview"
  and the confirm button. On a phone, holding a cover to move it turns the groups into
  full-width targets again, rather than narrow centred pills, and the strip that asks
  for the destination keeps the cover's name instead of stopping at "Tap the
  destination group…". In the review, the route of each cover is plain grey text again
  rather than a copy of the pending chip. A cover's card is headed by its name alone,
  not "Cover «Cover Living room 2»", and the profile's editor is titled "Edit the
  values", without the dots of the button that opens it. The introduction sets
  "**profile**" in bold, as the design does. Units are said once: "Ascent time … 14.9 s"
  rather than "Ascent time (s) … 14.9 s" on the cards, in the editors and in the impact
  preview, and the review's before/after table gives its numbers their unit. The long
  origin chips ("Inherited from profile «Tall»") and the refusals that name a profile use
  « » like every other sentence of the panel; the guided dialog is unchanged.
- **The guided calibration stops sending the shutter where it has just put it.** Three
  stages of the full measurement opened with a run towards an end stop the session had
  itself brought the shutter to one screen earlier — the ascent after "it is completely
  closed", the curtain travel after the full ascent, the descent after the curtain
  travel — and the check of route (B) did the same after the travel reading. Each one
  cost half a second of motor and put a positioning screen that had already been read
  back on the screen. The run is now made only when the session does not already know
  the shutter is there, and any command from outside makes it necessary again;
  "Repeat this step" and "It did not do what it should" always make it, because they
  are the user saying they do not believe what the session believes.
- **The bar of a positioning run says how long it will really take.** Between two tape
  readings the shutter is part way up its travel, and the run back to an end stop was
  planned for the *whole* run time of the model in use: seven seconds announced for a
  movement that took three. It is now planned for the distance that is really left —
  the fraction the shutter was last sent to, with the slat phase counted only on the
  run that goes through it. Nothing is measured from it: it is a progress bar, and the
  step still ends when the shutter stops and never when the bar fills.
- **The illustrations of the calibration are shown whole.** Three of the five — the full
  ascent, the curtain travel and the reading taken half way along it — lost their top and
  their bottom on every screen that carried them, on a desktop and on a phone alike. The
  slot they go through was a box of a fixed height with the picture as its background,
  which is a box that decides the shape of whatever is put in it; it is an image now,
  taking its height from the drawing rather than the other way round, so nothing is cut
  at any width. A check walks every screen of the calibration at 1280 and at 390 px and
  says, drawing by drawing, that the whole of it fits.
- **A choice in the guided calibration takes two gestures.** Pressing a shutter in the
  list, or one of the three routes, sent the calibration on at once: one gesture for two
  decisions, on a list long enough to scroll under a finger. A row is now selected and
  **"Continue"** is what acts, as the design draws it — and on a desktop a long list
  scrolls inside its own column instead of stretching the page until the button is off the
  bottom of it. The three routes start on **(A)**, which is the one to take when in doubt.
- **The screens of the calibration say each thing once.** The shutter's name was under the
  title of nearly every screen although the header above it already said it; the summary
  printed "Curtain travel (cm) … 110 cm" and struck a 14.3 s through to replace it with
  14.3 s; and the one control that opens the technical details called itself "Show every
  value, roll coefficients included" and then "Hide the roll coefficients", although what
  it hides includes the snippet for the configuration file. The name is said once, by the
  header; a unit is said once, beside its number; a value that did not move is one number
  and the word "unchanged"; the details open and shut with the same words, under a line
  saying what is behind them. "Continue with the thorough calibration" is a bordered
  button beside "Save for this shutter only", because it is a way forward and not a way
  out, and the screen that starts a run keeps the step's own instruction instead of
  blanking it — on the descent, which has no drawing, it left a title and two buttons.
- **"Calibration saved" says what was saved and what was made of it.** It used to read
  "«Shutter» is saved and already in use: it follows the profile «name» (Inherited from
  profile «name»)", which names the profile three times and explains none of them. Three
  sentences in the order they are asked: the calibration is saved, the profile was created
  (or updated), the shutter uses it from now on — with how a shutter like it is calibrated
  on a line of its own. A calibration saved for one shutter alone says so instead of
  naming a profile it does not follow.
- **The button under a tape reading says "Done, go on".** "That is right, go on" is the
  answer to a proposal, and what is being confirmed there is a number the user has just
  written down.
- **A click outside a side panel closes it, whatever is in it.** From a shutter's card the
  panel can be replaced by the card of the profile it follows; a click outside then went
  *back* to the shutter and a second click outside was needed to leave, which looks stuck
  to somebody who has already said they are done. A click outside now returns to the
  overview in one gesture, from however deep the panel has gone. The arrow in the head is
  what walks back one screen, and Escape still does what the arrow does.
- **The screens of the calibration stop explaining themselves and stop pointing.** Three
  of them told the reader why the screen during a movement carries a single line, which is
  a reason somebody had for drawing it that way and of no use to anybody holding a tape
  measure. A dozen others said "press the button below" or "write the centimetres below",
  which is true on a phone and false on a desktop, where the same button is the right-hand
  column. Both are gone, in all seven languages, and a check holds them out.
- **A timed run is briefed in two moments.** "One press only, at the instant the motor
  stops at the top" is not what happens: the run is started first and pressed afterwards,
  and the briefings now say so in that order. "A few centimetres above the base" — the
  answer that says a press went well — carries the two or three centimetres it means.
- **The briefing before the tape readings is written again from nothing.** It was one
  sentence that tried to describe two movements, a fraction and a reading at once. It is
  now four short ones: what the shutter does by itself, what to measure and where from,
  when to write, and what to clear before starting. English and Italian; the other five
  languages keep the old text until the Italian has been read on the wall.
- **The three routes say which one is yours.** Each of them opens with the case it is for,
  and the screen ends with "if in doubt, choose (A)" — the one that needs nothing measured
  beforehand, and the one the choice starts on.
- **What the calibration promises is what it can keep.** The figures were "1–2 cm near the
  end stops, 2–4 cm at intermediate positions", read off one installation. They are now
  **about 4 cm** after the basic calibration and **about 2 cm** after the thorough one,
  less than either near the end stops — on the route screen, in the summaries, in the
  panel's own review and in the documentation.
- **The check of route (B) offers the correction beyond 4 cm**, not beyond 3. It is the
  number the same route has just promised a basic calibration ends up within, and a
  check that contradicted the screen before it is a check nobody believes. The guided
  dialog keeps its own 3 cm for now; the two meet the next time it is touched.
- **The panel's address carries a fingerprint of the bundle it asks for**, not only the
  version: `/myhome_panel/myhome-panel.js?v=<version>-<twelve hex characters of the
  file's SHA-256>`. The version alone does not move between two installations of the
  same release — it is rewritten at tag time — so a browser went on serving the panel it
  had already cached, and a test installation could be twenty minutes of looking at a
  page that was no longer installed. The bundle is now read once at start-up, in an
  executor, and every build gets an address of its own while a released one stays
  readable. If the file cannot be read the address falls back to the version alone and
  the log says so; the static directory keeps its month of caching, which is what an
  address that changes with its contents is for.

## [0.5.0] - 2026-09-13

A basic shutter can now be calibrated from a dialog instead of from a stopwatch, a
tape measure and two action calls. **Settings → Devices & services → MyHOME →
Configure → "Calibrate a cover"** drives the shutter, times its runs from the
actuator's own status frames, asks for three tape readings and stores the result
where the shutter reads it. Nothing changes for a cover that is not calibrated this
way, and nothing is ever written to `myhome.yaml`.

### Added

- **Guided calibration of a basic cover**, under *Configure → "Calibrate a
  cover"*. Three ways in: **(A)** the first shutter of a kind — three button
  presses and three tape readings, about four minutes, ending on a named
  **profile** every similar shutter can inherit; **(B)** a shutter similar to one
  already measured — pick the profile, measure the curtain travel, with an optional
  check at half of it; **(C)** a shutter that has a profile and stops in the wrong place
  — its own run times, its own roll coefficients if it needs them, or the **thorough
  calibration on its own**: no timed run at all, four tape readings and a check, on
  the times the shutter already moves on, of which it stores the two roll coefficients
  and nothing else. A correction measures some of the model and leaves the shutter
  following its profile for the rest, which is what `profile <name>, adjusted` says.
  There is no
  stopwatch anywhere: the integration knows when the motor started (the actuator
  says so itself), so a press marks only the end of a run, which halves the human
  error and leaves the tape as the only tool. The ascent is measured by **two runs
  of one press each**: the first ends on the press that marks the bottom edge
  leaving its base — the dialog stops the shutter there, so the press can be
  checked by looking at it and, where it went in late, corrected with the tape —
  and the second runs the whole travel for the press at the top. Path A and a correction
  can both be followed by the **thorough calibration**: four more readings at a
  quarter and three quarters of the travel in each
  direction, which fit a scale factor on the times as well as the rolls — the tape
  corrects the finger — and a fifth at 40 %, a position nothing was fitted to, whose
  gap is what the summary reports as the accuracy. Expect 1–2 cm at the end stops
  and 2–4 cm at intermediate positions afterwards. The readings taken with a tape are
  a phase of their own: one screen warns that the shutter is about to move by itself,
  and from there the runs chain without a button between them, each naming itself on
  the progress bar. They are taken in the order that spares a run — the timed descent
  leaves the shutter at the bottom, so the ascent is read first and the shutter is
  opened completely once instead of twice. Nothing moves before a screen announces it and
  nothing is written before the last one; every measurement can be repeated on its
  own, and closing the dialog leaves the configuration untouched. The full page is
  [docs/guided-calibration.md](docs/guided-calibration.md).
- **Screens that manage what was measured**, in the same dialog. *Profiles and
  covers*: one selector per basic cover to assign a profile (and a follow-up form
  for the curtain travels nobody knows yet), plus view, hand-edit and delete for each
  profile — the delete names the shutters that lose it. *Calibrations*: per shutter,
  view the stored values, correct them by hand, measure again, or delete them and go
  back to the configuration file. A profile written in `cover_profiles:` is shown
  and never rewritten.
- **`Calibration source` and `Calibrating` attributes** on basic covers: where the
  travel model that is loaded came from, and whether a calibration step owns the
  shutter right now (`cover.set_cover_position` is refused while it does).
- **Spanish, German and Portuguese translations** of the whole integration, beside
  the existing English, French, Italian and Dutch.
- **Diagrams in the calibration screens** — what "the bottom edge leaves the base"
  and "measure from the base" mean, drawn rather than described. They are served by
  the integration itself, from `custom_components/myhome/images`.

### Changed

- **Configure opens a menu.** The connection settings are behind its last item,
  **"Gateway and connection"**, with exactly the same fields: address, port,
  password, configuration file path, command sessions, the event option and the
  session tunables. The other items are the calibration and what it stored. Saving
  that form still reloads the integration; the calibration screens rebuild the entry
  once, when the dialog is closed, and only if something was really stored.
- **`Calibration source` tells a measurement from an inheritance, and both from the
  mixture of the two.** It says `guided` for a shutter running on nothing but its own
  measured (or hand-edited) values, `profile <name>` for one that follows a profile
  and was never measured itself, `profile <name>, adjusted` when some keys were
  measured on it and the profile still answers for the rest — which is what a
  correction of the run times alone leaves behind — and `yaml` when nothing is
  stored for it and the numbers come from the configuration file or the defaults.
  The distinction matters because a profile assigned from the dialog ranks above
  the keys the cover's own configuration-file entry writes — it is a statement
  about that cover made after the file — while a `profile:` the file names itself
  does not, and a measurement of the cover always wins over either.
- **Where a cover's values come from, on the screens and not only in an attribute.**
  The **Calibrations** list, the action menu and **View the values** under it, **Give
  each cover a profile**, the three screens that close a calibration and a profile's
  list of followers all say it in words: *Measured*, *Inherited from profile "name"*,
  *Adjusted from profile "name"*, *From the file*, *Defaults*. They are decided in
  the same place as the `Calibration source` token, so a screen and the attribute can
  never disagree about one shutter; the fifth exists because `yaml` covers both "the
  file writes these times" and "nobody ever said", which is one word for two pieces of
  news.
- **One name per thing, on every screen and in the documentation.** The second level is
  the **thorough calibration** everywhere (it had been "the precise level", "refine"
  and "improve the accuracy" in different places), path C is the **correction**, a
  movement the user times is a **timed run**, and the distance the bottom edge runs
  between the end stops is the **curtain travel** — never "height", which had survived
  on thirteen screens that were not the ones measuring it, the path menu's
  "(height only)" among them. The `height:` key and the `Height` attribute keep their
  spelling, and the height of the bottom edge *above its rest* keeps its name, because
  it is a position and not the travel. In French the feature is *la calibration*
  throughout: the correction screen used to offer *le calibrage approfondi* two lines
  under *corriger la calibration*.
- **`myhome.cover_calibration_run` marks the cover `Calibrating` while it runs**, so
  `cover.set_cover_position` is refused for the half minute it takes. It is built
  out of the same primitives as the guided steps, and two things timing one motor
  would each measure a run the other one stopped. The action already refused to
  start on a cover that was moving.
- **The wording of the dialog, read through in all seven languages.** An outside
  review of every string produced 414 proposals; those that still describe the
  screens are in, in the impersonal Italian the rest of the flow uses, with the
  glossary each language settled on — *bottom edge*, *curtain*, *slat opening
  time*, *takes precedence over*, and their equivalents. Buttons keep Home
  Assistant's own imperative. The counts and the claims were then checked against
  the code rather than against the review: the correction asks for three tape
  readings and not two, the thorough calibration for five and not four, `Calibration
  source` is named as holding the origin and not the numbers, what is saved is
  applied when the dialog closes rather than at once, and the accuracy on the
  thorough summary is the verification's own answer — the gap at the one position
  nothing was fitted to — with the percentage the screen quotes taken from the run
  that produced it instead of a constant.
- **The deletion of a profile counts every shutter that follows it.** The count and
  the list on "Eliminare questo profilo?" came from the assignments this dialog
  makes, so a profile several shutters follow through the `profile:` key of
  `myhome.yaml` announced "0 covers" on the very screen that was about to remove
  it. Both sources are counted now, and named apart, because the deletion reaches
  them differently: the assignment is stripped from the stored record, while the
  `profile:` line stays in the file and goes back to naming the `cover_profiles:`
  entry it had been shadowing.

## [0.4.5] - 2026-09-12

### Fixed

- **A command written into a session the gateway had quietly closed is sent again.** A
  MyHOMEServer1 drops a command session that has had nothing to send for about half a minute,
  without telling anyone; the next write into that socket succeeds locally while the frame
  never reaches the bus, and only the acknowledgement that never comes says so. Since 0.4.3
  such a frame was neither sent again nor treated as lost — it was reported to the caller as
  delivered — so a light stayed off while Home Assistant showed it switching, and a shutter
  that never moved ran a phantom estimate to 35 %. Every transport failure is retried on a
  fresh session again, whatever the write itself returned, and a command counts as delivered
  only once the gateway has answered it (a refusal included), timed from the write that was
  answered. A command no attempt was answered for is dropped, so a cover cancels its estimate
  instead of timing a run that never started. The retry can put a second copy of a command on
  the bus, which for these commands changes nothing — on twice is on, up twice is up — and is
  the cheaper mistake by a wide margin.
- **An idle command session is given back before the gateway takes it.** Home Assistant held
  it for 60 seconds against the gateway's ~30, so in a quiet house the connection was usually
  already dead when the next command was written into it. It is now closed after 20 seconds
  of silence and re-opened on demand.

## [0.4.4] - 2026-09-08
Shutters that start half way no longer stop short. Twelve real shutters on one
MyHOMEServer1, replayed at their real bus timings: every run that started or ended at
an end stop landed within 1-2 cm, and every run that started from an intermediate
position stopped about 0.45 s of motor time short — 3-4 cm too high on a descent,
5-9 cm too low on an ascent of a 195 cm window. Cause: the actuator only starts
turning a fixed while after its direction frame, and keeps turning a little after its
stop frame, and the timed model had nowhere to put either cost. It now does.

### Added

- **`stop_latency` (default `0.1` s) and `start_delay` (default `0.5` s)**, per cover
  and per cover profile: the two fixed costs of driving a shutter over this bus, in
  seconds. They resolve like every other timing key — the cover's own value, then the
  profile's, then the default — and a profile carries them *unscaled*: a shorter
  window has less curtain to wind, not a faster gateway. `start_delay` is only used
  until (or instead of) the actuator's own "moving" status; a gateway that relays no
  status frames uses it for every run. Setting both to `0` reproduces the 0.4.3
  timing exactly. Both are published as `Start delay` / `Stop latency` attributes
  when they differ from the defaults, and both are named by the existing warning when
  they are written on an `advanced:` cover, where they do nothing.

### Fixed

- **Shutters that start half way no longer stop short.** A movement was timed from
  the moment its frame reached the bus, but the motor only starts about half a second
  later — the actuator says so itself, with a "moving" status — and it keeps turning
  about a tenth of a second past the stop frame. Every run that did not end at an end
  stop was therefore about 0.45 s of motor short: 3-4 cm too high on a descent, 5-9 cm
  too low on an ascent of a 195 cm window, with the errors cancelling on the way back.
  The run is now timed from the actuator's own "moving" status, and the stop frame is
  written early enough for the motor to coast onto the target.
- **`myhome.cover_calibration_run` measures the motor, not the frames.** It waits for
  the actuator to say it has started before counting its half run, writes the stop
  the same tenth of a second early a *set position* does, and reports `motor_seconds`
  between the two status frames when the actuator gives them. On an actuator that
  takes a second and a half to start, the old measurement was nearly a second long —
  and that number goes straight into `cover_calibration_compute`, which inverts the
  roll against it.
- **A shutter no longer stops the instant it starts when the command queue is very busy.** If
  the end of a run fell due at the same moment the movement's own frame reached the bus — a
  scene of nine or twelve covers on a slow gateway, a run barely longer than the queue in
  front of it — the stop could go out a tenth of a second behind the frame that started the
  motor: the shutter stayed where it was and the entity froze on the position it had been
  asked for. A run now ends only when its own clock says it does, and a timer that fires while
  the run is being re-based onto the bus (or onto the actuator's own "moving" status) re-arms
  itself at the real end instead of stopping anything.

### Changed

- **`opening_time`, `closing_time` and `slat_time` are motor times** — a stopwatch
  from the moment the curtain moves to the moment it stops. They always were, but
  until 0.4.4 the bus latency had nowhere else to go, so a user who padded them with
  half a second of bus should take it back off.
- **`motor_seconds`** (`myhome.cover_calibration_run`) is no longer floored at the run
  that was asked for; it is the measurement, and only a caller whose waits do not move
  the clock at all still gets the planned figure.

## [0.4.3] - 2026-09-08

Covers driven together stop where they are told again. A basic actuator timed its run
from the moment the command was *queued* rather than from the moment the gateway
actually wrote it on the bus, and a scene moving a dozen shutters at once left the
last ones running short. Nothing to configure: no new key, no changed default, no
change to the roll model, the profiles or the calibration maths.

### Fixed

- **Covers commanded together stopped too high.** One command worker writes about ten
  frames a second, so with twelve covers given `set_cover_position` at once the k-th
  direction frame left the socket roughly `0.1 × k` seconds after that cover had
  already started counting, while its stop — scheduled for the end of the run, and
  finding an empty queue by then — went out immediately. Every motor ran shorter than
  modelled: measured on a 195 cm shutter, the twelve stopped between 5 and 14 cm too
  high, the last ones worst, while the same covers driven one at a time landed within
  a centimetre or two. The run is now timed from the instant the frame is written to
  the bus, and the timed stop that ends it moves with that instant.
- **The stop that ends a *set position* or a tilt run is timed the same way.** The
  motor keeps turning while the stop frame waits its turn, so the estimate is frozen
  where the shutter really got to when the stop left, not on the target it had already
  passed. That stop is armed from the instant the direction frame reached the bus, and
  is not queued before it, so a run whose start waited its turn still runs its full
  length instead of being cut short by its own stop.
- **A movement command that never reaches the bus no longer moves the estimate.** When
  the command path gives up on a direction frame — the queue TTL expired, the gateway
  never answered — the cover goes back to the position it started from, instead of
  running a phantom estimate to an end stop nothing is heading for. A stop that is
  dropped after being queued keeps the behaviour a refused stop already had: the
  shutter runs on to its end stop, and the estimate runs with it.
- **The window in which a gateway echo is recognised opens when the frame is written**,
  not when it is queued. A command that spent a second in the queue is still recognised
  by its own repeat, instead of that repeat being read as somebody at the keypad.
- **A cover no longer runs to its end stop when its command waited in the queue.** A
  scene that moves several shutters at once can leave a frame waiting more than a second
  and a half before the gateway writes it; the gateway's own repeat of that command then
  arrived after the window in which it is recognised as a repeat, and was read as
  somebody pressing the keypad — the shutter ran to the end of its travel and the stop
  that should have ended the run was cancelled with it. The window now covers the wait as
  well, and a command is timed from the moment its frame reaches the socket rather than
  from the gateway's acknowledgement.
- **A command the gateway never acknowledged is not written a second time.** The frame
  had already left the socket, so the actuator has it: the retry only ever repeats a
  frame that never reached the socket at all. Such a command is still reported and
  counted as dropped, exactly as before.

### Changed

- **Stop frames overtake the command queue.** A stop (`*2*0*<where>##`) is handed to a
  sending worker before any movement or status frame already waiting **for another
  device**; ordering among stops, and among everything else, stays FIFO. Behind a
  frame of its own device it is inserted right after that frame, not appended behind
  every other cover's too, so a scene moving a dozen other shutters can no longer make
  the stop wait for all of them; what one device is told still reaches the bus in the
  order it was told, so a stop can never end a run that has not started. A status
  request for the same device does not hold the stop back either — only another
  movement frame does — and "same device" is `(WHO, WHERE, bus interface)`, so a light
  and a cover sharing a WHERE are told apart. A late stop lengthens a run exactly as a
  late start shortens it, and twelve stops can collide just as twelve starts can. The
  queue bound, the TTL, the published queue length and the diagnostics counters are
  unchanged and still count the total. This ordering is a guarantee of the queue, not
  of the bus: with `command_worker_count` set above its default of `1`, two adjacent
  frames for the same device can still be written out of order.
- **`myhome.cover_calibration_run` reports the interval the motor really ran.** It
  starts timing the half run when the direction frame reaches the bus, and
  `motor_seconds` is now the interval between that delivery and the delivery of the
  stop — never less than the run that was asked for — rather than the number of seconds
  the run was planned for. On an idle queue the two are the same figure. The action
  fails with a message naming the entity when either frame never reaches the bus,
  instead of reporting seconds for a shutter that did not move, or did not stop.

## [0.4.2] - 2026-09-08

Covers: the position estimate of a basic actuator now follows the shutter's real
mechanics instead of a straight line, it can be measured in centimetres with two new
actions, and one measured shutter can describe every other shutter of the same kind.
Read *Changed* before upgrading: the estimate of ordinary shutters moves by default,
and the tilt controls are now opt-in.

### Added

- **A roll model for basic covers** (`roll`, a number between `1.0` and `5.0`). A
  rolling shutter winds onto a tube: the motor turns at a constant speed, the curtain
  does not, because the roll is fat when the shutter is up and the tube is bare when
  it is down. `roll` is the ratio between the two radii, and therefore between the
  fastest and the slowest curtain speed. `1.0` is the linear model of every release
  so far; ordinary domestic shutters measure between `1.4` and `2.0`. Only the
  curtain phase goes through it — the slat phase stays linear and the end stops are
  still reached by running into them — and it applies to basic actuators only, an
  `advanced:` one reporting its own position. See
  [Configuration → Why the position is not linear](docs/configuration.md#why-the-position-is-not-linear-roll).
- **A roll per direction** (`opening_roll`, `closing_roll`, on a cover and in a
  profile; same range, both defaulting to `roll`). They mirror `opening_time` and
  `closing_time` exactly: write one when the shutter does not behave the same way up
  and down. Geometry says it should — the roll has the same radius at the same height
  whichever way the curtain moves — but a real shutter going up is lifting the whole
  hanging curtain and peeling the slats off the floor, and the measured difference is
  not small: the shutter these numbers were taken on wants about `1.7` coming down
  and `2.1` going up. Descents use `closing_roll`, ascents `opening_roll`, curtain
  phase only.
- **Cover profiles** (`cover_profiles:`, at gateway level beside the platform
  sections). A profile holds a `reference_height` in centimetres and the model
  measured at that height (`opening_time`, `closing_time`, `slat_time`, `roll`, or
  `opening_roll` / `closing_roll`); a cover then names it with `profile:` and gives
  its own `height:`, and the times and the rolls are scaled to it — each directional
  roll by the same formula, and the curtain times by the growth of the *closing*
  roll. Measure one shutter, describe the other twelve by their height. A key written
  on the cover still wins, key by key, so a single slower motor is one line, not a
  second profile. See
  [Configuration → Cover profiles](docs/configuration.md#cover-profiles).
- **Two calibration actions**, both returning response data:
  `myhome.cover_calibration_run` drives a targeted basic cover to one end stop and
  back for the seconds a linear *set position 50 %* would use, so that you can
  measure where it stopped; `myhome.cover_calibration_compute` turns those
  centimetres, with the cover's height, into the roll of that direction — the descent
  measurement gives `closing_roll`, the optional ascent measurement `opening_roll` —
  and a ready-to-paste `cover_profiles:` snippet, which carries a single `roll:` when
  the two agree within `0.1` and both directional keys when they do not. The two
  equations are independent: neither checks the other, and neither solves the
  `slat_time`, which is always the configured value or the one passed in the call. A
  measurement no coefficient in the accepted range can produce is refused, with the
  band of centimetres that direction can actually reach. The step-by-step procedure,
  with the accuracy to expect, is
  [Recipes → Calibrating a shutter in centimetres](docs/recipes.md#calibrating-a-shutter-in-centimetres);
  the fields, the response keys and the refusals are in
  [Services and events](docs/services-and-events.md#myhomecover_calibration_run).
- Cover keys `height:` (centimetres of curtain travel, what scales a profile) and
  `profile:` (the name of a `cover_profiles:` entry; an unknown name is a validation
  error listing the ones that are defined), and `tilt:` (see *Changed*).
- Basic covers gained the `Roll` state attribute — replaced by `Opening roll` and
  `Closing roll` when the two directions differ — and `Height` / `Profile` when those
  keys are written.

### Changed

- **The estimated position of basic covers of `class: shutter` — the default class —
  changes.** `roll` defaults to `1.6` there (and to `1.0` on every other class, which
  has no roll to model), so a shutter coming down from fully open now reads 44 % when
  half the curtain run has elapsed instead of 50 %, which is where it actually is.
  Nothing moves differently by itself, but `cover.set_cover_position` runs the motor
  for a different number of seconds, and an automation comparing
  `current_position` against a threshold may fire at a different moment. The two end
  stops are unaffected. Write `roll: 1.0` on a cover to keep exactly the 0.4.1
  estimate, or measure the real values with the calibration actions above. The same
  `1.6` is used in both directions until `opening_roll` or `closing_roll` says
  otherwise.
- **The tilt controls are now opt-in: `tilt: true`.** Until 0.4.1, `slat_time`
  greater than `0` on a basic cover both split the run in two phases *and* published
  the tilt features. It now only does the first: the timing model is unchanged — a
  run up from fully closed still spends `slat_time` on the slats, a
  `current_position` of `0` still means the curtain rests on the floor,
  `set_cover_position` still costs
  both phases — but `current_tilt_position` and the four `cover.*_tilt` services are
  only offered with `tilt: true` alongside `slat_time`. **Add `tilt: true` to every
  cover you tilt from Home Assistant**, otherwise those service calls have no target
  and a dashboard card loses its tilt buttons. The default changed because a
  `slat_time` written only to make the position honest was giving every such shutter
  a tilt control its user had not asked for.
- **`opening_time` is the official name of the full upward run; `shutter_run` is a
  legacy alias of it.** The alias is kept for good and needs no migration: files
  written for 0.1 through 0.4.1 load unchanged, and `closing_time` still falls back
  to the same value. The two may be written together only with the same number —
  different values are refused with a message naming both keys, since they are one
  setting. The documentation now uses `opening_time` throughout.
- **The `Shutter run` state attribute of basic covers is gone**, replaced by
  `Opening time`, `Closing time` and `Roll` — or `Opening roll` and `Closing roll`
  when the two directions differ — plus `Slat time`, `Height` and `Profile` when in
  use. `Shutter run` was `Opening time` under another name and would have
  been actively misleading next to a `Closing time` that no longer derives from it. A
  template or dashboard reading `state_attr(..., 'Shutter run')` has to be pointed at
  `Opening time`.
- The validator's `advanced:` warning covers the new keys: `roll`, `opening_roll`,
  `closing_roll`, `height`, `profile` and `tilt` do nothing on an actuator that reports its own position, and
  are named one by one in the log line, as the timing keys already were. The
  configuration still loads.

### Deprecated

- `shutter_run` on a cover, and inside a `cover_profiles:` entry. It keeps working,
  it is still accepted everywhere `opening_time` is, and there is no plan to remove
  it — a fork whose point is that configurations keep loading does not break one to
  rename a key. New configurations should use `opening_time`.

## [0.4.1] - 2026-09-08

A stabilisation release: no new feature and no new configuration key. Six rounds of
independent code review (each round re-reviewing the fixes of the previous one, with
every fix pinned by a test that fails without it) went over the gateway session, the
cover model, the platforms, the validator, discovery, the flows and the docs. The
suite runs in CI on every push. Read *Changed* before upgrading: a few configurations
that could never work are now refused at load, and one entity-identity effect is
listed there.

### Fixed

- Covers, found by the 2026-09-07 code review (all reproduced with tests):
  - an advanced actuator's real position could be overwritten by the time-based
    estimate after a plain "opening"/"closing" frame; advanced covers now only track
    the direction from those frames, and they finally report `opening` / `closing`
    from their own status frames (states 11-14);
  - `set_cover_position` to the value a moving cover was passing through did nothing
    and the cover ran on; it now stops there;
  - a full `open_cover` / `close_cover` did not re-calibrate: the actuator's end-stop
    frame froze the stale estimate instead of snapping it to `0` / `100`. It snaps
    now, once three quarters of the expected run have elapsed; earlier stops are
    still honoured as real stops;
  - the last position is restored *before* the first status request instead of
    racing it;
  - `inverted` now also mirrors the level of an advanced actuator, so direction
    flags and position agree;
  - a `slat_time` on an `advanced` cover could make the whole `myhome.yaml` fail to
    load. The key does nothing on an advanced actuator (it has no tilt phase), but it
    was still cross-checked against the run times, and that check ran before the
    warning that explains the key is inert there;
  - an actuator that reports its own position but was left at the default
    `advanced: false` broke its own entity on the first such frame: the timed
    estimate was stopped, the direction was set again without restarting it, and the
    cover read *Opening* at a percentage that never moved for the best part of two
    minutes, with nothing in the log to explain it — and no later frame could repair
    it. Position frames are now ignored on a cover declared basic, the estimate keeps
    running, and the debug log names `advanced: true` as the missing key.
- Covers, the frames we cannot tell apart from our own commands:
  - after a timed run short enough to finish before the gateway's late copy of our
    movement command arrives (a small tilt target on a short `slat_time`), that copy
    could start a phantom run to the end stop. Only a frame that can actually be the
    gateway echoing our own command is ignored now: a `stopped` frame after a
    movement we commanded, or a copy of the movement our own stop interrupted. A
    movement in any other direction is honoured immediately, a press in the same
    direction is recovered by a status re-read about two seconds later, and a stop
    Home Assistant could not even send — its command queue was full, or the
    connection was closing — now changes nothing at all, neither the repeat window
    nor the estimated position, on both of the two paths that send a stop. Without
    this a shutter driven from the wall could run fully open while Home Assistant
    reported it closed, until the next command from Home Assistant;
  - a `cover.stop_cover` the gateway could not take — its command queue was full, or
    the connection was closing — used to freeze the position half way and keep
    reporting it for good, because the actuator's own stop frame at the end of the
    physical run re-froze the same stale value. The shutter goes on running in that
    case, so the estimate now goes on running with it. The stop that ends a
    `cover.set_cover_position` or a tilt run follows the same rule, and had one
    failure of its own: it used to leave the position sitting on the target the
    shutter never reached, while the shutter itself ran on to the end stop. That run
    is now carried on to the end stop in the model too, so the actuator's own frame
    at the end of it puts the position back in step instead of confirming a wrong
    one. That now holds for short runs as well: a run that finished before the
    gateway repeated the command which started it used to be ended by that repeat,
    so a small tilt or a nudge of the position slider still froze on a value the
    shutter had already left behind. Keeping that repeat window has a cost of its
    own, and it is now paid: a *real* stop arriving in the same second and a half — a
    keypad press, an obstacle — cannot be told apart from the repeat either, so it is
    still ignored, but the actuator is then asked what it is doing and its answer
    ends the run about two seconds late. Before, such a stop was swallowed with no
    follow-up at all and the shutter was published as fully open while it stood still
    half way.
- Covers, an advanced actuator whose `stopped` frame is lost: it no longer stays
  *Opening* / *Closing* for ever. After the longest configured travel time plus 30 s
  the actuator's status is re-read, and the direction is dropped only if nothing
  answers within the time a single command may really take. That is not the
  **Command timeout** option alone: the request may have to re-open a connection to
  the gateway first — there is one command connection per gateway, shared by
  everything Home Assistant sends to it, and it is closed after a minute in which
  nothing at all was sent — and the whole attempt is retried once, so the wait is
  twice the connection timeout plus twice the command timeout plus a two-second
  margin — about 42 seconds with the defaults — and it grows with the **Command
  timeout** option. An actuator whose real run is longer than that timer is therefore
  not reported as *closed* (or *open*) in the middle of it, waking every automation
  watching for it. An ordinary scene — a dozen commands acknowledged in well under a
  second — is comfortably inside that. What is not covered is a queue whose backlog
  outlasts the wait: queued commands are dropped only after the **Command queue TTL**
  option, sixty seconds by default, and holding *Opening* for a whole minute after a
  genuinely lost frame would be worse than the problem. The reported position is
  never estimated.
- Sensors, binary sensors and climate, found by the same review:
  - a platform section written as a YAML list or a scalar (`light: [...]`) is
    reported as a normal validation error with its key path instead of crashing the
    setup with a traceback;
  - `icon` was documented as a common key but ignored by sensors, binary sensors,
    climate zones and the scenario-control event entity, and `icon_on` by binary
    sensors; they now work, `icon_on` given without `icon` included (the entity's
    default icon is used while off, the Lock/Unlock buttons keep their fixed icons,
    and the validator knows `icon_on` on a binary sensor, so it no longer reports it
    as an unknown key). On a `power` or `energy` meter `icon` applies to every entity
    of the meter, not only to the main one;
  - `entity_name` on a `class: power` meter now renames the Power entity;
  - in a plant with a central unit, every nameless zone was called "Central unit";
    only the bare `#0` is, `#0#5` is "Zone 5" again;
  - a thermo zone written with a leading zero (`zone: '01'`, or `where: '01'`) is
    normalised to the form the bus uses, so its frames reach the entity. It used to
    be keyed `4-01` while every frame for that zone arrives as `4-1`: the climate
    entity was created, was available and stayed `unknown` for ever, with nothing in
    the log but a debug line. The same mismatch hid a duplicate zone from the
    duplicate check and stopped a zone from sharing its device with the WHO 4
    temperature probe on the same zone. A WHO 4 temperature **sensor** written the
    same way (`where: '01'`) had the identical defect and is normalised with it: it is
    keyed `4-1` like its frames, is detected as a duplicate of the unpadded spelling
    and shares the zone's device like an unpadded probe;
  - a `sensor` of class `temperature` whose address resolves to zone `0` —
    `where: '0'`, `'00'`, `'100'`, `'200'`…`'900'`, `'1000'` — is now **refused**
    with the key path of the device instead of loading. The bus reports every one of
    those frames under the central unit's key (`4-#0`), so the entity was created,
    was named, was available and stayed `unknown` for ever while its readings were
    delivered to the central unit's `climate` entity — the same silent dead entity
    the zero-padding fix above removes. The central unit is a `climate:` device
    (`zone: "#0"`) and never a probe, so there is nothing to normalise these to;
  - a `climate` zone paired with a temperature `sensor` on the same zone lost the
    zone's name to the probe: the shared device keeps the climate name and the probe
    name becomes the sensor's `entity_name`;
  - `hvac_action` on a `heat: true, cool: true` zone could freeze as soon as the
    central unit reported *actuator* status (dimension 20) instead of *valve* status
    (dimension 19): at `unknown` when such a frame arrived first, and at `idle` from
    the first actuator off/on pair onwards — the ordinary duty cycle of a thermostat.
    Only a frame that actually carries a direction, or one on a heat-only /
    cool-only zone, or one reporting "not active", now settles the attribute;
    otherwise it is still derived from the temperature. On a plant that reports the
    valve status too, an actuator frame that only says "on" no longer overrules the
    direction the valve frame had just reported, which used to publish `idle` while
    the valve was open — precisely when the valve is modulating;
  - an explicit `keepalive_minutes` equal to the built-in default (125) was overridden
    by the *Default instant-power keep-alive* option; the file value now always wins;
  - a non-numeric *Default instant-power keep-alive* option, only reachable through a
    hand-edited entry, took the whole sensor platform down, the four gateway
    diagnostic entities included; it now falls back to the configured value with a
    warning, like the other tunables;
  - a WHO 1 illuminance sensor behind an F422 interface never received its interface
    and matched no reply;
  - a dimmer switched on with `transition:` kept a stale brightness;
  - the sensor refresh tasks are cancelled when the entity is removed, so a pending
    one cannot outlive a config entry reload;
  - the energy throttle resolves a sensor key whichever way its bus interface is
    spelled (`31#4#3` / `31#4#03`), like the frame dispatcher;
  - a WHO 25 dry contact whose WHERE does not have the `<type><number>` shape (it
    starts with neither `3` nor `4`) reports its `Sensor` attribute verbatim instead
    of being split at a meaningless place.
- Device triggers, blueprints, flows and diagnostics:
  - a device trigger on a device that is not a scenario control (a light, a cover,
    the gateway) is now refused with a readable error; it used to be accepted and the
    automation showed as *on* without ever firing. The shipped blueprints' device
    picker now only offers scenario controls;
  - the per-device diagnostics download no longer contains the device's `name` /
    `entity_name`, the HMAC password frame is redacted like the other negotiation
    frames, and the configuration file is reported by name only, never with its
    directory — with a `config_file_is_default_location` flag saying whether it sits
    where the integration would look for it anyway, and an entry that never set the
    option reported as `myhome.yaml`, in the default location;
  - the options flow no longer turns a gateway configured *without* a password into
    one with an empty password (which OWNd reports as "invalid password" instead of
    asking for one);
  - discovery: a thermoregulation zone is suggested as `climate` and a temperature
    probe of its own (WHERE above 99) as a `class: temperature` sensor. Before, the
    classifier tested an attribute OWNd does not have, so every probe became a zone.
    A probe wired as a zone's main sensor is indistinguishable from the zone on the
    bus and is reported as a zone; the first WHO 4 frame decides and is never
    revised. The same wrong attribute kept the `temperature` property out of
    `myhome_device_discovered` altogether; a WHO 4 device now really publishes its
    reading;
  - discovery: the WHO 25 "scan" entry never left the machine (OWNd cannot build a
    general dry-contact status request, and there is none on the bus); the entry is
    gone and the docs now say that dry contacts and keypads are seen only when they
    emit a frame during the run;
  - discovery: scenario controls report `platform: event`, not `button`, in
    `myhome_device_discovered`, and a device family with no `myhome.yaml` section
    (alarm devices) reports `platform: null` instead of `binary_sensor`, which the
    schema rejects;
  - discovery suggested a thermoregulation central unit as `climate: {zone: '0'}`, a
    value the configuration schema refuses — pasting it did not break one device, it
    made the whole `myhome.yaml` fail to load. Every WHO 4 frame whose WHERE is `0`
    (a plant-wide mode change, the plant temperature, the central unit's own actuator
    status) is now recognised as the central unit and suggested as
    `climate: {zone: '#0'}`, the form the schema accepts;
  - discovery treated the plant-wide addresses of a lighting or automation frame as
    if they were devices. On WHO 1 and WHO 2 the bus spells them in the WHERE: `0` is
    the general address (every light, or every shutter, of the plant), `00`, `1`-`9`
    and `100` are the areas (`100` is area 10) and `#1`-`#255` are the groups; only
    the group form was dropped. Any plant-wide or area button press during a run
    therefore produced a suggested device: `light: {where: '0'}`, an entity whose
    "turn on" switches on every lamp in the house and that can never show a state, or
    `light: {where: '100'}`, which the configuration schema refuses outright — and one
    refused block does not break one device, it makes the whole `myhome.yaml` fail to
    load, so every device of that gateway disappears. These frames are exactly the
    ones the gateway already refuses to hand to any entity; both now ask the same
    question;
  - a device on a private riser behind an F422 local bus interface was discovered as
    the main-bus device with the same address: the library reports `*1*1*11#4#3##`
    with a WHERE of `11` and keeps the interface apart, and discovery read the WHERE
    only. The suggested block therefore had no `interface:` key, so it drove the
    wrong actuator (`light.turn_on` sent `*1*1*11##`) and its entity never updated;
    and because both devices got the same identity, a plant with an actuator `11` on
    the main bus and one at `11#4#3` had one of the two silently never announced and
    never suggested. Discovery now reads the interface where the rest of the
    integration reads it, writes `interface:` into the suggestion, and identifies the
    device the way `validate.py` does. The `discovered_device` payload of
    `myhome_device_discovered` carries the interface too (unpadded, `null` on the
    main bus), and the `unique_id` of a device behind one now includes it
    (`{mac}-1-11#4#03`) — which is also the form `discovered_devices` reports in
    `myhome_discovery_completed`. A frame carrying an F422 interface outside the
    0-15 range (`…#4#16`) is now ignored rather than announced as the main-bus device
    with the same WHERE: such a frame should not exist on real hardware, and no
    suggestion is better than one that drives the wrong actuator. **If you ran
    discovery before this version and your plant has an F422 local bus interface,
    delete `myhome_discovered.yaml` before your next run**: the old file may hold two
    blocks for the same physical device, one without an `interface:` key, written by
    the earlier version, which is wrong, and one with it, which is right. That file is
    only ever added to, never cleaned up, so both survive and both are accepted by the
    schema. Nothing is lost by deleting it — a run rewrites it;
  - discovery: the line a run logs about devices it could not suggest counted every
    previous run as well — three runs reported "3 device(s)" for one keypad. It now
    reports what that run saw, and in two clauses rather than one: a CEN / CEN+
    scenario control really can be declared by hand, under `scenario_control:`, while
    a burglar-alarm device belongs to a family this integration has no section for
    anywhere. The old line sent a reader hunting for an alarm chapter that has never
    existed. It no longer names a CEN / CEN+ keypad you have already declared,
    either: such a control can never be written into `myhome_discovered.yaml`, and it
    was reported as one to "declare by hand" on every run, months after it was
    configured — it is now looked up under the key it is really stored by
    (`cenplus-<object>` / `cen-<where>`). Each device is named by its full bus
    address, interface included (`bus_cen_scenario_control@11#4#3`), so a keypad on
    the main bus and one on a private riser are no longer the same name twice; and a
    list cut at ten names ends with `, ... and N more` instead of showing ten names
    next to a count of eleven;
  - discovery: when `myhome_discovered.yaml` could not be parsed, the run kept the
    file untouched and wrote its suggestions to a `myhome_discovered.yaml.new`
    sibling — but the closing `Discovery finished: N suggestion(s) (M new) written
    to …` line still named the original file, contradicting the warning just above
    it and sending the user to a file that had not changed. That line now names the
    file the suggestions were actually written to.
- Gateway, sessions and setup, found by the same review:
  - one unexpected exception inside the command sending loop used to kill the
    command path for the life of the process: the loop now survives it, the command
    is dropped and counted, and the worker backs off;
  - a command session whose `open()` was cancelled while the worker was being shut
    down leaked the socket instead of closing it — gateways only hold a handful of
    concurrent sessions;
  - a crash inside `OWNd`'s session negotiation escaped as an unhandled exception;
    it is now a reconnectable session error like every other connection failure;
  - a command lost to an authentication failure was not counted: it now shows up in
    the **Commands dropped** diagnostic entity like the other lost commands;
  - the rate-limited log keys are bounded, and a NACK line is keyed by WHO/WHERE
    instead of by the whole frame, so a busy plant could no longer grow that table
    one entry per distinct frame;
  - an area lighting frame (`*1*0*3##`) re-requested the status of the *decoded*
    area number instead of the WHERE the frame carried, so `*#1*10##` asked actuator
    A=1 PL=0 rather than area 10, and the lights of areas `00` and `100` did not
    follow a physical area button;
  - the idle watchdog no longer arms itself when its probe could not even be queued
    (a full or closed command queue): reconnecting the monitor cannot help, so it
    simply retries on the next poll;
  - a platform that refuses to unload is now logged as an error instead of passing
    unnoticed; the sockets are already closed at that point, so the entry has to be
    reloaded.
- A key called `platforms:` written at gateway level in `myhome.yaml` was reported as
  unknown and ignored, and was not ignored: it replaced the integration's own list of
  platforms, so every light, cover, sensor and button of that gateway failed to be
  created and the integration entry ended in *Failed to set up*, with only
  `'str' object has no attribute 'get'` in the log to go on. The key is now genuinely
  ignored, and a platform list of the wrong shape can no longer take a gateway down.
- The release job tagged and packaged the *previous* version number: it created the
  tag and built `myhome.zip` before writing the new version into `manifest.json`,
  then committed the bump in a commit no tag pointed at. HACS reads `manifest.json`
  from the tag, so a release made with that job would have installed one version
  while Home Assistant reported the one before it. The bump now runs first, is
  asserted and committed, and the tag and the zip cover it. No shipped release is
  affected: every existing tag was made by hand with the bump already committed, so
  nothing needs re-installing.
- The release job's "tag already exists" guard asked only the local checkout, so on
  a checkout without the tags it would have bumped `manifest.json` and pushed that
  commit to the branch before dying on the tag push. The guard now asks the remote
  and keeps the local check for a tag made but never pushed. Every `uses:` of the
  job must also name a version tag or a commit SHA, which the suite checks, so a
  job holding the repository token can never run a third party's moving branch.

### Added

- CI runs `ruff` and `pytest` on every push and pull request
  (`.github/workflows/tests.yml`), with the rule set pinned in `ruff.toml` and the
  test tooling pinned in `requirements_test.txt`; the suite used to run only on a
  developer's machine. It now also covers the gateway failure surface (refused
  commands, general/area/group WHO 2 frames, the complete CEN/CEN+ press table, the
  idle-probe window, the listening loop's catch-all, the reconnect backoff cap), the
  session error paths, service-call refusals against their own translation key, the
  translation files, discovery and the release job. The two older workflows
  (`hassfest.yml`, `validate.yml`) moved to `actions/checkout@v5` and cancel a run
  that a newer push has superseded.
- `strings.json` as the source of the translations.
- `requirements_test.txt` (the one dependency list CI and the development docs
  install), `scripts/release_notes.py` (the CHANGELOG section of a version,
  unwrapped for the GitHub release page) and a `.gitattributes` pinning LF line
  endings, so the CRLF-to-LF rewrite of the five files it caught (`__init__.py`,
  `config_flow.py`, `manifest.json`, `LICENSE` and `release.yml`) cannot happen
  again file by file.

### Changed

- The *Probe window* option description now says what the watchdog does: the
  connection is rebuilt only when nothing arrived on the monitor session **and** the
  gateway acknowledged no status request — the probe or any other — on the command
  session. The *Default instant-power keep-alive* description says which values it
  gives way to: any `keepalive_minutes` written in `myhome.yaml`, under
  `sensor_defaults:` (alias `energy:`) as much as on the sensor itself.
- **A climate zone or a temperature sensor written with a zero-padded address**
  (`zone: '01'`, `where: '01'`) now gets the device key, `unique_id`, device and
  `entity_id` of the unpadded spelling (`4-1`). The old entity never received a frame
  — it was permanently `unknown` — so nothing that worked is renamed; the old, empty
  entity and device are pruned on the first load. The new entity is created before
  that prune, so it takes the old id with a `_2` suffix (`climate.my_zone` →
  `climate.my_zone_2`); the freed id can be given back to it from *Settings → Devices
  & services → Entities*. Either way, an automation that referenced the old
  `entity_id` has to be pointed at the new one. If the file happens to contain
  **both** spellings of the same zone — a padded entry written first and an unpadded
  one added later, which is what debugging the old bug produced — they are now the
  same device, so the duplicate check refuses the file and the **whole gateway does
  not load** (every entity of that gateway, not only the two sensors) until one of
  the two entries is removed. The message names both YAML keys and both spellings as
  written.
- **Binary sensors are named after their device** ("Window Contact", not "Window
  Contact Window"): they are now the main entity of their device like every other
  platform. Entity ids and history are unaffected; only the displayed name changes.
- Four configurations that used to load are now rejected with the key path of the
  offending device, because they could never work: `interface:` on a WHO 4/9/18/25
  sensor (their frames never carry it), a WHO 1 `binary_sensor` with a class other
  than `motion`, a `climate` zone with `heat: false` and `cool: false`, and a CEN
  `scenario_control` whose `where` is outside 1-2047.
- A CEN scenario control used to accept trigger types only CEN+ can fire
  (`rotate_cw_slow`, `pushbutton_long_press_repeat`); such a trigger now fails
  validation. It never fired; it used to fail quietly.
- A device trigger whose **button number** is outside the protocol's range (CEN+
  buttons are 1-32, CEN buttons are 0-31) is now refused when the automation loads,
  like a wrong event type. It used to validate and never fire.
- **The idle watchdog no longer reconnects a gateway that answered the probe.** It
  used to close and rebuild the event session whenever the probe produced nothing on
  the monitor within *Probe window* seconds. Some gateways answer on the command
  session without mirroring the reply onto the monitor, and those were reconnected
  every `idle watchdog + probe window` seconds for no reason: an ACK on the command
  port now re-arms the watchdog instead (it need not be the probe's own ACK), and
  only silence on the monitor together with no status-request ACK on the command
  session reconnects. The monitor socket
  itself is still guarded by TCP keepalive. The log line says exactly what was
  checked, each half with the window it was measured over — *"nothing on the monitor
  for N s and no status request acknowledged on the command session in the last
  M s"*, N being the monitor's silence and M the time since the probe went out — at
  least the *Probe window* option, rounded up to the next wake-up of the watchdog —
  instead of
  claiming the gateway answered nothing while it was demonstrably ACKing the user's
  lights, or letting one trailing duration read as if it qualified both halves.
- The warning for a command the gateway would not take now reads `dropped after 2
  attempts` instead of `dropped after two attempts`: the count is formatted from the
  constant that bounds the retry loop, so raising that constant can no longer make
  the message lie. A log filter matching the old wording has to be updated.
- **The Number of concurrent command sessions option is capped at 4** (gateways hold
  only a handful of concurrent sessions), and the options form now offers 1-4 rather
  than 1-10, explained in the dialog itself (*Default 1 (1-4)*). An entry saved with
  more than 4 opens 4; the form opens on that clamped number — the one the
  integration is actually running — and the first save writes it down, and the
  diagnostics download reports the same clamped number, so it agrees with
  `handler.sending_workers` a few lines below it. A non-numeric value left by a
  hand-edited entry falls back to 1 with a warning instead of failing the setup.
- Discovery suggests a **WHO 9 auxiliary channel as a `binary_sensor`** with
  `who: "9"`, not as a `switch`. The switch platform only accepts `who: "1"`, so
  copying the old suggestion into `myhome.yaml` blocked the whole setup.
- **A WHO 9 auxiliary binary sensor no longer claims to be `off` before it has any
  news.** The bus never answers a status request for an auxiliary channel, so there
  was nothing behind that `off`: the entity now starts `unknown` and restores its
  last known state across a restart or a reload. An automation triggered on `off` at
  startup will no longer fire.
- Timing keys (`shutter_run`, `slat_time`, `opening_time`, `closing_time`) written on
  an `advanced` cover now come with a warning that names only the keys actually
  written in the file, and says of each one whether it bounds the direction safety
  timer or does nothing at all. The warning used to call them all "ignored", which
  stopped being true when that timer landed.
- The error for an unquoted `where:` now echoes the value you actually wrote instead
  of an actuator address you never typed, and no longer promises that quoting it will
  make it valid — on a light, a switch or a cover a 3- or 5-digit address is refused
  either way. A negative `where:` gets its own message instead of being told to quote
  itself.
- **The diagnostics download no longer publishes the config entry's title**, which is
  reported as `**REDACTED**`. It defaults to "<model> Gateway", but Home Assistant
  lets a user rename an entry from the integrations page, and a renamed gateway
  commonly carries a household, street or family name — and this is the one file
  users are told to attach to a public issue. The gateway model is still reported,
  from the entry data.
- The placeholder addresses the UI shows are neutral examples: the manual gateway
  form suggests `192.168.1.35`, and the `gateway` field of every service shows
  `00:03:50:AA:BB:CC`.
- The two shipped CEN+ blueprints now say what happens if a CEN control is picked in
  their device selector (a CEN keypad sends the short press at the start of every
  press, so a hold acts twice) and point CEN users at the `myhome_cen_event` trigger
  with `pushbutton_short_release` / `pushbutton_long_press`.
- The dead `invalid_port` and `gateway_vanished` translation keys were removed
  (neither was reachable: `invalid_port` had no assignment at all, and the
  `gateway_vanished` branch sat behind the form's own schema validation), and so was
  an unload helper that could never cancel anything (the session close already does).

## [0.4.0] - 2026-09-07

Three additions: a two-phase travel model for covers, CEN/CEN+ scenario controls as
Home Assistant devices with UI-selectable triggers, and a bus event for wall
pushbuttons in dimmer mode. Nothing is renamed and no `entity_id` or `unique_id`
changes; the event-contract changes are additive (a new `mac` key on the CEN/CEN+ bus
events, one new event). A `myhome.yaml` written for 0.3.x keeps behaving exactly as it
did: the cover model and the scenario controls are opt-in through new keys.

### Fixed

- Timed cover targets (`set_cover_position`, tilt) were cancelled by the gateway:
  MyHOMEServer1 answers a movement command with a "stopped" frame immediately
  followed by the "opening"/"closing" one, and that stop was taken as the end of
  the run, so the shutter ran to the end stop. The stop echo arriving within 1.5 s
  of our own command is now ignored (one frame per command: a second stop inside the
  window, i.e. a keypad press, is honoured; keypad-started runs are unaffected).
  Found live on the first calibrated shutter.
- `myhome.send_message` crashed with an internal error on frames that OWNd's typed
  parser does not model, such as a CEN+ virtual press (`*25*21#1*#2##`, WHERE starting
  with `#`). Well-formed frames are now sent as generic commands; malformed ones
  raise a proper validation error. Found while testing the scenario controls.

### Added

- **Wall pushbutton events.** The gateway echoes what a physical light pushbutton
  sent (`*1*1000#WHAT*WHERE##`) right before the actuator answers; those frames were
  dropped. They are now republished as `myhome_light_pushbutton_event`
  (`mac`, `where`, `what`, `event`, `message`). The point is dimmer-mode pushbuttons
  wired to relays: a hold sends `dim_up`/`dim_down` about twice a second and nothing
  else on the bus reflects it, so this is the only way to turn such a button into a
  dimming remote for, say, a Zigbee bulb. Short presses give `on`/`off` next to the
  status the entity already follows. Found on a bedside pushbutton.
- **CEN / CEN+ scenario controls as devices, with device triggers and an event
  entity.** A wall keypad has no state, so until now its presses existed only as
  `myhome_cenplus_event` / `myhome_cen_event` bus events, usable from YAML and
  invisible everywhere else. Declaring the control under the new `scenario_control:`
  block in `myhome.yaml` now creates a **device** on the gateway carrying one
  **event entity** (`event.<name>_scenario_control`, state = timestamp of the last
  press, attributes `event_type`, `pushbutton`, `protocol`, `object`/`where` and
  `buttons`) and a set of **device triggers**, so "Button 2 held down on Living Room
  Keypad" can be picked in the automation editor instead of hand-written event
  triggers. Both CEN+ (`object`, buttons 1-32, including the long-press repeat and
  the four rotary events) and CEN (`where`, buttons 0-31) are supported; `buttons`
  decides which combinations the picker offers, never what reaches the bus. Controls
  that are *not* declared keep firing the bus events and create nothing, exactly as
  in 0.3.x.

  *The device-trigger module is ported from [fedem95/MyHOME](https://github.com/fedem95/MyHOME) by fedem95 (AGPL-3.0): the base-schema extension, the type/subtype split and the delegation to Home Assistant's own event trigger are theirs; the concept was also explored by [mantovanellimatteo/MyHOME](https://github.com/mantovanellimatteo/MyHOME). The event-entity model is ported from [adrael/MyHOME](https://github.com/adrael/MyHOME) by raphael (AGPL-3.0), whose `event.py` implements the same shape for a doorbell.*

  See [Configuration → Scenario control](docs/configuration.md#scenario-control-cen--cen)
  and [Recipes → Device triggers and blueprints](docs/recipes.md#device-triggers-and-blueprints).
- **`mac` in the `myhome_cenplus_event` / `myhome_cen_event` payloads.** Additive: the
  existing `object`, `pushbutton` and `event` keys are untouched, so automations
  written before 0.4.0 keep matching. It carries the normalised MAC of the gateway
  that saw the frame, so a multi-gateway plant can tell two controls with the same
  object number apart — which is what the device triggers filter on.
  *Suggested by fedem95, whose fork adds the same key.*
- **Two automation blueprints**, in `blueprints/automation/myhome/`:
  `cenplus_button_light.yaml` (short press toggles a light, long press turns it off)
  and `cenplus_button_cover.yaml` (hold up/down to open/close a cover, short press to
  stop). HACS does not install blueprints, so they are imported by URL — see
  [Recipes → Importing the blueprints](docs/recipes.md#importing-the-blueprints).

- **Two-phase travel model for basic covers (`slat_time`).** On most roller shutters
  the motor run is not all lift: from fully closed the first seconds only tilt the
  slats ("lamelle") open while the curtain stays on the floor, and when closing the
  motor keeps running for the same few seconds *after* the curtain has touched the
  floor, to close them again. The linear 0-100 estimate therefore reported "5 %" with
  the curtain still on the floor, and *set position 50 %* from closed ended around
  55-60 %. Declaring `slat_time` (seconds, default `0` = previous behaviour) splits
  every run into a **slat phase** and a **curtain phase**:
  - `current_position` now describes the curtain only — `0` = curtain on the floor
    whatever the slats do, `100` = fully open;
  - `current_tilt_position` describes the slats — `0` = closed, `100` = open — and the
    cover is `closed` only when both are `0`;
  - the tilt services (`cover.open_cover_tilt`, `cover.close_cover_tilt`,
    `cover.set_cover_tilt_position`, `cover.stop_cover_tilt`) appear on covers with a
    `slat_time`, which makes "closed with the slats open" a single service call; above
    the floor the slats are always open, so tilt commands are ignored there;
  - `cover.set_cover_position` computes the run through both phases (from closed,
    5 % costs `slat_time + 0.05 × (opening_time - slat_time)` seconds), and movements
    started from a physical keypad are tracked through the same model.

  See
  [Configuration → The two-phase travel model](docs/configuration.md#the-two-phase-travel-model-slat_time)
  and [Recipes → Covers](docs/recipes.md#covers).
- **Separate `opening_time` and `closing_time` for basic covers.** Both default to
  `shutter_run`, which stays the one value most installations need; set them when the
  motor is measurably slower in one direction. *The idea of separate up/down travel
  times comes from [andrea-parisi/MyHOME](https://github.com/andrea-parisi/MyHOME).*
- Basic covers expose `Slat time`, `Opening time` and `Closing time` as extra state
  attributes when those keys are in use, next to the existing `Shutter run`.

### Changed

- `cover.set_cover_position` with a target of `0` or `100` now runs the cover into its
  end stop instead of stopping it with a timer at the computed moment. The end stop is
  what re-calibrates a time-based estimate, and the stop command was redundant there.
- The estimated **tilt** is persisted next to the position, so "closed with the slats
  open" survives a restart or a reload.

## [0.3.1] - 2026-09-05

Hotfix release. Four bugs, no new features, no configuration change required. No
`entity_id`, `unique_id` or event contract is touched — entities behind an F422 bus
interface keep the exact ids they had in 0.3.0.

### Fixed

- **Devices behind an F422 local bus interface never received state updates.** The
  `OWNd` version we shipped (0.7.48) compared an integer WHO against a list of
  strings in `OWNMessage.interface`, so the property always returned `None` and the
  `#4#<interface>` part never reached the entity address: a frame such as
  `*1*1*11#4#3##` was reported as plain `1-11` and applied to the main-bus device
  with the same WHERE, if one existed. The dependency is now pinned to
  **`OWNd==0.7.49`**, which fixes this upstream (it also stops a `TypeError` on
  thermostat local-offset values 6/7/8 and makes session shutdown robust against a
  connection that was never opened). *Upstream `OWNd` fix; independently found by
  GreenGrassBlueOcean and pinned by Dav41K9 and rdr-66.*
- **Bus interface numbers were zero padded on the wire.** Every command the
  integration sent carried `11#4#03` while the bus writes `11#4#3`, so the address in
  our commands did not match the address in the gateway's replies — a mismatch that
  became visible the moment the `OWNd` fix above started reporting interfaces at all.
  `interface` is now accepted as an integer or as a 1- or 2-digit string (`3`, `"3"`,
  `"03"`) and always normalised to the unpadded bus form. **Entity ids are
  preserved:** the internal device key, and with it every `unique_id`, keeps the
  padded spelling (`1-11#4#03`), and incoming frames are matched against both
  spellings. See
  [Configuration → Local bus interfaces](docs/configuration.md#local-bus-interfaces-interface).
  *Problem identified by carferrer.*
- **The central heating unit de-synchronised zone 1.** `OWNd` rewrites a heating
  `zone 0` frame to the zone in the first WHERE parameter, so `*#4*0#1*20*1##` — the
  central unit's actuator — was reported as entity `4-1` and drove zone 1's climate
  entity with the central unit's state. Such frames are now routed to the
  central-unit entity (`4-#0`). *Fix contributed by jacopo-j, via
  [michnovka's fork](https://github.com/michnovka/HomeAssistant-MyHOME).*
- **`myhome.sync_time` blocked the event loop.** Building the command calls
  `pytz.timezone()`, which reads the timezone database from disk; it now runs in an
  executor, so Home Assistant no longer logs a blocking-call warning when the service
  is called. *Found by sxpert.*

## [0.3.0] - 2026-09-05

Robustness and observability. Everything in this release is **additive**: with the
default options nothing changes in how the integration talks to your gateway, and no
entity_id, unique_id or event contract is touched.

### Added

- **Diagnostics download.** *Settings → Devices & services → MyHOME → ⋮ → Download
  diagnostics* (also available per device) produces a JSON file for bug reports: the
  config entry with the password removed and the MAC/host/UDN partially masked, the
  tunables in effect, a summary of the validated `myhome.yaml` (per platform: device
  count and `who-where` keys, never your device names), the gateway statistics and
  the last 50 bus frames. Session-negotiation frames are replaced by a marker so a
  password hash can never end up in a public issue. See
  [Troubleshooting](docs/troubleshooting.md#diagnostics-download).
- **Gateway diagnostic entities** on the gateway device: a `connectivity` binary
  sensor and a "last frame" timestamp sensor (both enabled by default), plus
  reconnect, dropped-command and queue-length counters (disabled by default — enable
  them from the entity settings when you are chasing a problem).
- **Repairs.** The integration now raises a Home Assistant repair issue, in all four
  languages, when `myhome.yaml` cannot be loaded (with the file path and the exact
  validation message), when it contains keys the integration does not know (listed,
  with a "did you mean" hint, dismissable), and when the gateway's MAC address has no
  section in the file. Each issue disappears on its own as soon as a later load no
  longer hits it.
- **Tunable session options** in *Configure*, pre-filled with the values 0.2.x used
  internally, so leaving them alone changes nothing: idle watchdog (300 s), probe
  window (30 s), command timeout (10 s), command queue TTL (60 s) and the default
  instant-power keep-alive (125 min, used when a sensor does not set
  `keepalive_minutes` in `myhome.yaml`). See
  [Configuration → Options](docs/configuration.md#options).

### Changed

- Identical status requests that are already waiting in the command queue are
  coalesced instead of being sent twice, so a reconnect no longer floods the gateway
  with duplicate `*#…##` frames.
- Motion binary sensors keep their state across a reload or restart (the off-delay is
  restored with them), like covers already did in 0.2.1.
- Temperature and illuminance sensors ask for a fresh value when the gateway
  reconnects, instead of waiting for the next spontaneous frame.

## [0.2.1] - 2026-09-05

### Fixed

- Time-based cover position was lost on every config-entry reload (and on a
  restart while the gateway was down): the entity is already `unavailable` when
  Home Assistant snapshots it for restoration, so the position is now persisted
  through `extra_restore_state_data` instead of the state attributes.

## [0.2.0] - 2026-09-05

A stability-focused rewrite of the gateway session handling, the YAML validator and
every platform. See the [v0.2.0 release notes](https://github.com/Interstellar0verdrive/MyHOME-stability/releases/tag/v0.2.0)
for the upgrade story in plain language.

### Breaking changes

- **Lock/Unlock buttons are no longer generated automatically.** They used to be
  created for every light/switch/cover actuator (including General/Area addresses,
  where a single click could lock the whole plant). On upgrade these entities
  **disappear**. To keep them for a specific device, add `lock_buttons: true` under
  that device in `myhome.yaml` — they are only created for Point-to-Point WHEREs.
- Friendly names of power/energy sensors no longer repeat the device name (e.g.
  "Power" instead of "Kitchen Oven Kitchen Oven Power"). `entity_id`s are unchanged,
  but automations or dashboards matching on the old friendly name text need updating.
- Config entries are migrated to version 2 on first load after the update (unwraps
  `manufacturer`/`sw_version`/etc. that were stored as 1-element lists). This is
  automatic; no user action is required, but it cannot be rolled back to 0.1.x
  without reconfiguring the gateway.

### Fixed

- **Commands silently dropped after a failed reconnect.** The command session used
  to mark a command as sent even when OWNd gave up after repeated connection
  refusals, and a half-open socket had no send timeout, so the single command
  worker could block forever while the queue kept growing. Commands now have a
  10 s send timeout, are retried once on a fresh session, and are dropped (with a
  rate-limited warning) instead of being silently swallowed — this is the root
  cause of commands "not passing" that used to require a watchdog automation.
- **Dead event session never detected.** There was no TCP keepalive and no
  idle-connection watchdog on the event (monitor) session, so a silently dead
  socket kept reporting `is_connected = True` until the next full reload — the
  root cause of the daily reload workaround. The event session now has TCP
  keepalive, and after 300 s of silence it probes the gateway and reconnects
  (with exponential backoff) if nothing comes back. Entity `available` now
  actually reflects the gateway connection state.
- **Energy sensors stuck at `unknown`.** Two separate bugs: the instant-power
  noise filter was also applied to totaliser replies (which report 0 W and were
  therefore suppressed), and totals requested by the integration were read on the
  command socket, where they were discarded instead of reaching the entities.
  Both are fixed: the filter only ever applies to instant active-power frames,
  and command-session replies are dispatched to entities exactly like monitor
  events. Note: some gateways (e.g. MyHOMEServer1 with F520/F521 meters)
  acknowledge the totaliser requests without returning data; on such hardware
  the daily/monthly/total sensors still show `unknown`, which is why they stay
  disabled by default.
- **Duplicate WHERE silently dropped a device.** Two devices sharing the same
  WHO/WHERE (e.g. two covers both on `where: "81"`) used to have the second
  silently overwrite the first. This is now a setup error naming both YAML keys.
- `binary_sensor` crashed the whole platform when `class`/`device_class` was
  missing or used the alias key; `device_class` is now a documented alias of
  `class` on every platform.
- Options flow crashed (`AttributeError`) on Home Assistant ≥ 2025.12.
- Reauthentication was never triggered on a rejected password (missing
  `entry_id`); a stale password now starts a proper reauth flow.
- Gateway unreachable at startup raised a raw `TypeError` instead of a retryable
  `ConfigEntryNotReady`.
- Basic covers were always `unknown`/`unavailable`: `shutter_run`, `inverted`,
  `class` and `icon` were accepted by the schema but never read by `cover.py`.
- Light brightness of 1–2% turned the dimmer fully off instead of dimming.
- `switch` status requests ignored the configured bus `interface`.
- CEN+ "still held" was mapped onto the same event as the initial long press,
  producing repeated `pushbutton_long_press` events while a button was held; some
  rotation events fired with `event: null`.
- `manufacturer`/`sw_version` stored as 1-element lists produced a Home Assistant
  warning and would have failed setup entirely from HA 2026.12; fixed at the
  source and migrated for existing config entries (version 2).
- A dirty reload (stale flags instead of an ordered shutdown) could leave the
  platforms and command socket in an inconsistent state and leak sessions on the
  gateway across repeated reloads.
- Deprecated Home Assistant APIs closed before their removal: `via_device` →
  `via_device_id`, deprecated device-registry lookup helpers, missing
  `ClimateEntityFeature.TURN_ON`/`TURN_OFF` (climate `turn_on`/`turn_off`/`toggle`
  now work on HA ≥ 2025.1).
- The climate central unit could never be put in `auto` mode; an unusable
  `fan_mode` was advertised without any way to set it (`fan: true` is still
  accepted in YAML and only logs a warning).
- User-disabled entities could be silently re-enabled by the registry pruning
  logic after a couple of reloads; the gateway device and disabled entities are
  now always preserved.

### Changed

- **Availability**: every entity's `available` state now follows the real
  connection state of its gateway, published by the event session.
- **Instant-power keep-alive is now built in.** The integration arms and
  automatically renews the meter's instant-power reporting itself
  (`keepalive_minutes`, default 125 minutes, 5 minutes before expiry); a manual
  "resend `start_sending_instant_power` every 2 hours" automation is no longer
  necessary (harmless to keep running for a while as a safety net).
- **Discovery never rewrites `myhome.yaml` any more.** Suggestions for devices
  seen on the bus but not yet configured are written to `myhome_discovered.yaml`
  (next to your `myhome.yaml`) for you to review and copy in by hand.
- Logging: per-frame chatter (bus traffic, per-command acknowledgements) is now
  DEBUG instead of INFO; INFO is reserved for connection lifecycle events.
- `iot_class` corrected to `local_push`; `manifest.json` now declares the `OWNd`
  logger.
- Minimum supported Home Assistant version is now **2026.8.0** (needed for
  `via_device_id` and the device-registry lookup API used by the new pruning
  logic).
- Services are registered once (not once per config entry) and validate their
  input with proper schemas and translated error messages; a failed
  `send_message`/command now raises a visible error instead of failing silently.
- `start_sending_instant_power` now targets power sensor entities directly with
  `target:` (entity selector) instead of a MAC + WHERE pair.
- `energy:` as a top-level gateway key is folded into `sensor_defaults:` (both
  are still accepted; `sensor_defaults` wins on conflicting keys).

### Added

- `keepalive_minutes` (0-255, default 125, `0` disables it) — per-sensor or
  gateway-wide (`sensor_defaults:`) instant-power keep-alive interval.
- Time-based position tracking for basic (non-advanced) covers, using
  `shutter_run` (seconds) and `inverted`; `set_cover_position` is now supported
  on basic actuators, and position is restored across restarts.
- `lock_buttons: true` opt-in per light/switch/cover device (Point-to-Point
  WHERE only) to (re-)generate the Lock/Unlock configuration buttons.
- New CEN+ event value `pushbutton_long_press_repeat` (fired while a button
  stays held, distinct from the initial `pushbutton_long_press`) and rotation
  events `rotate_cw_slow`, `rotate_cw_fast`, `rotate_ccw_slow`, `rotate_ccw_fast`.
- Config entry migration (version 1 → 2).
- Full translation coverage (English, French, Italian, Dutch) for every new
  string, service and error message.
- Automated test suite (pytest + pytest-homeassistant-custom-component) and a
  `ruff` lint pass; see the README's Development section.

### Removed

- Automatic generation of Lock/Unlock buttons for every actuator (see Breaking
  changes above).
- Dead `device_handler.py` / `device_factory.py` modules and the unused
  OpenHAB-style device-type constants that only they imported.

## [0.1.1] - 2026-09-04

### Fixed

- Setup failure on Home Assistant Core 2026.9+: the new `probatio` schema engine
  compiles nested `Schema` instances directly and never called the overridden
  `__call__` of the device schemas, so every platform failed with `KeyError` and
  the config entry went to `setup_error`. Nested device schemas are now invoked
  through plain callables, which works on both `probatio` and `voluptuous`.

## [0.1.0] - 2026-02-22

Baseline release of this fork (branched from `anotherjulien/MyHOME` via
`artmakh/MyHOME`): configurable energy rate limiting (`min_delta_w`,
`min_interval_sec`, `suppress_log_interval_sec`) with global sensor defaults in
the YAML, quieter power-sensor logging, discovery refinements, and assorted Home Assistant
compatibility fixes.

[Unreleased]: https://github.com/Interstellar0verdrive/MyHOME-stability/compare/v0.5.0...HEAD
[0.5.0]: https://github.com/Interstellar0verdrive/MyHOME-stability/releases/tag/v0.5.0
[0.4.5]: https://github.com/Interstellar0verdrive/MyHOME-stability/releases/tag/v0.4.5
[0.4.4]: https://github.com/Interstellar0verdrive/MyHOME-stability/releases/tag/v0.4.4
[0.4.3]: https://github.com/Interstellar0verdrive/MyHOME-stability/releases/tag/v0.4.3
[0.4.2]: https://github.com/Interstellar0verdrive/MyHOME-stability/releases/tag/v0.4.2
[0.4.1]: https://github.com/Interstellar0verdrive/MyHOME-stability/releases/tag/v0.4.1
[0.4.0]: https://github.com/Interstellar0verdrive/MyHOME-stability/releases/tag/v0.4.0
[0.3.1]: https://github.com/Interstellar0verdrive/MyHOME-stability/releases/tag/v0.3.1
[0.3.0]: https://github.com/Interstellar0verdrive/MyHOME-stability/releases/tag/v0.3.0
[0.2.1]: https://github.com/Interstellar0verdrive/MyHOME-stability/releases/tag/v0.2.1
[0.2.0]: https://github.com/Interstellar0verdrive/MyHOME-stability/releases/tag/v0.2.0
[0.1.1]: https://github.com/Interstellar0verdrive/MyHOME-stability/releases/tag/v0.1.1
[0.1.0]: https://github.com/Interstellar0verdrive/MyHOME-stability/releases/tag/v0.1.0
