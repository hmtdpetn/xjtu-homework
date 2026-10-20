# Validated examples: from computer plots to notebook root loci

Read the general drawing standard and root-locus standard first. These are illustrations of METHOD, not universal answers for other equations. All coordinates are from the worked control-theory Chapter 4 exercises; recalculate if a new exercise changes the system.

## Example 1: Three real poles and one breakaway (Exercise 4.9)

Input: `L(s) = K / [s (s+2) (s+4)]`, K >= 0. User asks "which marks should be copied; how are all arrow directions drawn; which asymptote is 60 degrees?"

Mathematical check:

- Open-loop poles: `x` at `-4`, `-2`, `0`. No zeros.
- Solid real-axis locus ONLY `(-infinity,-4)` and `(-2,0)`.
- Three asymptotes meet at `sigma_a=-2`: upper-right `60 degrees`, left `180 degrees`, lower-right `300 degrees` (counterclockwise from positive real axis). The left asymptote overlaps the real axis; do not draw a second confusing dashed line.
- Breakaway `a=(-2+2*sqrt(3)/3, 0)`, approximately `(-0.8453,0)`; draw a SMALL FILLED DOT and label `a`. This is NOT an additional pole.
- Imaginary crossing: `b=(0,2*sqrt(2))`, `b'=(0,-2*sqrt(2))`, critical `K=48`. If the question asks for sustained oscillation, KEEP these crossings, label one `K=48`.

Required arrow map:

1. `x(-4)` -> negative infinity: LEFT on solid real-axis branch.
2. `x(-2)` -> `a`: RIGHT along the real axis.
3. `x(0)` -> `a`: LEFT along the real axis.
4. `a` -> `b` -> upper-right infinity: initially UP from real-axis point, then turning RIGHT/UP and following 60-degree asymptote direction; put a tangent arrow on the UPPER solid curve.
5. `a` -> `b'` -> lower-right infinity: initially DOWN, then RIGHT/DOWN and following 300-degree direction; put a tangent arrow on the LOWER solid curve.

Omit: `break`, orange plot markers, colored line legend, gray grid, English axes. Write `a` and, if needed, `b,b'`, not English labels.

## Example 2: Circular arcs, both real-axis gaps and arbitrary plot dots (Exercise 4.8)

Input: `L(s)=K(s+1)/[s(s-1)]`, K>=0. The printed problem originally omitted the variable after "vary with"; only assume K if the user permits that interpretation.

Correct copy:

- Poles: `x(0)`, `x(1)`; finite zero `o(-1)`.
- Solid real-axis intervals ONLY `(-infinity,-1)` and `(0,1)`. NEVER color `(-1,0)` as locus.
- Breakaway `a=(sqrt(2)-1,0)` approximately `0.414`; break-in `b=(-1-sqrt(2),0)` approximately `-2.414`. Both: small filled dot, letter `a`/`b`, NOT open-loop pole x.
- Complex part lies on `(sigma+1)^2+omega^2=2`, but only the upper/lower arcs FROM `a` TO `b` are actual locus. Center `(-1,0)` is already the open-loop zero, mark just `o`.
- The ONE asymptote points LEFT, `theta=180 degrees`. It lies on the real axis; no extra slanted dashed line.

Required arrow map:

1. `x(0)` -> `a`: RIGHT.
2. `x(1)` -> `a`: LEFT.
3. Upper arc `a` -> `b`: COUNTERCLOCKWISE around the center `(-1,0)`, tangent arrows moving from RIGHTMOST point across UPPER semicircle toward LEFTMOST point.
4. Lower arc `a` -> `b`: CLOCKWISE across LOWER semicircle from right to left.
5. From `b` -> `o(-1)`: RIGHT.
6. From `b` -> negative infinity: LEFT.

Mark `K=3`, `s=-1 +/- j*sqrt(2)` because the exercise asks for the corresponding K and poles at settling-time requirement. The stability boundary `K=1`, `s=+/-j` is another useful optional marker. Delete unrequested intermediate colored K dots.

## Example 3: Both `in` and `out` points must get different marks (Exercise 4.2 part 3)

Input: `L(s)=K/[s(s^2+8s+20)]`, K>=0.

