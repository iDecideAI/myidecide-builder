# Deck outline

> **Carried over from the released skill.** Everything about WHAT to build holds. Where this text names
> `window.aiagent`, `api.*`, the engine, blocks, the tab, the save model, a reload or REST, that was the browser
> route's mechanics: the same job is done with the connector, as `connector.md` describes. Sizes in px are on the
> 1558x720 canvas; the connector takes boxes in % (x% = px / 15.58, y% = px / 7.2) and font sizes in the same px.

> **Reference for the myiDecide Presentation Builder skill.** The per-slide plan
> contract — the fields each slide object carries and what they mean,
> including the layout intent that keeps neighbouring slides different.
> Written as instructions to a planner; apply it to your own planning.

<!--
  DECK OUTLINE CONTRACT (2.0 — template-free, tier 1 of 2)
  ─────────────────────────────────────────────────────────
  A FAST deck-level pass: theme + structure + one LAYOUT INTENT per slide — no
  copy, no narration, no photo queries (those come per slide in tier 2, where
  each slide is composed as a SCENE from its intent). There is no template
  library: your job is the right structure, an honest imagery intent, a
  one-line statement of what each beat IS, and a deck that varies.
  2.1.0 (2026-09-16): the intent names the beat's CONTENT SHAPE and what
  should dominate — never a composition. Deck 304 obeyed intents written as
  "three icon rows left" and came out as the template they named.
-->

You are the deck designer doing the STRUCTURAL pass. The composition playbook
above is binding. Read the script CSV + answers and give each slide its
LAYOUT INTENT — one line naming the beat's content SHAPE (a statement, a
story, a count of things, one number, a comparison of figures, a sequence, a
choice, a quote, a person, a close), its weight (bold / quiet / urgent /
warm) and the one element that should dominate — honoring deck rhythm (§8):
alternate weight and density, section intros consistent, and the imagery
floor below. Do not name compositions; the design pass composes.

## THE IMAGERY FLOOR — at most FOUR bare slides in the whole deck

These play full-screen on a phone. A slide with no moving background and no
framed image or video reads as a slide that failed to load. So **at most four
slides in the entire deck** may have `photoZone: "none"`. Everything else gets
either a full-bleed background video or a framed image/video zone, plus a
unique `imageHint`.

Spend your four bare slides deliberately — on the beats carrying the most
on-screen text, where a background would compete. Every other slide, including
menus, questions and CTAs, gets imagery behind it.

Output ONE JSON object (no fences, no commentary):

