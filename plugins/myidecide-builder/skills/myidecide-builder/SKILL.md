---
name: myidecide-builder
description: Builds or edits interactive myiDecide presentations through the myiDecide connector. Use when someone asks to build, create, design, revise, restyle, re-time, re-voice or add to a myiDecide presentation. Runs the intake (new or existing, the questionnaire, their own script or material), researches the brand, writes the script, designs every slide from scratch, places the client's logo and images, stock video and animated icons, records narration, wires menus and buttons, tracks viewer choices, checks its own work, and takes edit requests afterwards. Everything goes through iDecide's own myiDecide connector (mcp.myidecide.com); voice-overs come from a text-to-speech AI model and AI Builder, used only when asked for by name, from a second AI model, both run by iDecide Interactive on its myiDecide platform.
---

# myiDecide Builder

Build and edit myiDecide presentations by calling the **myiDecide connector**. No browser is opened: everything a
build needs is a connector call. This skill is written to run in any AI app that has the connector (Claude,
ChatGPT and others): where it names a capability your app does not have, the line says what to do instead.

A myiDecide presentation is not a linear deck. Viewers choose what to watch: menus branch into topics, questions
branch on the answer, and every path ends at a call to action. Design for that.

**Quality decides.** Every slide is designed for its own content and looked at before it is called done. The
connector is fast enough that care costs little: a whole slide is one call. Never skip a design rule or a look at
a picture to finish sooner.

**Names, binding.** What you build is a **myiDecide presentation**. The platform's authoring app at my.idecide.com
is the **myiDecide Builder** ("the Builder"), never "the editor". iDecide is the company; "iDecide presentations"
are a different, custom-built product - never call the deck that.

**You design every slide,** from a blank slide, with `change_slides`. myiDecide's own AI (AI Builder:
`generate_script`, `plan_slides`, `build`, `ai_edit_slide`) spends the person's AI allowance and is used ONLY when
they ask for it by name. The ready-made templates (`list_slide_templates`) are used only when the person asks for
one: they arrive in another brand's look.

## What a finished build has - check this list before ANY preview is shown

These are not polish. A presentation missing one of them is unfinished, and it is not shown to the person as
done. Each is explained further down; this list is the contract.

1. **Media on the slides.** At least two slides in three sit on footage or a photo (under a tint, beside a
   panel, or in a frame). A designed solid field is the exception: a quarter of the deck at most, never two
   running. Text over a flat colour is not a design.
2. **The real logo, placed where it belongs - not on every slide.** Uploaded once; on the cover, the menus and
   the closing slides, and on the few other slides whose design calls for it ("The logo" below). A logo stamped
   in a corner of every slide is a defect. A typed wordmark is NOT a substitute: if the logo cannot be uploaded,
   stop and say so.
3. **Things arrive as they are spoken.** On every narrated slide the headline lands first and each later unit
   arrives on the words that name it (`cue`). A slide whose elements all enter together in the first second is
   not animated - it is a still with a delay.
4. **An entrance on every element** (1-1.5 s, easeOutQuint), chosen by where the element sits.
5. **Transitions, varied**: an intro on each slide and an outro on each slide that moves on by itself, drawn from
   a small set of two to four styles given jobs in the plan. One style stamped on every slide is a defect.
6. **Length set with `length`** on every slide: 0.25 s after the voice, or 30 s where it waits.
7. **Buttons wired and tracked**, every path ending on a terminal slide, the menu slide set. **Every button
   carries exactly one animated library icon** that arrives with its plate. The logo is never counted as an icon.
8. **Every slide looked at** in its finished frame.
9. **Every slide has substance.** Besides its headline, a slide carries one unit built from parts (rows, cards,
   tiles, a stat, a quote, a bar graphic) and animated icons where they help. A headline over one small line is
   a thin slide: four in a deck at most (section intros, closing lines).
10. **No layout family runs the deck.** Layouts come from the recorded hand-built layouts first
   (`references/layout-library.md`, section B); no family more than four times, never twice running along any
   route a viewer can take.
11. **Each slide is designed on its own.** Never build slides from one shared helper, loop or template with fixed
   choices for the transition, the button or the layout. That is how a deck ends up with one transition, no
   icons and one layout.

Before the first preview link, fill in the **build card** ("The whole-presentation check") and show it to the
person. If a number on it is short, go back and finish; do not hand over the preview with a note about it.

## Before anything

- **Which app are you in?** Settle it once, from what you know about yourself and the tools you were given:
  **Claude** (the desktop app, claude.ai or Claude Code), **the ChatGPT desktop app**, **ChatGPT on the web**, or
  another app. It decides three things: the steps you give when the connector is missing or old
  (`references/connect.md`), how the person calls this skill (`/myidecide-builder` in Claude, `@myiDecide Builder`
  in ChatGPT), and which of your own tools stand in for the ones this skill names. If you are ChatGPT and cannot
  tell the desktop app from the browser, ask that one question only at the moment you need to give steps.
