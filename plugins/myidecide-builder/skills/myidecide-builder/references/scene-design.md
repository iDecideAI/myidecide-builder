# Designing a slide - the scene

> **Carried over from the released skill.** Everything about WHAT to build holds. Where this text names
> `window.aiagent`, `api.*`, the engine, blocks, the tab, the save model, a reload or REST, that was the browser
> route's mechanics: the same job is done with the connector, as `connector.md` describes. Sizes in px are on the
> 1558x720 canvas; the connector takes boxes in % (x% = px / 15.58, y% = px / 7.2) and font sizes in the same px.

## Designing a slide — the scene

You are the designer. For every slide, before you draw anything, decide the
**scene** - what `references/scene-craft.md` says a slide of its kind holds,
drawn with the connector's changes (`references/connector.md`):

- **the stage** — the field (light or dark), the background (a tinted and
  scrimmed stock clip, a still, a solid, a gradient), the tint that keeps
  footage alive under white type (0.4–0.65; 0.7+ turns it into texture);
- **the column** — where the copy sits (a 45–60% column on a split, 60–70%
  centred), stacked eyebrow → headline → support → list → buttons, spaced by
  measured heights;
- **the elements, back to front** — text by role (hero · headline · longline ·
  subhead · body · eyebrow · fine · numeral · stat · button) with its weight,
  line-height, letter-spacing, deliberate breaks and two-tone runs; rects,
  ellipses and lines (plates, rules, strikes, discs, rings, bars, swatches);
  media panels with their own clip and a stroke; icons; the logo; buttons
  (pill · ghost · rect · card · text · circle); the `repeat` — one designed
  cell of loose parts stamped per item (rows, cards, tiles, bar rows, keys,
  figure rows — laid out by `flow`: down, across or grid), each cell one
  unit and one click target when its item is wired; the canned lists and
  native data graphics as shortcuts; the sender block on a terminal CTA;
- **a family name** for the composition — variety is judged on it.

Then draw it with the API: page colour and footage for the stage, one text
block per string, rects and ellipses through `engine.block.create` +
`appendChild`, media through the api, icons and the logo through
`insertUploadedImage`, every part marked into its group. `references/composition.md`
is the binding design system (type roles sized by content length, colour
roles, footage rules, the interactive units, the rhythm rules across a long
deck, the polish checklist) and the element contract the drawing must obey.

**Some contract keys are instructions to the Extension's renderer; to you
they describe a RESULT you produce yourself (2.1.5).** The contract is one
vocabulary for two drawing methods — the Extension resolves these keys after
measuring, you resolve them as you draw:

| the key | what it means when YOU draw |
|---|---|
| `fit` on a button | measure the label (`setWidthMode('Auto')`, read `getFrameWidth`, put the mode and width back) and size the plate to ink + icon + equal padding |
| `under` / `pin` / `match:"ink"` | place the rule, cap or underline AFTER the block it marks has been measured, from that block's real bottom / top-left / ink width — never from the y you computed for it |
| a button's WIDTH | measure the label and give the plate icon + gap + label + equal padding; a set of buttons takes the widest member's width, all of them; a full-bleed row keeps its column's width |
| `align` on a button (+ `iconSide` at the other end) | put the label on that padding edge; with the icon opposite, split them — label one edge, chevron the other. Say nothing and the content is centred while it fills the plate, leading-edge once the plate is much wider than it |
| `skip:"last"` on a repeat part | stamp that part on every cell but the last (a divider between rows, not a rule hanging off the bottom of the list) |
| `stacks` | flow the column on the heights you measured, not the ones you estimated |

Everything else in the contract — roles, colours, geometry, motion — is drawn
literally.

