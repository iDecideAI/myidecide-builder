# The myiDecide connector - what it does, as run

The tools' own descriptions are the live reference and the connector changes often: read them. This file is what
they do not say, from six full builds (2026-12-21 to -23) and a test pass on the connector as it stood on
2026-12-23 afternoon. Lines marked READ were not run here.

## The model

- A presentation is named by `id`, a slide by `slideUuid`, an element by `id`. Ids belong to their own slide.
- `change_slides` takes up to 30 slides and 60 changes a slide (it was 30 until 2026-12-24). Each slide entry is
  `{slideUuid, revision, settings, changes}`. It is all-or-nothing on a malformed call: nothing is changed and the
  message names every fault (up to ten), e.g. `slide 1, change 3: stability is 0 to 1`.
- **A misspelled or unknown field is refused, and the refusal lists the fields that change takes.** That list is
  the quickest way to learn a change's fields. Nothing is dropped silently any more.
- Changes on a slide run in the order given. The answer has one result per change (`ok`, the `id` of an added
  element, `note`), `problems` (overlap, duplicate), the slide's `seconds`, its new `revision`, and one picture.
- **`revision`:** a blank slide from `add_slide` is revision 0 and can be changed at once. The answer's `revision`
  is good for the next change to that slide - no `get_slide` between your own edits. Read a slide first only when
  someone else may have changed it or you need ids you did not keep.
- `done: false` means the slides are still recording or drawing: `get_changes` waits up to 25 s for them.
- Boxes and places are % of the slide (1558 x 720). Font sizes are px on that canvas; `scale` 1 is 64 px.

## One slide, one call

```json
{"slideUuid": "…", "revision": 0,
 "settings": {"name": "Our Company - 1", "notes": "…", "autoAdvance": true, "autoAdvanceTo": "<slideUuid>"},
 "changes": [
  {"do": "narration", "text": "…", "voice": "<id>", "stability": 0.5, "similarity": 0.75, "style": 0.15},
  {"do": "add", "kind": "video", "as": "bg", "stock": "pixabay:198987", "place": {"by": "area", "area": "full"}, "behind": true},
  {"do": "add", "kind": "shape", "as": "tint", "color": "#03152B", "opacity": 62, "place": {"by": "area", "area": "full"}},
  {"do": "add", "kind": "text", "as": "head", "text": "A plan you\ncan trust", "font": "Playfair Display",
   "color": "#FAF8F3", "scale": 1.5, "place": {"by": "spot", "x": 5.1, "y": 26}, "size": {"width": 48}},
  {"do": "animate", "id": "bg", "enter": "fade", "seconds": 2.6, "easing": "easeOutQuint"},
  {"do": "animate", "id": "tint", "enter": "none"},
  {"do": "animate", "id": "head", "enter": "slide", "direction": "right", "seconds": 1.2, "easing": "easeOutQuint"},
  {"do": "length", "afterNarration": 0.25},
  {"do": "transition", "intro": {"style": "liquid-2", "color": "#03152B"}, "outro": {"style": "matte-transition-1", "color": "#FAF8F3"}}
 ]}
```

- **`as`** names an added element for the rest of THAT call: later changes use the name as `id` / in `ids`. In a
  later call use the real id from the results (they come back in change order).
- **`settings`** on the slide entry takes `name`, `notes`, `autoAdvance`, `autoAdvanceTo`, `showMenuButton`,
  `muteMusic`, `loop`, `loopTo` and `menu` (the menu slide; in the slide entry since 2026-12-24).
- **`loop` / `loopTo`:** a looping slide plays again when it ends, its narration and sounds on the first pass
  only; `loopTo` (seconds) is where it plays again FROM, so entrances that happened before that moment are not
  replayed. Use it only where the plan or the person calls for a slide that keeps moving while it waits; the
  standard waiting slide is still `length {seconds: 30}`. (Accepted 2026-12-23; not watched in the player.)
- **`length`** sets how long the slide lasts: `{"afterNarration": 0.25}` for a slide that moves on,
  `{"seconds": 30}` for one that waits. Everything with no timing of its own runs to that end. It replaces the old
  per-element `timing end` pass. A slide can now be shorter than 5 s (a 13-word line made a 3.57 s slide).
