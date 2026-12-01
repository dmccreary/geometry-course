# TODO: Pre-existing content gaps found during the Zensical migration

This file documents genuine, pre-existing content gaps found while migrating
this repo to build with Zensical alongside MkDocs. Nothing below was
introduced by the migration, and nothing was fabricated to silence a build
checker -- these are flagged for the author to address when convenient.
This file is excluded from the built site via `exclude_docs:` in
`mkdocs.yml` (`**/TODO.md`).

## Missing MicroSim screenshot images (136 of 170 `image:` references)

136 of the 170 `sims/<id>/index.md` pages have `image:` frontmatter pointing
at a `<id>.png` screenshot that was never generated. The frontmatter path
itself is correct (fixed as part of this migration -- see below); the files
just don't exist on disk yet. These pages fall back to the `social` plugin's
auto-generated card in production, so nothing is broken live, but the
intended custom per-sim preview image is missing. Generate real screenshots
for these sims, matching the 34 sims that already have one:

<details>
<summary>Full list of 136 sims missing a screenshot</summary>

dilation-scale-factors, parallel-transversal-explorer, inscribed-angle-theorem,
angle-type-explorer, rotation-explorer, cords, parallel-perpendicular-explorer,
secants-and-tangents, reflection-lines, slope-intercept-explorer,
triangle-centers-comparison, reasoning-detective, compass-parts,
triangle-classification-sides, regular-polygon-explorer, chords-in-circle,
postulate-visualization, translation-examples, sss-congruence,
perpendicular-lines-slopes, perpendicular-constructions, quadrilateral-hierarchy,
rolling-wheel-distance, impossible-constructions, vertical-angles-explorer,
angles-real-world, angle-builder, straightedge-vs-ruler,
isosceles-triangle-properties, word-cloud, special-segments,
surface-area-formulas-reference, transversal-eight-angles,
distance-formula-visualization, slope-explorer, angle-bisector,
similar-triangles-comparison, circle-area-explorer, postulate-gallery,
triangle-sum-theorem, surface-area-calculator, anatomy-of-proof,
point-slope-builder, rays-and-segments, four-related-conditionals,
complementary-angles-visual, euler-line-explorer,
comparing-perimeter-and-circumference, flow-chart-proof,
preimage-image-notation, parallel-lines-construction,
packaging-efficiency-comparison, copy-segment-steps, chapter-01-concept-map,
reflection-explorer, hinge-theorem, line-relationships-3d,
circle-parts-explorer, completing-square-circles, arc-types-explorer,
ch1-concept-map, slope-intercept-form, power-of-a-point,
angle-parts-notation, bisect-segment-steps, proof-anatomy,
transversal-angle-explorer, angle-classification-quiz, circle-angle-theorems,
parallel-lines-challenge, circle-circle-intersection, sas-congruence,
triangle-congruence-criteria, copy-segment, rigid-motion-summary, copy-angle,
construction-design-challenge, angle-pair-finder,
conditional-statement-structure, parallel-lines-coordinate,
three-dimensional-solids-gallery, composition-transformations,
coordinate-plane-quadrants, conditional-truth-explorer, nine-point-circle,
regular-polygon-explorer-quiz, centroid-explorer, slope-types,
circle-area-and-circumference-calculator, orthocenter-explorer,
triangle-congruence-identifier, acute-angle-explorer,
conditional-statement-transformer, parallel-postulate-history,
perpendicular-bisector-explorer, transversal-coordinate-analysis,
indirect-proof-explorer, chapter-03-concept-map, right-angle-contexts,
coordinate-proof-setup, peano-gosper-fractal, barnsleys-fern,
circumcenter-explorer, two-column-proof-builder, angle-relationships-summary,
polygon-interior-angles, inscribed-circumscribed-polygons, midpoint-explorer,
congruent-triangles-parts, circle-segment-vs-sector, sierpinski-triangles,
coordinate-proof-lab, triangle-classifier, tessellation-explorer,
rotation-origin, sierpinski-carpet, exterior-angle-theorem,
make-lines-parallel, conditional-transformer, trig-ratios-explorer,
translation-explorer, scale-model-builder, midpoint-formula-visualization,
construction-practice-workbench, four-conditionals,
circle-anatomy-and-formulas, adjacent-angles-comparison, triangle-congruence,
line-circle-intersection, construction-reference-chart,
triangle-classification-angles, koch-snowflake, coordinate-proof-diagonals,
bisect-angle-steps, angle-problem-solver, volume-formulas-comparison,
point-line-explorer, scale-relationships, linear-pair-structure,
perpendicular-construction-selector, cavalieris-principle-demonstration,
incircle-explorer, inscribed-quadrilateral-angles, degrees-vs-radians,
regular-polygon-area-explorer, triangle-area-explorer,
area-formulas-quadrilaterals, congruence-criteria-reference,
triangle-inequality-explorer, circle-equation-grapher, cross-section-explorer,
angle-bisector-construction

