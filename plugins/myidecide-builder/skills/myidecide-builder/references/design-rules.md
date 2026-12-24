# The rules that are not negotiable

> **Carried over from the released skill.** Everything about WHAT to build holds. Where this text names
> `window.aiagent`, `api.*`, the engine, blocks, the tab, the save model, a reload or REST, that was the browser
> route's mechanics: the same job is done with the connector, as `connector.md` describes. Sizes in px are on the
> 1558x720 canvas; the connector takes boxes in % (x% = px / 15.58, y% = px / 7.2) and font sizes in the same px.

## The rules that are not negotiable

These are earned from real failures. Breaking them produces decks that look
built and play broken.

- **The presentation's language is a question, never an assumption — and
  identities stay English in every language (2.3.6, 2026-11-03).** When the
  deck is in a language other than English, everything the viewer HEARS or
  READS is written natively in it: the Script column, On Screen copy,
  headlines, body copy, button and menu labels, captions, chart labels,
  notification text, finish titles — idiomatic, never a word-for-word
  rendering of English, with numbers, dates and currency in that language's
  conventions. Everything the build MATCHES BY TEXT stays English, exactly as
  the contracts say: the CSV header row; the canonical Slide Names (Get
  Started, Question N, Answer N - Correct / - Incorrect, Logo Reveal, Main
  Menu - First / - Return, Finish Up - N, Hamburger Menu, the action-named
  outcome slides such as Schedule A Call); JSON keys, kinds, enum values, op
  names; the `[sender-…]` / `[viewer-…]` shortcodes; stock-footage search
  terms and icon concepts (an English index); font names, colour names and
  hex values; narration tone tags such as `[warmly]`. A chapter's own Slide
  Name may carry its native title followed by " - N" — viewers never see
  Slide Names; the menu BUTTON labels are what they see. The navigation
  words the composer recognises by text — Move Ahead, Finish Up, Continue,
  Main Menu, Back, and the cover's "Click anywhere to Begin" — are listed per
  language in `references/viewer-words.md` (generated from the Extension's own
  language bundles; fr: Avancer · Terminer · Continuer · Menu principal ·
  Retour · "Cliquez n'importe où pour commencer") and are used VERBATIM, so a
  "Move Ahead" in French is still featured and still excluded from Topic
  Viewed. The platform's narration reads other languages as written (Bren,
  2026-11-03) — the same voice catalogue, nothing else to set.

- **Never call the img.ly export family.** `engine.block.export`,
  `engine.block.exportVideo`, `engine.block.exportWithColorMask`,
  `engine.block.exportAudio`, `cesdk.utils.export` — not once, not to compare
  two frames, not because the BlockAPI page lists them. img.ly METERS every
  one as a billable export against the myiDecide licence, and the calls
  pushed the account into a higher tier (Bren, 2026-09-28). To look at a
  slide use the engine's PREVIEW path — the calls the Builder's own timeline
  uses: `engine.block.generateVideoThumbnailSequence(page, 296, t, t, 1, cb)`
  (one `ImageData` of the composed page at time `t`; draw it on a canvas) or
  `engine.block.generateThumbnailAtTimeOffset(296, t)` (a PNG `Blob` of the
  current page; browser only). Both take the time as an argument, so no
  `setPlaybackTime` first; both cap at 512 px high. Details:
  the browser route's platform facts (not part of this package) § 2026-09-28.
- **Delivery is full-screen landscape on a phone.** The 1558×720 canvas is
  ~7 inches wide in the viewer's hand. **28px is the absolute minimum font
  size**, hero type is 44px+, and touch targets are finger-sized (≥490px wide
  option cards). Pixel-perfect work that only reads on a laptop is a defect.
  **28 is a footnote size, not a working one** (Bren, deck 307: "some text is
  getting close to too small to be viewed well on mobile devices" — 33 blocks
  in that build were written at 28-29). Source lines 28-30, captions and
  support lines 34-38, button labels / row labels 40-50, subheads 44-58,
  figures in units 50-116, headlines 68-120 (the scale grew by about a
  quarter on 2026-10-21 — Bren: "larger text across the board"; a headline
  that landed around 70 lands around 90).