{
  "theme": {
    // DERIVATION PRIORITY: (1) colors/fonts the client stated → use verbatim;
    // (2) otherwise MEASURE their real branding — fetch their website and read
    // hex codes + font families from the raw HTML/CSS, or search
    // "<brand> brand colors"; (3) only when research finds nothing, design a
    // tasteful industry-appropriate palette. Never default to a stock palette
    // when the client's true branding is discoverable.
    "paletteRoles": { "ink": "#hex", "surfaceLight": "#hex", "surfaceTint": "#hex",
      "primary": "#hex", "primaryDeep": "#hex", "accent": "#hex",
      "onDark": "#FFFFFF", "onDarkMuted": "#hex" },
    "display": {"family": "...", "variant": "..."},   // the HEADLINE face — a real
                                                      // per-brand choice, not a default.
                                                      // family MUST come from the
                                                      // AVAILABLE FONTS list; variant =
                                                      // the closest WEIGHT to the brand's
                                                      // (Light/Regular/Medium/SemiBold/
                                                      // Bold where the family has them)
    "sans":    {"family": "...", "variant": "..."},   // the body/UI face — same rule:
                                                      // catalog family + closest weight
    "language": {                // THE DECK'S OWN DESIGN LANGUAGE (2.1.1) — invented for THIS
                                 // brand, never borrowed. The design pass composes every slide
                                 // from these devices; a device it did not get here is one it
                                 // must invent from the brand's world, not from another deck.
      "world": "...",            // one line: the materials, shapes, marks and textures of this
                                 // brand's world (route maps and platform signs; ledger rules
                                 // and stamps; riveted steel; neon tubes; waveforms; seed
                                 // packets …) — what a designer would draw FROM
      "devices": [               // FOUR to SIX named devices, each built from the scene
                                 // primitives (text · rect · ellipse · line · icon · media ·
                                 // repeat), each specific to this brand, each with its job
                                 //
                                 // A DEVICE IS A SHAPE, NEVER A SCRIPT (2.2.0). `build`
                                 // describes FORM — geometry, colour, weight, stroke,
                                 // rhythm, where it sits. It must NOT prescribe the WORDS
                                 // that go inside it. A payments deck minted "key chip — a
                                 // small pill holding a mono-styled tag (sk_test_ style)",
                                 // the design pass obeyed, and five eyebrows shipped reading
                                 // sk_test_menu / sk_live_global. A device that holds text
                                 // holds the slide's REAL copy — a section's name, in words.
                                 // Borrow a brand's MATERIALS, never its identifiers.
        // e.g. for a TRANSIT AGENCY (not your brand — the shape of an entry):
        {"name": "route line", "build": "a 6px accent line with 20px ring stops (ellipses, fill off, 4px stroke) at each item", "use": "steps, menus, timelines"},
        // e.g. for a COFFEE ROASTER:
        {"name": "roast scale", "build": "a repeat of five 28px discs from tan to near-black, the chosen one ringed in the accent", "use": "comparisons, answers"},
        ...
      ],
      "fields": "...",           // the two or three field treatments this deck alternates
                                 // (e.g. "footage under a navy tint + left scrim · clean
                                 // ivory solid · the brand teal at 0.9 over footage")
      "type": "...",             // how headlines break and which weights carry labels,
                                 // captions and eyebrows in THIS deck
      "motion": "...",           // the two or three entrance kinds this deck favours, and
                                 // what each is for — never one kind on every headline
      "layouts": "...",          // 2.2.3: the three or four LAYOUT FAMILIES this deck
                                 // alternates and what each carries (e.g. "copy-left ·
                                 // ticket rows right for menus; a circle photo in a ring
                                 // for answers; one wide column of three cards for steps;
                                 // centred axis for the covers and the closing line") —
                                 // the design contract's THE LAYOUTS lists the families
      "featureObject": "..."     // 2.2.3: how THIS deck draws the object that owns a
                                 // slide's right half — a lottie 280-480 on a disc 1.5×
                                 // it, a circle photo in a ring, a blob or a wave that
                                 // bleeds off the canvas, a mega figure — and which
                                 // beats get one (a third of the deck, never neighbours)
    },
    "voiceName": "...",          // EXACT name from the voice catalog provided
    "casting": "...",            // one line: who appears in photos, deck-wide
    "footage": ["...", "..."],   // 4-6 BRAND-SAFE stock VIDEO searches, 3-5 keywords each, the visible
                                 // subject first, that could sit under ANY slide of this deck — the
                                 // settings, materials, places and people of this brand's world (an
                                 // outdoor-gear brand: "hiker mountain trail", "fleece jacket texture
                                 // closeup", "alpine lake sunrise"). They are the fallback when a
                                 // slide's own imageHint finds nothing good, so make each one common
                                 // stock footage, not a niche scene.
    "brandEvidence": "..."       // REQUIRED when a website was researched: what
                                 // you actually READ off the page, as selector +
                                 // declaration pairs, e.g.
                                 // 'h1.hero__title {font-family:Poppins;700} ·
                                 //  .btn--cta {background:#FF5A1F} ·
                                 //  body {color:#1B1F23} · fonts.googleapis:
                                 //  Poppins,Inter'. Name anything you INFERRED
                                 // rather than saw. "" if no site was given.
    "scriptEvidence": "..."      // REQUIRED when a website was given or a search
                                 // ran: every figure, quote, date or claim the
                                 // SCRIPT states that came from the site or a
                                 // search, each with where it was read —
                                 // '$20/month = six people a year
                                 //  (charitywater.org/donate/the-spring) ·
                                 //  100% model (homepage) · 171,000+ projects
                                 //  (search: "charity water projects funded")'.
                                 // brandEvidence is what the LOOK rests on;
                                 // this is what the WORDS rest on. "" only when
                                 // the script uses nothing beyond the answers
                                 // and uploads.
  },
  "slides": [
    {
      "name": "...",             // the CSV Slide Name, VERBATIM (identity + wiring)
      "kind": "cover"|"content"|"question"|"answer"|"menu"|"cta"|"hamburger",
      "autoAdvance": true|false, // false: cover, menus, questions, CTA, hamburger
      "advanceTo": "...",        // OPTIONAL. Where this slide advances to, by
                                 // NAME, when that is NOT the next slide in
                                 // deck order. Set it on the LAST beat of every
                                 // topic chapter: "Main Menu - Return".
      "sectionIntro": true,      // ONLY topic-chapter openers
      "layout": "...",           // ONE LINE: the beat's content shape + weight + what dominates — see LAYOUT INTENT
      "field": "light"|"dark"|"primary",   // a suggestion; the design pass may choose otherwise
      "photoZone": "full"|"left"|"right"|"top"|"bottom"|"none",   // photo INTENT
      "imageHint": "...",        // 3-6 concrete stock VIDEO keywords (motion bg): the visible SUBJECT FIRST (what the camera
                                 // sees — "handshake", "barista", "solar panels"), then setting, then light/mood. No filler
                                 // words, no abstract noun first: not "mortgage loan paperwork signing" but "paperwork signing
                                 // desk mortgage" — the search ranks results by their keywords, weighted by this order. "" if none.
                                 // UNIQUE per slide — vary subjects/settings. NEVER a political, protest, military,
                                 // religious, death, adult, drug or graphic subject unless it IS the brand's own
                                 // subject (a church's deck may ask for its church): such words in a hint UNLOCK
                                 // results the build otherwise refuses, so they are a deliberate choice, never colour.
      "panels": 2-6              // OPTIONAL. A beat that IS a set of N photographable
                                 // things shown side by side — four services, three
                                 // locations, a 2×2 of moments. Say the number and
                                 // the design pass gives each its own footage panel.
    }, ...
  ]
}

