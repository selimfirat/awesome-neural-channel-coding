<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img src="./assets/banner-light.svg" alt="Awesome Neural Channel Coding" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://awesome.re"><img src="https://img.shields.io/badge/awesome-Neural%20Coding-0F766E?style=flat-square&labelColor=111827" alt="Awesome Neural Channel Coding"></a>
  <a href="#papers"><img src="https://img.shields.io/badge/papers-22-0F766E?style=flat-square&labelColor=111827" alt="Papers"></a>
  <a href="#open-source-repositories"><img src="https://img.shields.io/badge/repos-18-0F766E?style=flat-square&labelColor=111827" alt="Open-Source Repositories"></a>
  <a href="#updates"><img src="https://img.shields.io/badge/updated-2026--12--14-0F766E?style=flat-square&labelColor=111827" alt="Last Updated"></a>
  <a href="https://github.com/selimfirat/awesome-neural-channel-coding/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/selimfirat/awesome-neural-channel-coding/ci.yml?branch=main&label=checks&style=flat-square&color=0F766E&labelColor=111827" alt="Repo Integrity Checks"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-CC0--1.0-0F766E?style=flat-square&labelColor=111827" alt="License: CC0-1.0"></a>
</p>

Curated list of papers, benchmarks, and repositories on **Neural Coding**.

## Contents

