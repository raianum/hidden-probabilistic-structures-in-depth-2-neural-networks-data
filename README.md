# Hidden Probabilistic Structures in Depth-2 Neural Networks — Figure 3 data

Companion dataset for Raian Suzuki, Saori Morimoto, and Makoto Katori, *Hidden Probabilistic Structures in Depth-2 Neural Networks* (v5e, 22 December 2026).

## Original training data

Both original parameter datasets supplied by the authors are copied byte-for-byte from their data.zip, excluding macOS metadata. Each contains p=200 neurons in R=10000 independently initialized runs.

- `data/h0/p_200/beta_1/raw_results.npz` and `config.json`: original h0 files.
- `data/h1/p_200/beta_1/raw_results.npz` and `config.json`: original h1 files.

The NPZ array schema is:

| Key | Shape | Meaning |
|---|---|---|
| a,b,c | (10000,200) each | float32 input weight, bias, fitted output coefficient |
| epoch | (10000,) | int32 stopping epoch |
| mse | (10000,) | float32 final unregularized mean squared error |
| beta,p,n_runs | scalar | experiment metadata |

The extended h1 file additionally records `hermite_order`, `xs`, `ys` (length 1000), and `predictions` (100,1000) for the first 100 runs. The older h0 schema does not contain those keys. The analysis reconstructs the expected grid and target for h0 and validates the saved MSE against the original coefficients. No metadata or arrays have been injected into either original NPZ file.

Network output: M(x) = sum_j c_j tanh(a_j x - b_j).
Target: H_n(x) exp(-x^2) / sqrt(pi * 2^n * n!).

## Reproduced results

`results/` contains newly generated figures and CSVs from both original parameter arrays using the historical positive-a selection and independent fitting of xi and tau. These reproduce the v5e manuscript Figure 3 values. The supplementary `window_audit.csv` contains results for a0=9,...,13 and separately labeled exact-bin/folding diagnostics.

`reference/` contains vector points and curve vertices extracted from the authors' v5e manuscript (PDF page 17). These are **derived verification references, not original training data** and are not used as fitting input. The manuscript PDF is not bundled. Its SHA-256 is `7bbc0ecc0e95dc29ba2df3103ad96670f21e11da5f61ab8b385e39f745f985b0`.

Use the separate code repository's `reproduce_figure3.py` to regenerate the figures. `verify_release.py` checks their correspondence to both manuscript panels. The exact original file bytes can be verified with `shasum -a 256 -c SHA256SUMS` (macOS).

## Citation and licensing

See CITATION.cff for provisional citation metadata. No DOI or license is asserted yet. Before public release, ensure the manuscript's description of the original positive-a selection is accurate and confirm the license with the authors.

## Use of Generative AI

Generative AI (ChatGPT, OpenAI) was used as an assistive tool for dataset organization, documentation, and reproducibility verification.

The original numerical datasets were preserved without modification.
