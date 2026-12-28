# Matrix Decompositions

The classical decompositions of real matrices (LU, QR, LDL^T, Cholesky and the SVD), the
convergence of the one-sided Jacobi method for the singular value decomposition, linear least
squares, the Moore-Penrose pseudo-inverse, and the Kaczmarz method for linear systems. Vectors
and matrices are records over finite sequences, with the entries of a matrix stored as an array
of rows, e.g., `makematrix(2, 2, [: [: 1, 2 :], [: 3, 4 :] :])`, so concrete matrices can be
evaluated in PVSio. The library has 146 theories with 5,140 proof obligations.

## Highlights

* **LU factorization.** LU with partial pivoting, `P A = L U`, for every square matrix, with `L`
  unit lower triangular, `U` upper triangular and `P` a permutation matrix; solving `A x = b`
  and computing the inverse from the factors.
* **QR factorization.** Thin QR by classical Gram-Schmidt for matrices with linearly
  independent columns, QR by Householder reflections for every matrix, uniqueness of the thin
  factorization, and agreement of the two methods.
* **LDL^T and Cholesky.** The LDL^T factorization when the leading principal submatrices are
  invertible, and the Cholesky factorization `A = L L^T` of every symmetric positive definite
  matrix.
* **Singular value decomposition.** Existence of the thin and the full SVD of every matrix.
* **One-sided Jacobi SVD.** For the column-cyclic order, the off-diagonal measure converges to
  zero (Forsythe and Henrici), and the iterates converge to an SVD of every matrix, square, tall
  or wide, with repeated singular values allowed (Drmač). The library also proves convergence
  to the singular subspaces, to the set of SVDs, and, when the singular values are distinct, to
  a single SVD.
