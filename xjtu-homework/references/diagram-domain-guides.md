# Domain-specific drawing checklists

Read this after `hand-copy-drawing-standard.md` when a diagram is involved. Apply ONLY matching sections. The objective is precision and hand-copy usability across all courses, not to impose root-locus graph conventions on other subjects. Do not assume a particular teacher's PPT style until inspecting that course's references.

These checklists supplement the detailed OCR, course-style priority and SVG/PNG delivery rules in `../SKILL.md`. They do not authorize skipping figure transcription, replacing a requested rendered image with prose, or introducing unprovided values from the examples. Give user-facing explanations in the user's language using the current course's notation.

## A. Electrical circuits and analog electronics

**Mathematical object:** a connectivity graph with directed/polarized components and sometimes a signal-flow path.

### Before drawing

- Identify the type: original schematic, equivalent circuit, small-signal model, DC bias model, amplifier block diagram, logic timing circuit, transistor working-point sketch, etc.
- Record the full node/connection list: which pins share one node, and which merely cross in the picture.
- Verify element designators and values/units: R, C, L, independent/dependent source, op-amp, diodes, BJT, MOSFET, connectors, supply rails and grounds.
- For active devices validate pin labels and orientation: op-amp + and - inputs, output, power rails if relevant; diode anode/cathode; BJT B/C/E or MOSFET G/D/S; source and load terminals. Do not invent absent pin data.

### How to hand-copy

1. Place the main signal path and components first, then side paths and feedback wires. Use a tidy orthogonal layout (horizontal/vertical wires) when feasible.
2. Trace connections from named node to named node. Draw a filled dot at a true electrical junction if it might be ambiguous. For a crossing with NO connection, show a clear non-junction according to the course's notation.
3. Label every essential component/value, plus power supply/ground and required ports. Preserve polarity (+/-) on voltage references and source terminals.
4. Add ONLY required current direction arrows, node voltage references or feedback/signal arrows. An unlabeled static schematic generally does NOT need an arrow on every wire. State whether a current arrow is an assumed reference or an actual known physical direction.
5. If the problem asks for an equivalent circuit, label what was removed/shorted/opened and why. Do not silently turn a capacitor/inductor into a wire.
6. In analog-electronics plots (transfer characteristic, transistor load line), switch to quantitative graph rules for axes, operating points, asymptotes and units.

### Typical copy guide wording

"Draw Vin at the left, R1 in series to summing node A, connect A to the op-amp's inverting (-) terminal, connect non-inverting (+) input to ground, and connect a feedback resistor Rf from output Vo back to A. Put a solid junction dot at A, write labels R1/Rf, +/- and Vin/Vo. No current arrows are necessary unless the question specifically defines them. Omit software routing grids and English pin/tooltips."

## B. Electrical machines: winding / coil / slot development

**Mathematical object:** a connection-and-position drawing with prescribed slot order, phase assignment, direction and layer.

### Before drawing

- Determine from problem/PPT which figure is requested: single coil, winding development, slot/star diagram, wave/lap winding, coil-group connections, single/double layer, terminal connection diagram, armature current distribution, magnetic field/phasor sketch.
- Record pole count, phase count, slot number, slot pitch/coil pitch, coil span, group composition, slots-per-pole-per-phase, phase order, starting and ending terminals, and top/bottom layer when provided.
- For each coil make a traceable ledger: coil ID; start slot and layer; finish slot and layer; winding orientation; start/end leads; grouping. If the task lacks this data, identify exactly what cannot be fixed rather than inventing a winding.

### How to hand-copy

1. Draw numbered slot positions with regular spacing and correct order/direction. If requested, distinguish top/lower layers with separate rows or standard mark conventions.
2. Place coil sides in their ACTUAL specified slots, then connect matching two sides over the correct pitch. Keep end-turn connections legible and use crossings without false junctions.
3. Mark coil starts/ends and phase names (A/B/C or U/V/W, X/Y/Z, etc.) in the source's notation. Preserve current direction and into/out-of-page markers as prescribed, distinguishing x (into page) from dot (out of page) when that convention is used.
4. Label group joins and terminal leads, with a physical wire trace from each start to its end. Check phase order and whether adjacent groups add or oppose under the given winding sense.
5. Distinguish conceptual flux/current arrows from decorative shapes. Draw these arrows only if they encode actual directions the question requires.
6. In the hand-copy advice, explicitly identify which wire CROSSINGS are not connections, which terminals need black dots or labels, and how to keep a crowded winding readable.

### Typical copy guide wording

"First number the slots 1 to N as in the diagram; put the coil's first side in the given slot and layer, second side exactly one given coil pitch away; connect the two only at their proper end turns; label beginning and end with the course's lead notation. Mark phases and current-in/current-out signs only if stated or derivable. Do not create extra joined nodes where connecting arcs visually cross. Keep coil topology; simplify only the curvature of end-turn arcs."