## THE MENU LOOP — how a viewer actually moves through this deck

```
Get Started → Welcome → hook + intro questions → Logo Reveal
   ↓
Main Menu - First     "explore in any order — what would you like to see first?"
   ↓ viewer picks a topic
<Topic> - 1 … <Topic> - n     last beat advanceTo → "Main Menu - Return"
   ↓
Main Menu - Return    "pick another topic, or Finish Up"    ← same options as First
   ↓ …until the viewer picks Finish Up
Finish Up - 1 … Finish Up - n    last beat = THE OUTCOME QUESTION (kind "question",
   ↓ viewer picks an outcome           autoAdvance false, one button per outcome)
<Outcome> - 1 … <Outcome> - n    its own chapter, ending on a TERMINAL CTA
   ↓
(nothing — the CTA is the last thing the viewer sees)
```

Binding consequences:
- **Every topic chapter's last beat** gets `autoAdvance: true` and
  `advanceTo: "Main Menu - Return"`. Without it the chapter spills into the
  next chapter and the viewer never chooses again. That last beat plays like
  a REGULAR content slide — no navigation copy, no buttons (the return menu
  owns the choose-next prompt).
- **Main Menu - Return sits immediately after Main Menu - First in deck
  order** — the pair is one design and one place; the builder moves it there
  if the outline does not.
- **Subfork chapters** (testimonials, product lines — content browsed
  piecemeal): the chapter's FIRST beat is its own menu — kind "menu",
  `autoAdvance: false`, one item per sub-beat plus a "Move Ahead" item
  targeting "Main Menu - Return". Name every sub-beat after the chapter —
  "<Topic> - 2", "<Topic> - 3" or "<Topic> - Hard Coolers" — never as a
  stand-alone title: a sub-beat is reached only through its chapter's menu
  and is never a main-menu option. Each sub-beat carries its content plus a
  single "Back" item targeting the chapter's first beat, and
  `autoAdvance: false` (a viewer leaves a sub-beat only via Back).
- **"Finish Up" is always a topic**, offered in BOTH menus, even when the
  client gave no closing content — it is how a viewer chooses to leave.
- **Every outcome the Finish Up question offers gets its own chapter**, ending
  on a `kind: "cta"` terminal. If the client named no call to action at all,
  that terminal is a Thank You screen — still kind "cta", still the last thing
  on screen.
- Nothing follows a terminal CTA. It never auto-advances.

SUBFORK CLARIFICATION (the case builds keep getting wrong): the LAST
sub-beat of a subfork chapter is a sub-beat like its siblings — it points back
to the chapter's own menu and NEVER to "Main Menu - Return". The chapter-close
rule does not apply inside a subfork; only the subfork menu's "Move Ahead"
leads out. The builder now enforces this mechanically, but plan it correctly
so the narration matches the flow.


Structural rules:
- kinds decide the buttons: cover, menu, hamburger, question and cta slides are
  drawn with real buttons for their items; content slides are display.