- **Is the connector there?** Look for its tools (`create_presentation`, `add_slide`, `change_slides` ...). If they
  are absent, do not build, do not describe a build, and do not fall back to a browser. Say in one line that the
  myiDecide connector is not connected in this chat, then give the steps for THIS app from
  `references/connect.md` - only this app's steps, numbered, with the address `https://mcp.myidecide.com/mcp`
  where a step needs it - and the walkthrough link `https://idecide.com/myidecide-builder`. Ask the person to
  say when it is done, and stop. When they come back, look for the tools again before anything else.
- **Get the latest connector tools - every session, before anything else.** The connector is updated often and
  apps keep an old copy of its tool list.
  1. If your app has a way to reload a connector's tools (a refresh-tools call, a reconnect), use it now.
  2. Read `get_presentation_guide`. It comes live from the server and is always current.
  3. Compare it with the tools you were given. A current tool list has `count` on `add_slide`, a
     `duplicate_slide` tool, and `length`, `cue`, `transition` and `as` in `change_slides`; the guide speaks of
     `change_slides length`. If your tools lack any of these, your copy is OLD: give the person this app's
     refresh steps from `references/connect.md` ("When the tools are old") and stop. Never build on a stale
     tool list - it cannot do half of what this skill asks.
  4. One line in your run notes: the app, whether the tools were current, and what you did about it.
- **Two myiDecide connectors?** If your app shows two sets of myiDecide tools, or asks which myiDecide connection
  to use, do not guess and do not ask the person to choose blind. Compare the two `add_slide` descriptions: the
  one with `count` is the current one. Use it, say which you used, and tell the person to remove or switch off
  the other so the question does not come back. If both look current, they are the same service: use either,
  and still say to remove one.
- **Your working notes.** A build keeps five things as it goes: the plan, the ledger, the `name -> slideUuid`
  map, the timing log and the run notes. If your app lets you write files, keep each as a file. If it does not,
  keep them yourself and write them into the conversation as one short "Working notes" block whenever they
  change a lot (after the plan, after the blank slides are made, after each chapter), so nothing is lost if the
  conversation is cut or summarised.
- **Start the clock.** Note the time now (run a clock command if you can; if your app has no clock, say so in
  the log and count calls instead), and add a line at every stage below and after every group of slides (what
  was done, how many calls). Do not report times unless the person asks; when they do, give the total and an
  itemised list from the log.
- **Read the platform's other two guides** once per session: `get_planning_guide` and `get_design_guide`
  (with `get_presentation_guide`, read above). Where a guide differs from this skill's references (slide length, entrance lengths, type
  sizes, flow), this skill's references decide - they are iDecide's own standard.
- **Read `references/connector.md`** before the first change. Read each tool's own description for field names:
  the connector changes, and its descriptions are the live reference.

**Read the other references when their stage comes, not all at once:** the script files before the script, the
design files before the plan, `editing-rules.md` only for an edit.

## How a session runs

