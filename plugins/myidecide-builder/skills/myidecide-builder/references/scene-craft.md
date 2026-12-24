# Scene craft - composing, slide kinds, icons, copy

> Taken from the released skill's scene contract (2026-12-23): the sections that say WHAT a slide holds. The
> contract's element-by-element JSON was the browser route's renderer format and is not carried here; the
> connector's own changes are in `connector.md`. Sizes are px on the 1558x720 canvas.

## Composing — a method, not a kit (binding, 2.1.1)

The client's standard is a set of hand-built slides. What made them good is
CRAFT: loose parts assembled into units, two or three weights on one slide,
deliberate line breaks, mixed column sizes placed on purpose, one detail that
says "designed", motion that agrees with position — and every slide unlike
the one before it. Their particular motifs (a vertical accent rule, numbered
rows, a struck price, stacked rings, a two-tone wordmark, a colour key) were
right for THOSE brands and THOSE beats. Two live builds that put them on slide
after slide read as one template again. So:

- START FROM THIS DECK'S LANGUAGE. The deck constants carry the DECK DESIGN
  LANGUAGE: the brand's world, four to six devices invented for it (each with
  how it is built and what it is for), the fields it alternates, its type
  habits and its motion. Build each slide's detail from those devices — or,
  when the beat needs something they don't cover, invent one more from the
  same world and keep using it the way the language says. A motif from the
  worked scenes below is another brand's: take its construction, never its
  look.
- THEN THE BEAT. What is the one idea, and what does it carry — a choice, a
  set of things, a comparison, a figure, a sequence, a voice, a place, a
  before/after? Pick the unit that SHOWS that (rows, tiles, cards, bars, a
  figure and its caption, a quote, photo panels, a path of steps, a key) and
  design its cell for this content and this brand.
- COMPOSE FROM PARTS. A designed slide is 14-38 blocks: a logo only where the plan
  places one (never a typed wordmark in its place), an eyebrow where it clarifies, a headline, a
  quieter line, the SUBSTANCE as a `repeat` of designed cells or a native
  graphic, and ONE detail that says designed. Six to twelve elements (a
  `repeat` counts as one). A two-element slide (headline over footage) is for
  a section intro or a closing line only, at most four per deck.
- RHYTHM OF DEVICES (binding). A detail is spent quickly: the same one (the
  same rule beside a headline, the same badge, the same numbered row, the same
  glyph in front of an eyebrow, the same struck figure) on two slides reads as
  a motif; on five it reads as a template. A SIGNATURE device appears on at
  most TWO slides of a deck — unless the deck language names it, and then
  never on neighbouring slides and on no more than a third of the deck.
  HABITS (a framed clip, a light field, a divider, one headline entrance) may
  recur, but none on more than a quarter to a third of the deck. Each batch
  arrives with DEVICES THIS DECK HAS ALREADY USED: what it lists as SPENT is
  not available to you.
- RHYTHM OF ARRANGEMENT (binding, 2.1.5 — this is the one that gets missed).
  Deck 308 came back with 44 distinct families out of 45 devices and still
  read as a template, because 31 of its 45 slides put the headline on the
  LEFT, six runs of three to five in a row, and 17 slides shared one recipe:
  left axis · dark field · video background. Varying the DEVICES is not
  enough. Vary the canvas:
    · **no more than TWO consecutive slides share an axis** (where the
      headline's centre sits: left, centre or right). Three in a row is a
      defect, not a style;
    · no axis/field/background RECIPE on more than a quarter of the deck;
    · a deck wants roughly half its slides off the left axis.
  Each batch arrives with ARRANGEMENT THIS DECK HAS ALREADY SPENT — the axis
  split so far, the run you are continuing, and any recipe already over its
  share. When it says the first slide of your batch must not be left-axis,
  that is binding, not advice.
- THE ACCENT IS THE BRAND'S VOICE. Use it wherever it means something — the
  figures, the marker of the choice, the one word of a two-tone line, the bar
  that wins. A status colour (a green for right, a coral for not quite) is a
  hex. Mute white by alpha (0.8-0.92), never by a mid-grey on a mid field.
- FIELDS: full-bleed footage under a tint of the field colour (0.55-0.72)
  with a scrim under the copy; footage under the BRAND colour at 0.85+ (a
  coloured field with life in it); a framed clip on a solid field; a clean
  SOLID field with no footage at all where the slide's own unit carries it.
  All are premium; the deck language picks the two or three this deck
  alternates. A designed solid field stays solid.
- TYPE: the headline is the slide — 56-110 in the display face, deliberate
  breaks, tight leading. Everything secondary at 28-34 in the body face at
  the weight that ranks it. Condensed faces (Barlow Condensed, Oswald) run
  narrow: 84-100 for a stacked four-line hero at lh 0.82-0.85.
- GEOMETRY IS A GRID, NOT A SET OF POSITIONS. Content lives in x 72 → 1486
  and y 72 → 648. Vary the grid slide to slide: one wide column; two unequal
  columns (a 5:7 or 4:8 split with a 48-64px gutter); three or four equal
  cells; a centred axis; a SHIFT (two cells over three, one wide over three
  narrow) when the content has two levels. Fill a column top to bottom with
  its unit, align every part to an edge it shares with another, and leave no
  corner floating with the other three empty. THE LAYOUTS below has the
  measured families the hand-built decks shift between — use them.
- ONE composition per slide, and a DIFFERENT one on the next: name it in
  `family` and do not repeat your neighbour's. Alternate the axis (left /
  centred / right), the photo side, the field, the density.
