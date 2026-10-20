# Examples of detailed hand-copy instructions across courses

These are CALIBRATION EXAMPLES for specificity and formatting. Do not use their circuit values, coil slots, axes, arrows or conclusions as facts for a different question. First read the real exercise and lecture reference; derive its actual properties and use the appropriate domain guide.

## Example A. Analog electronics: inverting op-amp circuit

**Hypothetical input**: A conventional inverting amplifier has input resistor R1 between Vin and summing node A; node A connects to the op-amp negative (-) input; non-inverting (+) input is grounded; resistor Rf feeds back from Vo to A. User asks how to DRAW the circuit in a homework notebook, not how to solve gain.

**Good specific hand-copy guide**:

1. Main layout: place the triangle op-amp on the right, its output to the right labeled `Vo`. Draw the negative (-) input above the positive (+) input only if consistent with the reference drawing; the + and - polarity labels are not optional.
2. Connections: from `Vin` at far left draw `R1` horizontally to one node `A`; from `A`, a SHORT line goes to the negative (-) pin. Connect the positive (+) pin to ground. From `Vo` route `Rf` in a separate upper/lower feedback loop back to exactly node `A`.
3. Marks: put ONE solid node dot at `A` if necessary to distinguish a genuine junction; do not put dots at every wire bend. Label `Vin`, `Vo`, `R1`, `Rf`, `+`, `-`, ground; supply rails only if supplied or demanded.
4. Direction arrows: none on the wires unless the problem defines a particular current reference or draws an explicitly directed signal-flow graph. A schematic is not a root locus.
5. Delete: gray background grid, colorful wire legend, extra pin-name tooltips; never remove the feedback connection or op-amp input signs.
6. Check by tracing: `Vin -> R1 -> A -> (-)`; `Vo -> Rf -> A`; `(+) -> ground`. Every endpoint lands on the intended node.

**Bad advice**: "Mark a break-in point at A and add arrows on both lines." A is an ELECTRICAL junction, not a root-locus event.

## Example B. Electrical machines: one coil in a slot development

**Hypothetical input**: The statement specifically gives a single coil whose first conductor side occupies slot 1, return side slot 4, with span of three slot intervals. It does NOT specify phase sequence, turns, current sense or double layer.

**Good specific hand-copy guide**:

1. Draw evenly spaced slot columns `1,2,3,4` in order. Do not add other numbered slots or top/bottom layer rows without evidence.
2. Place one side of the coil at slot `1` and the other at `4`, connect those sides by an end-turn arc according to the class layout convention. Label the given span as `y=3 slots` or the notation actually supplied.
3. Identify the two coil leads clearly as its first/return lead or the source's start/end symbols; do not silently equate those with a named A/B/C phase without phase data.
4. Do not place crosses/dots for into/out-of-page current unless a current direction is supplied or derivable. In motor drawings, an x could mean current into the page, NOT a pole like in root locus.
5. Keep exact slot positions and coil connection, simplify only cosmetic arc curvature; do not add connections between unrelated crossing lines.
6. Check: first side slot=1; other side slot=4; span=3; exactly one coil; no invented layer/phase/polarity.

**Bad advice**: "Draw three phases with 120-degree separation" without phase or winding information.

## Example C. Waveform: sinusoidal voltage

**Hypothetical input**: Draw `u(t)=10 sin(100*pi*t)` volts over `0 <= t <= 0.02 s`.

**Good specific hand-copy guide**:

1. Horizontal axis `t / s` from 0 to 0.02; vertical `u / V` with +10 and -10 ticks and horizontal zero line.
2. Period is `T=2*pi/(100*pi)=0.02 s`. Label five key time positions: `0`, `0.005`, `0.010`, `0.015`, `0.020` s.
3. The curve passes through `(0,0)` increasing, reaches `(+10 V)` at 0.005, crosses zero at 0.010, reaches `(-10 V)` at 0.015, returns to zero at 0.020. Draw one smooth period through these points.
4. Time-axis right arrow shows positive time. NO arrows placed along the sinusoidal trace itself; it is not a trajectory in a complex plane.
5. Omit computer grid, redundant intermediate sample dots, long English legend. Keep axis labels, unit values, key maxima/minima and zero crossings.
6. Check amplitude=10 V, period=0.02 s, correct initial rising slope and no sudden jumps.

**Bad advice**: "Put two branch arrows above and below the x axis" borrowed from root-locus curves.

## Example D. Mechanics: inclined block free-body diagram

**Hypothetical input**: Draw a mass `m` resting on a frictionless plane inclined by theta to the horizontal. The task asks for forces only, not solving acceleration.

**Good specific hand-copy guide**:

1. Draw a single sloped plane, angle `theta` between the slope and horizontal. Sketch and visually isolate the block ON that plane.
2. From the block's center draw `mg` vertically downward, not perpendicular to the inclined plane.
3. From the contact draw normal force `N` perpendicular OUT of the plane. No friction force for the stipulated frictionless surface.
4. If choosing coordinate axes, draw `x` along plane and `y` normal outward, and specify them; these are reference axes, not applied forces.
5. Keep labels `m`, `theta`, `mg`, `N` and correct orientation. Delete decorative shading/3D surface styling; do not insert a guessed acceleration arrow.
6. Check that the number of applied forces is two and the angle and perpendicularity are not contradicted.

**Bad advice**: "Draw mg down the slope" (this confuses gravity with one of its components).

## Example E. Control theory: root-locus arrow and labels

**Hypothetical input**: `L(s)=K/[s(s+2)(s+4)]`, K >= 0, user already has a computer locus plot and asks which English words and orange marks to copy.

**Good specific hand-copy guide**:

- Draw x marks at -4, -2, 0. Only `(-infinity,-4)` and `(-2,0)` are real-axis locus segments.
- The breakaway point is a small filled dot `a=(-2+2*sqrt(3)/3,0)`; do NOT write `break` or turn `a` into a new x mark.
- Dashed asymptotes meet at -2: ray to upper right `60 deg`, left `180 deg`, lower right `300 deg`. Mark angle beside the appropriate auxiliary ray, not the solid curve.
- Arrows: -4 goes LEFT; -2 goes RIGHT to a; 0 goes LEFT to a; from a upper branch goes UP then upper-right, lower branch goes DOWN then lower-right. All arrows represent INCREASING K.
- Mark critical imaginary crossings `s=+/-j*2*sqrt(2)` and `K=48` if oscillation condition is asked; omit other arbitrary orange K samples, English `pole/zero/break` and gray grid.
- This is ROOT-LOCUS-specific. Never transfer its x/o/sigma-angle system to Examples A-D.

For more root-locus examples with a break-in/breakaway pair and circular arcs, read `root-locus-cases.md`.

## General example for a user correcting a previously generated picture

User: "I can see the picture but do not know what to copy. Are those orange dots required? Where should I put the arrows?"

Good response behavior:

1. Identify the actual discipline and drawing type.
2. Say whether the computer figure is mathematically/physically correct; identify concrete errors before offering copy advice.
3. For THIS FIGURE, specify exact positions/connections, line styles, meaningful arrows or explicitly NO arrows, label vocabulary and optional/removable annotations.
4. Separate what is written IN the figure from formulas/analysis written BESIDE the figure.
5. If one diagram is ambiguous, ask about that missing source condition or visibly state a user-approved assumption; do not claim the figure is ready to copy when it is not.