- A 19-change slide (voice, footage, tint, scrim, type, rule, entrances, cue, length, both transitions) went in
  one call and answered `done: true` in about twelve seconds.

## The fields each change takes (from the connector's own refusals, 2026-12-23)

| Change | Fields |
|---|---|
| add text | text, calculation, place, size, like, font, color, scale, as |
| add button | text, link, place, size, like, color, textColor, fontSize, font, radius, as |
| add shape | color, shape, points, sides, opacity, radius, place, size, behind, as |
| add image / video | search, stock, upload, place, size, behind, as |
| add icon | search, icon, upload, color, place, size, as |
| add field / slider / embed | settings, place, size, start, as |
| add reveal | settings, place, size, as |
| narration | text, voice, upload, start, stability, similarity, style |
| length | seconds, afterNarration |
| timing | id, start, end, after |
| animate | id, enter, exit, seconds, easing, direction, reveal |
| sequence | ids, start, gap, enter, exit, seconds, easing, direction, reveal |
| cue | ids, say |
| transition | intro, outro |
| link | id, link (finishPresentation: type, outcome, sound, choice) |
| text | id, text, calculation (output, decimals, thousands, name) |
| textStyle | id, text, bold, italic, underline, weight, color, font, fontSize |
| textAlign | id, align, vertical |
| textBackground | id, on, color, opacity, padding, radius |
| list | id, style |
| font / size / case / spacing | id + font / fontSize, scale / case / lineHeight, letterSpacing |
| color / opacity / corners / outline | id + color / opacity / radius / color, width |
| shadow | id, on, color, opacity, x, y, blur |
| gradient | id, colors, degrees, opacities |
| background / recolor | color / from, color |
| box / move / resize / align / distribute | id, x, y, width, height / id, place, behind / id, size / id, ids, place / ids, direction, gap |
| rotate / flip / layer | id, degrees / id, horizontal, vertical / id, order, of |
| fit | id, fill, zoom, focus, turn |
| picture / video / icon | id, search, stock, upload (icon also: icon, color, lines) |
| playback / sound | id, volume, loop, from, to / id, upload, start, volume |
| duplicate / delete / hide / show | id (duplicate also: place, as) |
| settings | id, settings (an interactive element's own) |

`corners`, `timing` and `animate` are NOT fields of `add`: sending one refuses the whole call. Send them as their
own changes in the same call, by the `as` name.

## What was run and holds

**Voice.** `stability`, `similarity` and `style` are 0 to 1. The 10% speed-up and the silence trim are applied by
the platform to every take. `narration {upload}` uses an audio upload as it is. `get_slide` gives
`narrationSeconds` and `narrationWords`; `cue {ids, say}` lands elements on a spoken phrase (its note says to read
the slide for the time). A tone tag at the start of a line reaches the voice.

**Shapes.** `rect` (default), `ellipse`, `line`, `star` (`points`), `polygon` (`sides`), `arrow`, `triangle`,
`diamond`, `heart`, `cross`, `cloud`. `opacity` (5-100) and `radius` (0-50; 50 is a pill; rect and line only) go
on the `add`. A 0.6%-tall rule received an id and can be changed. A `gradient` with `opacities` on a shape makes
a scrim that fades (`[90, 0]`); with no id it paints the background. `shadow` works on shapes and pictures.

**Type.** `size.width` on an added text sets its box; `box` takes a height, which `textAlign vertical` (top,
middle, bottom) needs. `textStyle` with a `text` part restyles those words (colour, weight, underline, font,
fontSize); `text: ""` is the whole text. `list` (bullet, number, none). `textBackground` puts a padded, rounded
plate behind a text (a tag or chip in one element). `fontSize` goes to 400. A text with `like` copies another's
look.

**Pictures.** `add_upload` takes a picture as JPG or PNG of any size or shape (its own description, 2026-12-24:
"a logo is fine; a PNG keeps its transparency"), so a logo goes in as its PNG and is placed as an image. It
REFUSED an SVG on 2026-12-23 and still lists only JPG and PNG: convert an SVG to a PNG, or rebuild it as a
Lottie. `add_upload {url}` took JPG and PNG of every size tried (192 px portraits and 1200 px photos both went
in), video, audio and Lottie JSON. Uploads belong to ONE presentation. A vector logo goes in as a Lottie
(`add_upload {lottie}`, the JSON typed inline) and is placed as an icon. `corners` 50 on a picture or video makes
a circle or capsule; `outline` and `shadow` apply to it; `fit` sets fill, zoom, focus and turn.

**Buttons.** A button is a plate (shape) plus a label (text with `partOf`). The link lives on the plate; a linked
button is ONE element in `sequence` and `cue` - name the plate, never plate and label. `size` goes to the LABEL's
id. Add the button first, then lay an icon over it, then send the plate's `animate` and `cue`: the icon takes
the plate's entrance and start (RUN 2026-12-24: plate, icon and label all read `grow` 1.2 s, start 3.31 s, the
cue on icon and label). An icon added in a LATER call over a button that is already timed does not follow it
(same test: `fade` 0.6 s linear, no start, so it shows from 0 s while the plate arrives at 3.31 s): send that
icon its own `animate` and `cue` in the call that adds it, and read both starts back. After replacing a
button, check the slide for a leftover label from the old one (reported from a ChatGPT build: two label records
per plate) and delete it. An icon added before its button ends up under the plate. `outline` on a plate spreads to an icon
already on it - outline first, icon after. An icon's box is square on `add`; `box` afterwards.