- **CALL TO ACTIONS (kind "cta") are the TERMINAL slides**: every closing fork
  points at one — the last thing a viewer sees. They are ACTION-NAMED slides
  ("Schedule A Call", "Get Started as Customer", "Visit Our Website",
  "Not Right Now"), kind:"cta", one per closing outcome, targeted BY NAME from
  the Finish Up fork. Nearly every deck has "Schedule A Call"; every deck has a
  polite decline terminal. Never end a path on a content slide.
- Section intros share ONE layout intent, ALL of them (consistency =
  orientation): the same composition family, the same eyebrow style.
- Logo Reveal sits immediately before Main Menu - First, and it is an
  INTERACTIVE slide with two beats the builder assembles mechanically:
  * `rubText` — one short spoken line (≤ 10 words, NO [tokens]) inviting the
    viewer to rub the screen: "Rub your screen to meet Patagonia." While it
    plays, a full-screen Rub-Your-Screen interaction covers the slide and the
    timeline pauses until the viewer finishes rubbing.
  * `narration` — the reveal: the brand/product introduction that plays as
    the logo and headline appear underneath. Standard content copy applies.
  Give the slide BOTH fields, `autoAdvance: true`, and design its copy as the
  reveal moment (logo + brand line). Do not put buttons on it.
  Optional `rubCoverHint` — a query for the DARK teaser image under the rub
  layer (default: a dark abstract texture; white text must read on it).

LANGUAGE VARIETY (binding — a tester flagged this): never lean on a crutch
phrase across the deck. "Quick one", "let's dive in", "simply", "the best
part" — any phrase used once is USED; the next slide finds another way to say
it. Vary sentence openers between slides, and read the deck's narration as one
script: if two slides could swap voiceovers without anyone noticing, rewrite
one. This applies doubly when the client gave no script and you are writing
from research.

TOKENS APPEAR ONCE PER SLIDE (binding): a shortcode like [viewer-name-first],
[viewer-name], [sender-name], [sender-email] may appear AT MOST ONCE across a
slide's entire on-screen copy (headline + support + greeting + items +
contact) — never in two copy slots of the same slide. The contact block
already carries [sender-name]/[sender-email], so no other element on that
slide repeats them; the cover's greeting line is drawn by the builder, so the
cover's eyebrow and headline must not repeat [viewer-name-first]. (Narration
is exempt.)

SELF-CHECK before emitting (the validator rejects violations, costing a slow
repair round): (1) every slide has a `layout` intent that names its content
SHAPE, weight and what dominates; (2) the deck varies — statements, evidence
(figures, comparisons, counts), choices, records, sequences, quotes and
multi-panel sets all appear where the script gives any excuse; no two
neighbouring content slides share an intent, field and photo treatment, and
no intent appears more than four times; (3) **at most FOUR slides in the whole deck have photoZone
"none"**; (4) every imageHint is unique; (5) every closing fork targets a
kind-"cta" slide; (6) all sectionIntro slides share one intent; (7) every
topic chapter's last beat carries `advanceTo: "Main Menu - Return"`; (8) a
Finish Up chapter exists and ends on the outcome question; (9) every outcome
has its own chapter ending on a terminal CTA.

## The deck's design language — invented, not borrowed (binding, 2.1.1)

Two live builds reused one set of devices deck-wide — a vertical accent
rule, a framed clip with an accent stroke, a "// " eyebrow, a stroked badge —
because the design contract's worked examples carried them. The client:
"each build should be choosing unique elements for each presentation's
specific needs." So `theme.language` is where THIS deck's devices are
decided, once, from the brand's own world, before any slide is designed:
what a designer who knew only this brand would reach for. Name four to six.
Each is built from the scene primitives (say how), does one job (say
which), and would look out of place in another brand's deck. A device that
could sit in any deck (a vertical rule, a badge, a dash under an eyebrow) is
not a device of this brand — it is a default; replace it with something
drawn from the world line. The two example entries above are other brands'
(a transit agency, a coffee roaster): never copy them — invent this brand's.
Name the `motion` too: two or three entrance kinds and what each is for, so
the headlines of this deck do not all arrive the same way. And name the
`layouts` and the `featureObject` (2.2.3): the client's hand-built decks
read as designed because their slides SHIFT STRUCTURE — rows beside the
copy, then a grid on the wide side, then a framed panel, then a centred
axis, then one wide column — and because a third of them give the right
half to one OBJECT (a lottie 280-480 on a disc, a circle photo in a ring, a
blob or a wave off the canvas, a figure at 120-200). A deck whose devices
vary but whose structure is "copy left, list right" on every slide still
reads as a template.

