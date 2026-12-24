# Research the brand before you design

> **Carried over from the released skill.** Everything about WHAT to build holds. Where this text names
> `window.aiagent`, `api.*`, the engine, blocks, the tab, the save model, a reload or REST, that was the browser
> route's mechanics: the same job is done with the connector, as `connector.md` describes. Sizes in px are on the
> 1558x720 canvas; the connector takes boxes in % (x% = px / 15.58, y% = px / 7.2) and font sizes in the same px.

### 3d. Research the brand before you design

The Extension runs this step automatically between the questionnaire and the
outline; do the same, by hand, with your web tools. Three things come out of
it: the palette and type, the real logo, and the facts of record.

**The site.** Read the home page and one or two product/about pages: colours,
typefaces, proof, product names, prices. Facts come from here and from the
questionnaire — never invented (see the rules below).

**Spend the research on the script, not the palette (2.2.2).** Two live
builds spent their one search on "<brand> brand colors hex font" — a question
Brandfetch and the home page had already answered — and every figure in
their scripts came from the questionnaire. The palette costs one page; the
words need the pages behind it. So: after the home page, open the one or two
pages that hold the deck's substance — pricing/plans, about/story/founders,
proof (results, reviews, case studies, impact reports), the product or
service named in the intake — and search only for what the script needs and
the site did not say (a published statistic for a question slide, a customer
quote, an industry number, a founding date, a price). Then record what the
script leans on beside what the look rests on: `theme.brandEvidence` is the
selectors and declarations the palette came from; `theme.scriptEvidence` is
every figure, quote, date or claim the script states that came from the site
or a search, each with where it was read. A figure in the script that is in
neither the answers, the uploads nor `scriptEvidence` is a defect.

**Where the wordmark comes from when there is no logo (2.2.2).** The
Extension's renderers set the brand name as a typeset wordmark — the display
face, 30 px, spaced caps (0.16 tracking), ink or white for the field — in the
free corner of every content slide when the hunt below finds nothing. Do the
same: the hand-built demo decks (302/311) carry exactly that line on every
slide, and it is much of why they read as branded.

**The palette — who decides.** If the person gave colours or fonts in
`visual`, those win, full stop. If they gave none, look the brand up on
Brandfetch — `https://brandfetch.com/<domain>` (the site's domain) reads as a
page and lists the brand's colours, the fonts it uses and which logo files
exist — and **when it has a match, take its colours and fonts as the palette**
(still read the site to confirm they are current; a brand page that is
plainly stale loses to the live site). No match and nothing given → infer the
palette from the site and say in your report that it was inferred. Record
what you found and where it came from; a colour found on a brand page is
evidence the person can overrule in an edit turn.

**The logo — find the real mark.** When no logo file was attached, hunt for a
vector or a large PNG in this order, and stop at the first hit:

1. the client's own site — a `/brand`, `/press`, `/media-kit` or
   `/about/brand-guidelines` page, or the header mark (an inline SVG is often
   not returned by a summarising fetch; look for a linked `.svg`);
2. Brandfetch — the brand page above says which formats exist;
   `https://cdn.brandfetch.io/<domain>` (and `/w/512/h/512`) answers the brand
   icon openly;
3. Wikimedia Commons — search "<brand> logo svg wikimedia commons"; the FILE
   page is cache-only for a fetch, so compute the original's URL instead:
   `https://upload.wikimedia.org/wikipedia/commons/<h0>/<h0h1>/<File_Name>`
   where `h` is the md5 of the file name with spaces as underscores (parentheses
   raw, then percent-encode the URL);
4. worldvectorlogo — `https://cdn.worldvectorlogo.com/logos/<slug>.svg`
   (try `<slug>-1`, `<slug>-logo`, `<slug>-2`).

Prefer SVG; accept a PNG at least 1000 px wide; reject anything with a baked-in
plate unless it is the brand's own lock-up. Fetch the bytes **from the Builder
page** (a `fetch` in the page, then a `File`) — upload.wikimedia.org,
cdn.worldvectorlogo.com and cdn.brandfetch.io answer the page with CORS;
the brand's own site usually does not, and neither do logo.clearbit.com or
Google's favicon service. Small clients will often miss; check anyway, because
a hit replaces a typed wordmark with the real mark on every slide.

**The upload / reuse recipe (verified).** Recolour the SVG *text* before
upload — the mark's fill to `#ffffff` for dark fields and to the brand ink for
light fields — two uploads, no image editing. Then, once per drawing:

```js
const f = new File([svgText], 'brand-onDark.svg', { type: 'image/svg+xml' });
const id = await api.currentSlide.images.uploadAndInsertImage(f, 100, 100, 400, 80, 0, null); // all seven args; 0 = failed
const fill = engine.block.getFill(id);
const uri = engine.block.getString(fill, 'fill/image/imageFileURI')            // an r2 /images/<uuid>.svg url (SVG)
         || engine.block.getSourceSet(fill, 'fill/image/sourceSet')[0]?.uri;  // raster uploads carry a sourceSet instead
engine.block.destroy(id);
const rec = { id: uri, label: 'brand-onDark', meta: { uri, width: W, height: H, sourceSet: [] } };
// place it anywhere, any slide, after changeSlide:
await api.currentSlide.images.insertUploadedImage(rec, x, y, w, h, 0, null);
```

A response-shaped object carrying the r2 uri places everywhere (26 placements
on the brand test deck, all Ready after a reload); a bare URL string returns 0.
Contain fill mode; size from the SVG's aspect; pick the light or dark drawing
by the slide's field. `references/platform-facts.md` has the full entry.

**Where the logo goes** is the design's call — small at a consistent corner
on content slides, top-centre on the cover, large and centred on the Logo
Reveal — and the **embargo** always holds: on every slide before the Logo
Reveal (when the person chose to build intrigue first) there is no logo and no
brand name, on screen or in narration.

**Facts of record.** Only a household-name brand with an unambiguous public
record may carry well-established facts — founders, launch year, headquarters,
flagship products — where the story invites them. Everything else comes from
the client. Never user counts, revenue or results for anyone.
