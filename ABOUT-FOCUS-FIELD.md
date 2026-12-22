# About page: Focus Field guide

The Focus Field on `about.html` brings work examples, tools, practices, and
interests together in one visual map with a grouped-list alternative. The final
script in `about.html` is the source of truth: its `items` array and `GROUPS`
configuration build the desktop map, phone cards, and list.

The SVG uses a 1900 × 1700 viewBox. Engineering, Design, and Management have
large, shaded fields beneath their editorial headings, plus a separate hub at
the center of each field. Every practice or overlap has a hub inside its bubble
cluster; bubbles fan around the hub and labels stay below their dots. Practice
hubs are positioned relative to their parent field. Work hubs use the weighted
midpoint of their linked fields, with a layout offset to keep neighboring
clusters distinct. Off the Clock interests fan toward the fields in their
`links`. Optional `weights` change layout position only; they do not imply
proficiency or alter which connection lines appear. If no weights are supplied,
linked fields count equally. Hover or keyboard focus traces the relationships.
Drag and release a bubble and it eases back home. The map shows categories and
relationships, not proficiency or an exact project stack. Motion stops for
reduced-motion settings.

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
`domain` (`E`, `D`, or `M`), an `offset` from that field's center, a `bounds`
rectangle around the subsection hub, and a small `seed`. For example:

```js
{
  id: 'creative-code', name: 'Creative Code', domain: 'D',
  palette: 'design-creative', offset: { x: -80, y: 180 },
  bounds: { left: -240, right: 250, top: -180, bottom: 220 }, seed: 3.2
}
```

Then call `addToolGroup` with that ID and the subsection's labels. The hub is
placed at the parent field center plus the offset; tool bubbles are spread
around it within the bounds. Keep those bounds clear of neighboring clusters.

The heading, hub, and soft color field are generated from `GROUPS`. Add a CSS
color variable for the new palette in both `:root` and `body.light-mode`, add its
key to `paletteVars`, and use that key in the group configuration. Its `domain`
connects the group hub to its broad-field hub; each tool connects to the group
hub. The static settling pass then separates bubbles and labels.

## Add a major field

A new broad field changes the chart's hierarchy. Update the related pieces
together:

1. Add a dark and light color in `:root` and `body.light-mode`; add the key to
   `dcol` and the field name to `domainNames`.
2. Add its glow geometry to the `addGlow(...)` field list. Keep the wash under
   the large editorial field name; the name's position and the field hub center
   are separate by design.
3. Add a broad heading with a unique hub ID and add its center to
   `DOMAIN_CENTERS`. Add the field key and hub ID to `domainHubIds` so group and
   interest lines can reach the centered hub.
4. Add at least one `GROUPS` entry using the new domain key. For a new work
   group, add entries to `WORK_HUB_IDS`, `WORK_HUB_PALETTES`, and
   `WORK_HUB_LAYOUT`; define its parent fields, optional relative weights, bubble
   spread, glow size, and layout offset there.
5. Add the field to `renderTextAlternatives()`, its phone/list card styles, and
   the map legend. Extend the overlap gradient definitions and `hexBlend()`
   where work spans the new field.
6. If interests relate to the field, add its key to their `links` arrays.
7. Check that the label glow, subdomain glows, connecting lines, both themes,
   mobile cards, and reduced-motion layout stay clear.

## Add a work example or practice

Use the `addWork(...)` helper in the same script. The helper places examples
around their group's hub, so it no longer takes fixed `x` and `y` coordinates:

```js
addWork('kinetic-sculpture', 'ED', 'Engineering × Design',
    'Kinetic Sculpture', 'Optional short context');
```

- Give the bubble a unique `id`.
- `z` is `E`, `D`, `M`, `ED`, `EM`, `DM`, or `C` for a field, an overlap, or work
  spanning all three.
- `group` is the visible subheading used in the list and the map's relationship
  hub. For a new group, add its ID to `WORK_HUB_IDS`, its color to
  `WORK_HUB_PALETTES`, and its fields and spread settings to `WORK_HUB_LAYOUT`.
  The hub then links to each named broad field.
- `label` is always visible below the bubble. `detail` is optional context shown
  in the accessible label, tooltip, phone cards, and list.
- `WORK_HUB_LAYOUT.domains` lists the linked parent fields (`E`, `D`, `M`).
  `weights` is optional; for example, `{ E: 2, D: 1 }` places a hub two-thirds
  toward Engineering and one-third toward Design. With no weights, fields count
  equally. These are visual placement weights, not measures of skill, effort,
  or project contribution. `offset` is an art-directed position adjustment.
- `core: true` gives an all-three example the three-field gradient.

The category hub expresses where an example is grouped; it does not claim that
every tool in that group was used on that project.

## Add an Off the Clock interest

Add an object to the interest array. Its home position is derived from the
linked fields, so don't add `x` or `y`:

```js
{ id: 'climbing', label: 'Climbing', palette: 'running',
  detail: 'A short personal note', links: ['E', 'M'],
  weights: { E: 2, M: 1 } },
```

- Keep IDs unique and use a palette defined in `paletteVars`.
- Keep the label short; use `detail` for a human note that gives the interest
  some personality.
- `links` may contain relevant broad fields (`E`, `D`, `M`). The bubble connects
  both to the Off the Clock hub and by a dotted line to each selected field.
- Optional `weights` shape the direction in which the bubble sits inside the
  Off the Clock ring. A value of `2` counts twice as much as `1` for placement;
  it does not remove any link or claim a measured relationship. Without weights,
  linked fields count equally.
- The Off the Clock hub is centered at `DOMAIN_CENTERS.O` (currently near
  `(1645, 760)`), inside the ring with radius `250`.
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