**Links.**
- `{"type": "goToSlide", "slide": "<slideUuid>", "choice": {"name": "…", "value": "…"}}` - `choice` is Track Choice.
- `{"type": "openLink", "url": "[sender-scheduling-url]", "newTab": true}` - the shortcode is accepted.
- `{"type": "finishPresentation", "outcome": {"title", "notification", "then": {…}}, "choice": {…}}`. `then` takes
  `goToSlide`, `openLink` (the scheduling shortcode included) or `{"type": "noAction"}`, which CLEARS a follow-on.
- `{"type": "noAction"}` for a static pill.

**Interactive.** A slider's and a field's `settings` carry `label` (and a field's `name`): that label or name is
what `[Label]` and `{{[Label] * 12}}` read. A text with a calculation takes
`calculation {output: number|currency|percent, decimals, thousands, name}`; `name` lets later texts use the
result. Pictures do not draw interactive elements and show a calculation as its raw braces: that is the picture,
not the player. An embed or a Logo Reveal cannot sit on a slide with transitions.

**Slide 1** always waits for the viewer's click in review and when published, even if it was saved with
auto-advance on.

**Slides.** `add_slide {count}` makes up to 30 blanks in one call, each `autoAdvance: true` to "next",
`showMenuButton: true`. `position` puts new slides before an existing one. `duplicate_slide` copies content,
settings, notes and narration. `arrange_slides {removed: […]}` deletes slides; `order` reorders; `undo_edit` with
its `arrangementId` puts them back. There is still no delete for a presentation.

**Pictures of a slide.** The picture in a `change_slides` answer is ONE moment and on a slide with an intro it
can be the covered or empty start. `get_slide_picture at: "end"` is the finished frame; `at: "all"` gives start,
middle and end in one call. An animated library icon can show at an early frame of its own animation.

**Transitions.** 40 styles (`list_transitions`, with the seconds each runs at speed 1). `intro` may be
`{"fade": "#RRGGBB"}`. The answer says when the intro ends and the outro starts. A transition sits above what
existed when it was set: make it the last change.

**Placement.** `place by spot` x, y is the TOP-LEFT corner. An `area` keeps a margin; `full` is edge to edge.
`box` refuses x or y outside 0-100. An element added off the canvas is brought back on, with a note.

**Refusals worth knowing.** `pop` takes no `easing`. `sequence` needs 2-20 ids. A `link` change to a finish button
keeps the old follow-on unless `then` is sent (`noAction` to clear). On a DUPLICATED slide a button's label and
icon keep their old timing: set `length` again, or time them by id.

## READ, not run in the test pass

- `search_stock {searches: [... up to 10 ...]}` answers every search in one call (RUN 2026-12-24: two video
  searches, each with `kind: "video"`, `type: "film"`, `orientation: "horizontal"`, `minSeconds: 10`, `count: 3`,
  came back together). `type` keeps animation and illustration out before you rank (videos: film, animation, all;
  images: photo, illustration, vector, all); `minSeconds` keeps out clips shorter than the slide; several searches
  return up to 8 each. Each result has a `thumbnailUrl` that expires (look, do not save).
- `set_link_preview_image {uploadId}` (cropped to 1200 x 630 around its middle; answers with the cropped picture;
  live at the next publish), `list_music` / `set_music {trackId | uploadId}` (from slide 2 on, under the voice).
- `get_presentation` gives `hasUnpublishedChanges`.

`set_menu_button_color`, `showMenuButton`, `duplicate_slide`, picture uploads and `notes` were all used on a full
66-slide build (AIXCHANGE, 2026-12-23) and held.

## Still not possible

For any of these that the person wants done by hand, `get_editor_link` gives the presentation's address in the
Builder - a last resort, never a way to check or finish your own work.


- An icon INSIDE a button's plate (lay it over).
- Per-corner radii on a shape or picture; ring arcs, pies, line charts (draw bars, dots and rings from shapes).
- Grouping: move related elements by the same amount in one call.
- Deleting a presentation.

## A waiting slide with a button, as run (2026-12-24)

Syntax only - the styles, colours and words come from the plan, and no two slides share a call.

```json
{"slideUuid": "<uuid>", "revision": 0, "settings": {"name": "Plans - Question", "autoAdvance": false},
 "changes": [
  {"do": "narration", "text": "Here is one thing to look at first. When you are ready, compare plans."},
  {"do": "add", "kind": "button", "as": "topic", "text": "Compare plans", "fontSize": 40, "color": "#0878BE",
   "textColor": "#FFFFFF", "radius": 40, "place": {"by": "spot", "x": 30, "y": 60}, "size": {"width": 40, "height": 11},
   "link": {"type": "goToSlide", "slide": "<target uuid>", "choice": {"name": "Topic Viewed - Compare plans", "value": "Compare plans"}}},
  {"do": "add", "kind": "icon", "as": "sym", "search": "price tag", "color": "#FFFFFF",
   "place": {"by": "spot", "x": 31, "y": 60.5}, "size": {"width": 4.6, "height": 10}},
  {"do": "animate", "id": "topic", "enter": "grow", "seconds": 1.2, "easing": "easeOutQuint"},
  {"do": "cue", "ids": ["topic"], "say": "compare plans"},
  {"do": "length", "seconds": 30},
  {"do": "transition", "intro": {"fade": "#FFFFFF"}}
 ]}
```

The answer carried `transitions: {intro: {ends: 1.2, fade: "#FFFFFF"}}`, `get_slide` showed the same, and the
picture at `start` was plain white: an intro fade is native and can be checked. A ChatGPT build reported one
fade that answered ok with no intro in the read-back; that was not reproduced. If it happens, send the
transition change again by itself. Do not imitate a fade with a full-slide shape.

## Read on 2026-12-24 from the tool descriptions, not yet run

- A button's `outline` goes round its plate and its `shadow` falls from its plate; `delete` on a button's label
  takes the whole button; `box` cannot resize a button's label or plate separately.
- `link` types also include `toggleSelection` and `playVideo`.
- `cue` takes `say: "end"` (as the voice finishes) and answers `at` (seconds) when the narration has word times.
- `timing`: to end an element with the slide by hand, send the slide's `seconds` exactly as read, never rounded.
- `playback {id, volume, loop, from, to}` trims and loops a video.

## If the tools look older than this file

A ChatGPT build on 2026-12-23 reported "no batch creation or single-slide duplication" and timed layers by hand:
its app was holding a tool list from before `add_slide {count}`, `duplicate_slide` and `length` existed. When a
tool or field named here is missing, the app's copy of the connector is stale - have the person refresh or
reconnect it and start a new chat - rather than working around it.
