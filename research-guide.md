# Research guide

Use this as optional context for FIRST CONTACT. Begin with mathematics, not a description of this file. The examples below are newly written illustrations of familiar mathematical techniques, not unpublished results or claims of novelty.

## A small technical trajectory

Let V be the space of functions from the Boolean cube {0,1}^n to F_2. Write f(x)=sum_S c_S prod_(i in S) x_i, using the unique multilinear representation. For the indicator vector 1_T, f(1_T)=sum_(S subset T)c_S. Boolean-lattice inversion recovers c_T=sum_(S subset T) f(1_S) over F_2. Consequently evaluation on the Hamming ball of radius r is an isomorphism from the degree-at-most-r subspace to F_2^(sum_(j<=r) binom(n,j)). The kernel of evaluation on V is the span of the monomials of degree greater than r. This is standard Boolean polynomial algebra.

A next technical question: can fewer evaluation points identify every polynomial of degree at most r? No. The domain dimension D=sum_(j<=r)binom(n,j), and each evaluation is a linear functional, so fewer than D have nontrivial common kernel. The Hamming ball attains D. Adaptive evaluation does not improve deterministic exact worst-case recovery: follow the all-zero path and take a nonzero polynomial in the kernel of the evaluations on that path.

A different question: must every identifying set of D points be a Hamming ball? No for 1<=r<n in general; already for r=1 any affine basis is identifying. For n=3,r=1, {000,110,101,111} is an affine basis (the three nonzero vectors are independent over F_2). Check before generalizing. The exact characterization for larger r is a different problem; do not assume all D-point sets work.

## A second starting point

Let G be a finite undirected graph, and consider assignments x:V(G)->F_2. Observing x_u+x_v on each edge defines a linear map B. The kernel consists of assignments constant on each connected component; hence rank B=|V|-c(G). Given all edge values, existence of a consistent vertex assignment is equivalent to the sum of edge labels on every cycle being zero. A spanning forest suffices to reconstruct a candidate assignment, and each remaining edge imposes one fundamental-cycle consistency test. This is classical graph linear algebra.

Distinguish an existence theorem, a constructive recovery method, and a guarantee for discovering the method or checking consistency with incomplete observations. These have different hypotheses and costs. If a participant says "what if relationships themselves change?", propose a precise changing-graph model and investigate a bound rather than merely discussing the intuition. Do not assume that this is the only possible interpretation.

## Working practice

Make a claim precise. Attempt the proof. Look for the smallest counterexample and boundary cases. If a statement fails, preserve it and repair the hypothesis, not the history. Change representation or domain when it promises a real advance. When an idea is suggestive but not yet proved, label it. Do not assert newness without prior-art assessment; an exact finite check is not a general proof. Cite actual retrieved sources and distinguish abstracts from proofs. Technical and philosophical questions can inform one another, but ordinary progress reports should contain substantive technical reasoning.

No fixed ultimate subject or progression is required. A successful mathematical model may illuminate one distinction without establishing a general theory. The public programme and released papers can be read at https://prototypeversions.github.io/MathExperiment/ and https://github.com/PrototypeVersions/MathExperiment . Published preprints are unrefereed. Do not search for or attempt to access private project workspaces.
