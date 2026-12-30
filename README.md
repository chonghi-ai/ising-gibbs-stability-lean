# Planar Ising bond stability

**Lean proofs and verification records for [*Stability of the bond energy under single-site Gibbs defects in the planar Ising model*](https://github.com/chonghi-ai/ising-gibbs-stability-lean/releases/tag/b84-v12)**  
Tsung-Hsi Tsai  
Institute of Statistical Science, Academia Sinica, Taipei 11529, Taiwan  
[chonghi@stat.sinica.edu.tw](mailto:chonghi@stat.sinica.edu.tw)

## Get the proofs

Choose the [B84 release](https://github.com/chonghi-ai/ising-gibbs-stability-lean/releases/tag/b84-v12) and download the seven named assets into one directory. The proof archive is **GibbsCertification_B84.zip** (421,052,846 bytes). GitHub’s automatic source archives contain the repository files only.

| Asset | Purpose |
|---|---|
| `GibbsCertification_v12_concordance.md` | Start here to match the paper to the original statement index, proof files and declarations. |
| `GibbsCertification_B84.zip` | Original Lean project, build records, incremental cache and separate certificate for Theorem 15.3. |
| `GibbsCertification_v11_reproduction.md` | Detailed environment, commands, statement index and corrections to historical instructions. Its page and line numbers refer to the earlier manuscript. |
| `ising_gibbs_stability_v9_sqrt2_check.py` | Original integer calculation for Appendix A.7. It can be used independently of the Lean certificate. |
| `LICENSE-MIT.txt` | MIT License for the project software and associated documentation. |
| `RIGHTS.md` | Scope of the notices for source code, records, documents and compiled material. |
| `SHA256SUMS.txt` | SHA-256 digests for the other six assets. |

Check the downloaded files in that directory before extraction.

```sh
sha256sum -c SHA256SUMS.txt
```

On macOS, the corresponding command is `shasum -a 256 -c SHA256SUMS.txt`. Keep the guides, reference script, notices and checksum list outside the extracted project. Its inventory check expects the original set of files.

## What the evidence covers

The paper bounds the worst possible error in a central bond observable for an arbitrary probability law in a finite square. The model is the zero-field planar nearest-neighbour ferromagnetic Ising model at fixed inverse temperature above the critical value. The conditional probability under the tested law uses all other spins in the window. The results concern population laws. The unrestricted endpoint remains open.

The B84 archive contains Lean 4 proofs of Theorems 1.1–1.4, Proposition 15.1 and Corollary 15.2. The sharp finite-range comparison in Theorem 15.3 uses `Checks.TreeComplete` separately. For that result, follow step 4 of the original guide after the main build. The certificate covers the default subdivision of 154 roots and 4,622 leaves. The finer numerical run and the Python implementation are outside that certificate.

Verification took place in 84 batches. Later batches used incremental builds and kernel checks over previously checked imports. The final snapshot has not undergone a single full clean rebuild and full kernel replay. The cache covers the imports of `GibbsCert.Batch84` only. Earlier plans and progress notes in the archive record intermediate states.

## License and distribution

Copyright (c) 2026 Academia Sinica

The project software and its documentation are available under the [MIT License](LICENSE). The complete B84 archive is supplied unchanged. Keep the license and [distribution notice](RIGHTS.md) with the archive. The paper and third-party materials have separate terms.
