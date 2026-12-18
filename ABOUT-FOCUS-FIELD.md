# About page: Focus Field editing guide

The Focus Field is an interactive SVG in `about.html`. Its data lives in the
page's final `<script>` block. The canvas uses a `960 × 620` viewBox: Engineering,
Design, Management, and work spanning all three sit on the left; Off the Clock
sits on the right. The SVG uses a small physics simulation for spacing, with
fixed home positions for the Off the Clock bubbles.

For the page's other content, see the About section in `MANUAL.md`.

## Add a work skill

Add one object to the `NODES` array near the bottom of `about.html`:

```js
{ id: 'kinetic-sculpture', z: 'ED', label: 'Kinetic Sculpture' },
```

- Give every node a unique `id`.
- `z` chooses its current work region: `E`, `D`, `M`, `ED`, `EM`, `DM`, or `C`.
- `C` is for work spanning all three domains; add `core: 1` to make that node larger.
- Keep the label short enough to sit under a dot.
- Add the matching skill to the relevant `.vc-*` card in `.venn-cards`; those
  cards replace the diagram at widths up to 900px.

The physics moves work nodes around their `ZONE` anchor. If a region gets crowded,
shorten labels, adjust its anchor, or split skills into the correct overlap region.

## Add an Off the Clock bubble

Add a node to the Off the Clock group in `NODES`:

```js
{
    id: 'climbing',
    z: 'O',
    label: 'Climbing',
    detail: 'What the visitor sees on hover',
    links: ['E', 'M'],
    home: { x: 777, y: 286 },
},
```

- `z: 'O'` places the node in the Off the Clock field.
- `links` names the work domains that the hobby relates to. It controls the
  connecting lines and the bubble color: one link uses that domain's color, two
  links use its blend, and three links use the Engineering/Design/Management blend.
  Only add links that make sense for the person; an empty list is valid.
- `home` is the bubble's target point in SVG coordinates. Place it in an open
  slot inside the right hand ring. The current 3 × 3 layout uses x positions
  `777`, `847`, `917` and y positions `286`, `335`, `384`.
- `detail` is optional hover text. Keep the visible `label` brief.
- Add a corresponding `.bubble.mini` to `.offclock-mobile` so smaller screens get the
  longer description. Keep the chart node and smaller-screen list in sync.

The Off the Clock ring is centered at `(847, 335)` with radius `108`. If you add
more than nine nodes, redesign the grid and ring together; do not just append
another node to the current coordinates. The small orbit animation is shared by
all nodes, staggered automatically, and disabled for users who request reduced
motion.

## Add a new work domain

A new work domain touches several places. Adding a node by itself will not add a
new field or a working color blend. Update these pieces together:

1. **Colors:** add `--vX` in the page's `:root` and `body.light-mode` rules, then
   add `X` to `dcol` in the script. Check that the light and dark colors remain
   distinguishable from the existing domains.
2. **Field:** add its center to `FIELD`; add `X` to the radial-gradient setup and
   the field-circle drawing loop. Set an appropriate field radius.
3. **Work region:** add a node anchor to `ZONE` and its default link list to
   `ZDOM`. Add `X` to the `z` documentation and the skill-node color handling.
4. **Blends:** add each overlap gradient the new domain needs to the linear
   gradient definitions and ensure the node zone uses the matching gradient id.
   The existing pair blends are `ED`, `EM`, `DM`; the three-domain blend is `EDM`.
5. **Labels and legend:** add the domain name and coordinates to the ghost-title
   list, then add a legend item in the HTML. Update the SVG's accessible label.
6. **Compact layout:** add a card in `.venn-cards`, its color rule, and the skills
   that belong in that region. Update the helper copy and accessible labels too.
7. **Layout:** check the `960 × 620` viewBox, field centers, `ZONE` anchors, radar
   center, title positions, labels and links. Keep Off the Clock on the right.

For a domain that should not connect to other work areas, use an empty default
`ZDOM` list. For hobbies, use `links` on each `O` node instead.

## Before saving

- Check the chart in dark and light themes.
- Check a desktop width and a small-screen width. The SVG is hidden at widths up
  to 900px; review the skill cards and hobby bubbles there.
- Hover a work node and a hobby node to confirm the right links brighten.
- Use Tab to enter the map, arrow keys to move between bubbles, and Escape to clear focus.
- Confirm that labels do not collide and nodes remain inside their fields.
- Confirm the reduced-motion preference leaves bubbles still.
- Keep this guide, the source comments and the compact-screen content in sync.