</details>

Also missing: `docs/sims/templates/index.md`'s placeholder `image:
img/cover-preview.png` -- expected for the scaffold template page, no
`cover-preview.png` exists in `docs/img/`.

## Missing "Angle Explorer" MicroSim (`sims/angle-explorer/`)

`docs/faq.md` links to `sims/angle-explorer/index.md` four times (angle
classification, vertical angles) and `docs/chapters/intro/angle-explorer.md`
(an orphan page, not in `mkdocs.yml` nav) embeds an iframe pointing at
`sims/angle-explorer/angle-explorer.html`. Neither `docs/sims/angle-explorer/`
nor any file by that name exists anywhere in the repo -- it looks like this
sim was planned/drafted (the orphan `chapters/intro/` lesson-plan page) but
never actually built, or was renamed/superseded by `acute-angle-explorer`
and never had its references updated. Left as a genuine, documented gap
(not fabricated); causes 5 "page does not exist" warnings under
`mkdocs build --strict` / `zensical build -s`. Either build the sim or
update the 5 references to point at an existing sim (e.g.
`acute-angle-explorer`).

## Pre-existing anchor-id mismatches (not fabricated/fixed)

A handful of markdown links use an anchor fragment (`#some-heading`) that
doesn't match the real slug of any heading in the target page -- tolerated
silently by MkDocs' renderer, but flagged by both `mkdocs build --strict`
and `zensical build -s` as "does not contain an anchor." None of these were
introduced by the Zensical migration; left as documented content gaps:

- `docs/faq.md` -> several anchors in `chapters/02-logic-and-proof/index.md`,
  `chapters/06-transformations-congruence/index.md` (`#transformation`,
  `#rigid-motion`), `chapters/10-similarity-trigonometry/index.md`
  (`#pythagorean-theorem`, `#similar-figures`, `#sine-ratio`),
  `chapters/05-coordinate-geometry/index.md` (`#slope`), and
  `chapters/11-circles/index.md` (`#equation-of-circle`).
- `chapters/02-logic-and-proof/quiz.md`, `chapters/04-geometric-constructions/quiz.md`,
  `chapters/07-triangle-congruence/quiz.md`, `chapters/09-polygons-quadrilaterals/quiz.md`,
  and `chapters/10-similarity-trigonometry/quiz.md` each link to one or more
  anchors in their own chapter's `index.md` that don't match the real heading
  slug (quiz questions referencing content by a different heading phrasing
  than what the chapter actually uses).
- `docs/learning-graph/diagram-table.md` and `diagram-details.md` both link
  to `chapters/10-similarity-trigonometry/index.md#diagram-angles-of-elevation-and-depression`
  and `#diagram-trigonometric-ratios-visualization`, neither of which matches
  a real heading slug in that chapter.

Two of the two `faq.md` chapter-directory references that were simply
stale (`chapters/transformations/` and `chapters/trigonometry/`, from before
the chapters were renamed to their numbered form) were fixed as a mechanical
part of this migration -- only the dangling anchor fragments above remain.

## `sims/templates/` scaffold placeholders (expected, not a gap)

`docs/sims/templates/index.md` (the MicroSim scaffold template) links to
`./main.html` and `./template.png`, neither of which exists -- this is the
standard, expected state for a template/scaffold page across this book
series and is not something to fix.