## C. Magnetic circuits, motors, and electromechanical systems

- Draw magnetic core path, air gaps, magnetizing coils, pole faces and dimensions exactly as needed for reluctance equations.
- Label reluctances, magnetomotive-force sources, fluxes and air gap positions; ensure branch flux continuity and sign convention in parallel magnetic paths.
- Winding orientation and current determine flux direction: use specified right-hand/dot convention and show its derivation when it affects the result. Do NOT assume arrows from coil appearance alone.
- For motor/generator sketches distinguish stator vs rotor, rotational direction, torque arrow, back-EMF direction, electrical versus mechanical angle, and any sign choices.
- Simplify cosmetic core outlines freely only when it preserves gap count, connections and relative orientation; never simplify away a physical branch.

## D. Signal, waveform, phasor and frequency-response plots

### Waveform/time plots

1. Label horizontal axis `t` with units (s, ms, us) and vertical axis with physical quantity and units (V, A, W, etc.).
2. Set key reference lines: t=0, specific sample instants, period T, switching events, zeros, maxima/minima, initial/final values; keep scale proportional when the problem is numerical.
3. Draw continuous vs discontinuous segments correctly, including jumps, open/closed endpoints, saturation/clipping, conduction intervals and periodic extension if required.
4. For multiple curves use the teacher's line style and concise legend; do not assume two curves can be distinguished by color when copied with black pen.
5. The time-axis has a positive arrow; do NOT put root-locus-like arrowheads on a sinusoidal curve unless time evolution along a geometric trajectory is specifically requested.

### Phasor/space-vector plots

- Draw a common origin, reference direction and scaling; indicate magnitude/phase and positive angular rotation only if required. Phasor vector arrowheads are meaningful; a time waveform's curve arrows usually are not.
- Check whether a phase difference is leading or lagging before deciding clockwise/counterclockwise order.

### Bode/Nyquist/characteristics

- Label appropriate units (dB, deg, rad/s), log/linear axes and key break frequencies. Mark slopes in dB/dec on their proper segments; mark phase and encirclement direction only where relevant.
- Draw stability boundaries and asymptotic construction as auxiliary/dashed elements only if used. Do not transfer root-locus zero/pole x/o conventions into unrelated Nyquist or output characteristic plots.

## E. Mechanics / force diagrams / geometry

- Isolate the designated body BEFORE drawing forces. Keep only forces acting ON THAT BODY, not equal-and-opposite forces on other bodies.
- Draw weight through center of mass vertically downward, contact normal perpendicular to contact, tension along cable, moment as rotational arrow, friction only if included; if direction is unknown, state an assumed positive direction rather than inventing actual motion.
- Define x/y or tangential/normal axes; preserve dimensions, angles, support constraints and locations needed for moment arms.
- If drawing kinematics, clearly differentiate velocity and acceleration vectors. A graph of displacement vs time follows waveform conventions; a free-body drawing follows vector conventions.
- When the diagram is a geometry/projection figure, mark perpendicularity, parallel lines, known angles, construction lines and measured lengths; avoid optional decorative arrows.

## F. Process flow, control block diagrams and signal flows

- Preserve the number, ordering and functions of blocks, summing nodes, branch signals and feedback paths.
- Direction arrows on connection lines are ESSENTIAL for directed signal-flow or flowcharts. Each directed line should have an unambiguous head, especially in feedback loops.
- Label `+/-` at sum junctions, transfer blocks G(s), H(s), references, disturbances, sampled points, signal names and units if necessary.
- For decision flowcharts put branch labels (Yes/No or corresponding course notation) on correct outgoing edges; every path must reach a documented end or reentry point.
- Omit decorative block colors or software grid, but NEVER remove an essential branch sign or direction arrow.

## G. Root locus and other parameter trajectories

- Root locus requires its own mathematical phase/amplitude rules, poles/zeros, real-axis intervals, asymptotes and increasing-parameter arrows. Read `root-locus-standard.md` ONLY for a root-locus problem and optionally `root-locus-cases.md` for the worked examples.
- Other trajectories (phase portraits, Nyquist curves, parametric geometry) need arrows only if the parameter direction is integral to the requested graph. Derive their own conventions; do not blindly use root-locus `x/o`, real-axis odd-count or asymptote formulas.

## H. Newly encountered diagram types

If the course introduces a new figure type:

1. Classify the figure as topology, quantitative plot, vector/direction, spatial construction or process, or a combination.
2. Determine its subject-specific invariant: what MUST remain mathematically/physically the same even if hand-drawing style changes.
3. Extract teacher-specific conventions from source PPT and textbook; if unavailable, use standard clear notation but flag conventions not uniquely determined.
4. Give explicit position/connection steps, labels and meaningful arrows (or explicitly no arrows), removable extras and checks.
5. Do not pretend the example cases in this document are a universal formula for other courses.
