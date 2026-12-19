# About page: Focus Field guide

The Focus Field combines project examples, tools, practices, and interests in a
single chart, with a switch to a categorized list. **The final script in
`about.html` is the source of truth.** It builds the SVG, mobile cards, selector,
and list from the same `items` array and `GROUPS` configuration.

The chart uses a 1900 × 1550 SVG viewBox. Large, shaded Engineering, Design,
Management, and Off the Clock labels sit behind the map. Each tool subsection
has its own color; overlaps blend field colors, and interests use a varied warm
palette inside the right-hand ring. The chart uses small gradient bubbles with
thin, outside labels. Tool bubbles start in seeded, irregular clusters; the
settling pass clears labels before the slow float starts. Dragging temporarily
moves a bubble; on release, it eases back to its starting position. Motion stops
for reduced-motion preferences.

## Add a tool

Add a label to the matching `addToolGroup(...)` call near the top of the final
script in `about.html`:

```js
addToolGroup('ml-ai', ['TensorFlow', 'Keras', 'A new tool']);
```

Current group IDs and broad domains:

- `programming` — Engineering
- `ml-ai` — Engineering
- `data-cloud` — Engineering
- `design-creative` — Design
- `workflow-languages` — Management

A tool appears once in the map, selector, mobile cards, and list. Keep its name
consistent with the CV and work pages. If it already exists as a separate skill
bubble, remove that duplicate instead of adding another copy.

## Add a tool subsection

Add one configuration to `GROUPS` with a unique `id`, visible `name`, parent
`domain` (`E`, `D`, or `M`), heading center (`x`, `y`), heading baseline
(`headingY`), a reserved rectangle (`minX`, `maxX`, `minY`, `maxY`), and a small
`seed`. Then call `addToolGroup` using that ID and the subsection's labels. The
seed creates a repeatable loose scatter inside the reserved rectangle; it keeps
adjacent clusters from forming matching rows. Bubble size follows the visible
name, and the settling pass separates the labels. Keep each rectangle clear of
other groups and work examples. The list, phone cards, and selector are built
from `GROUPS` automatically.

## Add a work example or practice

Use the `addWork(...)` helper in the same script:

```js
addWork('kinetic-sculpture', 'ED', 'Engineering × Design',
    'Kinetic Sculpture', 565, 430, 'Optional short context');
```

- Give each bubble a unique `id`.
- `z` is `E`, `D`, `M`, `ED`, `EM`, `DM`, or `C` for a broad field, overlap,
  or work spanning all three.
- `group` is the short subsection heading used in the categorized list.
- `label` is always visible beside the bubble. `detail` is optional and appears
  in the native tooltip, selector, and text list.
- `x` and `y` are the bubble's initial center in the 1900 × 1550 viewBox. Keep it
  near the relevant work area. A dragged bubble eases back to this home position.
- `core: true` makes an all-three example slightly taller and gives it the
  three-domain gradient.

Work examples link to their field anchors using `ZDOM`. For a new overlap code,
add the corresponding link set and SVG gradient too.

## Add an Off the Clock bubble

Add an object to the hobby array in the same script:

```js
{ id: 'climbing', label: 'Climbing', group: 'Off the Clock', z: 'O',
  detail: 'A short personal note', links: ['M'], x: 1540, y: 650 },
```

- Keep hobby IDs unique and use only relevant `E`, `D`, and/or `M` values in
  `links`. An empty array is fine.
- The `x` and `y` values should start inside the Off the Clock ring at roughly
  `(1645, 760)`, radius `235`. The physics leaves labels room; avoid placing a
  long label on top of the heading or outside the ring.
- Details are optional. The visible bubble name should be concise; longer context
  goes in `detail`.
- If the collection grows beyond the ring, expand the chart `viewBox`, ring,
  and field together. The list and mobile cards update from the same data.

## Remove repeated items

Before adding a bubble, check its label and concept against the tool groups,
work examples, and interests. A tool and the professional practice that uses it
can both appear when they describe different things (for example, After Effects
and Motion Design). Keep one bubble when the wording refers to the same thing.
The map and List views are alternate views of the same data, not separate copies.

## Add a broad domain

A new broad domain needs coordinated changes to both presentation and grouping:

1. Add dark and light theme colors to `:root` and `body.light-mode`.
2. Add the name and color key to `domainNames`, `dcol`, and `FIELD`.
3. Add its field circle, heading, legend entry, overlap gradients, and `ZDOM`
   relationships.
4. Add its visual color treatment in `itemColor` and the bubble drawing code.
5. Include it in the `renderTextAlternatives()` domain iteration and selector
   grouping; style the phone and list cards.
6. Add at least one `GROUPS` subsection or work-example group for it.
7. Review label spacing, ring positions, both themes, and reduced-motion behavior.

## Interaction and accessibility checks

- Map/List controls are native buttons with `aria-pressed` state.
- A native select lists all tools, work examples, and hobbies for keyboard
  selection and highlighting. Keep it generated from the same `items` data.
- The SVG has a short accessible name; List view provides the complete readable
  alternative. Color and movement are not the only ways to identify an item.
- Check drag, hover, selection, clearing, long labels, phone cards, light and
  dark themes, and `prefers-reduced-motion` after substantial edits.
