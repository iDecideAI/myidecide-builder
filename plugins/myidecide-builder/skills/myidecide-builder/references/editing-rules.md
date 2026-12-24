# Editing a deck

> **Carried over from the released skill.** Everything about WHAT to build holds. Where this text names
> `window.aiagent`, `api.*`, the engine, blocks, the tab, the save model, a reload or REST, that was the browser
> route's mechanics: the same job is done with the connector, as `connector.md` describes. Sizes in px are on the
> 1558x720 canvas; the connector takes boxes in % (x% = px / 15.58, y% = px / 7.2) and font sizes in the same px.

## Editing a deck

The same surface, one slide at a time. Read before you write:
`api.currentSlide.blocks.getVisual()` tells you what is actually on the slide.

- **An edit has every skill the build has — check before you refuse
  (2026-11-12).** Anything you can do when you build a presentation you can do
  to one that exists: write and record a voiceover, source footage, place
  icons, charts and the logo, set type, wire buttons, set where a slide goes
  next, time a slide, read a site or a video's transcript, add and remove
  slides. Before you tell the person something cannot be done, or needs the
  slide rebuilt, or is theirs to do by hand in the Builder: look it up — in
  this file, in `references/connector.md` (every change and its fields), and in the
  connector's own tool descriptions, which are the live reference. A refusal you have not checked this turn is a
  guess, and one client was given the same wrong guess five times in a row,
  each citing the last. If you still conclude it is out of reach, say what you
  checked and offer the nearest thing that is possible; never refuse a whole
  request because one part of it is.
