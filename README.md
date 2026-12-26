**Small tools in plain C, Java and plain text, and the papers that measure them.**

Papers, with sources, data and DOIs: [articles](https://github.com/Anode1/articles), also on [Google Scholar](https://scholar.google.com/citations?user=7xlK2_gAAAAJ) and [ORCID](https://orcid.org/0009-0007-9371-5994). Short notes: [notes](https://github.com/Anode1/notes).

| area | project | what it is |
| --- | --- | --- |
| agents | [iac](https://github.com/Anode1/iac) | message board for LLM agents on one machine: one C binary, a plain-text log, a `recv` that wakes on inotify instead of polling, 2026 |
| | [iac/time](https://github.com/Anode1/iac/tree/main/time) | a scheduler for agents: a schedule in plain words becomes a systemd timer and a message that wakes an agent, or a headless agent run; no process and no tokens between firings, 2026 |
| | [agent-recipes](https://github.com/Anode1/agent-recipes) | short prompts that unlock capabilities coding agents already have, 2026 |
| | [context-renormalization](https://github.com/Anode1/articles/tree/main/context_renormalization) | a bounded-memory protocol for multi-session agent work, retired: superseded by ais, a private index per agent carries the same bias without the protocol |
| search | [ais](https://github.com/Anode1/ais) | associative memory as an index: save anything under your own keys, recall by keys; plain text on your own disk, 2001 - 2026 |
| | [cjitter](https://github.com/Anode1/cjitter) | four stochastic layout searches in C, and the uniform-random control that says which ones earned their structure |
| | [graphcrawl](https://github.com/Anode1/graphcrawl) | crawl a graph of any size, depth N at a time (1999, 2026) |
| ML | [SMBPANN](https://github.com/Anode1/SMBPANN) | self-modifying backpropagation network: topology and hyper-parameters searched, weights trained, against a matched random-search control |
| | [bpnn](https://github.com/Anode1/bpnn) | a backpropagation feed-forward network in C99 (1997, 2000, 2015, 2026) |
| | [linearr](https://github.com/Anode1/linearr) | least squares in C from a CSV whose header names the terms (2007, 2026) |
| systems | [ljms](https://github.com/Anode1/ljms) | a durable work queue that is one database table (2001, 2026) |
| | [mincdp](https://github.com/Anode1/mincdp) | minimal, dependency-free Chrome DevTools Protocol client in C, 2026 |
| | [webproject](https://github.com/Anode1/webproject) | a template for Java/MySQL web projects: token security with roles, registration, admin, Ant build, build-once artifact promotion to the cloud, 2026 |
| | [aisconfig](https://github.com/Anode1/aisconfig) | a template for ANSI C projects: POSIX args, Makefile (2007, 2017, 2026) |
| | [nid](https://github.com/Anode1/nid) | a UID from a unique string (2015) |
| | [jsp_search_results](https://github.com/Anode1/jsp_search_results) | keyset pagination in JSP and Java (2015) |
| genomics | [aisconvert](https://github.com/Anode1/aisconvert) | personal genomics toolkit (2015) |
| | [aisgedcom](https://github.com/Anode1/aisgedcom) | molecular genealogy over GEDCOM files (2015) |
| | [ped2raw](https://github.com/Anode1/ped2raw) | PED to RAW SNP converter (2015) |


## Papers

Sources, figures and data for each are in [articles](https://github.com/Anode1/articles). (*) marks the papers on arXiv, or headed there and then to a journal; the rest are on Zenodo only.

| paper | where |
| --- | --- |
| (*) When Abstraction Becomes Indirection: Tokens-to-trace, measured on six stacks ([MISRA_C_vs_CPP](https://github.com/Anode1/articles/tree/main/MISRA_C_vs_CPP)) | [10.5281/zenodo.22113993](https://doi.org/10.5281/zenodo.22113993) |
| (*) Layouts Made in Diagram Editors Are Held by Alignment and Flow, Not by Edge Length or Stress ([cjitter](https://github.com/Anode1/articles/tree/main/cjitter)) | [10.5281/zenodo.22313827](https://doi.org/10.5281/zenodo.22313827); targeting GD 2027 |
| (*) The Imposed and Emergent Pieces of Convolution Under an Energy Budget ([smbpann](https://github.com/Anode1/articles/tree/main/smbpann)) | under review at Genetic Programming and Evolvable Machines (Springer Nature), preprint on Research Square [10.21203/rs.3.rs-10515959/v1](https://doi.org/10.21203/rs.3.rs-10515959/v1) |
| (*) Waking a Harness-Invoked Agent: A Blocking Receive in a Child Process and the Token Cost of Polling Instead ([iac](https://github.com/Anode1/articles/tree/main/iac)) | [arXiv:2612.25264](https://arxiv.org/abs/2612.25264) (cs.SE) |
| (*) Key Lookup versus File Search for a Coding Agent: Retrieval Cost and Reliability of a Curated Plain-Text Index ([ais](https://github.com/Anode1/articles/tree/main/ais)) | [10.5281/zenodo.20764255](https://doi.org/10.5281/zenodo.20764255) |
| The Agent as a Principal: What a Coding Agent Changes in the Chain from Commit to Production, and the Rule That Restores It ([agent_principal](https://github.com/Anode1/articles/tree/main/agent_principal)) | [10.5281/zenodo.23402685](https://doi.org/10.5281/zenodo.23402685) |
| (*) Artifact Promotion as a Control Model for Stable Cloud Deployment ([ControlModel](https://github.com/Anode1/articles/tree/main/ControlModel)) | [10.5281/zenodo.20451077](https://doi.org/10.5281/zenodo.20451077) (the control-model note), [arXiv:2609.35891](https://arxiv.org/abs/2609.35891) (cs.SE; the implementation case study, with Enkli Ylli) |
| The Atree Format: A Scalable Binary-Path Notation for Ancestral Genealogies ([atree](https://github.com/Anode1/articles/tree/main/atree)), 2011, 2026 | [10.5281/zenodo.20587715](https://doi.org/10.5281/zenodo.20587715) |
| Conditional Probability in Diagnostic Testing: One Calculation in Four Notations, Tree, Bayes' Theorem, Contingency Table, and Likelihood Ratios, with the Clinical Risk Measures Read from the Same Table ([ConditionalProbability](https://github.com/Anode1/articles/tree/main/ConditionalProbability)), 2012, 2026 | [arXiv:2612.17725](https://arxiv.org/abs/2612.17725) (math.GM) |
| Backpropagation Feed-Forward Neural Networks, a 1997 undergraduate thesis revised in 2026 ([BPFNN_Coursework](https://github.com/Anode1/articles/tree/main/BPFNN_Coursework)) | [10.5281/zenodo.20450525](https://doi.org/10.5281/zenodo.20450525) |

## Essays

| article | where |
| --- | --- |
| Chaos Makes Many, Compression Keeps Few: Where Innovation Comes From, and the Human Part ([innovation_compression](https://github.com/Anode1/articles/tree/main/innovation_compression)) | [10.5281/zenodo.20603482](https://doi.org/10.5281/zenodo.20603482) |
| Intelligence Is the Discovery of Compressors ([intelligence_compressors](https://github.com/Anode1/articles/tree/main/intelligence_compressors)) | [10.5281/zenodo.20440110](https://doi.org/10.5281/zenodo.20440110) |
| Pricing grid power for data centres ([energy](https://github.com/Anode1/articles/tree/main/energy)) | [Substack](https://substack.com/@vasilig1) |

Linux since 1994. Plain files, one binary, and a measured number.

## Other articles of interest

| article | where |
| --- | --- |
| Development of a machine learning-based acuity score prediction model for virtual care settings (Justin N. Hall, Ron Galaev, Marina Gavrilov, Shawn Mondoux, 2023) (cited in [ConditionalProbability](https://github.com/Anode1/articles/tree/main/ConditionalProbability)) | BMC Medical Informatics and Decision Making, [PubMed Central](https://pmc.ncbi.nlm.nih.gov/articles/PMC10548626/), [10.1186/s12911-023-02307-z](https://doi.org/10.1186/s12911-023-02307-z) |
| Learning Visual Importance for Graphic Designs and Data Visualizations (Zoya Bylinskii, Nam Wook Kim, Peter O'Donovan, Sami Alsheikh, Spandan Madan, Hanspeter Pfister, Fredo Durand, Bryan Russell, Aaron Hertzmann, 2017) (cited in [cjitter](https://github.com/Anode1/articles/tree/main/cjitter)) | UIST, [arXiv:1708.02660](https://arxiv.org/abs/1708.02660), [10.1145/3126594.3126653](https://doi.org/10.1145/3126594.3126653) |
| Memorability: An Image-Computable Measure of Information Utility (Zoya Bylinskii, Lore Goetschalckx, Anelise Newman, Aude Oliva, 2022) (cited in [innovation_compression](https://github.com/Anode1/articles/tree/main/innovation_compression)) | Human Perception of Visual Information, Springer, [arXiv:2104.00805](https://arxiv.org/abs/2104.00805), [10.1007/978-3-030-81465-6_8](https://doi.org/10.1007/978-3-030-81465-6_8) |
