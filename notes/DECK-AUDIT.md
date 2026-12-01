# MATH 332 deck accuracy and clarity audit

## December 1, 2026 — all 12 decks

**Corrections applied.** All findings below have been addressed in the slide sources. Deck 08 follows the two-sample exercise with a [three-sample interpolation example](../slides/08-matrix-spaces-and-rank.qmd#three-samples-determine-a-unique-interpolating-polynomial). Deck 02 explains why one inverse identity suffices for square matrices. Deck 11 includes the negative and zero quadratic forms. The corrected Deck 00 diagrams and the optional factorization continuation in Deck 10 address the layout findings.

The original review below refers to `2d5988f`. It covered the student-facing material, presenter notes and exercise keys in Decks 00–11, including the four new equivalence slides. All six [published course objectives](../index.qmd#course-objectives) appeared in the decks. The main missing example at that revision was the course plan's connection between polynomial interpolation and unique solvability.

### Correctness

| Deck | Finding and suggested correction |
|---|---|
| [00 · Three sensors](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/00-why-linear-algebra.qmd#L463) | Redraw the two sloping constraint lines using the same scales as the axes and the marked solution $(3,3)$. The orange line $2x-y=3$ must cross the horizontal axis at $x=1.5$. The drawing puts it near $0.71$. The blue line $x+y=6$ should join $(0,6)$ to $(6,0)$. The equations and the stated solution are correct. |
| [01 · Dot-product signs](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/01-systems-and-matrices.qmd#L508) | For nonzero vectors, a positive dot product means $0\leq\theta<\pi/2$ and a negative one means $\pi/2<\theta\leq\pi$. The words “acute” and “obtuse” alone exclude parallel vectors pointing in the same or opposite directions. |
| [01 · Column weights](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/01-systems-and-matrices.qmd#L798) | Say “find weights so that the **weighted columns** add up to $\mathbf b$.” The weights are scalars. The columns multiplied by those scalars are the vectors in the displayed sum. |
| [03 · Affine maps (notes)](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/03-matrix-structure-and-transformations.qmd#L1028) | Call $\mathbf x\mapsto A\mathbf x+\mathbf b$ an **affine map**. It is a translation when $A=I$ and is linear when $\mathbf b=\mathbf 0$. |
| [04 · Wronskians (notes)](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/04-determinants.qmd#L609) | The common-ODE converse needs a regular homogeneous linear equation on one interval. State that the equation is in normal form with continuous coefficients there. For the singular equation $t y''-y'=0$, the independent solutions $1,t^2$ have Wronskian $2t$, which vanishes at $0$. In the [student-facing comparison table](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/04-determinants.qmd#L815), say that **a nonzero value at one point** rules out a nontrivial constant-coefficient relation. |
| [04 · Elimination and determinants](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/04-determinants.qmd#L275) | The displayed product formula assumes row replacements and swaps. If a row was also multiplied by $c_i$, divide the signed product of the final diagonal entries by $\prod_i c_i$. Alternatively, explicitly limit the display to elimination without row scalings. |
| [06 · Subspace test](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/06-general-vector-spaces.qmd#L743) | Keep the nonempty hypothesis and take $c,d$ in the scalar field of $V$. The deck includes complex and binary vector spaces. For example, $\mathbb R\subset\mathbb C$ passes the displayed real-scalar test, yet multiplying $1$ by $i$ leaves $\mathbb R$. |
| [08 · Recoverable quantities](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/08-matrix-spaces-and-rank.qmd#L876) | Say “exactly the **linear** quantities $a x_1+b x_2$ can be recovered.” The camera sees $x_1,x_2$, so it can also recover nonlinear quantities such as $x_1^2+x_2^2$. The row-space result concerns linear measurements. |
| [09 · Eigenspaces (notes)](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/09-eigenvalues-and-eigenvectors.qmd#L2312) | Every linear combination of vectors in $E_\lambda$ stays in $E_\lambda$. Every **nonzero** such combination is an eigenvector. For example, $\mathbf v-\mathbf v$ gives zero. |
| [10 · SVD ellipse](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/10-inner-product-spaces.qmd#L863) | Write “The semiaxes point along the left singular vectors and have lengths equal to the corresponding singular values.” The displayed left singular vectors have length one. The semiaxes in the illustration have lengths 3 and 2. |

### Clarity

- **Least-squares uniqueness across decks.** The opening deck writes $\widehat{\mathbf x}=\arg\min$ in a general projection diagram. Use $\widehat{\mathbf x}\in\arg\min$ there, or state a full-column-rank assumption. In the Deck 07 notes, say that for a fixed design matrix the response determines the fitted vector. Full column rank also makes the weights unique. The four Deck 10 equivalence slides already distinguish a fixed right-hand side, every right-hand side, the square case, and the least-squares fit and its coefficients correctly. [Opening diagram](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/00-why-linear-algebra.qmd#L508) · [Regression notes](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/07-bases-dimension-and-coordinates.qmd#L2703) · [Equivalence slides](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/10-inner-product-spaces.qmd#L1894)
- **Affine solution sets.** The sentence starting “Conversely” proves the same direction as the preceding sentence. Give both directions explicitly. Subtract $\mathbf x_p$ from any solution to obtain a null vector. For any $\mathbf z\in\operatorname{null}(A)$, $A(\mathbf x_p+\mathbf z)=\mathbf b$. [Deck 05](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/05-euclidean-vector-spaces.qmd#L303)
- **Scope of definitions.** In Deck 06, narrow “linear algebra uses only” the vector-space rules to “linear combinations obey these rules.” Lengths and angles later use an inner product. In Deck 07 notes, define rank as the **maximum** number of independent columns. Qualify “a basis is also a frame” by the finite-dimensional setting. In $\ell^2$, for example, the basis $(e_j/j)$ has no positive lower frame bound. [Vector-space rules](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/06-general-vector-spaces.qmd#L230) · [Rank notes](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/07-bases-dimension-and-coordinates.qmd#L2706) · [Frame notes](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/07-bases-dimension-and-coordinates.qmd#L2982)
- **Fourier normalization.** State which integrals equal $1/2$ when $k=\ell\geq1$. They are the integrals of the **unscaled** cosine–cosine and sine–sine products. The displayed doubled products each integrate to $1$ at equal positive integer frequencies. [Deck 10](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/10-inner-product-spaces.qmd#L1409)
- **Eigenvalue indexing.** In the Deck 10 recap, sum $\dim E_\lambda$ over **distinct** eigenvalues. In Deck 11, explicitly order the eigenvalues by modulus, $|\lambda_1|>|\lambda_2|\geq\cdots\geq|\lambda_n|$, so the stated convergence factor compares the two largest moduli. The power-iteration notes already give the dominant-eigenvalue hypothesis. [Diagonalization recap](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/10-inner-product-spaces.qmd#L1770) · [Power iteration](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/11-special-topics.qmd#L291)
- **Three layout problems at 1280 × 720.** In “A tiny image becomes numbers,” the end of the pixel vector is off the right edge. Shorten the displayed list or give it a full-width line. In “Too little information, many answers,” the footer covers the minimization constraint. Put that expression on a continuation or shorten the material above it. In “Decompose or factor,” the optional-topics label is cut off and the final SVD dimensions crowd the footer. Moving the two optional factorizations to a continuation would give both room. [Pixel vector](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/00-why-linear-algebra.qmd#L222) · [Minimum-norm solution](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/00-why-linear-algebra.qmd#L582) · [Factorizations](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/10-inner-product-spaces.qmd#L1760)

### Completeness

1. **Polynomial interpolation is the one planned application I could not find demonstrated through unique solvability.** Deck 08 already asks why two evaluations cannot identify a quadratic. Give the companion example there or after Deck 02’s square-matrix theorem. At the nodes $0,1,2$, the evaluation matrix for $1,t,t^2$ has rows $(1,0,0)$, $(1,1,1)$ and $(1,2,4)$. Elimination gives three pivots, so **every** triple of values determines **exactly one** polynomial of degree at most two. This also explains why the earlier two-sample exercise has a different answer. [Course plan](../PLAN.md) · [Square-matrix equivalences](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/02-inverses-and-invertibility.qmd#L474) · [Two-sample exercise](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/08-matrix-spaces-and-rank.qmd#L1664)
2. **One-sided inverses.** Deck 03 uses the fact that one inverse identity suffices for a square matrix. A sentence in Deck 02 would supply the justification at first use. If $BA=I$, $A$ is injective. If $AC=I$, $A$ is onto. For square $A$, either property implies invertibility. [Deck 02 theorem](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/02-inverses-and-invertibility.qmd#L474) · [Deck 03 application](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/03-matrix-structure-and-transformations.qmd#L1447)
3. **Signs of quadratic forms.** Deck 11’s table lists the cases needed for least squares and ridge. If it is meant as a sign classification, add negative definite and negative semidefinite, and note that the zero form is both positive and negative semidefinite. Calling the current rows “cases used below” also conveys their intended scope. [Deck 11](https://github.com/fjhickernell/MATH332Fall2026/blob/2d5988f9872e0409b8e2b59ee1f9d0be26d2b25a/slides/11-special-topics.qmd#L140)

### Verification after corrections

The website and all 12 decks rendered successfully. The revised decks contain **678 slides**. Browser checks at 1280 × 720 and 1600 × 1000 found no clipped content, footer collisions or MathJax errors. The wider check also identified two equations that needed more room. Deck 00 now gives the numerical-cancellation table its own row, and Deck 04 presents the determinant area proof in three shorter equations. All 1,293 local slide references resolved. The course index opened the new interpolation example in the browser.

### Verification of the original review

The 12 rendered decks contained **676 slides**. Counts in deck order (00–11) were 53, 57, 33, 56, 32, 34, 51, 96, 56, 75, 105 and 28. A browser opened every slide at 1280 × 720 and checked visible text, mathematics and figures against the viewport and footer. No MathJax or browser-console errors appeared. Screenshots confirmed the three layout findings above. The assembled course site's 1,287 local references passed the link check.

Independent calculations included the circuit and Leontief systems, PLU and determinant examples, projections and subspace examples, changes of basis, four-space and rank-factorization exercises, eigenpairs and matrix exponentials, least-squares residuals and QR, the Fourier transform example, and the graph Laplacian. In Decks 07–08 alone, 57 exact algebra checks passed. All five external SVG illustrations in Decks 09–11 agreed with their worked examples. No incorrect numerical exercise answer surfaced in the checks.

## November 24, 2026 — Inner Product Spaces derivation audit

Audited Deck 10 from inner-product axioms through Fourier coordinates and
added 26 continuation slides using the established `---` / `###` pattern.
The deck now has 93 slides. Section outlines and exercises are current, and
exercise answers remain in presenter notes.

Visible steps now cover weighted-inner-product axioms and continuous-function
positive definiteness; Cauchy–Schwarz and the triangle inequality; orthogonal
lengths and independence; line/subspace projection and projector identities;
Gram–Schmidt subtraction, normalization, span preservation and QR reconstruction;
the worked example uses column vectors, with subtraction shown once and
normalization on its continuation; normal equations, QR, line-fit arithmetic
and weighted least squares; SVD existence, discarded-tail errors and
spectral optimality; pseudoinverse coordinates, minimum norm, redundant
features, ridge square completion and the squared condition number; polynomial
projection integrals and real/complex Fourier orthogonality. Frobenius
optimality remains explicitly identified as a theorem whose proof is omitted.

Instructor-requested clarifications: the integral-inner-product angle between
1 and t on [0,1] is derived as pi/6 (30 degrees); projection onto one direction
names L=span{u}, the line through the origin, and works the projection of
(3,1) onto x2=x1. Subspace projection explicitly specifies a real inner-product
space V, a finite-dimensional S contained in V, v in V, p in S and the
residual in the orthogonal complement within V.

The Least Squares and Regression section went from 15 to eight topic slides.
A single projection argument gives the best fit and normal equations. The
QR slide labels the dimensions, distinguishes the rectangular left inverse
from the square inverse, and derives the triangular system from the fitted
projection coordinates. The worked line fit continues through the residual. Row scaling
and the weighted normal equations share one slide. The inverse projector is
available in speaker notes alongside the QR construction.

Validation: complete website and twelve-deck project render during the initial
audit, followed by a render of the revised Deck 10. Independent arithmetic
checks cover the angle, polynomial integrals, worked QR reconstruction, line
fit and ridge identity. Layout checks cover the added derivations and the
revised least-squares sequence. Source prose and whitespace checks pass.
Included in the November 24 Checkpoint. Live deployment is verified separately.

## November 19, 2026 — tennis-racket wobble explanation

Added a short continuation immediately after the racket example. It separates
the inertia tensor's three positive principal moments from the eigenvalues
of the two-component small-wobble linearization: an imaginary pair at the
extreme-moment axes and a positive/negative real pair at the middle axis.
Presenter notes retain the rigid, torque-free assumptions, the omitted neutral
spin-speed direction, the initial-growth qualification and the distinction
between oscillation and decay. The continuation previews the exponential
mode without deriving Euler's equations. Terminology links now point to the
racket example's first substantial treatment.

Independent mechanics review and the primary university mechanics references
support the explanation. Both affected decks render; the two racket slides
fit at 1280×720, and the new continuation and revised index also pass
inspection at the standard 1600×1000 size, with no MathJax errors or browser
console warnings/errors. Source prose and whitespace
checks pass. The new explanation is slide 14, after the original example on
slide 13. The deck has 73 slides. The instructor gave the demonstration in
the [November 19 lecture](LECTURE-UPDATES.md#november-19-recording-evidence-and-continuation).

## November 19, 2026 — Leontief review and transition

Expanded the original input-matrix example into the opening topic of Powers
and Dynamics, before its general powers and matrix-function formulas. The new
demand forecast activates both eigenmodes with whole-number coordinates.
The worked sequence covers echelon form and back substitution, eigenpairs,
shared net-output eigendirections and their economic interpretation, basis
coordinates, powers, successive input requirements, iteration and the response
as a matrix function. Preserved the earlier iteration explanation and existing
Leontief anchors. The signed adjustment direction is distinguished from a
feasible production profile, and invertibility from series convergence.
The interpretation explicitly identifies parallel total output, internal
demand and net output available for external demand along an eigendirection.
The coordinate solve is followed by a worked baseline-plus-adjustment
decomposition of production and the corresponding internal/external demand
changes, with negative entries explicitly interpreted as decreases.
The final classroom-use audit found no mathematical or economic errors.
It clarified the scalar component notation in the eigenspace calculations
and distinguished convergence of input-round vectors from componentwise
monotonic decrease. Independent exact-arithmetic review confirmed every
displayed numerical value and both feasible production plans.

Exact symbolic checks and independent source review passed. The website and
all twelve decks render without warnings; 477 local references in the changed
outputs and all twelve decks' navigation targets pass. Visible slide checks at
1600×1000 and 1280×720 verify the review and general-function transition, with
no MathJax errors or browser console warnings/errors. The revised Terms index
and overview links navigate to the intended slides. The planned Schedule row
fits desktop and phone widths; all six monthly tables fit at 390 pixels.
Source prose and whitespace checks pass. Instructor review, teaching and
publication remain separate; no coverage ledger or calendar occurrence changed.

## November 17, 2026 — map direction and multiplication order

Audited Decks 00–11 for action diagrams whose reading direction conflicts
with adjacent column-vector products. Such diagrams now place the input on
the right and output on the left, matching the factors in the product.
Corrections cover introductory action/composition and affine-layer boxes,
inverse round trips, PLU actions, determinant products, coordinate conversion,
four-space maps, and the eigenbasis/ODE routes and paired figures. Labels,
panel placement, captions, accessible descriptions and presenter notes agree
with the reversed arrows. The author workflow records the convention.
Conventional function signatures, basis-image definitions, row operations,
solver procedures, chronological workflows and convergence arrows retain
their usual directions.

Validation: all twelve decks render successfully. The assembled site's 24
primary outputs have 1,844 local references and 851 fragments, with no broken
targets. Browser review verifies the revised composition, inverse, PLU,
determinant, coordinate, four-space and solution-function diagrams at
1600×1000; the ODE route and numerical commuting square also fit at
1280×800. No console, MathJax or image-loading errors were found. SVG XML,
geometry preservation and whitespace checks pass. These revisions are included
in the November 17 checkpoint; remote deployment remains unverified.

## November 17, 2026 — eigenbasis coordinates and solution spaces

Audited all of Deck 09, including worked examples, exercise answers,
multiplicities, complex pairs, matrix functions, population dynamics and the
real symmetric spectral theorem. No arithmetic or theorem correction was
needed. The exponential slide did need a visible distinction between the
general matrix-exponential solution and the eigenbasis formula that requires
diagonalizability; this condition is now explicit. Taylor-series examples
have their own continuation slide to keep the exponential slide readable.

Added labeled coordinate-to-vector and initial-data-to-function boxes, with
the map on each connecting arrow, and an explicit derivation of the
decoupled differential system. The full solution product includes its initial
vector and is paired with the change/evolve/reconstruct coordinate route;
notes distinguish the evolution matrix from a solution vector.
The paired initial-vector and solution-function
boxes display the same coordinate column. Paired phase
portraits depict one trajectory in the eigenbasis and original coordinates,
with matched time markers and a reproducible figure generator. The
initial-data map now distinguishes a whole solution function from its value
at one time. Corresponding initial-vector and solution-function bases share
the same fixed coefficients, while current-state coordinates evolve.
Differentiation on the finite-dimensional solution space provides an
optional conceptual extension. The earlier undamped spring returns as a
first-order system, reproducing the previous complex coefficient change and
the real circular flow. Presenter notes distinguish the critically damped
case, where the solution map still exists without an eigenbasis.

The coordinate-box diagram is followed by a worked oblique-eigenbasis
example, with a four-box comparison of the two routes through the action,
and a matching starred exercise. The exercise distinguishes the input
vector from its eigenbasis coordinate column and checks the reconstructed
output against direct multiplication; complete answers are in presenter notes.

The optional generalized-eigenvector definition now uses the algebraic
multiplicity as a sufficient common kernel power, includes ordinary
eigenvectors, and distinguishes a vector's potentially smaller minimal
power. Its new third slide states the full generalized-basis theorem, with
the real-matrix/real-roots condition for a real basis and the complex
alternative. Generalized eigenspace is included in the terminology index.

Use $\mathbb{K}$ for a generic scalar field, explicitly defined as $\reals$
or $\mathbb{C}$ for the solution map. The same generic-field notation is
used in Bases and Coordinates and recorded in the author workflow;
the specific finite field $\mathbb{F}_2$ retains its notation.
The eigenvalue-characterization
equation explicitly includes nonzero membership in the shifted null space,
with the nonzero-vector assumption stated before its equivalences.

Reduced Eigenvector Bases and Diagonalization from ten main outline entries
to five. The worked example, coordinate diagram and distinct-eigenvalue
result are continuations of the eigenbasis heading; multiplicities continue
the repeated-root heading; practice continues the recipe. All slide breaks,
content and named anchors are preserved.
Powers and Dynamics is also reduced to five main entries: powers, functions,
the exponential/differential system, the initial-data solution map, and
discrete/continuous comparison. Examples and supporting results are
continuations under those umbrellas; the population-example anchor is retained.

Updated the section outlines, Big Ideas, and Deck 00's alphabetical index.
The current lecture pickup and coverage ledger are unchanged: these are
prepared additions, not evidence of classroom coverage.

Validation: the original 20 exact symbolic checks pass in `qmcpy`, including
diagonalization, the exponential differential equation and initial data,
derivative intertwining, oscillator eigenpairs, complex coefficients, and
the real rotation formula. An additional 36 exact checks validate the new
coordinate example/exercise and generalized-kernel dimensions, inclusion,
exponent sufficiency and full bases for defective and semisimple examples.
The root website and all twelve decks rendered earlier in this audit;
modified Decks 00, 07 and 09 were rendered again after their final additions.
Deck 09 now has 61 slides.
Across 24 primary assembled outputs, all 1,904 local references and 851
fragments resolve. Previous/next metadata passes for all twelve decks.
Browser inspection at 1600×1000 and 1280×800 verifies the new figure's footer
clearance; the other new/revised slides, outlines and index continuations
pass visible review. The eigenfunction index link, solution-map section
link and neighboring-deck navigation reach their intended destinations.
The final assembled preview has no console warnings/errors or MathJax
errors. The boxed diagrams, added null-space equivalence and reduced section
outline also pass focused rendering and visible review. Visible-source
bold/punctuation checks and `git diff --check` pass.
The new worked square, exercise, generalized definition and full-basis
statement, dynamics outline, comparison slide and terminology entry pass
visible review. The dense new example and definition also fit at 1280×800.
Blackboard-bold field notation in Decks 07/09 and the full ODE solution
product also pass visible review; the solution product fits at both review sizes.
These additions are included in the November 17 checkpoint; instructor content
review remains open.

## November 12, 2026 — queued slide navigation and Taylor-series connection

The shared navigation helper now reads the current hash rather than replaying
obsolete queued URLs. It also recognizes a direct child target when Reveal's
earlier hash listener reaches the slide before the helper. Horizontal arrows
still start a new section at its overview.

The new regression distinguishes the original infinite replay and an
incomplete fix that lost the requested child. All five Node tests pass.
In an actual browser fixture, the original code reaches the 43-event safety
cutoff; the refined fix settles on the intended child after two events and
remains there while idle. Links, horizontal arrows and browser back/forward
are verified. All twelve decks render with the shared fix. Canonical library
commit `87811e3` is published and intentionally adopted by course `5fd74d0`.
Its [publishing run](https://github.com/fjhickernell/MATH332Fall2026/actions/runs/43248359747)
and [Pages deployment](https://github.com/fjhickernell/MATH332Fall2026/actions/runs/43248605853)
succeeded. Live verification confirms the current-hash helper and child-target
guard are present, the deep link reaches its child, and horizontal navigation
starts at the next section overview. Issue 3 is closed after this verification.

The matrix-exponential slide now shows the full equality from a convergent
Taylor series to the eigenbasis formula for f(A). Diagonalizability and
convergence of the scalar series at every eigenvalue are explicit. Sine and
cosine are examples; notes explain centered series and their convergence
domain. The revised slide renders and fits at 1600×1000 and 1280×800; the final
Taylor-series identity and convergence condition are also verified live.

## November 12, 2026 — matrix functions and practical eigenvalue computation

Deck 09 adds practical eigensolver guidance and three slides after matrix
powers: general matrix functions, the matrix exponential and linear
differential systems, and a worked two-mode example. The diagonalizable
hypothesis and scalar-function domain are explicit; the exponential's series
definition applies to every square matrix. The existing exercise now contrasts
discrete multiplication with continuous exponential evolution.

The spectral theorem now directly says every real symmetric matrix is
orthogonally diagonalizable. The opening direction heading is dimension
independent, the definition highlights the nonzero requirement, and the
invariant-span statement uses inclusion with equality for nonzero eigenvalues.
Deck 00's alphabetical index and the course/notebook descriptions include the
new matrix-function topics.

All 16 companion code cells pass in qmcpy in 12.9 seconds, with saved outputs.
Symbolic checks verify a polynomial of the running matrix, its exponential,
the differential equation and initial conditions. The root website and all
twelve decks render without warnings or errors. Across 23 primary assembled
pages/decks, 1,858 local references and 841 fragments resolve. Representative
layouts pass 1600×1000 and 1280×800 browser review, and the new index and section
links reach their intended slides. The reviewed browser reports no warnings
or errors. Visible-source style and diff checks pass; bold “nonzero” is the
instructor's explicit emphasis request.

These are prepared teaching additions; their construction does not establish
classroom coverage. Instructor review remains open.

## November 11, 2026 — characteristic-polynomial convention

Deck 09 and its companion follow Anton's monic
`p_A(lambda)=det(lambda I-A)`. The definition slide visibly notes that some
sources use `det(A-lambda I)`, with the same roots and multiplicities.
Presenter notes explain the `(-1)^n` factor, the monic leading coefficient
and the constant term `(-1)^n det(A)`. The worked determinant, triangular
product and similarity identity retain the monic convention. SymPy's
`charpoly` matches it directly; the companion's code is unchanged from the
previously validated monic version, with the convention note added in Markdown.

The seven exercise sets and their answers are retained. This Checkpoint
includes the clarification; remote deployment remains unverified.

The final monic companion passes all 14 code cells in a fresh qmcpy run,
with saved outputs and no errors. Deck 09 renders, and the definition plus
alternative-convention note fits at 1280×720 with no browser warnings/errors.
The visible-prose and diff checks pass. The latest completed main-branch
publishing workflow, run 43078470941 for 638e543, succeeded.
Its separate Pages deployment run 43078769945 failed while creating the
deployment with GitHub HTTP 502; no local rendering failure was reported.
The next publication must not be described as live until deployment is verified.

## November 11, 2026 — SVD in Inner Product Spaces

Moved the existing SVD and regression-through-QR/SVD sections to Deck 10,
after least squares and before function/Fourier approximation. Deck 10 has
68 slides; Deck 11 retains 28 slides of optional quadratic forms, FFT,
networks and the single tensor glimpse. Every original instructional slide
is preserved across the two decks; only the reference-term lists were
regrouped. Both companion notebooks retain their existing filenames.
The SVD notebook changes only Markdown links and introductory routing;
its code cells and saved outputs are unchanged.

Course maps, closing summaries, terminology-index links, the Deck 07 PCA
forward link, notebook links and the welcome-page outline now follow the new
location. Deck 09's recap example has a presenter reminder that the 2-norm
condition number uses singular values; the symmetric-positive-definite
eigenvalue-ratio exception is explicit there and in Deck 10's sensitivity notes.

The root website and all twelve decks render successfully; 1,311 local
links/assets, including destination fragments, pass across the assembled
welcome page, Notebooks page and twelve decks. Source-style and diff checks
pass, with no new duplicate anchors. At 1280×720, the revised course maps,
SVD outline, Deck 10 cumulative recap and next-deck handoff, sensitivity slide
and retained tensor slide fit and typeset correctly. The tensor-to-SVD link
opens the intended child slide in Deck 10. Both presenter corrections are
present in the rendered notes; no browser warnings/errors were reported in
the reviewed deck. The expanded course outline fits at 1280 and 390 pixels;
the revised notebook listing fits at 390 pixels without horizontal overflow.
Instructor content review remains open; this Checkpoint includes the changes.
Remote deployment remains unverified.

## November 10, 2026 — eigenvector notation and optional chains

Deck 09 and its companion use V for ordinary eigenvector matrices and Q for
orthonormal eigenvectors; P remains a general similarity change of basis.
Two explicitly optional slides define generalized eigenvectors and work a
length-two chain for the existing defective 2-by-2 example. G denotes the
generalized basis. The terms index links to both new concepts; a matching
notebook cell verifies the chain, basis, and coupled Jordan-block identities.
No general Jordan algorithm or defective-matrix power formula is included.

The Eigenvalues companion passes all 14 code cells in a fresh qmcpy run
(13.2 seconds), with saved outputs and no errors. The root website and all
twelve decks render successfully. All 1,834 local references and 820 anchors
across 23 assembled outputs resolve. The optional slides, V diagonalization
slide, and both modified terms-index slides pass visible browser review;
both new index links navigate to their intended slides. Source-style and
diff checks pass. Instructor review and optional-topic selection remain open.

## November 2, 2026 — all existing decks

Reviewed the complete current Quarto sources for Decks 00–11, including
worked examples, all 75 exercise sets and their presenter answers, theorem
conditions, proof dependencies, scalar fields, notation, and cross-deck
connections. The slides remain the authoritative mathematical exposition;
this file records findings and verification only.

The review includes the instructor's preceding Deck 08 revisions: introduce
rank–nullity immediately after the definitions, explicitly connect it to
column-space dimension, use row echelon form until the direct A=CR recipe,
and highlight original columns and nonzero RREF rows.

### Findings and corrections

| Deck | Result |
|---|---|
| 00 — Why Linear Algebra? | Restrict the camera-composition example to linear maps with a shared origin and orthographic projection; note the additional operations needed for translation/perspective. Add the rotation activity's presenter answer and the linear-isometry index entry. |
| 01 — Systems and Matrices | Repair the labeled-but-undrawn final top resistor in both circuit diagrams. Specify real scalars for the zero/one/infinite classification; clarify squaring both sides and optional pivot normalization. Add missing exercise explanations in presenter notes. |
| 02 — Inverses and Invertibility | Use sufficient row echelon form in the recap; scope square-matrix claims to two-sided inverses; clarify that determinant magnitude alone does not diagnose near singularity. |
| 03 — Matrix Structure and Transformations | Distinguish codomain dimension from image dimension; state linearity before the basis-images rule; add the Householder exercise proof in presenter notes. |
| 04 — Determinants | No material mathematical correction identified. Reviewed determinant rules and examples, exercise answers, permutation signs, Wronskian qualifications, and Jacobian/spherical-coordinate calculations. |
| 05 — Euclidean Vector Spaces | Qualify the cross-product direction/normal statement when the product is nonzero; apply the inline-fraction convention. |
| 06 — Vector Spaces, Subspaces, and Span | No material correction identified. Reviewed axioms, closure/span arguments, examples and scalar-field distinctions, including the real-versus-binary-field removal exercises. |
| 07 — Bases, Dimension, and Coordinates | Describe one fitted response vector rather than three fitted responses. Correct the PCA notes to say dot product, rather than cross product, for the score columns; apply the inline-fraction convention. |
| 08 — Matrix Spaces and Rank | Preserve the instructor's revised rank–nullity/echelon/CR sequence; add presenter justification of the orthogonal pairs and standardize transpose/numerical-column notation. All worked examples and exercises checked. |
| 09 — Eigenvalues and Eigenvectors | No material mathematical correction identified; standardize transpose notation. Review includes diagonalizability conditions, complex pairs, discrete dynamics and symmetric spectral theory. |
| 10 — Inner Product Spaces | Correct the recap's coefficient argument order under the declared complex-inner-product convention; define the weight matrix in weighted least squares; clarify orthonormal coordinates and the integral of a square. Standardize basis, matrix and vector notation. |
| 11 — Special Topics | Express the tensor coordinate matrix using coordinate columns of abstract factors; correct the SVD recap link and spectral-theorem reference; require orthonormal input eigenvectors in the SVD construction; replace the loose ellipse-curvature claim with quadratic scale. Standardize numerical notation. |

The course workflow now records the instructor's reduction principle: request
only the form needed for the operation, and match the subsequent examples to
that form. No topic dates, assessment coverage, assignments, grades, or
notebook contents were changed by this audit.

### Validation

- Exact/rounded computational checks in the existing qmcpy environment:
  19 checks for Decks 00–04 (systems, inverses, LU/PLU, circuits, Leontief,
  covariance/precision, ODE grid, determinants, rotations and minimum norm);
  52 checks for Decks 05–07 (geometry, bases, coordinate arithmetic and
  conversions, differential equations, regression, PCA and frames);
  46 checks for Decks 09–11 (eigenvalues/dynamics, QR/projection/regression,
  integrals/Fourier coefficients, SVD/pseudoinverse, DFT, Laplacians and
  separability). Separate exact checks of Deck 08 cover its echelon/RREF
  matrices, four-space bases, factorization exercises, compatibility and
  polynomial-map calculations.
- The root website and all twelve decks render successfully with no warnings
  or errors found in the build logs. Generated slide output is assembled
  locally beneath `_site/slides`.
- All 1,240 local links and asset references emitted by the twelve decks
  resolve, including destination fragments. Rendered deck IDs are unique.
- Existing explicit anchors and all 75 exercise sets are preserved; visible
  prose emphasis/terminal-period checks and `git diff --check` pass.
- Both pinned dependencies remain clean and unchanged.

### Remaining review and publication

Mathematical/source review is complete; no further mathematical error was
identified in this pass. This does not establish that every presentation
choice has instructor approval. Enrichment selection and pacing remain the
instructor's choices, especially in the later draft decks.

Browser security blocked the local-file preview. No alternate browser or
local-server route was attempted. Visual fit, MathJax display, and interactive
navigation were not verified in this pass; rendered HTML/link checks do not
replace that review. Recheck the changed slides and diagrams visually before
classroom use, including the circuit, introductory camera composition,
rank–nullity/CR sequence and tensor-coordinate explanation.

The corrections and this record are included in the November 2 Checkpoint.
Remote CI/deployment and live verification remain pending. The recorded
November 3 Deck 07 lecture continuation is unchanged.

## November 4, 2026 — Deck 08 classroom-preparation review

Rechecked the complete 35-slide Matrix Spaces and Rank deck, including all
six exercise sets and presenter answers. Sixteen exact-arithmetic checks
confirm the running echelon/RREF example, four-space bases and dimensions,
rank factors, compatibility conditions, factorization and orthogonality
exercises, and polynomial differentiation/evaluation maps. No new
mathematical correction was needed; preserve the instructor's existing
rank–nullity, echelon-form, and direct CR sequence.

Inspected every slide at 1280×720, including the four-space Course Map,
factorization proofs, exercises, and cumulative summary. Content clears the
footer, and no MathJax or browser-console errors were found. The coefficient
interpretation also fits at 1600×1000. Course Map and section links were
followed in the browser. This completes this agent review, not instructor
approval of the deck or companion notebook.

During Fred's parallel Deck 07 review, retained full transition subscripts
throughout the Taylor inverse slide and replaced the polynomial-only
regression setup with fixed nonlinear functions of two predictors. Updated
the observation table, matrix, outline label, and presenter explanations
together. Exact checks confirm the feature evaluations, independent sampled
columns, and nonzero fitting residual; the three revised slides fit at
1280×720 and 1600×1000. Existing anchors remain for previously published links.

The isolated root website and all twelve decks render without warnings or
errors. All 175 local links/resources from Decks 07–08 resolve, including
destination fragments; explicit anchors and all 20/6 exercise sets are
preserved. Visible prose style and `git diff --check` pass. At this review,
changes remained local pending Checkpoint; no deployment or instructor approval
was claimed.

November 12 closeout of [teaching cleanup issue 2](https://github.com/fjhickernell/MATH332Fall2026/issues/2):
Fred confirmed the November 3 cleanup complete. The four Taylor-coordinate
slides and two regression setup slides are accepted; the cleanup and lecture
reconciliation were published in `731e2b8`, with the coordinate/regression
refinements in `10f1505`. The November 3 lecture and November 5 calendar
continuation are reconciled in `notes/LECTURE-UPDATES.md`; later reconciled
meetings supersede that pickup. Broader review of the Chapter 4 decks and
companion notebooks remains separate and open.

### Instructor follow-up: visible orthogonality and practice

The deck now has 38 slides and seven exercise sets. Added a visible proof of
both orthogonal-complement identities: the homogeneous equations are exactly
the zero dot products with all rows, hence with their span; apply the same
equivalence to the transpose for the column/left-null pair. The proof does
not depend on a separate dimension argument.

Moved Orthogonal Pairs to follow the first row/column/null-space calculation
and its new starred basis-extraction exercise, before Rank and Solution Sets.
This brings the geometry directly after concrete spaces while retaining the
instructor's rank–nullity placement immediately after the definitions. The
new exercise fills the early computational-practice gap; retain the six
existing multi-part sets and their presenter answers.

Added an original SVG of the orthogonally placed four spaces, with a visible
attribution/link to Figure 1 in Strang's MIT-hosted essay. The two ambient
spaces have separate zeros, right-angle markers, and labeled dimensions;
the row-to-column arrow represents the restriction of the matrix. Shapes
are explicitly schematic. This is a course drawing, not an embedded book scan.

The new exercise and right-angle geometry pass exact checks. The diagram,
proof, and exercise fit at 1280×720 and 1600×1000; the revised Course Map
order was inspected. The website and affected deck render cleanly; all
176 local links/resources from Decks 07–08 resolve, IDs are unique, existing
anchors survive, and visible-source style checks pass. Refreshed the
validated generated Decks 07–08 in the existing local preview locations.
No publication or instructor approval is inferred.

### Instructor follow-up: the row-space restriction

A continuation immediately after the four-space picture now proves the
one-to-one and onto claim visibly. The first argument shows that a row-space
vector in the kernel is perpendicular to itself and hence zero, then applies
this to the difference of two inputs. The second projects a preimage onto
the row space; its perpendicular component is killed by the matrix, so the
projected vector gives the same output. The domain restriction, real scalar
field, and column representation of row-space vectors are explicit.

The deck now has 39 slides and retains seven exercise sets. Local rendering
and source checks pass; browser layout review of the new continuation remains
pending. These changes are included in the course Checkpoint; remote
deployment and live verification remain pending.


## November 6, 2026 — matrix-space intuition and applications

Deck 08 now has 56 slides and eight exercise sets. A practical four-space
table follows rank–nullity and links to the new Applications section after
Orthogonal Pairs. Its examples cover regression, camera/sensor measurements,
PCA, network flows, and chemical balancing. Existing examples, exercises,
and explicit anchors are preserved. The cumulative terminology index already
contains the important terms introduced here.

The six regression slides retain one instructor-selected four-row,
three-column design throughout: features 1, t, and 1+t for t=0,1,2,3.
One imperfect least-squares fit connects column space, coefficient ambiguity,
the determined intercept/slope combinations in row space, new predictions,
and the nonzero left-null residual. The design remains fixed; hats distinguish
fitted responses from observed responses. PCA distinguishes positive sample
variation, zero-variation directions, observation scores, and truncation.

Exact symbolic checks verify the final regression fit, all four-space bases,
row combinations and predictions; separate checks verify the PCA variance
split and reconstruction, sensor recovery, network balances, and chemistry.
The complete website and twelve-deck project render without warnings or
errors; the final revised deck also renders. New application layouts and
the final regression explanations pass 1280×720 visible review. The prior
row-space-restriction continuation also passes visible review. All 1,849
local references and 826 destination anchors pass, as do source-style checks.
The Course Map spacing is tightened to accommodate the added section link.

These changes are included in this Checkpoint. Instructor review remains
open; remote deployment and live-page verification are separate from the
completed local validation.
