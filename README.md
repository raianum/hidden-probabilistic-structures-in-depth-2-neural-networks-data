# Hidden Probabilistic Structures in Depth-2 Neural Networks — Figure 3 data

Dataset accompanying Raian Suzuki, Saori Morimoto, and Makoto Katori, *Hidden Probabilistic Structures in Depth-2 Neural Networks* ([arXiv:2612.39320v1](https://arxiv.org/abs/2612.39320v1)). For the reproduction and verification scripts, see the [companion code repository](https://github.com/raianum/hidden-probabilistic-structures-in-depth-2-neural-networks-code).

## Original training data

The two original parameter datasets are preserved byte-for-byte. Each contains p=200 neurons in R=10000 independently initialized runs.

- [`data/h0/p_200/beta_1/raw_results.npz`](data/h0/p_200/beta_1/raw_results.npz) and [`config.json`](data/h0/p_200/beta_1/config.json): target h0.
- [`data/h1/p_200/beta_1/raw_results.npz`](data/h1/p_200/beta_1/raw_results.npz) and [`config.json`](data/h1/p_200/beta_1/config.json): target h1.

| Key | Shape | Meaning |
|---|---|---|
| a,b,c | (10000,200) each | float32 input weight, bias, fitted output coefficient |
| epoch | (10000,) | int32 final training epoch |
| mse | (10000,) | float32 final unregularized mean squared error |
| beta,p,n_runs | scalar | experiment metadata |

The h1 file additionally records `hermite_order`, `xs`, `ys` (length 1000), and `predictions` (100,1000) for the first 100 runs. The h0 file contains the core arrays and metadata; the analysis reconstructs its input grid and target and verifies the stored MSE against the saved coefficients.

Network output: M(x) = sum_j c_j tanh(a_j x - b_j).

Target: H_n(x) exp(-x^2) / sqrt(pi * 2^n * n!).

## Reproduced results

[`results/`](results/) contains reproduction figures, binned sums, and fits for both panels of Figure 3, including the independently fitted scale and amplitude parameters in Eq. (1.21). The additional `window_audit.csv` records supplementary diagnostics. See the [code repository](https://github.com/raianum/hidden-probabilistic-structures-in-depth-2-neural-networks-code) for the numerical procedure.

[`reference/`](reference/) contains figure coordinates derived from the preprint-preparation PDF for verification only, never as fitting input. Their correspondence to the public preprint has been independently checked. See [PROVENANCE.md](reference/PROVENANCE.md).

The existing CSV identifiers are retained for compatibility and exact reproduction: `metadata_format=legacy_h0` denotes the core h0 array/metadata format, and `published_xi`, `published_tau`, and `matches_published_rounding` refer to fit values reported in the associated preprint and their agreement at the stated rounding precision.

File integrity can be checked using:

```bash
shasum -a 256 -c SHA256SUMS   # macOS
# or
sha256sum -c SHA256SUMS      # Linux
```

## Citation and license

Please cite the [associated preprint](https://arxiv.org/abs/2612.39320v1) when using these materials. See [CITATION.cff](CITATION.cff). The authors' data, reproduced results, manuscript-derived reference coordinates, and accompanying documentation in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). See the [full license text](LICENSE), the [official legal code](https://creativecommons.org/licenses/by/4.0/legalcode), and [LICENSING.md](LICENSING.md) for the scope and attribution details. The companion code is separately licensed under the MIT License.

## Use of generative AI

ChatGPT (OpenAI) was used as an auxiliary tool for organizing the companion materials, preparing documentation, implementing reproducibility checks, and numerical testing. The original numerical datasets were preserved without modification. The authors have verified the contents of these materials and take full responsibility for them. See the [AI Use Declaration in the manuscript](https://arxiv.org/html/2612.39320v1) for the use of ChatGPT in preparing the paper.
