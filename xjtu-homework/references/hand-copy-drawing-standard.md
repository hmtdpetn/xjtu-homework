# Universal hand-copy drawing standard for university homework

This file is the DEFAULT drawing protocol for EVERY course and EVERY diagram type. It is not limited to control theory. Apply it for circuits, analog electronics, electrical machines, windings, magnetic circuits, waveforms, phasors, mechanics, geometry, process diagrams, experimental curves, and diagrams not yet known. Then consult `diagram-domain-guides.md` for domain-specific details. For root-locus diagrams, additionally consult `root-locus-standard.md` and, as examples only, `root-locus-cases.md`.

## Scope and delivery rules

Follow `../SKILL.md` for task stages, detailed figure OCR, source-style priority, and image delivery. This reference adds per-figure explanation and notebook-copy instructions; it does not replace those requirements. For a confirmed exercise requiring a new or redrawn figure, create SVG, render and embed PNG, inspect it when visual tools are available, and supply the generated SVG source at the end of that question. A hand-drawing plan alone is appropriate only when the user asks solely how to copy an existing figure or when an explicitly stated tool limitation prevents image delivery. Preserve the original text, table and figure-description OCR format before confirmation; do not turn OCR into a solution.

Write the user-facing guidance in Chinese unless the user requests another language, retaining the course's technical notation. Use source problem symbols first, then textbook conventions, then matching lecture PPT; an explicit instructor requirement or user-selected PPT convention takes precedence. Verify technical correctness independently rather than copying a mistaken reference.

## Main objective

Produce a mathematically or physically correct diagram that the student can reproduce BY HAND in an ordinary notebook using clear, sparse, teacher-compatible labels. A technical plot that merely looks sophisticated is not a finished student diagram. Supply exact instructions for each figure, not a vague phrase such as "draw the curve as above."

**Generalize the level of DETAIL, not the same visual symbols.** No single rule such as "every drawing must have a parameter arrow, asymptote, x/o poles, or a special filled dot" applies to all subjects. Those are root-locus conventions only. Some drawings need many directional arrows (signal or power flows); some need none (a static circuit schematic or a sine waveform with a time axis).

## 1. Classify each figure before drawing

Pick the actual visual model, possibly more than one:

- TOPOLOGICAL: electrical schematic, coil connection, flow chart, magnetic circuit. Correct connectivity and orientation outrank geometric resemblance and plotting scale.
- QUANTITATIVE PLOT: waveform, Bode/amplitude-phase graph, load or mechanical characteristic. Axes, units, numerical scales, intercepts, curve shape and discontinuities are key.
- QUALITATIVE / PARAMETRIC PLOT: root locus, trajectory, qualitative response. Important locations, topology of branches, boundaries, arrows ONLY IF they encode movement with increasing parameter.
- SPATIAL / CONSTRUCTION: winding layout, geometry, projections, mechanical diagrams. Relative ordering, dimensions, parts, symmetry, coordinate systems and intersections matter.
- VECTOR / DIRECTIONAL: free-body diagram, flux and electromagnetic field lines, force/phasor diagram. Directions and reference polarities are essential.
- PROCESS / SIGNAL FLOW: block diagram and flow chart. Boxes, ports, decision branches, signal flow and directed connectors are essential.

Consult `diagram-domain-guides.md` for whichever types apply. When no example matches, infer equivalent essentials based on the problem, and state any uncertainty rather than forcing an unrelated course template.

## 2. Source and evidence first

1. Confirm the course and exact exercise. Read the supplied problem, any source figure, textbook and matching lecture PPT. Do not mix information from another course or chapter.
2. Transcribe and verify numbers, physical quantities, subscripts, signs, symbol meanings, component connectivity and the problem's exact requested scope. Do not silently fix a missing symbol or assume unprovided connections.
3. Identify what the teacher's figures establish: notation, level of detail, recommended layout and label placement. Match this style when possible, but independently verify technical correctness.
4. Establish what the user needs: a hand-copy guide for an existing drawing, a new diagram to be generated, a detailed worked solution, or only the mathematical/physical drawing steps. Do not automatically redo full derivations when the user asks only how to copy a diagram.
5. If any essential property is underdetermined (e.g., coil orientation, missing supply polarity, missing phase sequence), mark that exact missing information. Ask only when indispensable; do not invent information in the final picture.

