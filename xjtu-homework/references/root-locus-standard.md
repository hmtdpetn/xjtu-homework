# Root-locus mathematics and handwritten-figure protocol

This is an OPTIONAL DOMAIN-SPECIFIC REFERENCE for control-system ROOT LOCUS only. Apply when a question asks to DRAW, REDRAW, INTERPRET, OR HAND-COPY a root-locus diagram, including generalized/parameter root locus. Never apply these pole/zero/asymptote conventions to circuits, coils, windings, ordinary waveforms or other subjects. Consult hand-copy-drawing-standard.md as well. Use the user's textbook and lecture PPT for conventions and examples; do not assume every class uses identical notation.

## First identify the independent parameter

For ordinary negative-feedback gain root locus, put the characteristic equation into `1 + K L0(s) = 0` with K >= 0 and `L0` independent of K. For generalized root loci in `tau`, `alpha`, etc., rearrange the COMPLETE characteristic equation into `1 + q Leq(s) = 0`, where q is the specified variable. The poles/zeros used for the plotted generalized root locus are from Leq, NOT necessarily the poles/zeros of the original system.

If the problem has a missing variable sign/letter in print, explicitly note that defect. Only use an inferred variable (such as K) if the user confirms it or authorizes that assumption. Keep the assumption visible in the written answer.

## Compute and independently validate

Let the equivalent open-loop transfer function be `K N(s)/D(s)` with n open-loop poles and m open-loop zeros (multiplicity counted).

1. Form the EXACT closed-loop characteristic equation `D(s) + K N(s) = 0` and verify signs.
2. Mark `n` branches beginning at the n open-loop poles for K = 0; m terminate at finite zeros, n-m at infinity (for the usual proper transfer function).
3. For ordinary positive-K locus, a point on the real axis belongs to the locus iff the total number of REAL open-loop poles and zeros strictly to its RIGHT is ODD, counting multiplicities. Check EVERY consecutive interval. Repeated real poles can change local branch directions.
4. If `n>m`, compute asymptote centroid `sigma_a = (sum poles - sum zeros)/(n-m)` and the angles `theta_k = (2k+1)*180/(n-m)` degrees for k=0..n-m-1, measured COUNTERCLOCKWISE from the +real axis. Angles are ray directions from the centroid toward infinity; an asymptote through the +real region does not mean a root-locus SOLID line exists there.
5. Find repeated-root candidates by differentiating `K(s) = -D(s)/N(s)` and setting `dK/ds=0`. Retain only geometrically valid breakaway/break-in points on the positive-K locus. An original repeated open-loop pole is NOT automatically a new breakaway dot. For a general parameter q substitute q for K.
6. At open-loop complex poles/zeros compute departure/arrival angles via the PHASE condition; distinguish the tangent direction at the singularity from the asymptote angle far away.
7. For imaginary-axis crossings use `s=j*omega` and solve the real and imaginary equations, or Routh's criterion. Note the critical parameter and exact coordinates. `omega=0` is a separate possible boundary.
8. To determine ARROWS follow the continuous closed-loop roots as the variable increases from 0 to infinity. At a real-axis merge, distinguish INCOMING versus OUTGOING arrows; verify the local branch connections by the K(s) sign and limiting behavior. For a curved branch, choose arrow tangent to the local curvature, not merely a point-to-point diagonal.
9. For circular/root-locus-arc cases distinguish the full auxiliary circle equation from the actual included locus ARCS. Do not paint excluded arcs or real-axis gaps as actual root locus.
10. If generating a numerical plot, sample the parameter monotonically, compute polynomial roots for several values, match branches continuously, and verify all limiting points. Never infer K direction solely from plot colors; do not claim a graph was verified unless checked.

## Figure content and labels

- Horizontal axis `sigma`, vertical axis `j*omega`, labeled as in the class slides.
- Open-loop poles `x`, zeros HOLLOW `o`, all at true coordinates. Draw a double pole as a pole with a clear "double" or multiplicity annotation (do not silently create an extra independent location).
- ONLY real-axis segments meeting the odd-count test should be SOLID and drawn as the root locus. If a computer figure incorrectly contains a segment, explain explicitly that it must be erased from the paper version.
- Asymptotes: THIN DASHED lines/rays; write centroid `sigma_a` and angles next to corresponding RAYS: upper-right, upper-left, left, lower-left, lower-right, as applicable. If the ray coincides with the negative real axis, avoid redrawing a misleading dashed line over the axis; annotate `theta=180 deg` in the text or in unobtrusive diagram space.
- At `break/in/out` draw one SMALL FILLED DOT, label distinct names `a,b,c`, and provide e.g. `a(-10/3,0)` in text. This is not a new pole `x` or zero `o`.
- For characteristic parameter values or required design points (imaginary crossings, damping ratio intersections, specified poles) mark a SMALL DOT, label `b` or a concise `K=...`, and show exact point in text. Delete arbitrary colored `K` sampling dots.
- Put arrows on EACH SOLID root-locus branch, including incoming and outgoing parts where needed. Their direction follows INCREASING gain or specified parameter. For generalized loci explicitly label the varied symbol q.
- Match the source course's notation and use black-and-white hand-copy-ready output when the source uses black-and-white figures: axes and numerical points, solid locus, dashed asymptotes, arrows, and only essential letters/values. Do not add decorative colors or software interface elements absent from the required style. Follow `../SKILL.md` for SVG generation, embedded PNG and source delivery; the handwritten guide supplements the required figure.

## Per-diagram explanation that MUST be supplied

For EACH figure (do not collapse nine figures into one vague legend):

A. Specify poles and zeros and any valid included real-axis intervals.
B. For each `break`, `in`, `out`: identify whether it is a breakaway or confluence point, give coordinate and a distinct hand-copy letter.
C. Describe each asymptote by numerical angle AND POSITION: e.g. "all through sigma_a=-2; upper-right ray=60 deg; negative-real ray=180 deg; lower-right ray=300 deg". Also explain if the line overlaps an axis.
D. Provide a DIRECTION TABLE or explicit set of sentences for EVERY branch: from which pole to which break-in/breakaway/zero/infinity, including arrow LEFT/RIGHT/UP/DOWN and turning or circular direction (clockwise/counterclockwise).
E. Give a KEEP list, DELETE list and a short set of required labels. Explain which orange or numeric-K points are necessary because of the question.
F. Visually verify against the PPT example and mathematics before recommending the figure as ready to copy.

## Recurring error-pattern checks

- Three real poles at -4,-2,0 with no zeros: real intervals are `(-infinity,-4)` and `(-2,0)`, not the entire negative real axis.
- Open-loop poles at -3,-2,0 and a zero at -5: real intervals are `(-5,-3)` and `(-2,0)`; `(-3,-2)` must NOT be solid locus.
- Open-loop poles at 0,1 and zero at -1: real intervals are `(-infinity,-1)` and `(0,1)`; `(-1,0)` must NOT be solid locus; the arc emerges from a point between 0 and 1.
- Double pole at 0 and zero at -2: real interval is `(-infinity,-2)`; `(-2,0)` must NOT be colored as real-axis locus, though the upper/lower circular arcs may pass outside the real axis.
- A circled or dotted special K point is not an OPEN-LOOP ZERO. Distinguish filled point vs hollow zero, and the upper/lower symmetric points.