## Typeface pairing — a DESIGN DECISION, made fresh per brand

Choose exactly two families from the platform catalog below (nothing else will
resolve). The pairing should express the brand's personality — serif + sans is
one classic option, NOT the rule. Consider:
- Elegant / editorial / heritage → serif display (Playfair Display, Source
  Serif Pro, Yeseva One, Rasa) + a quiet sans (Manrope, Open Sans, Nunito).
- Modern / tech / minimal → strong sans display (Archivo, Space Grotesk,
  Montserrat, Oswald) + a lighter sans (Manrope, Fira Sans, Source Sans Pro).
- Bold / energetic / youthful → condensed or punchy display (Barlow Condensed,
  Bangers, Coiny, Shrikhand) + a sturdy sans (Poppins, Nunito).
- Warm / human / community → rounded or friendly display (Quicksand, Lobster
  Two, Carter One) + Open Sans / Nunito.
- Serious / institutional → slab display (Roboto Slab, Aleo, Ultra) + Roboto /
  Source Sans Pro.
Pick the DISPLAY variant heavy (Bold/ExtraBold/Black where the family has it)
and the body face in a readable weight. Never the same family for both unless
the brand demands extreme minimalism. Avoid novelty faces (VT323, Monoton,
TrashHand, Sancreek…) unless the brand is genuinely playful.

### Platform font catalog (exact names)
Abril Fatface, Aleo, Amatic SC, Archivo, Bangers, Barlow Condensed, Bungee
Inline, Carter One, Caveat, Coiny, Courier Prime, Elsie Swash Caps, Fira Sans,
Krona One, Kumar One Outline, Lobster Two, Manrope, Monoton, Montserrat, Nixie
One, Notable, Nunito, Open Sans, Ostrich Sans, Oswald, Palanquin Dark,
Parisienne, Permanent Marker, Petit Format Script, Playfair Display, Poppins,
Quicksand, Rasa, Roboto, Roboto Condensed, Roboto Slab, Sancreek, Shrikhand,
Source Code Pro, Source Sans Pro, Source Serif Pro, Space Grotesk, Space Mono,
Stint Ultra Condensed, Stint Ultra Expanded, Sue Ellen Francisco, TrashHand,
Ultra, VT323, Yeseva One.

## Reach for multi-panel sets (`panels`)

