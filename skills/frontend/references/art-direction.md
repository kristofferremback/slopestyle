# Art direction

A look is art-directed once and reused everywhere after. Design it from a **concept**, build it from **drawn assets**, and prove it in a **lineup** against shipped work. Recolouring and refonting the components that already exist is a **theme swap**: it keeps the default layout, the default boxes, and the default sameness, and people read the result as generated.

## Steps

1. **Brief.** Name the subject, the audience and the one job the design does. Propose any the owner left open and say so. The owner's words win over everything below. Work with real content from the start. Done when all three are written down.
2. **References.** Find at least five shipped interfaces in the same medium that set the bar the owner named or would recognise. Look at their screenshots, not your memory of them. For each, write the devices it uses: type, shapes, materials, density, hierarchy, motion. Done when every device on your list is tied to a screenshot you looked at.
3. **Concept.** State in one sentence what the interface *is* in the product's world: an object, a place, a document, a machine. Then list every element on every screen with the thing it is under that concept. Done when each element has an answer; an element without one is drawn as the plainest thing the concept contains.
4. **System.** Fix the values before any screen exists:
   - Type: one workhorse family for everything that is read, at most one display face for titles, clearly distinct from it. Choose both for this subject. Keep running text under 80 characters a line. Set the real strings and the longest real numbers at device size, and check each digit against its neighbours.
   - One spacing scale, one shape language (corners, strokes), one way to show depth.
   - Colour by role: a base palette of four to six named values. Each accent belongs to one meaning.
   - Layout: a one-sentence concept and a rough wireframe per screen, including alignment.
   - One icon set, drawn at one weight.
   - One motion curve and a short list of durations.
5. **Plan review.** Before building, imagine the plan you would write for a neighbouring brief. Any shared part that the brief, references or concept does not call for is a default: revise it for this subject, and record what changed and why. Done when every remaining choice traces to the brief, the references or the concept.
6. **Assets.** Draw the concept's objects as assets: vector shapes, textures, nine-slices, illustration. A panel is an asset with its own edge, material and wear, built once and reused.
7. **Composition.** Give each screen one hero, the thing that screen is for; on an opening screen, the most characteristic thing in the subject's world. Make it several times the size of the quietest text. Spend the boldness there and keep everything around it quiet. Group by proximity and alignment; give a frame only to what the concept frames. Borders, dividers, numbers and labels each encode something true about the content: numbered markers mean a sequence. Take density from the references.
8. **Lineup.** Render each screen at device size and place it between the references. Name what marks yours as the weakest in the row, fix that, remove any ornament that does not serve the concept, and repeat. Done when you can name nothing, and when the screen would still be recognisable as this product with its name removed.
9. **Show the lineup.** Send the owner your screens beside the references, with the concept sentence. The comparison is the proof.

## Tells

Check the plan against these in the plan review and each screen in the lineup. Revise every match the owner did not ask for.

Marks of a theme swap:

- Every element sits in its own bordered box.
- A novelty display face carries body text, labels or numerals.
- Everything is centred, evenly spaced and about the same size.
- The palette is a dark neutral with one gold or neon accent, and gradients and glows serve as decoration.
- Ornament that belongs to no object in the concept.
- Icons from more than one set or weight.
- Text that is cramped, clipped or scaled to fit its box.
- A new screen that is an old screen recoloured.

Marks of a generated page, whatever the subject:

- A warm cream background with a high-contrast serif and a terracotta or clay accent.
- A near-black background with one acid-green or vermilion accent, or tinted near-black standing in for black.
- A broadsheet layout: hairline rules, square corners, dense columns.
- Content cut into identical rounded cards, each with the same radius and soft grey shadow.
- A hero built from a big number, a small label, supporting stats and a gradient.
- An all-caps, letter-spaced label above headings.
- One word of a headline set in italic, bold or another colour.
- Meta strings joined with middle dots, labels built as "WORD — fragment", and "→" appended to links and buttons.
- Monospace for small data labels.
- Sections that fade and slide up on scroll, and hover transitions on every card.

## Placeholders

Interim UI is labelled **placeholder** on the artifact itself and in the message that carries it, with what it stands in for. Unlabelled, it is judged as the design.
