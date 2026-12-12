# MATH 510 Final Project

## Comparing Lanczos and Block Lanczos for a Tensegrity Stiffness Matrix

This project uses scalar Lanczos and block Lanczos methods to approximate eigenvalues of a symmetric stiffness matrix assembled from a six-bar tensegrity ball. A dense eigensolve provides a reference for evaluating the iterative methods.

## Model

The model contains 12 nodes in three dimensions, connected by six compression bars and 24 tensile members. Its stiffness matrix is \(K=K_\phi+K_\sigma\), with dimensions \(36\times36\).

The notebook uses:

- Bar stiffness \(k_b=100\ \mathrm{N/mm}\)
- Cable stiffness \(k_s=1\ \mathrm{N/mm}\), with a factor of \(1/2\) in each cable stiffness contribution
- Bar prestress coefficients \(\lambda_i=3\) and cable prestress coefficients \(\gamma_j=2\)

The dense reference spectrum has six zero eigenvalues, corresponding to the rigid-body motions of a free three-dimensional structure, and 30 positive eigenvalues.

## Notebook contents

Run \`Project.ipynb\` from top to bottom. It:

1. Defines the node coordinates, member connectivity, and prestress coefficients.
2. Assembles \(K_\phi\), \(K_\sigma\), and \(K\), and checks equilibrium.
3. Computes a dense reference spectrum.
4. Compares scalar Lanczos and block Lanczos approximations.
5. Varies the iteration or block count from 1 to 25 and tracks approximate zero eigenvalues.
6. Varies the block size from 1 to 10, choosing \(\lceil36/b\rceil\) requested blocks for block size \(b\).

The block-size sweep uses a seeded random starting matrix (\`default_rng(123)\`) and counts Ritz values within the notebook's near-zero tolerance,
\[
\tau=10^{-8}\max\left(1,\max_i|\lambda_i(K)|\right).
\]

## Requirements

Use Python 3.11 or later with NumPy, Matplotlib, and Jupyter Notebook or JupyterLab.

Install the packages with:

\`\`\`bash
python -m pip install numpy matplotlib notebook
\`\`\`

Then open and run the notebook:

\`\`\`bash
jupyter notebook Project.ipynb
\`\`\`

Alternatively, open \`Project.ipynb\` in JupyterLab or VS Code and select **Run All**.

## Reading the results

The dense spectrum is the reference for this 36-dimensional example. With a block size of 2, 18 blocks can span the full 36-dimensional space, so that run compares the methods at full dimension rather than demonstrating a reduced-subspace efficiency advantage.

The parameter studies are diagnostic. The iteration-count sweep's block method reaches the expected six near-zero Ritz values at 18 blocks, but the count increases beyond six for larger block counts. In the block-size sweep, the current implementation returns 36 Ritz values and six near-zero values for most tested sizes; at block size 4 it stops early with 34 Ritz values and four near-zero values. These behaviors show sensitivity to numerical rank and stopping decisions; they should not be interpreted as a general ranking of block sizes.

The saved scalar Lanczos run includes Ritz values outside the dense spectrum's interval. Treat those scalar approximations as provisional until the implementation is corrected and the results are checked using basis orthogonality and Ritz residuals. For a larger problem, those checks are important before drawing conclusions from the iterative spectrum.

## Project files

- \`Project.ipynb\` — model construction, numerical methods, and parameter studies
- \`FinalReport.tex\` — written report source
- \`ref.bib\` — bibliography for the report
- \`time_log.csv\` — project time log