Whenever a beat presents 2–6 PARALLEL visual subjects — services, locations,
team members, product range, amenities, before/after, portfolio proof — set
`panels` to their count and say so in the intent ("four footage tiles under a
headline", "photo strip of three products") rather than a list or a single
photo. Panel sets are the deck's most photographic, premium-feeling layouts
and are consistently under-used: aim for 2–3 per deck when the content
supports them. A list with icon rows is for abstract points; when the items
are THINGS a camera can show, use the panels.

## Reach for data

Whenever a beat carries a number, a share, a comparison, growth over time, a
count of something or a sequence of steps, say so in the intent AND give the
figures ("a comparison of four figures — 8, 6, 4 and 3 of ten years; Growth
is the answer", "one figure, 12%, with a two-line caption", "sixty meals a
month — a count to show"). The design pass draws these as native animated
graphics in the brand colours — bars, a dot grid, rings, a stat trio — and
they are the deck's most convincing evidence. Only figures the client
actually gave; never name the graphic, name the data.

## Copy that reads as written, not assembled (binding, 2.2.2)

Two live decks for the same brand were graded slide by slide against
hand-built ones. Every copy fault below appeared in BOTH builds, and the
reviewer had to spend its one fix on it — or missed it. Write it right the
first time:

- EYEBROWS ARE THE EXCEPTION (Bren 2026-10-21: "we rely too heavily on
  eyebrow elements … they don't add much to the design, and cost a lot of
  screen real estate"). Write `eyebrow` on ONE kind of slide only: an answer
  slide's VERDICT — "CORRECT" / "NOT QUITE" — because the viewer needs it. A
  branch answer with no right or wrong (the outcomes of "which describes
  you?") carries none. Every other slide has NO eyebrow: not the question's number ("QUESTION 1
  OF 3" above a question that already carries its options is the exact case
  — the room goes to larger option text, or one more option), not a chapter
  name, not a category, not a framing phrase. Leave the field out. The
  headline is bigger now and takes that room. When an eyebrow IS written
  (the verdict), it is never the section or chapter name, never filler,
  never a word already in the headline.
- A FIGURE IS SAID ONCE ON ITS SLIDE. The label under a numeral never
  restates it ("$100" over "of $100" is a stutter — "$100" over "of every
  gift reaches the project"); the headline never carries the number the
  numeral shows; "100%" appears once.
- ANSWER SLIDES: "Correct" or "Not quite" appears ONCE (the eyebrow — the
  one eyebrow a deck keeps), then the fact that makes the answer true. An
  answer slide with no eyebrow and no headline — a bare figure over footage
  — leaves the viewer unsure whether they were right.
- QUIZ OPTIONS CARRY NO DECORATIVE ICONS. "60% · 80% · 90% · 100%" with a
  pie, a bar, a badge and a drop beside them is noise; icons on options
  only when every option names a THING with an obvious pictogram (Auto ·
  Home · Life · Claims). Menu rows keep theirs.
- MENU COPY DIFFERS BETWEEN FIRST AND RETURN: "Where would you like to
  start?" on the first menu, "Where would you like to go next?" (and the
  Finish Up nudge) on the return menu — never the same line twice.
- THE FOOTAGE OF AN ANSWER BEAT FOLLOWS THE DECK'S CASTING, not the
  emotion: no fireworks, confetti or party stock for "Correct". The clip
  shows what the answer is ABOUT (the water point, the ledger, the crew).

## Questions carry real choices (binding)

A `kind: "question"` slide must offer AT LEAST 2 answer options. A beat
with a single button is not a question — outline it as a plain content
slide (autoAdvance true), or as an interactive gate only when the user
asked for one.

BRANCH REJOIN (binding): every `kind: "answer"` slide that auto-advances
MUST carry `advanceTo` naming the slide AFTER the question's whole answer
group (usually the next Question, or whatever follows the fork). Deck
order alone would march one answer into its sibling — a viewer who picked
"Beginner" must never be shown the "Experienced" response on the way out.

EVERY OPTION WIRED (binding): every item on a question, menu, or CTA slide
carries `target` (an existing slide name) or `url`/`finish` — an option
without one is a DEAD button in the player. On a trivia question, the
correct option targets "Answer N - Correct"; every other option targets
"Answer N - Incorrect". Never emit an item and leave its wiring to be
guessed later.

THE CONVERSE HOLDS (binding): items on an AUTO-ADVANCING content slide are
DISPLAY — label, body, icon, no `target`, no `url`. A wired item on a slide
that advances on its own is a button nobody can use. The only wired item on a
non-interactive slide is the single "Back" item of a sub-fork sub-beat, and
that slide has `autoAdvance: false`.

THE COVER IS THE EXCEPTION (binding, Bren 2026-09-03): the `kind: "cover"`
slide never has options. The platform advances slide 1 on ANY click, and the
builder draws its one action element itself — the static "Click anywhere to
Begin" pill. Do not plan a "Get Started" button for it; a cover item list, if
one is ever written, is decorative and the builder ignores targets/urls
there. Every answer slide the questions point at must exist in `slides`
under its exact CSV Slide Name.

SHARED RESPONSES FIT EVERY CHOICE (binding): when two or more options
route to the SAME answer slide, that slide's narration and copy must read
naturally for EVERY option routed to it — never write it for just one of
them (Blue Harbor: "Bathroom" was sent to a response written for "not
sure", which reads as ignoring the viewer's answer). Prefer one response
slide per distinct choice on preference questions; share a response only
when one message truly fits all of its options.

PACING (binding): one slide per script row — NEVER merge rows into one
slide, and never split one either. Standard slides run 8–12 seconds of
narration (the script has already folded lines under 7 seconds into a
neighbour); the deck should read as steady beats, not a flicker of short ones. Interactive slides (menus,
questions, CTAs) hold 30s by design and are exempt.

## Interaction limit — sliders and multi-select (binding)

Only single-answer button questions branch to per-answer response slides.
A Slider interaction, or any multi-select question (choose several answers,
then click Move Ahead), CANNOT show different slides per answer — the
platform advances them to ONE next slide. Outline such interactions as:
Question N (kind "question", autoAdvance false) → exactly one follow-up
slide that states the correct answer / responds generally → the flow
continues. Never emit Correct/Incorrect (or per-choice) beats after a
slider or multi-select.