- Poles: `x(0)`, `x(-4+j2)`, `x(-4-j2)`; no zeros.
- Solid real-axis interval `(-infinity,0)`.
- `in` is the confluence point `a=(-10/3,0)`, at `K=400/27`. Label with ONE filled dot `a`.
- `out` is the later breakaway point `b=(-2,0)`, at `K=16`. Label with ONE filled dot `b`.
- Asymptote centroid `sigma_a=-8/3`; ray directions upper-right `60 degrees`, left `180 degrees`, lower-right `300 degrees`. The centroid is NEITHER `a` NOR `b`; do not merge these three different coordinates.

Arrows:

1. Upper complex pole `-4+j2` -> confluence `a`: toward lower-right, arriving at a.
2. Lower complex pole `-4-j2` -> confluence `a`: toward upper-right, arriving at a.
3. From `a`: one root moves LEFT toward negative infinity.
4. From `a`: the other root moves RIGHT along real axis toward `b`.
5. From `x(0)`: LEFT along real axis toward `b`.
6. From `b`: upper branch curves RIGHT/UP to upper-right infinity; lower branch curves RIGHT/DOWN to lower-right infinity.

Translate English `in` -> `a` and `out` -> `b`; tell the user which is merging and which is splitting. Put incoming and outgoing tangent arrows on EACH side of both marked points.

## Example 4: Repeated pole and a circle; extra false blue segments (Exercise 4.15)

Input after solving the requested feedback coefficient: `L(s)=K(s+2)/(2 s^2)` with `K_h=1/2` already fixed and K>=0.

- Open-loop double pole `x(0)` with multiplicity 2; zero `o(-2)`.
- The only solid real-axis portion is `(-infinity,-2)`; especially `(-2,0)` is NOT solid locus, even if an existing computer figure mistakenly highlights it.
- The complex portions lie on `(sigma+2)^2+omega^2=4`; the upper/lower arcs go from pole `(0,0)` to break-in `a=(-4,0)`.
- One asymptote points LEFT (`180 degrees`) through formal centroid `sigma_a=+2`; no extra solid segment or filled-dot break at positive real 2.
- Arrows: from the DOUBLE POLE at 0 along upper arc COUNTERCLOCKWISE to `a`; from 0 along lower arc CLOCKWISE to `a`; from `a` one branch LEFT toward negative infinity and the other RIGHT to hollow zero `o(-2)`.
- The problem prescribes closed-loop poles `s=-1 +/- j*sqrt(3)` at `K=4`. They are two REQUIRED SMALL FILLED DOTS ON THE ARCS (not additional x or o), label `b,b'` and write `K=4` once. `a=(-4,0)` occurs at `K=16` and is useful to retain.
- Do NOT copy English tooltips, sample orange K dots, or any false real-axis segment between -2 and 0.

## Example 5: User asks about a picture after the full solution

User: "I understand the math, but the computer plot has no arrows; what exactly should I copy?"

Good response pattern:

- Acknowledge the diagram is only a computer reference; do NOT falsely say it can be copied as-is.
- State `x/o` marks and their mathematical coordinates.
- Identify every `in/out/break` separately, specify small filled dot, handwritten letter, and coordinate. State when the point already is a true x or o.
- Give exact solid real-axis intervals and identify misleading displayed segments that must be deleted.
- Specify every dashed ray: centroid coordinate AND signed / counterclockwise angle AND orientation such as upper-right. If the dashed ray is on an axis, say no duplicate dash needed.
- Give arrows for every branch FROM -> TO; identify upper/lower semicircle as clockwise/counterclockwise when applicable.
- State which K dots are required by the subquestions; omit arbitrary orange points and software English.
- Avoid re-deriving all algebra unless user asks for it. Do not use a single generic table in place of nine distinct per-figure guides.

Bad response patterns:

- "Follow the blue curves and add some arrows" (no direction per branch).
- "Keep the orange K points" (without determining what they represent).
- "Draw the 60 degree angle somewhere on the curve" (confuses asymptote and actual root trajectory).
- "Mark the in point with x" (mistakes a special closed-loop multiple root for an open-loop pole).
- "The real-axis root locus is everywhere the plot is blue" (trusts unverified rendering).