- **Eyebrows are the exception** (Bren 2026-10-21: they "don't add much to
  the design, and cost a lot of screen real estate"). The only eyebrow a deck
  keeps is an answer slide's verdict — "CORRECT" / "NOT QUITE" — on a slide
  with little text and open space, where it says what the viewer chose.
  No question numbers ("QUESTION 1 OF 3" over a question that already carries
  its options: that room goes to larger option text, or one more option), no
  chapter names, no framing phrases. A kicker is its headline alone.
- **A button-heavy slide gives up its dressing, not its buttons** (Bren
  2026-10-21, the YETI build). When the buttons do not fit after the rhythm,
  the media and the type have given: the plates step to the 64px touch floor,
  then the logo line goes to a corner, then the eyebrow, then plates to 56px,
  and on a slide with three or more buttons the headline itself — navigation
  is never dropped, truncated or piled. Six or more menu rows go TWO ABREAST
  before they go under the floor (a side photo gives width, then gives way).
  A terminal CTA sizes its targets first and its headline from what is left;
  a circle target is never smaller than the icon and label inside it.
- **Imagery is chosen once** (Bren 2026-10-21): rank the candidates and pick
  the best on the first pass; what it lands on stays, however the review feels
  about the match — only brand safety (political, extremist, violent,
  religious, death, adult, drugs, gambling, graphic) replaces a clip.
- **Polish is geometry** (Bren 2026-10-21): the review pass centres labels in
  their buttons, fixes unintended line breaks, spacing and padding, and brings
  lines back on the canvas — it repairs in place and never re-plans a slide,
  swaps its variation or rewrites its copy (an eyebrow removal aside).
- **A sub-beat is its chapter's.** Name every beat of a sub-fork after the
  chapter — "Shop the Range - 2" or "Shop the Range - Hard Coolers" — and
  reach it only through the chapter's own menu; it is never a main-menu
  option. "Main Menu - Return" sits right after "Main Menu - First" in deck
  order.
- **A label is one line.** An eyebrow, a row label, a button label, a tag
  line, a stat caption: draw the box wide enough (≈0.55 × size per character,
  plus a fifth), and when a line breaks anyway, widen the box or take the size
  down one step — never leave a two-word label broken in two. A break you
  WANT is a "\n" you wrote.
- **No word breaks in two, and a set shares one label size** (2.3.4, the
  Lemonade and Orangetheory builds). The platform cannot wrap inside a word:
  a box narrower than its longest word draws "Corpor / ation". Every text box
  is at least as wide as its longest word at its size — measure the word
  (Auto width on a throwaway block in the same face), widen toward the
  column edge, and step the size down to 28px for what the room cannot give.
  A menu or answer set whose long labels stepped down takes ONE size, the
  smallest, for every label. A rule sits on its heading's axis, a quote mark
  on its quote's, an icon with its label — never on the canvas's centre.
- **A hollow shape says so.** A ring is `fill:"none"` with a stroke; without
  it the platform draws a solid disc (deck 307's three "contour rings" came
  out as one cream disc with the figure lost inside it).
- **No decorative dots on a plate.** A 12-18px disc on a tag — a punch hole, a
  bullet, a marker — reads as a speck of dirt beside the label, and one per
  card of a row reads as a rash (Bren, deck 307, with four screenshots). A tag
  reads as a tag from its shape, its shadow and its stitch line.
- **A row of icons is a set.** Deck 307's menu drew a book, a compass in a
  ring, a bar chart, a speech bubble, a planet and a checkered goal sign, and
  Bren could not tell what they were for. Choose icons that belong together —
  the same KIND of thing, plain common nouns — and take the library item
  NAMED for the word over one that merely lists it as a synonym (a "flag" is
  `transport/flag`, not `sport-and-fitness/goal-sign`; a "globe" is
  `transport/globe`, not `nature-and-weather/planet`). Prefer the 2-tone wired
  drawings (`class: "multicolour"`) throughout: a 1-tone system drawing in a
  row of 2-tone ones reads as a different family. A noun the library names
  nothing for can be answered by a specialisation of it — a bar chart is a
  chart — but never by a different noun.
- **Two elements never share a spot.** Text over a plate, a panel or footage
  is layering and is right; two lines of COPY on the same rectangle is a
  mistake (deck 307 drew a 240px six-line column 8px above the eyebrow beside
  it). Add up your own boxes before you place them: about `size × 1.3` per
  line, and about `w / (size × 0.55)` characters to a line.
- **The bottom edge is an edge.** Nothing readable ends below y=664: not the
  last row of a menu, not the sender block, not a footnote. A column designed
  to the bottom of the canvas is a column that will be crowded once its text
  is measured.
- **Slide 1 is silent and never auto-advances.** The opener waits for a click.
  The platform refuses auto-advance there, and narration on it is wrong.
- **The cover has exactly ONE action element: a static "Click anywhere to
  Begin" pill.** No wired buttons, no accent chip with a target, no
  `Get Started → Welcome` item. The platform advances on *any* click on slide
  1, so a wired button there is a second, competing way to do the same thing
  — and a review that asks for a "Begin" button on the cover is wrong; the
  pill *is* the button. Never set an action on slide 1; if one exists, remove
  it.
- **A silent slide has empty narration.** Never write a marker — not
  `(NO VOICEOVER)`, `(no narration)`, `[silent]`, `(none)`, `n/a` or `—`. A
  marker is text, and text gets narrated ("no voiceover", spoken aloud) or
  fails generation. Empty string, default timing, nothing else.
- **Facts come from the client.** Names, dates, places, products, prices,
  numbers and claims come from the questionnaire and the client's own site.
  Only a household-name brand with an unambiguous public record (Duolingo,
  Patagonia, IKEA) may carry well-established facts of record — founders,
  launch year, headquarters, flagship products — where the story invites
  them; never user counts, revenue or results for anyone, never a fact you
  are unsure of. In doubt, stay impressionistic ("two computer scientists").
  A data graphic draws only figures the client actually gave.
- **Every non-menu slide gets designed copy; its wiring never changes.**
  A question, a CTA or a sub-fork slide with only its buttons still needs a
  headline from the script beat — never its internal name ("Finish Up - 3")
  as a title. Designing it may dress its buttons (icon, body) but never
  change a label, target, url or finish the outline gave.
- **A named person is never a stock face.** An item or slide naming a real
  person (founder, owner, staff, a quoted customer) gets no portrait or
  headshot from stock — illustrate the role, the place or the product, or
  use an icon only. Real faces come only from the client's own files.
- **Production prefixes are script notation, never voice.** `(LABEL:
  slide16_p1_first)`, `IF "OPTION"` / `IF CORRECT` / `IF INCORRECT`, `STORE
  ANSWER IN NOTIFICATIONS` sit in the Script cell ahead of the words; strip
  them before anything is narrated or written to a slide's notes, and take
  EVERY line of a multi-line cell (a menu once narrated "LABEL slide sixteen
  p one first" for four seconds and lost its real sentence).
- **Every script row carries its Slide Name.** Answer rows most of all — a
  blank name means the slide never exists, every button that pointed at it
  dies, and the viewer hits a dead end. Names are identities; fill them once,
  from the outline order, and keep them.
- **Keep the Builder tab visible and focused for every long pass.** The
  Builder (img.ly under the hood) does not boot, render or change slides in a
  background tab: a navigated pass with the tab behind something else stalls
  at `changeSlide`, times out snapshots and skips slides. Bring the tab to the
  front before you start, and tell the user not to switch tabs until it
  finishes.
- **Every auto-advance names its target explicitly, on every slide.** Never
  rely on deck order. A chapter's last beat advances to the menu, not to the
  next chapter. And every slide `createMultiple` makes arrives with
  `autoAdvanceAfterNarration: true` pointing at "next-slide" — on a menu,
  question or CTA that is a 10-second auto-advance off a slide meant to wait,
  so the shell step sets `setAutoAdvance(id, false, next)` on every waiting
  slide and `setAutoAdvance(id, true, targetId)` on every content beat.
- **The save model:** a documented `api.*` mutation marks a slide dirty;
  `api.slides.changeSlide` commits it. A raw `engine.*` write marks nothing —
  pair it with a documented `api.*` call before the commit or it is lost.
  `location.reload()` discards anything uncommitted. A whole hand-composed
  slide (engine-created shapes, api media, api text) commits with one
  documented call + `changeSlide` — verified across a 21-slide build and a
  reload. **The pairing is not proven for position moves** (2026-10-26, deck
  234): a label re-fit (size + width) paired with `updateTiming` persisted;
  a headline's `setPositionX` and eight rows' `setPositionY` on the same
  slide, paired the same way, were gone after a `changeSlide` away and back,
  twice. A hand repair that MOVES blocks saves with
  `engine.block.saveToString([page])` + the Builder's own slide PUT
  (`PUT /api/builder/builderSession/<sid>/slides/<id>`, the full slide record,
  with the `X-Session-UUID` header set to the deck's `sessionUuid` from
  `GET /api/builder/builderSession/<sid>`), then verifies after a reload.
- **Buttons are multi-layer.** The click action goes on the **background**
  layer (it covers the whole clickable area); the text and icon layers must
  carry no action. **A text-style button — a label with no background — gets
  a transparent plate**: an alpha-0 rect (`{r:0,g:0,b:0,a:0}`) the size of the
  whole row, inserted as the BACKMOST layer of the button's group, timed with
  the label, carrying the action. A bare label misses clicks.
- **Every button carries exactly ONE animated icon.** The label's concept
  drawing when it has one; otherwise an arrow — right for a way forward, left
  for Back, a check on finish / yes / agree labels. Never an arrow beside a
  concept icon, never a typographic glyph (→ ← ✓ ›) standing in for one.
- **Narration audio belongs at z0** — `engine.block.insertChild(page, audio, 0)`.
  And it plays to its LAST syllable: `addAudio` inserts a clip 50-80 ms short,
  so set `playback/trimOffset` 0 and `playback/trimLength` to the file's total
  duration (`engine.block.getAVResourceTotalDuration(audio)`, once it reads
  above 0.1 s), and the audio block's duration to the same.
- **No two elements overlap.** Measure after composing; if two units collide,
  push them apart. See "Placement" below.
- **The column you chose decides the axis.** A slide composed left-aligned /
  centred / right-aligned keeps that axis for EVERYTHING in its content zone —
  text, button groups, Back pills, stat units, graphics, photo-card strips,
  the sender block. Left stays left, right stays right; only the user's edit
  request changes it. A left column with a centred headline is a defect, not
  a choice.
- **A deck alternates its compositions.** Never the same composition family
  twice in a row (a mirrored split is still a split); no family more than four
  times in a deck; alternate the axis, the photo side, the field and the
  density from one slide to the next, so the deck is a mix of left, centred
  and right rather than a run of one. Parallel beats stay identical: one
  section-intro composition, one menu composition (First and Return share
  footage and layout), one CTA family per deck.
- **The kind outranks the category.** A question, a menu and the hamburger
  are built with wired answer/option buttons whatever category the outline
  put them in; a terminal CTA gets its targets; the cover its start
  affordance. A question drawn as display rows is a dead end in the deck's
  fork — check every fork's slides for real buttons before you wire.
- **A button is sized to what it holds** (Bren 2026-09-18; this replaces the
  2026-09-04 rule that everything inside a button is centred). A standalone
  action is as wide as icon + gap + label + equal padding and no wider; a SET
  — answers, a menu column, a pair of actions — takes ONE width, the widest
  member's; a full-bleed ROW is the deliberate exception, a plate sized by its
  column with its words on the leading edge and its chevron on the far one.
  Where the content sits follows from the width: centred while it fills the
  plate, at the leading edge once the plate is much wider than its content.
  A button that looks wrong is a WIDTH problem — never fix it by setting the
  label's text alignment or moving the label alone.
- **No answer key.** Only a way-forward button (Move Ahead, Finish Up,
  Continue, Next) may wear the contrast colour, and never on a question slide:
  every answer gets the same plate colour. Buttons differ in colour only when
  exactly one is the way forward, or every one has its own colour by design.
- **Buttons only where the viewer must leave by hand.** On a content slide
  that auto-advances, the items are display — photo cards, rows, chips paired
  with the script — and carry no click. Wired items belong on menus,
  questions, CTAs and on a sub-fork that needs its Back.
- **Where the beat carries a number, draw it.** A share, a growth, a
  comparison, a count: an animated bar chart, a dot grid ("73 of 100"), a
  ring, a big stat — one data graphic per slide, from the client's figures
  only, never on a menu, question or terminal CTA. The headline still says
  what the number means; the graphic is the evidence. The test builds' bar
  graph, dot grid and rings made their points faster than any sentence.
- **Graphics are units in the flow.** Icons, rings, charts, images, lotties and
  videos are grouped with the text they belong to and take the composition's
  spacing; a ring stat is ONE unit — figure measured first, ring sized around
  it and placed behind it, label under the ring. Nothing is dropped at a fixed
  spot after the layout is done.
- **One shortcode per slide.** `[viewer-name-first]`, `[sender-email]` and
  friends appear at most once on a slide; the contact block owns the sender
  tokens. The cover's greeting line ("Hi [viewer-name-first]," or the like)
  is its own text block and the only place the name token appears — never
  repeat it in the headline. Tokens never appear in narration.
- **Say it once.** One FIGURE per slide: on a stat composition the numeral or
  the graphic carries the number and the headline/eyebrow say what it means
  without the digits ("ABOUT 5 MINUTES / 5 minutes survives a bad day. / 5
  min" is one fact three times and reads as a mistake). Items never restate
  the headline word for word. Chapter openers carry no eyebrow at all since
  2026-10-21 (nor does any slide but an answer). Two answers to one question may share a headline (a
  viewer sees only one); any other two slides may not.
- **The 2-tone wired outline is the default icon drawing, everywhere.**
  Every animated icon — standalone, above a line of text, in a button or
  pill — is placed as the library's wired outline, painted in the brand
  colours (ink on light fields, white on dark). "These match the style of
  presentations a little better and feel more intentionally branded." The
  designed wired flat and the 1-tone system outline/solid drawings stay
  available: the user can ask for any of them by name (an edit of one
  icon, or a row), and they are the fallbacks when an icon has no outline —
  a button: outline → system outline (light) or solid (dark) → the other
  system style → flat; a display icon: outline → flat → the system pair.
- **Three concepts per icon.** Every icon slot names its first choice plus
  two alternates — different THINGS that could draw the same line, not
  respellings ("Designed in-house": a pencil-ruler, a house, glasses;
  "Thirty days": a calendar, a delivery truck, a watch). Take the first one
  the animated library actually has, and when two items on a slide would
  land on the SAME drawing, the later one takes an alternate — a list of
  rhyming labels ("Five days" / "Thirty days") must not draw one calendar
  twice. None in the library → the first choice stays and that slot uses the
  static glyph.
- **One icon style per group.** Buttons on a slide share one icon style
  (the 2-tone wired outline by default, or system solid / system outline);
  a row of icons above lines of text shares one (wired outline by default,
  or wired flat). When one member has no drawing in the default style but
  every member has the next style on the ladder above, the whole group
  takes that style; when no style is shared, the default stands and the odd
  icon falls back alone — down the ladder, then the static SVG as the last
  resort. An icon the library does not know stays SVG and never pulls the
  group off the default.
- **A detail line hangs off its title.** Pair a subordinate line with the
  text directly above it in its own column — never with a tall numeral or
  icon beside that text; tight inside the pair (16 px), wider between pairs.
- **A `STOCK:` line is direction, never copy.** Shot lists in the On Screen
  cell — `STOCK:`, `4 PANELS:`, `3 tiles:`, `clips:` — describe footage; a
  grid whose copy is its panel labels needs no headline.
- **The deck in the tab is the truth; your plan is not.** Slides get deleted,
  renamed and re-ordered — by you in an earlier session, by the person in the
  editor, by a build that stopped halfway. Before any structural work (adding,
  removing, re-ordering, re-wiring) and before answering any question about
  what the deck contains, read `api.slides.get()` and work from THAT list:
  names, ids, order, `isMenuSlide`, `autoAdvanceSlideId`. Read it again after
  every add and every removal. A slide in your notes that the live list does
  not have is gone — do not "leave it alone because it already exists", do
  not edit by its dead id (the call hangs, and the person waits through the
  timeout), and never describe it to the person as present. A slide in the
  live list that your notes don't have is real — adopt it under its own
  name. When the two disagree, say so plainly and name the live deck.
- **The ☰ opens the Hamburger Menu.** `api.slides.setMenuSlide(id, true)` is
  UNIQUE — setting it on a slide unsets every other — so set it on the
  Hamburger Menu slide only, never on menus in general, and re-check
  `slides.get()` (`isMenuSlide`) after every build, restore and structural
  edit.
- **Measure only what has stopped moving.** The engine lays text out with the
  font it has at that instant; a display face still downloading measures as
  the fallback and lies about the wrap. Before spacing anything, sample every
  text frame twice ~120ms apart and wait until they agree (give up after
  1.5s). Two text blocks in one column are always two rows. Condensed display
  faces (Oswald, Barlow Condensed) render taller than the box maths says —
  give them 15–20% less size and check visually.
- **After any interrupted or timed-out page script, audit before you do
  anything else.** A script that has started keeps running in the page even
  when the tool call is rejected or times out; never assume it did not run.