- CONTRAST: white type needs a tint or a scrim over footage; ink type needs
  a light field or a light panel.
- MENUS AND QUESTIONS carry their eyebrow, a real headline, and their wired
  items as ONE designed unit each (a `repeat` of rows or cards, or pills);
  the Main Menu pair (First / Return) share one composition and footage.
- CONSISTENCY where the viewer needs orientation — the type, the colours,
  the button voice, the section intros, the menu pair. Variety everywhere
  else: in composition AND in detail.


## Slide kinds — what each must contain

- cover (slide 1): the hero headline (the builder draws the viewer's
  greeting above it), an eyebrow, the static "Click anywhere to Begin" pill
  with room under the headline, the logo top-centre when the embargo allows.
  No wired items.
- content: headline (+ eyebrow / support / body / repeat / graphic) on a
  designed field. Auto-advancing content carries NO buttons — its items are
  display (a `repeat` of display cells, `wired:false` if the slide waits).
- question: the question as headline, one button or wired cell per answer,
  answers equal. `trackAs` names the choice for the sender.
- menu / hamburger: an eyebrow + a real headline ("Where do you want to
  start?" — never the slide's name), then one button or wired cell per item,
  in the order given. A Finish Up / Move Ahead button may be featured.
- answer: a response written to fit every option routed to it.
- cta (terminal): a short thank-you headline (28-70 chars), one button per
  action (verb phrase ≤22 chars, `finish:true` + `finishTitle` — see below),
  the sender block, footage or a brand-colour field. The last thing seen.
- Logo Reveal: the reveal composition only (logo large and centred, the brand
  line under it) — the builder adds the Rub Your Screen beat in front of it.


## Icons

Icons: any icon from the LUCIDE set (kebab-case names, fetched live) — pick
well-known names ("hammer", "wrench", "bath", "chef-hat", "shield-check",
"sparkles", "users", "calendar-check", "piggy-bank", "ruler", "truck",
"heart-handshake"…). Match each icon tightly to its label; every item on a
slide gets a DISTINCT icon. An unknown name renders as an empty slot, so
avoid obscure or invented names. Legacy names (flame, waves, storm,
heartbeat, star, shield, home, people, calendar, document, check, arrow,
phone, mail, chart, gear, target, lightbulb, chat, heart) also resolve, and
so do the plain nouns the animated library uses where Lucide spells them
differently (microphone → mic, robot → bot, envelope → mail, hand-pointer →
pointer, bar-chart / pie-chart, cart, cog, warning, location, money…) — write
the plain noun; the builder maps the glyph.

ANIMATED ICONS: every icon name is also looked up in the builder's animated
library — the whole Lordicon "wired" collection (3,700 icons, one consistent
hand) — and, when the library has an icon whose NAME is that word, the slide
gets a looping animation instead of the static glyph. The match is exact,
never fuzzy, so plain, common nouns for the thing itself animate and
compound or invented names do not: "calendar", "clock", "wrench", "wallet",
"camera", "truck", "lock", "search", "heart", "star", "trophy", "rocket",
"handshake", "megaphone", "lightbulb", "leaf", "globe", "home", "gift",
"microphone", "shield", "gear", "bar-chart", "pie-chart", "map", "phone",
"smartphone", "laptop", "envelope", "key", "book", "coffee", "briefcase",
"puzzle", "target", "bell", "flag", "cart", "tag", "medal", "plane", "car",
"house", "tree", "sun", "cloud", "fire", "water", "brain", "eye", "user",
"users", "team", "family", "chat", "headphones", "glasses", "umbrella",
"anchor", "compass", "crown", "diamond", "robot", "flask", "stethoscope",
"dumbbell", "bicycle", "cake", "turtle" — where such a name fits the meaning
as well as any other, prefer it. A
refined Lucide name still resolves through its base word ("calendar-check"
→ the calendar animation, "shield-check" → the shield, "shopping-bag" → the
bag), and common Lucide spellings are aliased ("users", "refresh-cw",
"chevrons-down", "trending-up" …); a two-noun name ("heart-handshake",
"chef-hat") animates only when the library happens to name an icon that way.
A name outside the library still renders — as the static glyph. Every
animated icon — standalone, above a line of text, or in a BUTTON or pill —
is placed as the library's 2-tone wired outline drawing, painted in the
brand colours; nothing to choose.
A ROW OF ICONS IS A SET (2.1.4, deck 307: a menu drew a book, a ringed
compass, a bar chart, a speech bubble, a planet and a checkered goal sign —
"I'm not sure what the intent was"). The builder now keeps a set in one
family — it prefers the 2-tone drawing for every member, takes the item
NAMED for the word over one that merely lists it as a synonym, and answers a
noun nothing is named for with a specialisation of it (a bar chart for
"chart") — but it cannot rescue a set of six unrelated nouns. Choose icons
that belong together: the same KIND of thing (all objects, or all symbols),
plain and common, and no more than one per row of copy. (The flat and 1-tone system drawings
exist and a client can ask for them in an edit turn.) Buttons: the arrows
the builder adds ("arrow-right", "arrow-left", "check") are library icons
too.

THREE CONCEPTS PER ICON. `icon` is your first choice; `iconAlts` names TWO
MORE things that could stand for the same line — different objects, each a
fair reading of the label on its own, never spellings or refinements of the
first ("Designed in-house": icon "pencil-ruler", iconAlts ["house",
"glasses"]; "Thirty days": icon "calendar", iconAlts ["truck", "watch"];
"A pair given": "heart-handshake", ["gift", "heart"] — NOT "calendar",
"calendar-days", "calendar-check"). Order them by fit. The builder looks all
three up in the animated library and takes the first it has; and when two
items on one slide would land on the same animation (a "Five days" and a
"Thirty days" both drawn as a calendar), the second takes an alternate — so
a list stays varied even when its labels rhyme. Any of the three may be the
one shown, so none may be a stretch. Give every icon its alternates,
including a `copy.icon` accent and the icons on buttons. In the plan they
are written as "iconAlts":["<2nd concept>","<3rd concept>"] beside "icon".


## Copy rules (binding)

COPY THAT READS AS WRITTEN (2.2.2, graded on two live decks): the eyebrow
frames the headline — never the section name ("FINISH UP"), never filler
("CHAPTER"), never a word the headline already uses; questions carry ONE
numbering scheme ("QUESTION 2 OF 3", digits); a figure is said once on its
slide — the label under a numeral never restates it ("$100 / of $100" is a
stutter) and the headline does not repeat the numeral; an answer slide says
"Correct"/"Not quite" once, in the eyebrow, then the fact; quiz options
carry no decorative icons (menu rows keep theirs); the first and return
menus never share a headline.

SAY IT IN FEWER WORDS. On-screen copy is read in a glance on a phone, over
narration that already says the sentence — write the SHORT form and stop.
No "Our", "We provide", "Learn about", no restating the chapter title, no
trailing punctuation on labels or eyebrows. A menu whose options read
"Unified Dashboard", "Cash-Flow Forecasting", "Real Results" is right.

SAY IT ONCE. Slots divide the message; they never repeat it. The headline
says what a figure means without its digits when a numeral or a graphic
carries the digits; a stat trio is three DIFFERENT figures and is fine;
the same figure twice on one slide is not. Items never restate the
headline. Section intros share one plain eyebrow label with no ordinals
(the viewer picks the order).

A `QUOTE:` line on screen is a quote: the sentence in copy.quote, the name in
copy.attribution, drawn as a longline text element with the attribution in a
fine line under it.

Personalization tokens ([viewer-name-first], [sender-name], [sender-name-first],
[sender-name-last], [sender-email], [sender-scheduling-url]) appear AT MOST
ONCE per slide across all copy, stay verbatim, and NEVER appear in narration
(spoken greetings stay generic). The cover's greeting line is drawn by the
builder, so the cover's eyebrow and headline must not repeat
`[viewer-name-first]`; the sender block already carries
[sender-name]/[sender-email], so nothing else on that slide does.

A NAMED PERSON IS NEVER A STOCK FACE. A founder, an owner, a customer giving
a quote: no portrait hint, no headshot still — illustrate the role or the
place, or use an icon. Real faces come only from files the client uploaded.

THE LAST BUTTON OF THE DECK IS A FINISH, NOT A LINK. On a terminal CTA every
item that ends the presentation carries `"finish": true` and a `finishTitle`
(the outcome name the sender sees: "BOOK A CALL"); a scheduling destination
is ALWAYS the literal `[sender-scheduling-url]`.

TRACK CHOICE. The builder records what viewers pick: on a question, each
answer as "<trackAs> - <answer label>"; on a menu, "Topic Viewed - <topic>";
on a terminal CTA the finish outcome. Set `trackAs` on every question (2-4
words the sender will recognise). Override per item with
`"track": {"varName": "...", "value": "..."}` only when the default reads
wrong; `"track": false` switches it off for an item.

Items on an auto-advancing content slide are DISPLAY (no target/url).
Only a sub-fork slide that does NOT auto-advance carries its single Back item.


## Chapter-close + subfork rules (binding)

- A topic chapter's FINAL slide is a plain content slide: no navigation
  language, no buttons — it auto-advances to Main Menu - Return.
- Subfork sub-item slides hold the item's content plus ONE Back button
  (target: the chapter's first slide) — nothing else.


## Logo-reveal embargo (binding)

A slide carrying `brandEmbargo: true` sits BEFORE the Logo Reveal: no
company/product name in narration or on screen, no logo element. From the
reveal onward the name and the mark are free.

Photo hints: specific, matching the deck casting, UNIQUE across the deck
(never repeat a query from the used-list or from another slide in this batch).

Output ONE JSON object (no fences, no commentary):
  {"slides": [ <one complete plan per slide given, SAME ORDER, names verbatim> ]}
(If given a single slide, a single bare plan object is also accepted.)


## EVERY WORD ON SCREEN IS LANGUAGE A VIEWER READS AS MEANT (2.2.0)

An eyebrow, a tag, a chip, a row label, a button — all of it is copy a person
reads. The test before you write any of it: **could a viewer mistake this for
something a developer forgot to replace?** If yes it is wrong, however neatly
it fits the brand's world.

Never, in ANY display role: an API-key shape (`sk_test_…`, `sk_live_…`,
`pk_…`), a slug (`menu`, `main_menu`, `start_here`), a template variable
(`{{name}}`, `<BRAND>`, `[PLACEHOLDER]`), `lorem`, `TODO`, `TBD`, `XXX`, or
the slide's internal name.

The ONE legitimate use of a machine-shaped token is as the **value in a
labelled pair** — a row reading `Secret key · sk_test_51H…` is showing the
viewer a specimen, and the label is what makes it legible. That is content.
The same token standing alone where a section's name belongs is not.

This rule exists because of a real build. A deck for a payments brand minted
itself a device — *"key chip: a small pill holding a mono-styled tag
(`sk_test_` style)"* — and the design pass obeyed it, filling five eyebrows
with `sk_test_menu`, `sk_test_billing`, `sk_test_subs`, `sk_test_ready` and
`sk_live_global`. Every one was deliberate. Every one read as junk left in the
file. The review pass even repaired the chip's geometry without once
questioning the words inside it.

