# About page: Focus Field guide

The Focus Field on `about.html` brings work examples, tools, practices, and
interests together in one visual map with a grouped-list alternative. The final
script in `about.html` is the source of truth: its `items` array and `GROUPS`
configuration build the desktop map, phone cards, and list.

The SVG uses a 1900 × 1700 viewBox. Engineering, Design, and Management have
large, shaded fields centered beneath their headings. Each practice and
intersection has a softer color field of its own. Every bubble connects to a
small hub at its heading; those hubs connect to the broad field or fields they
belong to. Off the Clock interests connect to the professional fields listed in
their `links`. Hover or keyboard focus traces that path. Drag and release a
bubble and it eases back home. The map shows categories and relationships, not
proficiency or an exact project stack. Motion stops for reduced-motion settings.

## Add a tool

Add a label to the matching `addToolGroup(...)` call near the top of the final
script in `about.html`:

```js
addToolGroup('ml-ai', ['TensorFlow', 'Keras', 'A new tool']);
```

Current group IDs and their broad fields:

- `programming` — Engineering
- `ml-ai` — Engineering
- `data-cloud` — Engineering
- `design-creative` — Design
- `workflow-languages` — Management

The map, phone cards, and grouped list draw from the same entry. Check the other
groups before adding an item; avoid spelling variants or repeated bubbles.

## Add a tool subsection

Add a configuration to `GROUPS` with a unique `id`, visible `name`, parent
`domain` (`E`, `D`, or `M`), heading center (`x`, `y`), heading baseline
(`headingY`), reserved rectangle (`minX`, `maxX`, `minY`, `maxY`), and a small
`seed`. Then call `addToolGroup` with that ID and the subsection's labels.

The heading, hub, and soft color field are generated from `GROUPS`. Add a CSS
color variable for the new palette in both `:root` and `body.light-mode`, add its
key to `paletteVars`, and use that key in the group configuration. Its `domain`
connects the group hub to its broad-field hub; each tool connects to the group
hub. Keep its reserved rectangle clear of neighboring groups and work examples.
The static settling pass separates bubbles and labels.

## Add a major field

A new broad field changes the chart's hierarchy. Update the related pieces
together:

1. Add a dark and light color in `:root` and `body.light-mode`; add the key to
   `dcol` and the field name to `domainNames`.
2. Add its glow geometry to the `addGlow(...)` field list. Keep the glow center
   aligned with the broad heading's coordinates so the color sits beneath its
   name.
3. Add a broad heading with a unique hub ID. Add the field key and hub ID to
   `domainHubIds` so group and interest lines can reach it.
4. Add at least one `GROUPS` entry using the new domain key. New work groups need
   entries in `workHubIds` and `workHubDomains`; define the intended parent field
   or fields there.
5. Add the field to `renderTextAlternatives()`, its phone/list card styles, and
   the map legend. Extend the overlap gradient definitions and `hexBlend()`
   where work spans the new field.
6. If interests relate to the field, add its key to their `links` arrays.
7. Check that the label glow, subdomain glows, connecting lines, both themes,
   mobile cards, and reduced-motion layout stay clear.

## Add a work example or practice

Use the `addWork(...)` helper in the same script:

```js
addWork('kinetic-sculpture', 'ED', 'Engineering × Design',
    'Kinetic Sculpture', 565, 430, 'Optional short context');
```

- Give the bubble a unique `id`.
- `z` is `E`, `D`, `M`, `ED`, `EM`, `DM`, or `C` for a field, an overlap, or work
  spanning all three.
- `group` is the visible subheading used in the list and the map's relationship
  hub. For a new group, add its ID to `workHubIds`, add its broad-field links to
  `workHubDomains`, and call `heading(...)` with that same ID. The hub then links
  to each named broad field.
- `label` is always visible below the bubble. `detail` is optional context shown
  in the accessible label, tooltip, phone cards, and list.
- `x` and `y` are the bubble center in the 1900 × 1700 viewBox. They become its
  home position after the static layout settles.
- `core: true` gives an all-three example the three-field gradient.

The category hub expresses where an example is grouped; it does not claim that
every tool in that group was used on that project.

## Add an Off the Clock interest

Add an object to the interest array:

```js
{ id: 'climbing', label: 'Climbing', palette: 'running',
  detail: 'A short personal note', links: ['M'], x: 1540, y: 650 },
```

- Keep IDs unique and use a palette defined in `paletteVars`.
- Keep the label short; use `detail` for a human note that gives the interest
  some personality.
- `links` may contain relevant broad fields (`E`, `D`, `M`). The bubble connects
  both to the Off the Clock hub and by a dotted line to each selected field.
- Place the initial position inside the Off the Clock ring centered near
  `(1645, 760)`, radius `250`.
- If the group grows beyond its ring, expand the SVG viewBox, ring, field, and
  chart proportions together.

## Avoid duplicates

Check an item's label and meaning against the tool groups, work examples, and
interests before adding it. A tool and a practice can both appear when they mean
different things (for example, After Effects and Motion Design). Keep one bubble
when two labels refer to the same skill or experience. The visual, phone cards,
and grouped list are alternative views of the same data.

## Interaction and accessibility

- `Visual` and `Grouped list` are native buttons with `aria-pressed` state.
- Map bubbles are keyboard-focusable and expose their names and context. Focus
  or hover highlights one bubble and its connection; Escape clears keyboard
  focus. Pointer or touch drag moves a bubble, and release starts its return.
- The SVG has a title and description. Phone cards and the grouped list expose
  every item without requiring hover or color recognition.
- Keep label text below its dot and allow the static settling pass to resolve
  collisions. If the chart shape changes, check desktop and phone layouts, both
  themes, keyboard focus, pointer/touch drag, and reduced-motion behavior.