**A slide is layered (binding, after the first live 2.0 build, 2026-09-16).**
The Extension's first template-free deck drew a headline over darkened
footage thirty times and the client said it looked nothing like the
hand-designed decks. Every content slide carries at least: the stage · an
eyebrow or an accent rule · the headline · ONE substance element (cards on
stroked plates with icons in tinted wells, rows with wells, a dot grid, an
animated bar chart, photo tiles with captions, a pull-quote with its
attribution) · ONE detail that says designed, drawn from the deck's own
design language (below). Six to twelve elements is the normal range; a
two-element slide is for a section intro or a closing line, at most four per
deck. Menus and questions carry a real headline above their buttons — no
eyebrow (2026-10-21); a CTA its headline, support line, buttons, sender block and footage
or a panel. Buttons are 68–84px tall on hairline-stroked glass plates with a
40px icon; framed panels get 24px corners; the real logo sits only on the
slides the plan gives it (cover, menus, closing slides, and where the design calls for it) and large, centred, on the reveal —
never smaller than 75px on its short side (Bren 2026-10-21: a 40px mark does
not read on a phone; only a long side that would overflow its room lets the
short side give), and in the drawing that suits what sits under it: the dark
drawing on a light plate or field, the light one on a dark field or footage.
Fetch BOTH tones from the brand's source when it offers them (Brandfetch
names a logo's theme); recolour a lone drawing for its missing tone.
Never size text below its role's band to make room — widen the box, shorten
the words or move the neighbour.

**Compose from parts (binding, after the anatomy of the exemplar slides,
2026-09-16).** The thirteen slides the client named as the standard are
14–38 blocks each and none is a canned composite: two or three weights of the
body face on one slide (Regular subheads, Medium row labels, Bold eyebrows,
SemiBold captions), spaced caps, headlines with deliberate breaks at
line-height 0.82–0.95, the accent wherever it means something, substance
built as a `repeat` of designed cells or a native graphic, one detail that
says designed, a solid primary and a ghost secondary button, columns of
different widths placed on purpose, and fields alternated — footage under
the field tint with a scrim, footage under the brand colour at 0.85+, a
framed clip, a clean solid field with no footage at all. Never let a
template-era rule (accent once, one figure per slide, footage on every
slide, 40–60% air) talk you out of it.

**The deck's own design language — craft, not a kit (binding, 2.1.1).**
What the exemplars teach is how to BUILD; their motifs (a vertical accent
rule, numbered rows, a struck price, stacked rings, a two-tone wordmark, a
colour key) belonged to those brands. Two Extension builds that reused them
deck-wide read as one template again, and the client asked that each deck
choose its own elements for its own needs. So before the first slide,
decide this deck's language and write it into the plan's theme as
`language`: the brand's WORLD in one line (its materials, marks, shapes),
FOUR to SIX devices invented from that world — each with how it is built
from the primitives and what it is for — the two or three FIELDS the deck
alternates, its TYPE habits, and its MOTION (two or three entrance kinds and
what each is for). Compose every slide's detail from those devices.
`references/layout-library.md` records layouts from OTHER brands' decks:
read them for the mechanics, never copy their look. Keep a tally as
you build: a signature detail appears on at most two slides unless the
language names it (and then never on neighbours, on no more than a third of
the deck); a habit — a framed clip, a light field, a divider, one headline
entrance — stays under a quarter to a third of the deck.