## 3. Separate required, optional, and removable content

For EVERY drawing create these three conceptual lists:

A. REQUIRED: elements needed to represent the mathematical or physical object and satisfy subquestions (e.g., wired nodes, coil terminals, correct axes, coordinates, extrema, current/force/flux arrows, phase labels, decision branches, critical points).

B. OPTIONAL: annotations that make checking easier but are not explicitly demanded (e.g., selected numerical point, one contour label, a calculated slope or extra coordinate). State when an optional detail may be omitted safely.

C. REMOVE: software interface artifacts, overspecified grid, arbitrary sample markers, overlapping labels, tooltips, English explanations not used by the teacher, decorative colors and unnecessary repeated geometry. **Never remove an essential direction, node, scale mark or sign merely because it appears in a software legend.**

A software color, square, circle or line type has no universal meaning: interpret it from the actual graph and legend first. In non-root-locus diagrams, a circle may indicate a junction, a wire crossing, a connector, a terminal, a sensor or an open data point; do not automatically call it a pole/zero or special root.

## 4. Mathematical and physical verification before plotting

- CONNECTION diagrams: list nodes and connections or a netlist, verify polarity, dot convention, signal/reference directions, open/closed switches, crossing versus connected wires. If handed a drawing, compare its connectivity against the problem, not against appearance only.
- WINDINGS: verify numbered slots, layer (top/bottom), coil pitch, starts/ends, direction of conductors, group connections and phase order as given. Never invent phase sequence or winding sense. Check the final connectivity by tracing leads.
- GRAPHS: derive the needed curve behavior analytically; check the axes, units, intercepts, signs, extrema, endpoints, asymptotes, jumps, phase, symmetry and valid intervals. Verify any numerical dots and labels.
- VECTORS and fields: check positive reference direction, vector location, moment direction, basis, right-hand rule or other cited convention; avoid mixing actual and reference arrows.
- FLOWCHARTS: verify every branch and connector destination, including decision labels, loop back and exit nodes.

If numerical plotting is used, validate it separately before calling the image correct. When software output conflicts with the math or source, specifically point out the wrong segment, value, sign or connection and correct it before advising the student to copy.

## 5. How to give a specific step-by-step hand drawing plan

For EACH DIFFERENT FIGURE, provide enough specificity that the student can reproduce it without opening a computer plotting program:

1. **Start / layout:** paper orientation and order of construction (axes first? main circuit path? stator slot grid? body outline?). Name coordinate axes and units if relevant.
2. **Keep / place:** EXACT elements and positions or connections; coordinates for numerical plots, node and pin names for circuits, slot numbers for windings, time instants for waveforms. Say how many of each mark are needed.
3. **Connect / trace:** draw each wire, component, coil edge, curve segment or relationship in a precise FROM -> TO or left-to-right order. State which tempting segments or connections must NOT appear.
4. **Labels / marks:** give precise words, algebraic symbols, units, polarities, unique point letters, terminal identifiers and their placement. Explain what each filled/hollow dot or cross actually represents IN THIS DIAGRAM TYPE. Do not reuse `a`, `x`, `o` without defining them.
5. **Arrows IF MEANINGFUL:** state what an arrow represents (current, flux, force, voltage reference, signal, motion, increasing parameter). For every essential arrow, state tail -> head, orientation and location on the drawing. If no arrows belong on the diagram, **say "no curve arrows required"** and why; never force root-locus arrows onto a sine wave or circuit.
6. **Auxiliary lines / special annotations:** list which dashed lines, construction lines, angles, dimension lines, numerical marks and sample values to keep; write their exact meaning and any required angle reference axis. If there are none, explicitly state none.
7. **Omit / self-check:** identify removable software text, colors, grids or figures; give 2-4 concrete correctness checks (connectivity, sign, count, axis range, start/end, parameter direction, match teacher conventions).

If there are 8 diagrams, produce 8 distinct copy guides with this specificity; do not give only a global legend. Use short tables where useful, but do not bury important labels or arrow directions in an unrelated text wall.

## 6. Arrows are semantic, not decorative