- [Papers](#papers)
  - [Transformer & Attention-Based Decoders](#transformer-attention-based-decoders) (6)
  - [Neural Belief Propagation & Factor-Graph Decoders](#neural-belief-propagation-factor-graph-decoders) (7)
  - [End-to-End Learned Channel Codes & Autoencoders](#end-to-end-learned-channel-codes-autoencoders) (4)
  - [Diffusion & Quantum Neural Decoders](#diffusion-quantum-neural-decoders) (5)
- [Open-Source Repositories](#open-source-repositories) (18)
  - [Paper Implementations](#paper-implementations)
  - [Simulation Toolkits & Frameworks](#simulation-toolkits-frameworks)
- [Datasets & Benchmarks](#datasets--benchmarks) (3)
- [Scope and Inclusion Criteria](#scope-and-inclusion-criteria)
- [FAQ](#faq)
- [Related Lists](#related-lists)
- [Data Files & AI Agents](#data-files--ai-agents)
- [Updates](#updates)
- [Contributing](#contributing)

## Papers

### Transformer & Attention-Based Decoders

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Error Correction Code Transformer**](https://doi.org/10.52202/068431-2804) | NeurIPS | Applies a parity-check-masked Transformer over bit magnitudes and syndromes for general algebraic block code decoding. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.52202/068431-2804) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2203.14966) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2203.14966) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/yoniLc/ECCT) | <a><img src="https://img.shields.io/badge/2022-111827?style=flat-square" alt="2022"></a> | <a><img src="https://img.shields.io/badge/159-0F766E?style=flat-square" alt="159"></a> |
| [**CrossMPT: Cross-attention Message-Passing Transformer for Error Correcting Codes**](https://arxiv.org/abs/2405.01033) | ICLR | Replaces full self-attention with iterative bipartite cross-attention between bit and check nodes to reduce decoding complexity. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2405.01033) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2405.01033) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/iil-postech/crossmpt) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/46-0F766E?style=flat-square" alt="46"></a> |
| [**Multiple-Masks Error Correction Code Transformer for Short Block Codes**](https://doi.org/10.1109/jsac.2025.3559154) | IEEE JSAC | Official implementation of Multiple-Masks Error Correction Code Transformer for short block codes. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/jsac.2025.3559154) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/iil-postech/mm-ecct) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/23-0F766E?style=flat-square" alt="23"></a> |
| [**Accelerating Error Correction Code Transformers**](https://arxiv.org/abs/2410.05911) | arXiv | Reduces ECCT inference latency through structured attention pruning and hardware-friendly syndrome tokenization without degrading BER. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2410.05911) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2410.05911) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/mlaetvayn/AECCT) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/20-0F766E?style=flat-square" alt="20"></a> |
| [**Nested Construction of Polar Codes via Transformers**](https://doi.org/10.1109/isit57864.2024.10619466) | IEEE ISIT | Uses a transformer policy to construct rate-compatible nested polar code sequences optimized for successive cancellation list decoding. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/isit57864.2024.10619466) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2401.17188) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2401.17188) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/14-0F766E?style=flat-square" alt="14"></a> |
| [**TransCoder: A Transformer-Based Neural-Enhancement Framework for Channel Codes**](https://doi.org/10.1109/tcomm.2026.3717020) | IEEE TCOM | Introduces a Transformer-based neural enhancement framework that improves decoding performance across standard channel codes. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/tcomm.2026.3717020) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2511.22539) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2511.22539) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/smeshk/TransCoder) | <a><img src="https://img.shields.io/badge/2026-111827?style=flat-square" alt="2026"></a> | <a><img src="https://img.shields.io/badge/0-374151?style=flat-square" alt="0"></a> |

### Neural Belief Propagation & Factor-Graph Decoders

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Learning to decode linear codes using deep learning**](https://doi.org/10.1109/allerton.2016.7852251) | Allerton | Unrolls belief propagation on Tanner graphs into a trainable neural network with edge weights for linear block codes. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/allerton.2016.7852251) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/1607.04793) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/1607.04793) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/paviudes/CorrelatedBPDecoderWithCER) | <a><img src="https://img.shields.io/badge/2016-111827?style=flat-square" alt="2016"></a> | <a><img src="https://img.shields.io/badge/677-0F766E?style=flat-square" alt="677"></a> |
| [**Deep Learning Methods for Improved Decoding of Linear Codes**](https://doi.org/10.1109/jstsp.2017.2788405) | IEEE JSTSP | Extends neural belief propagation and min-sum decoding with recurrent parameter sharing and overcomplete parity-check matrices. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/jstsp.2017.2788405) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/1706.07043) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/1706.07043) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/lorenlugosch/neural-min-sum-decoding) | <a><img src="https://img.shields.io/badge/2018-111827?style=flat-square" alt="2018"></a> | <a><img src="https://img.shields.io/badge/668-0F766E?style=flat-square" alt="668"></a> |
| [**Deep Learning for Decoding of Linear Codes - A Syndrome-Based Approach**](https://doi.org/10.1109/isit.2018.8437530) | IEEE ISIT | Estimates channel noise from received syndromes and bit reliability magnitudes so neural decoding is invariant to the transmitted codeword. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/isit.2018.8437530) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/1802.04741) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/1802.04741) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/jajo2520/Ecc-Sim) | <a><img src="https://img.shields.io/badge/2018-111827?style=flat-square" alt="2018"></a> | <a><img src="https://img.shields.io/badge/152-0F766E?style=flat-square" alt="152"></a> |
| [**Neural Enhanced Belief Propagation on Factor Graphs**](https://arxiv.org/abs/2003.01998) | AISTATS | Augments standard belief propagation with a learned graph neural network correction module on loopy factor graphs. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2003.01998) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2003.01998) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/ThyLor/Channel-Coding-Project) | <a><img src="https://img.shields.io/badge/2020-111827?style=flat-square" alt="2020"></a> | <a><img src="https://img.shields.io/badge/132-0F766E?style=flat-square" alt="132"></a> |
| [**Boosted Neural Decoders: Achieving Extreme Reliability of LDPC Codes for 6G Networks**](https://doi.org/10.1109/jsac.2025.3531553) | IEEE JSAC | Applies importance-sampled boosting to neural belief propagation to lower the error floor of short and moderate-length LDPC codes. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/jsac.2025.3531553) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2405.13413) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2405.13413) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/ghy1228/LDPC_Error_Floor) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/26-0F766E?style=flat-square" alt="26"></a> |
| [**Quaternary Neural Belief Propagation Decoding of Quantum LDPC Codes With Overcomplete Check Matrices**](https://doi.org/10.1109/access.2025.3539475) | IEEE Access | Applies quaternary neural belief propagation over overcomplete parity-check matrices to suppress short-cycle trapping sets in quantum LDPC codes. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/access.2025.3539475) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2308.08208) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2308.08208) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/kit-cel/Quantum-Neural-BP4-demo) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/26-0F766E?style=flat-square" alt="26"></a> |
| [**Toward Universal Belief Propagation Decoding for Short Binary Block Codes**](https://doi.org/10.1109/jsac.2025.3536505) | IEEE JSAC | Learns generalized belief propagation message weights that decode diverse short binary block codes without code-specific retraining. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/jsac.2025.3536505) | <a><img src="https://img.shields.io/badge/2025-111827?style=flat-square" alt="2025"></a> | <a><img src="https://img.shields.io/badge/19-0F766E?style=flat-square" alt="19"></a> |

### End-to-End Learned Channel Codes & Autoencoders

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Turbo Autoencoder: Deep learning based channel codes for point-to-point communication channels**](https://arxiv.org/abs/1911.03038) | NeurIPS | Jointly learns an interleaved neural encoder and iterative neural decoder that approaches state-of-the-art reliability on AWGN and non-AWGN channels. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/1911.03038) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/1911.03038) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/yihanjiang/turboae) | <a><img src="https://img.shields.io/badge/2019-111827?style=flat-square" alt="2019"></a> | <a><img src="https://img.shields.io/badge/201-0F766E?style=flat-square" alt="201"></a> |
| [**Recent Advances in Deep Learning for Channel Coding: A Survey**](https://doi.org/10.1109/ojcoms.2024.3472094) | IEEE Open Journal of the Communications Society | Surveys neural channel decoders, learned block codes, and transformer-based decoding architectures for 5G and 6G wireless links. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1109/ojcoms.2024.3472094) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2406.19664) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2406.19664) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/49-0F766E?style=flat-square" alt="49"></a> |
| [**DeepPolar: Inventing Nonlinear Large-Kernel Polar Codes via Deep Learning**](https://arxiv.org/abs/2402.08864) | ICML | Generalizes polar code kernels into learned nonlinear neural blocks paired with successive cancellation neural decoders. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2402.08864) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2402.08864) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/22-0F766E?style=flat-square" alt="22"></a> |
| [**Learning Linear Block Error Correction Codes**](https://arxiv.org/abs/2405.04050) | ICML | Differentiably optimizes binary parity-check matrices jointly with neural error-correction decoders to discover high-performing linear codes. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2405.04050) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2405.04050) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/20-0F766E?style=flat-square" alt="20"></a> |

### Diffusion & Quantum Neural Decoders

| Paper | Venue | Focus | Links | Year | Cites |
| :--- | :---: | :--- | :--- | :---: | :---: |
| [**Neural Belief-Propagation Decoders for Quantum Error-Correcting Codes**](https://doi.org/10.1103/physrevlett.122.200501) | PRL | Adapts trainable neural belief propagation to degenerate quantum low-density parity-check codes. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1103/physrevlett.122.200501) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/1811.07835) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/1811.07835) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/tatsumasaogawa/nbp-qecc-decoders) | <a><img src="https://img.shields.io/badge/2019-111827?style=flat-square" alt="2019"></a> | <a><img src="https://img.shields.io/badge/162-0F766E?style=flat-square" alt="162"></a> |
| [**Transformer-QEC: Quantum Error Correction Code Decoding with Transferable Transformers**](https://arxiv.org/abs/2311.16082) | arXiv | Applies transferable Transformer architectures to decode quantum error-correcting codes across varying code distances. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2311.16082) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2311.16082) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/QuEraComputing/QRISE_2024) | <a><img src="https://img.shields.io/badge/2023-111827?style=flat-square" alt="2023"></a> | <a><img src="https://img.shields.io/badge/51-0F766E?style=flat-square" alt="51"></a> |
| [**Denoising Diffusion Error Correction Codes**](https://arxiv.org/abs/2209.13533) | ICLR | Formulates linear block code decoding as iterative reverse diffusion guided by parity-check syndrome violations. | [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2209.13533) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2209.13533) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/yoniLc/DDECC) | <a><img src="https://img.shields.io/badge/2023-111827?style=flat-square" alt="2023"></a> | <a><img src="https://img.shields.io/badge/49-0F766E?style=flat-square" alt="49"></a> |
| [**Deep Quantum Error Correction**](https://doi.org/10.1609/aaai.v38i1.27756) | AAAI | Adapts error correction code transformers to stabilizer syndromes for decoding surface and topological quantum error-correcting codes. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1609/aaai.v38i1.27756) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2301.11930) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2301.11930) [![Code](https://img.shields.io/badge/Code-334155?style=flat-square&logo=github&logoColor=white)](https://github.com/yoniLc/DQEC) | <a><img src="https://img.shields.io/badge/2024-111827?style=flat-square" alt="2024"></a> | <a><img src="https://img.shields.io/badge/36-0F766E?style=flat-square" alt="36"></a> |
| [**Neural Decoders for Universal Quantum Algorithms**](https://doi.org/10.1103/vjn1-mbxl) | PRX Intelligence | Trains neural decoders to handle correlated circuit-level errors during non-Clifford and universal fault-tolerant quantum operations. | [![DOI](https://img.shields.io/badge/DOI-1D4ED8?style=flat-square&logo=doi&logoColor=white)](https://doi.org/10.1103/vjn1-mbxl) [![arXiv](https://img.shields.io/badge/arXiv-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2509.11370) [![PDF](https://img.shields.io/badge/PDF-B45309?style=flat-square&logo=readthedocs&logoColor=white)](https://arxiv.org/pdf/2509.11370) | <a><img src="https://img.shields.io/badge/2026-111827?style=flat-square" alt="2026"></a> | <a><img src="https://img.shields.io/badge/31-0F766E?style=flat-square" alt="31"></a> |

## Open-Source Repositories

Official paper implementations and core open-source libraries ordered by GitHub stars within each subsection.

### Paper Implementations

| Repository | Paper | Focus | Stars |
| :--- | :--- | :--- | :---: |
| [**yihanjiang/turboae**](https://github.com/yihanjiang/turboae) | [TurboAE](https://arxiv.org/abs/1911.03038) | Official PyTorch implementation of Turbo Autoencoder for learned point-to-point channel codes. | <a><img src="https://img.shields.io/badge/%E2%98%85-113-0F766E?style=flat-square&labelColor=111827" alt="★ 113"></a> |
| [**yoniLc/ECCT**](https://github.com/yoniLc/ECCT) | [ECCT](https://arxiv.org/abs/2203.14966) | Official implementation of the Error Correction Code Transformer (NeurIPS 2022). | <a><img src="https://img.shields.io/badge/%E2%98%85-62-0F766E?style=flat-square&labelColor=111827" alt="★ 62"></a> |
| [**lorenlugosch/neural-min-sum-decoding**](https://github.com/lorenlugosch/neural-min-sum-decoding) | [Neural-BP / Min-Sum](https://arxiv.org/abs/1706.07043) | Extends neural belief propagation and min-sum decoding with recurrent parameter sharing and overcomplete parity-check matrices. | <a><img src="https://img.shields.io/badge/%E2%98%85-51-0F766E?style=flat-square&labelColor=111827" alt="★ 51"></a> |
| [**kit-cel/Quantum-Neural-BP4-demo**](https://github.com/kit-cel/Quantum-Neural-BP4-demo) | [Quaternary Neural BP qLDPC](https://arxiv.org/abs/2308.08208) | Applies quaternary neural belief propagation over overcomplete parity-check matrices to suppress short-cycle trapping sets in quantum LDPC codes. | <a><img src="https://img.shields.io/badge/%E2%98%85-24-0F766E?style=flat-square&labelColor=111827" alt="★ 24"></a> |
| [**ghy1228/LDPC_Error_Floor**](https://github.com/ghy1228/LDPC_Error_Floor) | [Boosted Neural LDPC](https://arxiv.org/abs/2405.13413) | Applies importance-sampled boosting to neural belief propagation to lower the error floor of short and moderate-length LDPC codes. | <a><img src="https://img.shields.io/badge/%E2%98%85-22-0F766E?style=flat-square&labelColor=111827" alt="★ 22"></a> |
| [**yoniLc/DDECC**](https://github.com/yoniLc/DDECC) | [DDECC](https://arxiv.org/abs/2209.13533) | Formulates linear block code decoding as iterative reverse diffusion guided by parity-check syndrome violations. | <a><img src="https://img.shields.io/badge/%E2%98%85-20-0F766E?style=flat-square&labelColor=111827" alt="★ 20"></a> |
| [**iil-postech/crossmpt**](https://github.com/iil-postech/crossmpt) | [CrossMPT](https://arxiv.org/abs/2405.01033) | Official implementation of CrossMPT: Cross-attention Message-Passing Transformer for Error Correcting Codes. | <a><img src="https://img.shields.io/badge/%E2%98%85-18-0F766E?style=flat-square&labelColor=111827" alt="★ 18"></a> |
| [**iil-postech/mm-ecct**](https://github.com/iil-postech/mm-ecct) | [mm-ecct](https://doi.org/10.1109/JSAC.2025.3559154) | Official implementation of Multiple-Masks Error Correction Code Transformer for short block codes. | <a><img src="https://img.shields.io/badge/%E2%98%85-13-0F766E?style=flat-square&labelColor=111827" alt="★ 13"></a> |
| [**ThyLor/Channel-Coding-Project**](https://github.com/ThyLor/Channel-Coding-Project) | [NEBP](https://arxiv.org/abs/2003.01998) | Augments standard belief propagation with a learned graph neural network correction module on loopy factor graphs. | <a><img src="https://img.shields.io/badge/%E2%98%85-7-0F766E?style=flat-square&labelColor=111827" alt="★ 7"></a> |
| [**yoniLc/DQEC**](https://github.com/yoniLc/DQEC) | [Deep QEC](https://arxiv.org/abs/2301.11930) | Adapts error correction code transformers to stabilizer syndromes for decoding surface and topological quantum error-correcting codes. | <a><img src="https://img.shields.io/badge/%E2%98%85-7-0F766E?style=flat-square&labelColor=111827" alt="★ 7"></a> |
| [**mlaetvayn/AECCT**](https://github.com/mlaetvayn/AECCT) | [Accelerating ECCT](https://arxiv.org/abs/2410.05911) | Reduces ECCT inference latency through structured attention pruning and hardware-friendly syndrome tokenization without degrading BER. | <a><img src="https://img.shields.io/badge/%E2%98%85-6-0F766E?style=flat-square&labelColor=111827" alt="★ 6"></a> |
| [**smeshk/TransCoder**](https://github.com/smeshk/TransCoder) | [TransCoder](https://arxiv.org/abs/2511.22539) | Introduces a Transformer-based neural enhancement framework that improves decoding performance across standard channel codes. | <a><img src="https://img.shields.io/badge/%E2%98%85-6-0F766E?style=flat-square&labelColor=111827" alt="★ 6"></a> |
| [**QuEraComputing/QRISE_2024**](https://github.com/QuEraComputing/QRISE_2024) | [Transformer-QEC](https://arxiv.org/abs/2311.16082) | Applies transferable Transformer architectures to decode quantum error-correcting codes across varying code distances. | <a><img src="https://img.shields.io/badge/%E2%98%85-5-0F766E?style=flat-square&labelColor=111827" alt="★ 5"></a> |
| [**paviudes/CorrelatedBPDecoderWithCER**](https://github.com/paviudes/CorrelatedBPDecoderWithCER) | [Neural-BP (Allerton)](https://arxiv.org/abs/1607.04793) | Unrolls belief propagation on Tanner graphs into a trainable neural network with edge weights for linear block codes. | <a><img src="https://img.shields.io/badge/%E2%98%85-2-0F766E?style=flat-square&labelColor=111827" alt="★ 2"></a> |
| [**jajo2520/Ecc-Sim**](https://github.com/jajo2520/Ecc-Sim) | [Syndrome-DL](https://arxiv.org/abs/1802.04741) | Estimates channel noise from received syndromes and bit reliability magnitudes so neural decoding is invariant to the transmitted codeword. | <a><img src="https://img.shields.io/badge/%E2%98%85-0-0F766E?style=flat-square&labelColor=111827" alt="★ 0"></a> |
| [**tatsumasaogawa/nbp-qecc-decoders**](https://github.com/tatsumasaogawa/nbp-qecc-decoders) | [Neural-QEC-BP](https://arxiv.org/abs/1811.07835) | Adapts trainable neural belief propagation to degenerate quantum low-density parity-check codes. | <a><img src="https://img.shields.io/badge/%E2%98%85-0-0F766E?style=flat-square&labelColor=111827" alt="★ 0"></a> |

### Simulation Toolkits & Frameworks

| Repository | Description | Stars |
| :--- | :--- | :---: |
| [**NVlabs/sionna**](https://github.com/NVlabs/sionna) | GPU-accelerated library for physical-layer communications including 5G LDPC, Polar, and neural receiver components. | <a><img src="https://img.shields.io/badge/%E2%98%85-1.8k-0F766E?style=flat-square&labelColor=111827" alt="★ 1.8k"></a> |
| [**ipc-lab/kaira**](https://github.com/ipc-lab/kaira) | PyTorch-based toolkit for simulating wireless channels, channel coding, and neural communication models. | <a><img src="https://img.shields.io/badge/%E2%98%85-63-0F766E?style=flat-square&labelColor=111827" alt="★ 63"></a> |

## Datasets & Benchmarks

| Benchmark | Type | Focus |
| :--- | :--- | :--- |
| [**RPTU Channel Codes Database**](https://rptu.de/channel-codes) | Code Matrix Repository | Standard parity-check matrices and reference parameters for LDPC, Polar, BCH, and Turbo channel codes. |
| [**AFF3CT**](https://github.com/aff3ct/aff3ct) | Simulation Benchmark | Open-source fast forward error correction toolbox providing reference BER and FER baselines across AWGN and fading channels. |
| [**ECCT Parity-Check Code Suite**](https://github.com/yoniLc/ECCT) | Neural Decoder Benchmark | Standard short and moderate block-length BCH, Polar, LDPC, and MacKay parity-check matrices used to evaluate neural decoders. |

## Scope and Inclusion Criteria

Included entries directly study at least one of the following areas:
- Transformer and attention-based decoders for linear block, LDPC, BCH, and polar codes
- Neural-enhanced belief propagation, syndrome decoding, and factor-graph neural decoders
- End-to-end learned channel encoders and decoders such as Turbo Autoencoders
- Diffusion-based and quantum error-correction neural decoders plus open-source simulation toolkits

Classical non-learned algebraic or iterative channel decoders without neural components are excluded from the paper tables.

## FAQ

**What is neural channel coding?**  
Neural channel coding uses deep neural networks, such as Transformers, graph neural networks, or unrolled belief propagation, to enhance or learn error-correcting encoders and decoders over noisy channels.

**How do Transformer decoders like ECCT, CrossMPT, and TransCoder incorporate code structure?**  
They condition attention masks or cross-attention layers on the code parity-check matrix and channel syndromes so the network respects algebraic constraints while generalizing across noise levels.

**Where can AI agents and scripts access machine-readable data?**  
Use llms.txt for an agent index, llms-full.txt for a single-file badge-free Markdown digest, catalog.jsonld for Schema.org linked data, papers.json and repos.json for JSON arrays, or papers.bib for BibTeX.

## Related Lists

- [**Awesome DeepJSCC**](https://github.com/selimfirat/awesome-deep-jscc): Curated research papers, benchmarks, and open-source repositories on Deep Joint Source-Channel Coding and semantic communications.
- [**Awesome Over-the-Air Computation**](https://github.com/selimfirat/awesome-over-the-air-computation): Curated research papers, benchmarks, and open-source repositories on Over-the-Air Computation (AirComp) for wireless edge AI.

## Data Files & AI Agents

- [`llms.txt`](./llms.txt): Concise index following the `llmstxt.org` specification for AI agents and RAG pipelines.
- [`llms-full.txt`](./llms-full.txt): Complete, badge-free single-file Markdown digest of every paper, repository, benchmark, and FAQ.
- [`catalog.jsonld`](./catalog.jsonld): Schema.org JSON-LD graph (`Dataset`, `ScholarlyArticle`, `SoftwareSourceCode`, `FAQPage`).
- [`papers.json`](./papers.json): Machine-readable metadata for all papers (title, authors, year, OpenAlex citation count, venue, arXiv ID, DOI, code URL, category, and summary).
- [`repos.json`](./repos.json): Machine-readable metadata for all open-source repositories (slug, URL, GitHub star count, category, and description).
- [`papers.bib`](./papers.bib): BibTeX entries ready for LaTeX, Zotero, or JabRef.
- [`feed.xml`](./feed.xml): Atom 1.0 feed of newly added papers for RSS readers and Zotero.

## Updates

Citation counts (OpenAlex), repository star counts (GitHub), and newly published implementations are refreshed automatically on a recurring schedule, with structural and link integrity verified via `scripts/validate_catalog.py`.

## Contributing

To suggest a missing paper, implementation, or correction, open an issue or pull request following [`CONTRIBUTING.md`](./CONTRIBUTING.md).

## License

This repository is dedicated to the public domain under [CC0 1.0 Universal](./LICENSE).