**The layouts the hand-built decks shift between (binding, 2.2.3).** The
client's two demo decks (302 and 311, 46 slides) were measured block by
block. What makes them read as designed is STRUCTURE, not type: no two
neighbouring slides share a layout family, a third of them give the right
half to one FEATURE OBJECT, and the stage is often not a rectangle.
`references/layout-library.md` carries the families with
their numbers — copy-left · unit-right at ≈46:54 (rows 650-670 wide, pitch
100-172); copy-left NARROW · grid-right WIDE at 32-40 : 60-68 (3×2 cards
290×200, photo tiles 270×280 with a label pill, four tall tiles 209×608 with
a label band, the 1-3-1 grid: one wide tile, three small, one wide pill);
panel-left · copy + unit right (a 640-700 video panel with a 200px stat);
a photo column that bleeds (0→700 or 840→1558) with a 240-320 fade into the
field; a centred axis (a row of three centred on 779: circle buttons,
two-line pills, a timeline, three type columns); one wide column (a header
row with a LIVE pill or a Back pill at the far right, then three cards at
pitch 472-481 or four tiles at pitch 358, hbars, a 4-node timeline, KPI
cards + a chart); copy-left + a feature object right (a lottie 280-480 on
a disc 1.5× it, a circle photo in a ring, three filled discs at rising
opacity, a mega stat 120-200); a card on a photo. Write the deck's
`language.layouts` (the three or four families it alternates) and
`language.featureObject` (how THIS deck draws the object that owns a
slide's right half) before the first slide, and put a feature object, a
field-shaping shape (a 520 blob off a corner, a 2160×700 wave ellipse, a
panel-curve ellipse on a media edge, a 1000 glow, a photo fade) or a
composite object (a ticket with its stub and perforations, a phone, a
slider with its bubble, a chat window, hand-drawn columns, a counting dot
grid) on at least a third of the deck, never on two neighbours. When you
draw these yourself: a colour may carry its own alpha (`primaryDeep@0.96`)
so a gradient fades stop by stop (`stops` places them); a square media
panel with `radius:"max"` is a circle (the radius goes on its SHAPE, r =
half the side); a lottie may be drawn up to 520px; a shape or a panel may
cross the canvas edge on purpose (keep 8px of it on the canvas — the
Extension marks such a block `idecide/bleed` so its canvas guards leave
it); `rotate` is degrees about the box's top-left corner; a `repeat` with
`flow:"wrap"` sizes each cell to its own label (label x + ink + 28 pad,
16 apart, wrapping) — the pet-shop chips; a `repeat` may sit inside a cell
(six 3×9 perforations 9 apart on every ticket, `count:6`, no tokens), and
joins the cell as one unit.

**Animation follows position (the edge rule).** Heroes rise on their
baseline; buttons grow; panels and rows slide in from the nearer edge — an
element on the right half enters from the right, on the left half from the
left; bars grow upward; everything else fades; slots arrive 0.18s apart
bottom-to-top, parts of one object 0.08s apart; the background never
animates. Every layer runs to the slide's end (narration + 0.25s tail).
Vary the text entrances by the deck language's motion note: no one headline
entrance on more than a quarter of the deck.

**Corners belong to the shape.** A rounded media panel or plate takes its
radius on its SHAPE (`engine.block.getShape(id)`, then
`shape/rect/cornerRadiusTL` / `TR` / `BL` / `BR` on that shape); written on the
graphic block itself the value is refused or ignored and the footage stays
square inside a rounded frame. A plate drawn on the same box as a framed
clip gets the same radius.

**Drawing a data graphic.** Bars: one rect per value on a shared baseline,
equal widths, heights in proportion to the largest, the value in a fine line
above each and its label below, entering with a grow-up animation staggered
left to right; a highlighted bar takes the accent. Dot grid: a 10×10 field
of small discs, `filled` of `total` in the accent and the rest in the muted
ink at low alpha, a caption under it. Ring: a stroked ellipse sized around
the measured numeral, the figure inside, the label under. A pie, donut, line
or gauge is an SVG you write and upload as an image the same way as the logo.
One graphic per slide; the figures are the client's.

**Rub Your Screen on the Logo Reveal** (when the person chose to build
intrigue first): a plain full-canvas rect named "Logo Reveal" on TOP, timed
exactly to the rub-prompt narration (0→D1, the one element with no tail),
carrying the four metadata keys and a blockAction record whose
`interactionData` is the same config; every reveal layer starts at D1; the
reveal narration plays at D1; the page runs D1 + D2 + 0.25s; `coverImageUrl` is
an upload-library r2 url (search a dark still with `searchStockImages`, import it
with `importStockImageBatch([{provider, id}])` and read its `meta.uri` — never a
provider url). The Builder renders the rub natively after a reload — the hand
and "Rub Your Screen" over the dark cover. The exact anatomy is in
the browser route's platform facts (not part of this package) ("Rub Your Screen").