- Diagram axes: coordinate-axis arrowheads show POSITIVE axis direction; they do not indicate the physical movement of a branch or electrical current.
- Circuit: current-arrow direction denotes selected positive reference (not necessarily measured current). Voltage is commonly shown by + and - terminals or a directed reference according to source convention. Mark only directions needed by the problem/teacher.
- Coil/magnetic: arrow may mean current direction through conductor, winding sense, induced EMF, magnetic flux, motion or rotation. Explicitly identify which. Do not infer flux or polarity from an unlabeled coil alone.
- Mechanics: arrow represents an applied force/velocity/acceleration or a chosen reference, NOT a random tangent. For unknown reactions, choose and state a consistent assumed direction.
- Waveform: horizontal t-axis arrow indicates increasing time; normally DO NOT place arrows along the sinusoidal curve. Phasors, rotating vectors and parameter sweeps have different arrow meanings.
- Root locus / parameter trajectories: each solid locus branch needs a tangent arrow for the INCREASING variable; when several branches merge/split, identify arrows on both incoming and outgoing segments. Asymptote ray orientation is not a substitute.
- Flowchart: connectors ARE directed; mark flow with consistent arrowheads and branch decisions.

When an arrow is required, describe exact placement and direction. When it is optional, say so. When none is required, say so.

## 7. Label precision: topology and coordinates are different

- A POINT on a graph with known coordinate: a small filled dot + letter if requested, with precise coordinate in working. A point used only to aid construction can be unmarked or lightly ticked.
- A REPEATED DATA POINT or open endpoint: choose filled/open mark according to the mathematical domain; do NOT import root-locus pole/zero notation.
- A WIRE JUNCTION: solid node dot at a T-connection or explicit junction, according to the lecture's symbol convention. A nonconnected crossing must remain visibly nonconnected.
- A COIL TERMINAL: show the correct lead identifier (e.g., start/end) and routing; do not treat it as a plotted point.
- A DIMENSION / ANGLE: preserve the correct reference line, arrowhead and units; label at the appropriate location.
- A CROSS on a graph may denote a pole in root locus but may mean a conductor current direction INTO the page in electrical machines, an incorrect answer mark, or an ordinary tick elsewhere. Verify before assigning meaning.

Use teacher's language and notation in handwritten output. If software uses English, translate or omit it only after determining whether it conveys essential meaning.

## 8. Output format and scope

When solving a confirmed drawing exercise:

- **Part I Student version:** compact derivation, essential equations, final values, and a clean, correctly labeled rendered PNG embedded in the answer. Use the SVG-to-PNG workflow from `../SKILL.md`; a hand-drawing plan is a fallback only under the explicitly stated delivery limitations above. Do not copy unrelated lecture-style exposition into the student's response.
- **Part II Key points and hand-copy guide:** apply the 7 steps above, with exact keep/delete labels, connections/segments, direction of every essential arrow, and final error check. This section is explanation and is not intended for copying into the notebook.
- **Generated figure source:** place each generated or modified SVG in the question's final source appendix, after the explanation and guide. Keep the image, source and instructions synchronized. If the user asks only for the student version, omit the extended explanation and hand-copy guide unless separately requested, but retain the required image and generated-source appendix.

When only asked how to copy or interpret an EXISTING picture: do not redo OCR or the complete solution. Lead with any specific corrections and supply its diagram-specific 7-step copy guide. If multiple images, distinguish each one. When the user requests a repair or redraw, also deliver corrected SVG and rendered PNG using the main workflow; explain-only scope does not remove an explicit redraw request.

When asked only to study a chapter or OCR an exercise, do not start constructing solutions or output graphics unrequested.

## 9. Ready-to-copy quality gate

Do NOT claim "ready to copy" unless all applicable items pass:

- Source and model are established; no unannounced guesses.
- No missing/extra connections, curves, components, conductors or graph segments.
- Correct symbol meanings, orientations, signs, count, dimensions, axes and units.
- Correct arrow semantics and directions where needed; none added where meaningless.
- Special labels and dashed guides are assigned only if relevant and scientifically correct.
- When an image is generated or supplied and visual access is available, inspect it and check consistency with the hand-copy guide. If image access or rendering is unavailable, state the limitation and distinguish a checked construction plan from an unverified picture.
- The student knows exactly what to KEEP, how to MARK IT, and what to OMIT.

If unable to verify any item, name the uncertainty and present a provisional guide rather than asserting correctness.