* **Least squares and the pseudo-inverse.** The normal equations, least squares through QR and
  through the SVD (the solvers behind MATLAB's backslash and `numpy.linalg.lstsq`), and the
  Moore-Penrose conditions and uniqueness of the pseudo-inverse `V S^+ U^T`.
* **Kaczmarz method.** Convergence of Kaczmarz's 1937 iterative method for linear systems and of
  its relaxed variant.
* **Examples.** Test matrices in the style of MATLAB's `gallery`, and numeric examples of every
  decomposition.

### Major theorems

| Theorem | Location | PVS Name | Contributors |
| --- | --- | --- | --- |
| P A = L U for every square A (partial pivoting) | `lu_correctness` | `lu_decompose_correct` | J. Tanner Slagel |
| For invertible A, the LU solution of A x = b is the only solution | `lu_solve_invertible` | `lu_solve_invertible` | J. Tanner Slagel |
| Thin QR (Gram-Schmidt) for linearly independent columns | `textbook_decompositions` | `qr_independent_columns` | J. Tanner Slagel |
| QR (Householder) for every matrix | `qr_householder` | `qr_every_matrix` | J. Tanner Slagel |
| Uniqueness of the thin QR factorization | `qr_uniqueness` | `qr_thin_unique` | J. Tanner Slagel |
| Householder QR equals Gram-Schmidt QR for independent columns | `qr_householder_eq_gram_schmidt` | `householder_eq_gram_schmidt` | J. Tanner Slagel |
| A = L D L^T when the leading principal submatrices are invertible | `ldl_leading_minors` | `ldl_reconstruction_leading_minors` | J. Tanner Slagel |
| Cholesky A = L L^T for symmetric positive definite A | `textbook_decompositions` | `cholesky_spd` | J. Tanner Slagel |
| Existence of the full SVD of every matrix | `svd_full` | `svd_full` | J. Tanner Slagel |
| One Jacobi rotation lowers off(A) by 2 (a_p . a_q)^2 | `jacobi_off_monotone` | `jacobi_rotation_monotone` | J. Tanner Slagel |
| off(A_k) -> 0 for the column-cyclic order (Forsythe and Henrici) | `jacobi_off_to_zero` | `jacobi_convergence_colcyclic` | J. Tanner Slagel |
| Jacobi converges to an SVD, square A (Drmač) | `jacobi_svd_convergence_full` | `jacobi_svd_convergence_full` | J. Tanner Slagel |
| Jacobi converges to an SVD, m x n A with m >= n and with m < n | `jacobi_svd_convergence_rect`, `jacobi_svd_convergence_wide` | `jacobi_svd_convergence_rect`, `jacobi_svd_convergence_wide` | J. Tanner Slagel |
| Convergence to the singular subspaces | `jacobi_svd_subspaces`, `jacobi_svd_subspaces_wide` | `jacobi_svd_subspace_convergence` (`_rect`, `_wide`) | J. Tanner Slagel |
| Convergence to the right and left singular subspaces | `jacobi_svd_subspaces_left` (`_rect`, `_wide`) | `jacobi_svd_subspace_convergence_lr` (`_rect`, `_wide`) | J. Tanner Slagel |
| Convergence of the columns for distinct singular values | `jacobi_distinct_singular_vectors` (`_rect`), `jacobi_svd_convergence_wide` | `jacobi_singular_vectors_converge_distinct` (`_rect`, `_wide`) | J. Tanner Slagel |
| Convergence to the set of SVDs: eventually within eps of an SVD | `jacobi_svd_near_svd` (`_rect`, `_wide`) | `jacobi_svd_near_svd` (`_rect`, `_wide`) | J. Tanner Slagel |
| Convergence to one SVD for distinct singular values | `jacobi_svd_limit_distinct` (`_rect`, `_wide`) | `jacobi_svd_limit_distinct` (`_rect`, `_wide`) | J. Tanner Slagel |
| The least-squares solution minimizes the residual | `least_squares` | `least_squares_optimal` | J. Tanner Slagel |
| Least squares from a QR factorization and from an SVD | `least_squares_solvers` | `householder_least_squares`, `svd_least_squares` | J. Tanner Slagel |
| The pseudo-inverse V S^+ U^T satisfies the Moore-Penrose conditions; uniqueness | `pseudo_inverse` | `pinv_svd_moore_penrose`, `moore_penrose_unique` | J. Tanner Slagel |
| Convergence of the Kaczmarz method (Kaczmarz 1937) | `kaczmarz` | `kaczmarz_convergence` | Sydney Miller, J. Tanner Slagel |

### Strategies

The file `pvs-strategies` defines proof commands for goals about vectors and matrices of this
library. They are loaded automatically by PVS in this directory.

| Command | Description |
| --- | --- |
| `(grind-vecmat)` | Algebraic `grind`: the dimension, algebra and inverse lemmas are installed as rewrites, while the basic operations and the decomposition definitions stay opaque. Accepts the options of `grind`. |
| `(eval-vecmat)` | `grind` for concrete goals: the operations are expanded entry by entry, followed by extensionality on matrices, rows and entries. |
| `(vecmat-normalize)` | Puts the sums of matrices and vectors in the goal and the hypotheses in standard form: terms sorted, equal terms collected, zero terms dropped. |
| `(vecmat-close)` | Combines the above: dimension side goals, then `grind-vecmat` and `vecmat-normalize` while the sequent changes, then `eval-vecmat`. |
| `(matsuite "<name>" p1 ... pk)` | Introduces a test matrix of the gallery (e.g., `hilb`, `vander`, `pascal`, `householder`) into the sequent. |

The theories `vecmat_simplify_examples`, `vecmat_normal_form` and `vecmat_normalize_examples`
test these commands.

## How it was made

The specifications and proofs of this library were developed with an LLM-based coding agent,
specifically Claude Code with Claude Sonnet 5, Claude Opus 5.5 and Claude Fable 5.1, directed
by J. Tanner Slagel.

![dependency graph](./matrices-matrix_decompositions-zoomed.svg "Dependency Graph")

# Contributors
* J. Tanner Slagel, NASA Langley Research Center, USA
* Sydney Miller, Salisbury University, USA (vectors, matrices and the Kaczmarz method)
* Esther Conrad, NASA Langley Research Center, USA (reviewer)

## Maintainer
* J. Tanner Slagel, NASA Langley Research Center, USA

# Dependencies
NASALib's `reals`, `analysis`, `mv_analysis` and `structures`.

![dependency graph](./matrices-matrix_decompositions.svg "Dependency Graph")

# References
* S. Kaczmarz, Angenäherte Auflösung von Systemen linearer Gleichungen, *Bulletin International
  de l'Académie Polonaise des Sciences et des Lettres, Classe des Sciences Mathématiques et
  Naturelles, Série A*, 35:355–357, 1937.
* G. E. Forsythe and P. Henrici, The cyclic Jacobi method for computing the principal values of
  a complex matrix, *Transactions of the American Mathematical Society*, 94(1):1–23, 1960.
* Z. Drmač, A global convergence proof for cyclic Jacobi methods with block rotations, LAPACK
  Working Note 196, 2007; *SIAM Journal on Matrix Analysis and Applications*, 31(3):1329–1350,
  2009.