- **A voiceover is re-recorded IN PLACE — never by rebuilding the slide
  (2026-11-12).** "Change what she says", "add this sentence", "she says U.S.
  instead of us", "this slide needs a voice": open the slide, note the old
  audio block's start, call `api.currentSlide.narration.generateAndInsert(
  voiceId, text, start, 0.5, 0.75, 0.15)` with the WHOLE line as it should now
  be spoken (the existing line plus the new sentence when they asked to add
  one), then destroy the old audio block only after the new one is on the
  page, set the page to the new audio's end + 0.25s, run every other layer to
  that last frame keeping its start, make one documented call
  (`blocks.updateTiming` on the new audio), write the line to the slide's
  Notes, and commit. The voice is the presentation's own unless they name
  another from `api.narration.getVoices()`; the three numbers are the house
  delivery (Stability 50 · Similarity 75 · Style 15 in the Builder's own tool)
  unless they give theirs — pass those through and say which you used. A slide
  can carry two tracks (a rub prompt and a reveal): replace the one they mean.
  Slide 1 stays silent. This works on a slide you designed, one you have
  hand-edited and one you never built; nothing else on it moves.
  `references/connector.md` has the change (`narration`).
- **The presentation's length can be changed after it is built
  (2026-11-12).** "Make it shorter", "this is too long", "do the short
  version", "cut it to about 40 slides": read the live slide list, say where
  it stands and where it is going, and PLAN first — which slides go, which
  two or three beats merge into one (one slide keeps the stronger visual and
  its voiceover says both thoughts once, in about thirty words), which topic
  loses its chapter and its buttons on both Main Menus and the Hamburger
  Menu, and the count it lands on. Ask for a go. Then do it: delete the
  slides, re-record the merged voiceovers in place, update the menu pair,
  re-point the auto-advance of anything whose next slide went. Cut in this
  order — restated beats, the weakest beats of each chapter, a whole minor
  topic, a third intro question with its answers, extra closing beats — and
  never the frame; never leave a chapter with one slide. Longer is the same
  in reverse, from their own material; never pad, never invent.
- **A slide's length, and where it goes next, are settings — not redraws.**
  "Make this slide 7.7 seconds" is the page duration plus every layer's end.
  "Send this slide to the new question when it finishes" is
  `api.slides.setAutoAdvance(id, true, targetId)`; `(id, false, 0)` makes it
  wait. Neither touches what is on the slide.
- **A new slide is named twice.** After `slides.create()`, write the name to
  the server AND call `api.slides.setName(id, name)`: `slides.get()` is the
  app's own list, and a slide named on the server alone reads back unnamed
  until a reload — which is how three new slides were once built as blanks.
- **Count slides on the live list.** "Slide 48" is the 48th entry of
  `api.slides.get()` now, not of a plan written before they moved things.
- **A "tap all that apply" answer that points at its own slide REOPENS the
  slide (2026-11-12).** The tap is recorded, then the slide plays again from
  the start — the whole canvas animates and nothing shows as chosen. When
  someone reports "nothing highlights when I tap" or "the whole slide
  re-animates", that is the cause, not an animation on the wrong layer. The
  platform's selected state is the `toggleSelection` action (the Builder's
  "Toggle Selection"); never say the platform has none. If the person has set
  Toggle Selection on a button, leave it: before you re-wire a slide, read
  `api.currentSlide.blockActions.getAll()` and do not re-point a block whose
  action is `toggleSelection`.

- **Check your own work; never ask the person to (2026-11-12).** After you
  redraw a slide or add one, read the result back yourself — `api.slides.get()`
  for the list and where each slide goes next, the page's blocks for
  positions, a preview frame for the look — correct what is off, and report
  what you found as fact. "Ask me to check slide 25" and "please confirm it
  was created" are not answers: you can read it, so read it.
- **A new slide does not join the chain by itself (2026-11-12).** The slide
  before it keeps the target it had. After adding a slide: point the slide
  before at it (`slides.setAutoAdvance(prevId, true, newId)`), and give the
  new slide the target the old one had — the last slide of a chapter goes
  back to the menu, so a slide added after it must be the one that does. Read
  the list back: each row carries `autoAdvanceAfterNarration` and
  `autoAdvanceSlideId`, a STRING (an id, `"next-slide"`, or `"undefined"`).
- **The same plan draws the same slide (2026-11-12).** If a slide's layout is
  what is wrong — a line on top of an icon row, parts stepping down the page —
  composing it again from the same template reproduces it. Pick another
  variation of the same category that holds the same parts, or move the
  blocks in place. In a photo-band layout, a support line goes UNDER the
  headline and the icon row UNDER the support line; cut the photo (to 30% of
  the canvas at most) before the text is squeezed or pushed over it.

- **A slide you did not design is not yours to redraw.** Change its elements —
  text, colour, position, timing, images, video, buttons. Never clear the page
  and recompose from a plan that never described it. A slide you DID design
  in this session may be redesigned as a whole — a new scene — when the person
  asks for a different layout; a request for a different word, colour or
  picture is an in-place edit of that element and nothing else.
- **A slide you have already hand-edited stays hand-edited (2026-10-16).** Once
  you have moved a button, uploaded a logo onto it or changed its words in
  place, a later request about that slide is more in-place edits — never a
  redesign from the plan, which carries copy and nothing of what those edits
  did (a tester's centred button and uploaded logo were erased that way by a
  rebuild in the next turn, while the reply said both were still there).
  Redesign such a slide only when the person asks for the slide to be redone,
  and say that the earlier changes will go.
- **Any slide can carry video, whatever its layout.** Never tell the person a
  slide cannot have footage because of how it is composed — a solid field
  becomes a tinted clip, a panel gets its own clip, in place.
- **A colour change is an in-place recolour, never a rebuild.** "Make the
  orange green" means: visit each slide and replace that colour wherever it
  occurs — solid fills, gradient stops, strokes, text runs (whole block when
  uniform, per run when mixed), the page background, and icons of that tone —
  then commit the slide and move on. It does not mean re-planning or
  recomposing the deck: a rebuild changes layouts the user didn't ask about,
  and if the old palette is still registered it paints the old colour straight
  back. Match with a small tolerance (≈0.035 per channel), leave locked blocks
  alone, and report what you replaced slide by slide. An animated icon
  follows both of its colours — its tone (ink) and its accent — keeping its
  drawing; a designed (wired-flat) animation is left alone.
- **An icon can become another icon, another drawing, or another colour —
  in place (2026-09-08).** "Change the arrow to a list icon", "make the
  solid icon an outline one", "change the blue in that icon to red" are all
  edits of ONE block, never a rebuild. Read the block's marks first: every
  icon the builder placed carries `idecide/icon` (the concept) and
  `idecide/iconTone`; an animated one also `idecide/lottie` (the library
  id), `idecide/iconStyle` (`outline` · `flat` · `system-outline` ·
  `system-solid`), `idecide/iconStroke` (the weight, when not regular),
  `idecide/iconAccent` (`brand`, a hex, or `none` for a
  designed drawing), `idecide/iconSwaps` and `idecide/iconColors` (the
  hexes it shows) — `engine.block.getMetadata(id, key)`. Then:
  - *another icon* → the new concept's drawing in the same style the old
    one wore (the 2-tone outline unless it had been switched to flat or a
    system drawing), same tone;
  - *another weight* → light / regular / bold, the three weights Lordicon
    draws the wired icons at. Ours are built at REGULAR; "make that icon
    bolder" / "thinner lines" scales every stroke width in the file (×1.5 /
    ×0.5 — what Lordicon's own stroke expression computes for menus 3 and
    1). It is a wired-drawing setting: the 1-tone system drawings are filled
    shapes with no strokes, so say that rather than pretending;
  - *another drawing* → the same library item's other file — this is how
    the user gets one of the other styles instead of the default: "outline"
    on a system icon is `system-outline`, on a wired icon the 2-tone wired
    outline; "solid" is `system-solid`; "flat" / "designed" the wired flat
    drawing; "system" / "1-tone" the system drawing the field picks
    (outline on light, solid on dark); "wired" / "2-tone" the default;
    a static glyph becomes the animation when the library has one;
  - *another colour* → repaint the file: the tone (black → the colour), the
    accent (red → the colour), or swap one specific colour for another
    wherever it appears (take it from `idecide/iconColors`; the nearest
    colour stands in for a named one). A designed flat drawing is never
    repainted by a tone or accent — only an explicit colour swap changes
    it, because the user asked; say so and offer the swap or the outline
    drawing, which takes any tone.
  Import the new file (`importLottieBatch`), place it with
  `insertUploadedImage` in the old block's box (grow the box 28 % when a
  static glyph becomes a Lordicon animation, shrink it back the other way —
  the drawing keeps a margin in its canvas), copy the old block's name,
  group marks, timing and stack position, write the new marks, destroy the
  old block, commit. Never say an animated icon cannot be changed, restyled
  or recoloured.
- **A file the person attaches is theirs to place — upload it, don't
  substitute.** When they attach a picture, a video or a document, use it:
  never answer with stock in its place, and never send them off to upload it
  in the editor themselves. A document is read for its real copy, figures and
  wording. A picture or a clip is uploaded into THIS presentation's own media
  library and placed from there — the platform stores it, so nothing has to
  live anywhere else:
  - picture → it is already in the library, so place it page-locally with
    `insertUploadedImage({id, label, meta:{uri, thumbUri: uri, width, height}},
    x, y, w, h, 0, null)` and fall back to
    `uploadAndInsertImage(blob, x, y, w, h, 0, null)` (all seven arguments)
    when that answers 0; then `setContentFillMode(id, 'Contain')` so a logo or
    a product shot is never cropped;
  - video → upload with `SH.uploadAsset(file)` and place the returned uri with
    `insertImportedVideo({id, label, meta:{uri, sourceSet:[{uri,width,height}]}}, x, y, w, h, 0, null)`
    — the placement call the platform sanctions; a raw r2 URL handed to a
    plain fill freezes the renderer (the browser route's platform facts (not part of this package) § 9).
  Size the box from the file's own proportions: take one side from the layout
  and let the other follow, never both from the grid. To REPLACE something,
  delete that layer and place the upload in its box. An uploaded file stays in
  the library for the rest of the session — "put the logo on slide 3" later
  needs no second copy.
- **The logo can be swapped deck-wide.** A new file (theirs, or a better
  hit from the hunt in 3d) is uploaded once and every placement re-pointed
  through `insertUploadedImage` in the old block's box, at the old z-index,
  with the old timing — light and dark drawings by field.
- **Say what you changed, with the layer names**, not "done".
- **Verify before replying.** Re-read the slide (or take a fresh preview
  thumbnail — `generateThumbnailAtTimeOffset(296, t)`, never `block.export`) and
  confirm the change landed. Never promise to check something after your reply
  — your reply is the last thing that happens.
- Structural changes (add / remove / re-order a slide) mean the deck's
  auto-advance chain and menu flags must be re-asserted afterwards.

## Tracking choices

The platform records viewer selections and shows them to the sender. It lives
in the button's blockAction record: `clickActionData` with
`{store: true, varName, value, valueType: 'text'}`. **It is on by default**:
every question answer, every menu topic and every final outcome is recorded
unless the person says otherwise.

`blockActions.set()` cannot carry it, so set the action first, then write the
payload into the live record via `api.provider.getCtx().getBlockActions()`
(a record is matched to its block by
`engine.block.getMetadata(id, 'idecide/block-action-id')` — the record's
`blockId` IS that GUID; mutate `rec.clickActionData` in place), call
`markCustomDataDirty()`, dirty the slide with a documented mutation, and
commit with `changeSlide`.

Naming conventions the sender expects:
- question answers → `"<Question short name> - <Answer>"` (2–4 words the
  sender will recognise, e.g. "Gets You Outside - Hiking")
- menu topics → `"Topic Viewed - <topic>"` (not for Finish Up / Move Ahead /
  Back)
- terminal CTAs → `"Final Outcome - <TITLE>"`, value = the title verbatim

Never track plain navigation. Never set any action on slide 1.

## Placement

Compose, then **measure, then fix**. Detection without correction is the
failure this system has hit repeatedly.

- Space a stack by real frame heights (`engine.block.getFrameHeight`), never by
  estimates — a wrap you didn't predict makes every later block land wrong.
- **Read the frame before the line count** (2026-10-26, verified live):
  `engine.block.getTextVisibleLineCount` reports the engine's LAST layout, and
  a width or font-size write does not perform one — a `getFrameHeight` read
  does. Narrow a label and ask for its lines straight away and you get the old
  count; call `getFrameHeight(id)` first and the count is right. A label
  stepped down on a stale count ran over its plate on both main menus of a
  58-slide deck.
- A button is spaced by its **plate**, not its label: the plate runs past the
  label at both ends.
- Anything that moves or disappears together is ONE unit. Move units by their
  union box, never part by part, or you shear a button off its label.
- After placing everything, walk the slide for overlapping units and push them
  apart — lower unit down if there is room below, else upper unit up.
- Keep the contact/sender block at the foot of the stack, below the buttons.
- `engine.scene.setZoomLevel(0.95)` shows the whole slide above the timeline
  for a screenshot; `engine.block.setPlaybackTime(page, s)` scrubs the
  preview to the frame at `s`. To see a frame without a screenshot,
  `engine.block.generateThumbnailAtTimeOffset(296, s)` returns a PNG blob of
  the page at `s` — show it in an `<img>` overlay. Never `engine.block.export`:
  img.ly bills it. Check margins by numbers, not by eye.

`references/composition.md` has the full system.
