<h1 align="center">Gauss - Numerical Linear Algebra Toolkit for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-1f6feb?style=flat" alt="Release 2026"></p>

<p align="center"><i>Gauss - sparse matrix solvers, eigenvalue decomposition, statistical distributions, linear algebra library</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Gauss on Windows, reference page banner" width="100%"></p>

<h2 align="center">Quick Setup for Windows</h2>
​
<p align="center">
  <a href="https://kevinkoc09.github.io/gauss/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Gauss

Gauss is a numerical linear algebra library for Windows desktop, published by Gauss Numerical Software. It provides sparse matrix solvers, eigenvalue decomposition routines, and statistical distribution functions for researchers and data analysts working in scientific computing.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit, 21H2) | Windows 11 (23H2 or later) |
| CPU | Dual-core x64, SSE4.2 | Quad-core x64 with AVX2 |
| RAM | 4 GB | 16 GB or more |
| GPU | Not required | CUDA-capable GPU for accelerated solvers |
| Storage | 500 MB free | 2 GB SSD space for scratch files |
| Matrix size | Dense up to 2,000 x 2,000 | Sparse systems beyond 1,000,000 nonzeros |

## Recipes

### Recipe 1: Solve a sparse linear system from a Matrix Market file

Load a `.mtx` system and compute the solution vector with a direct solver.

1. Open **File > Open Matrix** and select your `.mtx` file.
2. In the **Solver** panel, choose **Sparse Direct (LU)** from the method drop-down.
3. Set the fill-reducing ordering to **AMD** under **Options > Ordering**.
4. Click **Solve** and inspect the residual reported in the **Results** pane.

**Gotcha:** Matrix Market files store 1-based indices, so do not re-index the file before import or the solver will read the wrong entries.

### Recipe 2: Compute the leading eigenvalues of a large symmetric matrix

Extract the first k eigenpairs of a symmetric operator without a full decomposition.

1. Load the matrix and open **Analysis > Eigenvalues**.
2. Select **Symmetric Lanczos** as the algorithm.
3. Enter the number of eigenvalues, for example `10`, in the **k** field.
4. Set the convergence tolerance to `1e-10` and click **Run**.
5. Review the eigenvalue list and export it via **File > Export Results** to CSV.

**Gotcha:** Lanczos requires a symmetric input, so symmetrize or verify the matrix first or the routine will return complex or unstable values.

### Recipe 3: Evaluate a statistical distribution over a value range

Generate density and cumulative values for a chosen distribution.

1. Open **Statistics > Distribution Calculator**.
2. Pick the distribution family, for example **Student t**, and set its parameters.
3. Enter the lower and upper bounds of the evaluation range.
4. Choose **PDF** and **CDF** output, then click **Compute**.
5. Copy the resulting grid to the clipboard with **Edit > Copy Table**.
​
**Gotcha:** Degrees-of-freedom parameters must be positive integers for the t distribution, otherwise the dialog silently coerces the value.

### Recipe 4: Run a matrix factorization and save the factors to disk

Decompose a matrix once and persist the factors for later reuse.

1. Open your matrix and go to **Analysis > Decompose**.
2. Select **QR** or **Cholesky** depending on whether the matrix is symmetric positive definite.
3. Set the output folder under **Settings > Workspace**.
4. Click **Decompose and Save** to write `.q` and `.r` factor files.

**Gotcha:** Cholesky fails on indefinite matrices, so check the pivot report before assuming the factorization succeeded.

### Recipe 5: Batch solve many right-hand sides with one factorization

Reuse a single factorization across a set of right-hand side vectors.

1. Open the coefficient matrix and run **Solver > Factorize Only**.
2. Load your right-hand side vectors as a `.csv` via **File > Import RHS**.
3. Choose **Solver > Back-Substitute** and point it at the saved factorization.
4. Review the solution matrix in the **Results** grid and export it.

**Gotcha:** The RHS file must have one vector per column and match the matrix row count, or the substitution step will reject the batch.

### Recipe 6: Export solver statistics and residuals for a report

Capture convergence data and residuals for documentation.
​
1. After a solve, open **View > Solver Log**.
2. Enable **Detailed Residuals** to record per-iteration norms.
3. Click **Export Log** and choose HTML or plain text.
4. Attach the exported file to your analysis notes.

**Gotcha:** The detailed log only appears when iteration output is enabled before the solve starts, not retroactively.

## FAQ

### Does Gauss support iterative solvers such as GMRES and BiCGSTAB?

Yes. The **Solver** panel includes GMRES, BiCGSTAB, and conjugate gradient variants alongside direct methods, each with configurable preconditioners.

### Can I link Gauss routines from my own C or C++ program?

The Windows build ships a static library and C header, so you can call solver and eigenvalue entry points directly from a compiled project.

### What matrix file formats does Gauss read and write?

It reads Matrix Market (`.mtx`), CSV, and a native binary format, and writes factors, solutions, and logs to CSV, text, or HTML.

### Does Gauss require a GPU for large sparse systems?

No. A GPU is optional and only used when you select a CUDA-accelerated solver; CPU solvers handle large sparse systems without one.

## Notes

Gauss is a product of Gauss Numerical Software. Windows is a trademark of Microsoft Corporation. CUDA is a trademark of NVIDIA Corporation. Matrix Market is a file format maintained by the National Institute of Standards and Technology.

<!-- m:f52faf7cf9 -->