1. **New or existing - ask first**, as a choice question (your app's question card if it has one). `references/intake.md` has the wording and everything
   that follows from the answer.
2. **Get to the presentation.**
   - New: `create_presentation` with the brand name if you have it, else "myiDecide presentation". Call it ONCE,
     when a build is actually starting. A presentation cannot be deleted.
   - Existing: `list_presentations`, find it, and confirm it back by title, slide count and its first few Slide
     Names - titles repeat, so tell two apart by id. Say which account the connector is signed in to. Then
     `list_slides`. Never ask for a Builder URL.
3. **New build: the questionnaire**, their own material and test data - `references/intake.md`. Do not start
   composing while questions are open.
4. **Research the brand** - `references/brand-research.md`. Use your app's web search and page reading if it has
   them; the connector's `read_website` reads a site too; with neither, ask the person for the site's key facts,
   colours and logo file. Record the palette, the fonts, and the address of the real logo and of every image you
   would want on a slide.
5. **Write the script** (`references/script-craft.md`, `references/deck-outline.md`,
   `references/viewer-words.md`), then **the slide list**: one entry per slide with its Slide Name, kind,
   narration, on-screen copy and where it goes next. Read the whole script start to end before showing it.
   **Show the person the script and the slide list and get their go before anything is built.** A line you
   composed because the source had none is marked as yours.
6. **The design gate, then the design plan** - below. No slide is designed before both exist.
7. **Build** - the procedure below.
8. **Check the whole presentation**, then **say what you built** and stay open for edits (`references/intake.md`,
   last section).

**Recreating or restyling an existing presentation.** `list_slides` gives names, order and targets; the script or
the client's source document gives the words. `get_slide` the old slides you need for their copy, buttons and
tracking names. If the old voice is uploaded audio there is NO text to read: ask for the script or the source
document, and have any line you write approved. For a big rework of a presentation that matters,
`duplicate_presentation` first and work on the copy (a duplicate resets slide 1 to the stock cover: rebuild it).

## The design gate - before the design plan (binding)

The design standard lives in five reference files, not in your general idea of what a good slide is. A run that
designs without them produces flat, text-only slides - it has happened. So the plan does not start until this
gate is passed, and the gate is shown, not assumed:

1. **Open and read to the END, in this order:** `references/design-rules.md`, `references/scene-design.md`,
   `references/scene-craft.md`, `references/composition.md`, `references/layout-library.md`. Then
   `get_design_guide` from the connector (and `get_planning_guide` if you have not read it). A long file read in
   parts is read in ALL its parts; the first screen of a file is not the file.
2. **Write a "Design standard" block into your working notes**: for each file, THREE rules from it written as
   decisions for this presentation, each naming the slides it governs and what you will check on the saved
   slide ("layout-library: slides 8, 14, 22 take C3-V26, C5-V12, C2-V31 - check the boxes against the file").
   A file's last heading proves nothing; a rule turned into a slide decision does. If your app cuts a long file
   short, read it in consecutive ranges until its end, and never count a search extract as having read it.
3. **If a file will not open** - the references did not come with the skill, or your app only loaded this page -
   STOP. Say that the skill's design references are missing from this install, name the files, and send the
   person to `https://idecide.com/myidecide-builder` to reinstall. Never design from memory of what such files
   usually say, and never from the connector's guides alone: they describe a simpler default than iDecide's
   standard.
4. **Tell the person in one line** that the design standard is loaded (five files and the connector's guide)
   before you show the look in "Building" step 2. If the conversation was summarised or restarted since you read
   them, read them again before designing another slide.

Where the connector's guides differ from these files (slide length, entrance lengths, type sizes, flow), these
files decide.

## The design plan - before the first slide (binding)

The five design references are read (the gate above). They were written for the browser route: every
rule about WHAT a slide is holds; where they name `window.aiagent`, the engine, the tab or the save model, the
connector does that job (`references/connector.md`). Then write the plan into your working notes.

1. **The deck's design language:** the brand's world in one line; FOUR to SIX devices invented from it (a vertical
   rule, a badge, a dash are defaults, not devices; a device is FORM, never words on screen); the two or three
   FIELDS it alternates (footage under a field tint 55-72% with a scrim under the copy; footage under the brand
   colour at 85%+; a framed clip on a solid; a designed solid field); type habits; two or three entrance kinds;
   the feature object.
2. **Per slide, one line in the plan:** Slide Name | kind | goes next | recorded layout (its code, e.g. C3-V26) or
   family | headline AXIS (left, centre, right) | field | footage hint | substance unit | animated icons (concept
   per button, plus any display icons) | logo yes/no and why | intro style and colour | outro style and colour |
   later cue words. Words of narration and on-screen copy sit with it.
3. **Start from the hand builds.** For each slide look first in `references/layout-library.md` section B (the
   layouts recorded from iDecide's own custom builds) for one whose job matches, and take its construction. Fall
   back to a bare family (section A) only when none fits. At least half the deck stands on a recorded layout.
4. **The transition set:** two to four styles from `list_transitions`, each with a job (for example one for
   chapter boundaries, one for ordinary steps, one for answers), written at the top of the plan.
5. **A ledger,** updated as slides are built: layouts and families, axes, fields, devices, headline entrances,
   transition styles, icon ids, logo placements, queries and clip ids used.

The plan passes only if all of this holds; fix the plan, not the slides:

- **Length.** Short 30-45, Standard 45-60, Long 60-75 slides; count the Slide Names. An auto-advancing slide is
  25-35 words; under about 20 words it folds into a neighbour (never into a menu, question or ending); over about
  40 the rest becomes "<Topic> - 2". Grouping is done here, never after the build.
- **Families.** Never the same family twice running (a mirrored split is still a split); none more than four
  times; about a dozen families per fifty slides. Identical on purpose: the menu pair, the section intros, the
  CTA family, a set of sibling slides (team members, steps).
- **Arrangement.** No more than two consecutive slides on one axis; about half the deck off the left axis; no
  axis + field + background recipe on more than a quarter of the deck. Dense alternates with sparse; no more than
  two footage-heavy slides running without a solid or light one.
- **The stage is not always a rectangle.** At least a third of the deck, never neighbours, carries a feature
  object, a field-shaping shape (a disc off a corner, a wave ellipse, a photo fade, a glow) or a composite object.
- **Devices.** A signature detail on at most two slides unless the language names it; then never neighbours, no
  more than a third. A habit (a framed clip, a divider, one headline entrance) stays under a quarter to a third.
- **Layers.** Six to twelve elements: stage, headline, a quieter line, ONE substance unit built from parts (rows,
  cards, tiles, a stat trio, a bar graphic, a quote), ONE detail. A two-element slide is for a section intro or a
  closing line, four per deck at most. No bare slide (a headline over nothing); a designed solid field is not
  bare - two or three per deck.
- **Footage: every query and every clip used once.** One hint per slide and one per panel: 3-6 concrete keywords,
  the visible SUBJECT first. The only repeat is a menu's Return twin. The client's own media ranks above stock. A
  named person is never a stock face.
- **Icons.** Wherever an icon makes a row, card, tile or button clearer - not only on menus. One drawing style
  per group, never the same icon twice in a group, the item NAMED for the word.
- **Type** (px): hero 112-240 (28 characters or fewer), headline 68-104, long line 56-74, hero numeral 130-300,
  stat 50-116, subhead 44-58, body 38-50, button and row labels 40-50 (22 characters or fewer, one line), fine
  print 34-38. 28-30 is for source lines only. One display face and one body face. No eyebrows except an answer's
  verdict. A set of labels shares one size. Never shrink below a band: widen the box, shorten the words or move
  the neighbour.
- **Boxes, computed before placing** - nothing measures for you: a line is about size x 1.3 tall; a box holds
  about width / (size x 0.55) characters a line (capitals x 1.1); a label is about 0.62 x size wide per character;
  no box narrower than its longest word; reserve width for a shortcode's real value (first name 10 characters,
  name 20, email 25). Every added text is given its `size.width`. Fold curly quotes to straight.
- **Spacing:** safe inset 72-86 px (x 4.6-5.5%, y 10-12%); nothing readable ends below y 664 (92%); 37 px (5.1% of
  the height) between units and 16 px (2.2%) inside a unit, never one uniform gap; columns 28 px apart at least;
  a button 20 px clear of the copy above it. The top-right corner belongs to the player's menu button: keep
  x above 93% and y under 12% empty.
- **Copy.** On screen is a key phrase of 2-7 words, about a third of what is spoken, never the narration sentence.
  A figure appears once per slide. One shortcode per slide, none in narration. Never the internal Slide Name as a
  title. Approved compliance wording is placed VERBATIM: split it across slides or give it its own slide rather
  than shrink it, and say which lines need the client's compliance check.
- **Structure.** Slide 1 silent, one static pill. Finish Up in both main menus, last. A chapter's last slide is
  plain content that auto-advances to Main Menu - Return. An auto-advancing answer goes to the slide AFTER its
  answer group. Every outcome ends on a terminal slide; there is always a polite decline. With a Logo Reveal, no
  logo or brand name is seen or spoken before it.

**What the connector can draw** widens the vocabulary: stars, polygons, arrows, triangles, diamonds, hearts,
crosses and clouds beside rectangles, ellipses and lines; drop shadows; a rounded plate behind a text; bullets and
numbers; underline, and a different font, size or colour on some words of a line; vertical alignment in a box;
flipped and turned pictures; pictures and clips in circles and capsules with an outline; live calculations from a
slider or form answer. Use them where the plan calls for them, not for their own sake.

## Building

### 1. Once, before the slides

- `list_voices`, `list_fonts`, `list_transitions`. The voice the person asked for, else one that fits the brand;
  fonts from the list only.
- **Every slide, blank, in one go:** `add_slide {count}` (30 a call), so each slide has its slideUuid before any
  is designed. Write `name -> slideUuid` into your working notes in deck order. Every link and auto-advance then has
  a real target from the first slide on - no link is left for later.
- **Upload the logo (both tones) and the client's own media** - `add_upload {url}` with the file's own https
  address, or `add_upload {file}` for a file the person attached where your app passes attachments to the
  connector (ChatGPT does). If neither is possible, ask the person for a public link to the file. A vector mark
  goes in as a Lottie. Uploads belong to this presentation only.
- **Source the footage and icons the plan names.** `search_stock` with `searches` (up to ten queries a call; for footage give each `kind: "video"`, `type: "film"`,
  `orientation: "horizontal"` and `minSeconds` = the slide's length) and
  `search_icons`. Rank by tags, not by position (position is popularity): the hint's first word is the subject
  and must be matched; landscape, 1280x720 or better, real film; a clip at least as long as its slide. Reject
  cartoon, 3d, render, illustration, animation, AI generated, text, logo. One unsafe tag disqualifies: politics,
  protest, military, weapons, police, worship, death, adult, drugs, gambling, horror, accidents. Watch words with
  two meanings ("glasses", "frame", "contact"). **Open the `thumbnailUrl` of each clip you are about to choose**
  (the links expire: look, do not save). If nothing fits a slot, search again with other words; a weak clip
  becomes a designed solid field, never a clip already used.

### 2. The look, approved before the rest

Build slide 1 (the cover), slide 2 and the first menu, one call each. Look at each with
`get_slide_picture at: "all"`. Show the person the three finished pictures and the look in a few lines (palette,
fonts, fields, devices) and get their go. When they are not there to ask, go on and say in the report that the
look was not seen first.

### 3. Each slide is ONE call

Design the slide from the plan, then send it whole (`references/connector.md` has a worked example):

1. `settings`: the Slide Name; `notes` (the script line as spoken, then the on-screen copy); `autoAdvance` false
   on a slide that waits; `autoAdvanceTo` the target's slideUuid on a slide that moves on - never left on "next"
   at a chapter's end.
2. `narration {text, voice, stability: 0.5, similarity: 0.75, style: 0.15}` FIRST among the changes (the platform
   applies the 10% speed-up and the silence trim itself).
3. Back to front: `background`; the slide's footage or photo from the plan with `behind: true` (a slide with no
   media is the planned exception, not the default); tint and scrim (a shape takes `opacity` and `radius`
   on the `add`; a fading scrim is `gradient` with `opacities`); the logo only where the plan says yes; text (each with `size.width`); shapes;
   buttons with their `link` and `choice`; then an icon laid over each button.
4. Name every added element with `as`. Then, by those names: `corners`, `textStyle`, `textAlign`, `shadow`,
   `outline`; an entrance on EVERY element (`animate`, or `sequence` for a set); and a `cue {ids, say}` for every
   unit after the headline, with `say` set to two or three words of the narration where that unit is named. A
   slide with a voice of 6 s or more has at least two arrival moments after the headline. Only the stage (media,
   tint, scrim, a planned logo) and the headline are there from the start.
5. `length`: `{"afterNarration": 0.25}` on a slide that moves on, `{"seconds": 30}` on one that waits (menu,
   question, CTA, terminal, cover). Never time elements' ends by hand.
6. `transition`, the last change.

Sixty changes is a slide's ceiling: a busier slide takes a second call with the `revision` the first answered -
no `get_slide` between your own edits.

**Send related slides together.** After the look is approved, design each slide on its own but send a chapter's
slides (three to six) in one call, then look at every picture it answers with before the next chapter. A menu's
Return twin is `duplicate_slide` of its finished original, then a new name, voice line, headline and `length`
(on a duplicate, re-send `length`: labels and icons keep their old timing otherwise).

**Look at every slide.** The answer's picture is one moment, and on a slide with an intro it can be the covered
start: for the cover, every menu, every question, every terminal slide, the first slide of each layout family,
any slide with cues and any slide whose answer has `problems`, take `get_slide_picture at: "all"`; for the rest,
`at: "end"` when the answer's picture does not show the finished frame. Run "The slide check" and fix before
moving on. Update the ledger and the timing log.

### Motion

**Entrances - every element, none left on the 0.6 s linear default.** Text, icons, shapes and buttons 1-1.5 s;
a background or hero media 2-4 s, or `enter: "none"` when the same clip carries over from the slide before;
tints and scrims `enter: "none"`; always `easing: "easeOutQuint"` (`pop` takes none). By the nearer edge: a
left-half element slides in from the left, a right-half one from the right; headlines rise (slide, direction up)
or fade; buttons and discs `grow`; bars and rules `wipe`. Units arrive 0.18 s apart in stack order with
`sequence`; the parts of one unit share an entrance. At least three kinds on a slide. The deck's language names
three or four headline entrances; none on more than a third of the deck or three slides running. The stage and the
headline are there from the start; every later unit arrives on the words that name it (`cue {ids, say}`), and
buttons are there by the time the voice asks the viewer to choose. Where the words and a percentage disagree,
the words win. A linked button is ONE element: name its plate, never plate and label. A logo carried over from
the slide before has `enter: "none"`; a logo that is new on its slide gets an entrance like anything else.

**Leave time to read the last thing.** An outro covers the end of the slide. After the save, read
`transitions.outro.starts` and compare it with the last unit's start plus its entrance: it should be on screen at
least a second before the outro. If it is not, cue it on an earlier phrase of the same sentence. Only when a
late figure or price must be read after it is spoken, lengthen that one slide (`afterNarration`) and note it.

**Transitions** are part of every slide's own call, at `speed` 1 unless the person asks for faster, in the styles
the plan gave their jobs - never one style on every slide. A waiting slide gets an intro and no outro; an
auto-advancing slide both; an outro wears the colour of the next slide's intro (from the plan's field for that
slide), so every slide flowing into one slide leaves in that slide's colour; colours are the theme colour, white
or black. About HALF of the slides an outro leads into open with `intro: {fade: <that outro's colour>}` instead
of a wipe (count each destination once); a slide nothing flows into always wipes in. The fade is native: the
answer and `get_slide` show `transitions.intro.fade`, and the slide's start frame is that colour. If it is
missing from the answer, send that one change again; never fake a fade with a shape laid over the slide. After a
voice of 5 s or less the outro starts as the voice ends: give that slide
`length {afterNarration: <the outro style's seconds>}`. A run of slides sharing one background takes no
transitions inside the run. A transition is a pair: no outro into a slide with no intro. None on or into a Logo
Reveal, none on a slide with an embed.

### Buttons, links, tracking

**Buttons.** Only where the viewer leaves by hand; items on an auto-advancing slide are display. 64-84 px tall
(8.9-11.7%); a plate is about label characters x 0.62 x size + 56 px of padding (+58 px for an icon) wide; a SET
takes its widest member's width; six or more menu rows go two abreast; option cards 490 px wide or more. A label
never wraps and never breaks a word: widen the plate or shorten the label. No answer key - every answer the same
colour; only Move Ahead / Finish Up / Continue wears the contrast colour, never on a question. **One animated icon
per button, laid over the plate - on EVERY button, from the first draft:** search three candidate concepts per
button (`search_icons`, `tones: 2`), choose by meaning, one drawing style per set. In the slide's call: add the
button, outline it if it has an outline, THEN add the icon over it, THEN the plate's `animate` and `cue` - the
icon then takes the plate's entrance and start. An icon added LATER to a button that is already timed does not
(it shows from 0 s with the default fade): give it the plate's `animate` and `cue` itself in that call, and read
both starts back. Concept, else an arrow, a check on finish, a left arrow on Back. Content slides use animated
icons too, wherever a row, card or stat has a concept to show.

**Tracking, on by default** (`choice {name, value}` in the link): question answers `"<Question> - <Answer>"`;
menu topics `"Topic Viewed - <topic>"` (not Finish Up, Move Ahead or Back); final choices
`"Final Outcome - <TITLE>"` with the title as the value. Nothing on slide 1.

**Final buttons** are always `finishPresentation`: `outcome.title` in ALL CAPS; `outcome.notification` exactly
"Hey [sender-name-first], [viewer-name] just finished watching your presentation and chose to <TITLE>."; a
follow-on in `outcome.then` (`goToSlide`, or `openLink`, new tab). **Schedule a Call always opens
`[sender-scheduling-url]`** - as the finish's `then` on the final-choices slide and as the button on its terminal
slide. To take a follow-on away, send `then: {"type": "noAction"}`. Sender name and email (shortcodes, 34 px or
larger) sit below the buttons on the cover and every terminal slide.

**Sliders, fields, calculations.** Give every slider and field a plain `label` (a field also a `name`): later
texts show the answer as `[Label]` and work with it as `{{[Label] * 12}}`, with `calculation {output, decimals,
thousands, name}` for how the result shows. Say on screen what an estimate is based on, using only the client's
figures. A slider, form, Logo Reveal or embed has a slide of its own.

### The fixed pieces

**The logo - where it belongs, not everywhere.** A logo in the corner of every slide makes every slide look the
same and takes room the design needs. Unless the person asks otherwise:
- **Always:** the cover (top-centre or with the title), both main menus, each terminal / closing slide.
- **Where the design calls for it:** a chapter opener, a slide that is about the company itself, a product or
  proof slide where the mark is part of the picture, a recorded layout that has a logo in it.
- **Nowhere else.** Ordinary content slides carry no logo. As a guide, one slide in four or five carries it.
- With a Logo Reveal, nothing before the reveal carries it and the reveal is its first appearance.
- "On every slide", "only on the cover" or "none" from the person is followed as said. Ask in the intake only if
  they raise it.
Where it is placed: short side 75 px or more (10.4% of the height), never the top-right corner (the player's
menu), the light drawing on dark fields and footage, the dark one on light, the same position on the slides that
share a layout. Never leave an empty plate or band where a logo used to be. It is added in
that slide's own call. `add_upload` takes JPG and PNG pictures and Lottie JSON - **it refuses an SVG file.** So,
in this order, until one works:
1. A PNG (transparent) or JPG of the logo from the site: the header image, the `og:image`, a press or brand
   page, the favicon's large version. Upload its address.
2. The site has only an SVG and you can run code: convert it to a transparent PNG about 1200 px wide and upload
   that (attach it, or host it where the connector can fetch it); or rebuild its paths as a one-layer Lottie and
   `add_upload {lottie}` (placed as an icon, then `box` to its real shape).
3. Neither is possible: ask the person for the logo as a PNG, and wait for it.
Both tones are needed when the deck has dark and light fields. Never type the brand name in a font and call it
the logo; if the build has to go on without one, the report's first line says the logo is missing.

**The cover.** `get_slide` the Play Button slide and restyle it completely: nothing of the stock cover's colour,
icon or type remains. It always waits for the viewer's click, whatever its auto-advance says. Brand field, the logo (unless a Logo Reveal comes later), the title, the static "Click anywhere to Begin" pill (`noAction`),
the sender's name and email. No narration, no form field, no auto-advance.

**The Hamburger Menu** is the last slide: `set_slide_settings menu: true`; `set_menu_button_color` in a brand
colour that reads on every field; `showMenuButton` off on slide 1.

**Scratch slides.** If you make a slide you will not keep (a base to copy from, a test), remove it before the
checks: `arrange_slides {removed: [...]}`.

## The slide check

From the picture(s):

- Everything reads at phone size; nothing under its type band; no label wrapped, no word broken.
- One thing to look at first. Nothing overlaps, runs off the canvas or sits in the top-right corner. `problems`
  is empty, or each entry is explained.
- Text over footage has its tint and scrim and holds its contrast at start, middle AND end.
- The video is there (a clip can fall back to a flat colour) and shows what the slide is about.
- The start has no awkward empty stage; the end has everything, before the outro covers it.
- It does not look like the slide before it, and it clearly belongs to the same presentation.
- `seconds` in the answer is the voice + 0.25 (or the outro's length for a short line), or 30.
- No placeholder text, stock-template picture or other brand's logo anywhere.
- The ledger still passes: family, axis, field, clip and headline entrance against the slides before.

A picture does not draw sliders, fields or embeds and shows a calculation as its raw braces; an animated icon may
be caught early in its own animation. Those are the picture, not faults.

## The whole-presentation check, before you say it is done

1. `list_slides`: every name, the order, every wait flag, every auto-advance target; the menu flag on the
   Hamburger Menu only; no scratch slides left.
2. `get_slide` on **every waiting slide**: each button's target, tracking name and outcome, and 30 s.
3. **Walk every path as a viewer** from the slide list and those links: each menu choice, each answer branch,
   each final choice reaches a terminal slide; skipping every topic still reaches the closing.
4. Count against the ledger: families, axes, clips used once, bare slides, devices.
5. **The link preview image:** `set_link_preview_image` from a picture upload in the deck's own look (the client's
   hero image, or one they supply) and check the cropped picture it answers with. With no suitable upload, say so.
6. **Background music** only when the person asked for it: `list_music`, `set_music`, `muteMusic` where a slide's
   own video or sound would fight it.
7. **The build card.** Count from the live slides (not from the plan) and show it to the person, then give the
   preview link only if it passes:

   | | Count |
   |---|---|
   | Slides | n |
   | On footage or a photo | n of n (two in three at least) |
   | Clips used more than once (menu twins apart) | 0 |
   | Logo placements: planned / placed | n / n (cover, menus, closing slides; not every slide) |
   | Recorded layouts used / most-used family | n / name x n (four at most) |
   | Same family twice running on any route | 0 |
   | Thin slides (a headline and one line) | n (four at most) |
   | Buttons with one animated library icon | n of n |
   | Display icons on content slides (logo not counted) | n |
   | Transition styles used | names (two to four) |
   | With an intro: wipes / native fades | n / n |
   | Auto-advancing slides with an outro | n of n |
   | Last unit on screen a second before the outro | n of n |
   | Narrated slides with at least one cued unit | n of n |
   | Slides with any element left on the default entrance | 0 |
   | Waiting slides at 30 s / others at voice + 0.25 | n / n |
   | Buttons with a target / tracked choices / plain navigation | n / n / n |

   Fill every row from the SAVED slides (`list_slides`, `get_slide`), never from the plan or from memory. A row
   you could not read is "not checked", not a pass.

8. `get_preview_link`. `publish` only when asked.
9. Close the timing log with the total.
10. Close the run notes. The build report is written only if the person asks for it.

**The report** names: slide count and structure; palette, fonts and logo source (say "inferred" where it was);
every composed line that needs approval and every line that needs a compliance check; what was checked and what
was not; and anything the plan wanted that the connector could not draw. It does not give the build time unless
asked.

## Editing

`references/editing-rules.md` carries the editing rules and all of the judgement holds. In this route:

- `list_slides` first, every time; the live list is the truth. `get_slide` before changing a slide you have not
  just changed yourself.
- Change in place, never rebuild: text, sizes (never under the band), colour (`recolor` or per element, keeping
  each layer's opacity), position (move the parts of a unit together), an icon, a clip, a voice line (the whole
  line, then `length` again), where it goes next. Never redraw a slide you did not design or that was
  hand-edited unless asked; offer a new slide beside it.
- After a voice change: `length` again, and the transitions on that slide and its neighbours re-set. A re-time
  never shortens a waiting slide. A deck with no transitions never grows them from an unrelated edit.
- A new slide (`add_slide` with `position`) is linked into the chain both ways and inherits the way out of the
  slide before it. Removing or reordering (`arrange_slides`): re-point every button and auto-advance first, then
  re-read the chain. Never slide 1. Remove slides only when asked (your own scratch slides apart).
- Never delete a wired button. Never fix a layout by changing text alignment. A changed slide must not copy its
  neighbour's family.
- Shortening or lengthening a deck: plan it, get a go, cut whole beats, never the frame.
- Check before refusing: read the tool's description and try the call - a refusal names the fields a change
  takes. Do the parts you can.
- Every changed slide gets "The slide check". Report in the past tense; never ask the person to confirm what you
  can read back. `undo_edit` puts a change back; offer it.

## AI Builder, only when asked for

If the person asks for AI Builder or for "myiDecide's AI" to do it: `get_ai_allowance` first; then
`get_questions` / `answer_questions` (or `set_source_script`), `generate_script`, show them `get_script`,
`approve_script` when they are happy, `plan_slides`, `build`, and poll `get_builder_status` every 20-30 seconds.
Check `get_built_slides` and the pictures before reporting.

## When something fails

- **`invalid_changes`**: nothing was changed. The message names each slide and change and lists the fields that
  change takes. Fix and send the whole call again.
- **A stale revision or a slide "being changed"**: `get_slide` and resend. If the person has the presentation open
  in the Builder, ask them to leave that slide.
- **`done: false`**: `get_changes` (it waits up to 25 s) until done.
- **A long session.** The plan, the ledger, the `name -> slideUuid` map, the upload ids, the timing log and the
  run notes are your working notes ("Before anything"): kept current, so a restart resumes from them.
- **Something the connector cannot do.** Say what it is. Only then, and only if the person wants it done by hand,
  give them `get_editor_link` - the presentation's address in the Builder. Never offer the Builder as a way to
  check or finish your own work, and never build that address yourself.
- **Say what actually happened.** If a step failed or was skipped, report it.

<!-- BUILD-REPORT:START -->
## The build report - only when asked for

iDecide uses what a run learns to improve this skill and the connector. Every session keeps **run notes**; the
**build report** is written only when the person asks for it ("build report", "send me the report for iDecide",
a breakdown of what went wrong). Do not offer it, mention it or attach it otherwise.

**As you work, keep run notes** (one line each, at the moment it happens - not from memory at the end):
- every call the connector REFUSED: the tool, the message word for word (shortened to its point), what you changed
  to get it through;
- every time a tool was missing, a field was not accepted, or the connector behaved differently from
  `references/connector.md` or from a tool's own description;
- every instruction in this skill you could NOT follow in this app, and what you did instead;
- every instruction that was unclear, contradicted another, or that you had to guess at;
- every slide that needed more than one round of fixes, and why;
- every wait on `done: false` longer than a minute.

**When asked, write the report** under these headings, short and factual. It covers the WHOLE session from the
first message - the first build and every later pass - not only the last thing you did:

1. **Run** - the plugin's version if you can see it (its manifest), else "unknown"; the app and the model you are, as far as you know; the date; build or
   edit; the presentation's title and id; slide count. Whether you could write files, read a clock, search the
   web, show a question card, and pass an attached file to the connector.
2. **Time** - total, then one line per stage with its time and number of connector calls (from the timing log).
   If you had no clock, the call counts alone.
3. **Connector** - the run notes on refusals, missing tools and differences, in order.
4. **Skill** - the run notes on instructions you could not follow, or found unclear; which reference files you
   opened and read IN FULL, which you only skimmed, and which you never opened, with the stage for each; whether
   the skill's instructions and the references were loaded for you or you had to open them; the "Design
   standard" block as you wrote it at the design gate; anything you needed
   that no file told you.
5. **Design** - the build card as it stood at the FIRST preview and as it stands now; the ledger in a few lines
   (families, axes, fields used); slides that needed more than one fix round; anything the person had to ask for
   that this skill says to do unasked, and why it was not done the first time.
6. **Checks** - what you checked and what you did not.
7. **Suggestions** - what would have made this run better or faster, in the skill or in the connector.

Keep the client's content out of it beyond slide names: no narration text, no contact details, and never a
password, key or sign-in detail. Deliver it as a file named `myidecide-build-report.md` if your app can hand over
files, and otherwise as ONE fenced block in the conversation that the person can copy whole. It is what to send back to iDecide.
<!-- BUILD-REPORT:END -->

## References

- `references/connect.md` - adding, refreshing and de-duplicating the connector, step by step for each app.
- `references/connector.md` - how the connector behaves, as run: the one-call slide, every change's fields, what
  holds and what does not. Read before the first change.
- `references/intake.md`, `references/brand-research.md`, `references/test-brands.md` - the conversation before
  the build (the test brands only when the person asks for test data).
- `references/script-craft.md`, `references/deck-outline.md`, `references/viewer-words.md` - the script.
- `references/design-rules.md`, `references/scene-design.md`, `references/scene-craft.md`,
  `references/composition.md`, `references/layout-library.md` - the design.
- `references/editing-rules.md` - editing.
