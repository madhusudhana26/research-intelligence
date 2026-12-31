# LLM Classification Quality Audit

**Purpose:** verify that 'direct LLM' classification reflects genuine language-model research, not broad generative-AI or domain-foundation-model signals.
**Method:** targeted audit pool of 203 unique records - 241 group entries across five strata (30 highest-cited direct-LLM, all 78 multi-domain-flagged, all 44 foundation-model-only-signal, all 39 general-subcategory, 50-record random sample; 38 entries appear in two strata; seed=42) - reviewed using titles, abstracts and metadata from the frozen dataset - plus a genomic-FM generic rule applied to the full 360-record direct set.
**Original dataset and classifier were NOT modified.** All changes live in an overlay (`classification_overlay.json`) used only by the revised deliverables.

## Definitions used in this audit

- **Direct LLM**: research advancing language models, multimodal/audio-language models, or VLA language-conditioned models themselves, or LLM methodology (training, inference, alignment, evaluation, safety, agents).
- **Indirect LLM**: generative-AI / foundation-model research that is not a language model (genomic, biological, materials, video-diffusion, robotics-only FMs), or applications that use LLMs as a component inside another domain (EDA, networking, earth science).
- **Unrelated**: no LLM/generative-model research relation.

## Headline result

| Metric | Rule-based (original) | Audited (overlay) |
|---|---:|---:|
| Direct-LLM works | 360 | **325** |
| Indirect-LLM works | 145 | **179** |
| Not-LLM-related | 1,022 | **1023** |
| Direct share of 1,527 works | 23.6% | **21.3%** |

Changes: **34 demoted direct→indirect**, **1 demoted direct→unrelated**, **30 subcategory corrections within direct**, from 65 total change records (62 manual-review overrides, 3 generic genomic-FM rule). 30 changes are medium-confidence and marked for human review; all others are high-confidence.

## Audited LLM subcategory distribution (direct set, after overlay)

| Subcategory | Rule-based | Audited |
|---|---:|---:|
| llm_reasoning | 90 | 73 |
| llm_multimodal | 52 | 52 |
| llm_alignment_post_training | 53 | 43 |
| llm_evaluation | 35 | 33 |
| llm_general | 39 | 29 |
| llm_agentic | 22 | 22 |
| llm_efficient_inference | 15 | 18 |
| llm_safety_security | 17 | 18 |
| llm_pretraining_scaling | 16 | 13 |
| llm_rag_retrieval | 15 | 12 |
| llm_embodied_robotics | 1 | 8 |
| llm_synthetic_data | 4 | 3 |
| llm_training_systems | 1 | 1 |

Notable movements: embodied/robot-foundation-model papers move from 1 to 8 (VLA research was previously scattered into multimodal/alignment/reasoning); audio-language models consolidate into multimodal; systems papers (NCCL, collectives, PIM compilation) leave the direct set entirely.

## Demotions: direct → indirect (domain foundation models and LLM applications)

| Paper | Original | Proposed (category) | Confidence | Basis (title/abstract evidence) |
|---|---|---|---|---|
| [Genome modelling and design across all domains of life with Evo 2](W7133517058) (575 cites) | llm_alignment_post_training | scientific_computing | high | All of life encodes information with DNA. Although tools for genome sequencing, synthesis and editing have transformed biological research, we still l... |
| [RoboCasa365: A Large-Scale Simulation Framework for Training and Bench](W7133954504) (60 cites) | llm_evaluation | robotics_embodied | high | Recent advances in robot learning have accelerated progress toward generalist robots that can perform everyday tasks in human environments. Yet it rem... |
| [Open ASR Leaderboard: Towards Reproducible and Transparent Multilingua](W4415097571) (52 cites) | llm_evaluation | speech_audio | high | We present the Open ASR Leaderboard, a reproducible benchmarking platform with community contributions from academia and industry.It compares 85+ open... |
| [GPU-Initiated Networking for NCCL](W4416763689) (26 cites) | llm_evaluation | networking | high | Modern AI workloads, especially Mixture-of-Experts (MoE) architectures, increasingly demand low-latency, fine-grained GPU-to-GPU communication with de... |
| [JEPA-DNA: Grounding Genomic Foundation Models through Joint-Embedding ](W7130721914) (16 cites) | llm_alignment_post_training | scientific_computing | high | Genomic Foundation Models (GFMs) typically rely on Masked Language Modeling (MLM) or Next-Token Prediction (NTP) to learn the "Laws of Nature". While ... |
| [Fluid Intelligence: A Forward Look on AI Foundation Models in Computat](W7106818726) (12 cites) | llm_pretraining_scaling | scientific_computing | high | Driven by the advancement of GPUs and AI, the field of Computational Fluid Dynamics (CFD) is undergoing significant transformations. This paper bridge... |
| [NCCL EP: Towards a Unified Expert Parallel Communication API for NCCL](W7138426444) (12 cites) | llm_general | networking | high | Mixture-of-Experts (MoE) architectures have become essential for scaling large language models, driving the development of specialized device-initiate... |
| [PRAGMA: Revolut Foundation Model](W7154153183) (12 cites) | llm_alignment_post_training | other_ai_ml | medium * | Modern financial systems generate vast quantities of transactional and event-level data that encode rich economic signals. This paper presents PRAGMA,... |
| [PhysAlign: Physics-Coherent Image-to-Video Generation through Feature ](W7137958624) (9 cites) | llm_alignment_post_training | computer_vision | medium * | Video Diffusion Models (VDMs) offer a promising approach for simulating dynamic scenes and environments, with broad applications in robotics and media... |
| [Designing AI-programmable therapeutics with the EDEN family of foundat](W7123347033) (8 cites) | llm_alignment_post_training | scientific_computing | high | Abstract The ability to interpret, modify, and design DNA has driven many of the most significant advances in modern medicine, from diagnostics, biolo... |
| [Text2Structure3D: Graph-based generative modeling of equilibrium struc](W7163692215) (5 cites) | llm_general | scientific_computing | medium * | This paper presents Text2Structure3D, a graph-based Machine Learning (ML) model that generates equilibrium structures from natural language prompts. T... |
| [Towards Efficient and Effective Multi-Camera Encoding for End-to-End D](W4417297117) (4 cites) | llm_efficient_inference | autonomous_driving | medium * | We present Flex, an efficient and effective scene encoder that addresses the computational bottleneck of processing high-volume multi-camera data in e... |
| [SPARC: Reliable Spatial Annotations from Robot Demonstrations at Scale](W7164536068) (4 cites) | llm_reasoning | robotics_embodied | medium * | This work introduces Spatial Annotations from Robot Demonstrations with Reliability Calibration (SPARC), a risk-aware framework that automatically lab... |
| [I-Scene: 3D Instance Models are Implicit Generalizable Spatial Learner](W4417461715) (3 cites) | llm_reasoning | computer_vision | medium * | Generalization remains the central challenge for interactive 3D scene generation. Existing learning-based approaches ground spatial understanding in l... |
| [VISTA-PATH: An interactive foundation model for pathology image segmen](W7125701526) (3 cites) | llm_pretraining_scaling | medical_health_ai | high | Accurate semantic segmentation for histopathology image is crucial for quantitative tissue analysis and downstream clinical modeling. Recent segmentat... |
| [GFMBench-API: A Standardized Interface for Benchmarking Genomic Founda](W7130641325) (3 cites) | llm_evaluation | scientific_computing | medium * | The rapid scaling of Genomic Foundation Models (GFMs) has created a critical need for standardized evaluation frameworks. Current benchmarking practic... |
| [Temporal AI model predicts drivers of cell state trajectories across h](W7147583936) (3 cites) | llm_general | scientific_computing | medium * | Foundational AI models have recently shown promise for predicting the impact of perturbations on cell states. However, current models typically consid... |
| [Every Microsecond Matters: Achieving Near Speed-of-Light Latency in GP](W7169774266) (3 cites) | llm_rag_retrieval | ai_infrastructure_systems | high | GPU collective communication is typically optimized for bandwidth, yet many emerging workloads are increasingly limited by latency. Long-context decod... |
| [Multimodal Chip Physical Design Engineer Assistant](W4415947749) (1 cites) | llm_alignment_post_training | ai_infrastructure_systems | medium * | Modern chip physical design relies heavily on Electronic Design Automation (EDA) tools, which often struggle to provide interpretable feedback or acti... |
| [DCC: Data-Centric Compilation of Machine Learning Kernels for Processi](W7106265503) (1 cites) | llm_general | ai_infrastructure_systems | high | High-performance Host processors can integrate Processing-In-Memory (PIM) devices, which can accelerate memory-intensive kernels of Machine Learning (... |
| [NCCL M2N: A Layout- and Topology-Aware Collective for Distributed Tens](W7220912260) (1 cites) | llm_training_systems | ai_infrastructure_systems | high | Distributed training and rollout generation often use different tensor layouts, requiring model weights to be resharded across distinct process groups... |
| [BLASTNetv3: Multiphysics Simulation Dataset](W7223733705) (1 cites) | llm_general | scientific_computing | high | Go to https://blastnet.github.io/ to access and download this reacting and non-reacting flow physics simulations. Mission BLASTNet is developed to pro... |
| [Beyond the Forecast: Hybrid Intelligence as a Force Multiplier for Ear](W7135190513) (0 cites) | llm_agentic | scientific_computing | medium * | AI-driven weather and climate prediction has become highly visible in recent years, and most Earth scientists are now familiar with learned forecast m... |
| [Agentic AI-Assisted Network Management for User-Centric Cooperative Sa](W7165034615) (0 cites) | llm_agentic | networking | medium * | Non-terrestrial networks (NTN), including low Earth orbit (LEO) satellite networks, form an essential pillar of next-generation (xG) networks for prov... |
| [Interpretable gene networks from single-cell foundation models reveal ](W7171419721) (0 cites) | llm_alignment_post_training | scientific_computing | high | Abstract Interpreting large-scale single-cell transcriptomic data remains a major challenge for understanding disease mechanisms. Recent single-cell f... |
| [Robotic ultrasound scanning platform with autonomous control, multimod](W7171798853) (0 cites) | llm_general | medical_health_ai | medium * | PURPOSE: Autonomous robots can streamline repetitive and time-consuming surgical tasks like ultrasound scanning. AI can provide the necessary intellig... |
| [VLMs for Videogame Data Annotation](W7201840605) (0 cites) | llm_multimodal | computer_vision | medium * | Vision Language Models (VLMs) and Artificial Intelligence (AI) agents have revolutionized how engineers approach complex problems in real-world applic... |
| [Beyond 3D: From Real-World Objects to Digital Assets and Physical AI](W7202358129) (0 cites) | llm_general | graphics_simulation | medium * | This three-hour course traces the life of a small set of cultural-heritage artifacts from physical specimen to physically simulated digital twin. We u... |
| [DNT: Diploid Genomic Foundation Model](W7212364419) (0 cites) | llm_evaluation | scientific_computing | medium * | Abstract Clinical interpretation of genetic variation depends on the diploid genotype, including zygosity, allele dosage and whether multiple variants... |
| [SkipFold: Test-Time Dynamic Depth for Scalable Biomolecular Inference](W7215039755) (0 cites) | llm_reasoning | scientific_computing | medium * | Biomolecular foundation models predict protein structure at near-experimental accuracy, but proteome-scale deployment is bottlenecked by the O(N3) Pai... |
| [VANDAM: Viewing a nucleotide sequence with DNA molecular priors](W7219155436) (0 cites) | llm_pretraining_scaling | scientific_computing | medium * | Contemporary Genomic Foundation Models (GFMs) rely on a DNA-as-a-string paradigm that employs masked token prediction objectives for pretraining. Howe... |
| [NVIDIA/GFMBench-api: v1.0.1](W7221448751) (0 cites) | llm_evaluation | scientific_computing | high | GFMBench-API is an extensible benchmarking suite for assessing genomic foundation models (GFMs) across a diverse set of downstream tasks, including cl... |
| [LucidLyra: Feed-Forward Generative 3D Scene Reconstruction and Joint U](W7224780068) (0 cites) | llm_evaluation | computer_vision | medium * | We present LucidLyra, a framework that makes generatively reconstructed 3D scenes directly queryable for semantics and instances in a feed-forward man... |
| [Bioactivity foundation model for hit identification and hit-to-lead op](W7225002509) (0 cites) | llm_evaluation | scientific_computing | high | Learning from large-scale bioactivity archives is complicated by heterogeneous assay readouts and differences in data reliability. Here we show that a... |

## Demotion: direct → unrelated

| Paper | Original | Proposed | Confidence | Basis |
|---|---|---|---|---|
| TOG 45(6) Editorial | llm_general | other | high | TOG 45(6) editorial - journal front-matter; LLM mention is editorial text, not research. |

## Subcategory corrections (kept direct)

| Paper | Original subcat | Audited subcat | Confidence | Basis |
|---|---|---|---|---|
| SONIC: Supersizing motion tracking for natural humanoid whole-body con (236 cites) | llm_multimodal | llm_embodied_robotics | high | SONIC: humanoid whole-body control via vision-language(-action) scaling; VLA research - move to embodied. |
| MiniMax Sparse Attention (78 cites) | llm_reasoning | llm_efficient_inference | high | MiniMax Sparse Attention: sparse attention for ultra-long-context LLMs - efficiency architecture (was reasoning). |
| PersonaPlex: Voice and Role Control for Full Duplex Conversational Spe (72 cites) | llm_synthetic_data | llm_multimodal | high | PersonaPlex: voice/role control for duplex conversational speech models - audio-language model (was synthetic_data). |
| DeSTA2.5-Audio: Toward General-Purpose Large Audio Language Model With (70 cites) | llm_alignment_post_training | llm_multimodal | high | DeSTA2.5-Audio: large audio language model (was alignment). |
| Audio Flamingo Next: Next-Generation Open Audio-Language Models for Sp (53 cites) | llm_reasoning | llm_multimodal | high | Audio Flamingo Next: open audio-language models (was reasoning). |
| Ψ₀: An Open Foundation Model Towards Universal Humanoid Loco-Manipulat (46 cites) | llm_alignment_post_training | llm_embodied_robotics | high | Psi-0: open foundation model for humanoid loco-manipulation (VLA). |
| How Fast Can I Run My VLA? Demystifying VLA Inference Performance with (33 cites) | llm_multimodal | llm_evaluation | medium * | VLA-Perf: VLA inference-performance benchmark - evaluation contribution. |
| Do What You Say: Steering Vision-Language-Action Models via Runtime Re (27 cites) | llm_reasoning | llm_embodied_robotics | high | Runtime reasoning-action alignment verification for VLA models. |
| Open-World Task and Motion Planning via Vision-Language Model Generate (24 cites) | llm_multimodal | llm_embodied_robotics | high | VLM-generated constraints for task-and-motion planning. |
| Scalable Training of Mixture-of-Experts Models with Megatron Core (23 cites) | llm_rag_retrieval | llm_training_systems | high | Megatron Core MoE training: integrated memory/communication/computation optimizations for LLM MoE training at scale - training-systems contr |
| MemLens: Benchmarking Multimodal Long-Term Memory in Large Vision-Lang (22 cites) | llm_multimodal | llm_evaluation | medium * | MemLens: benchmarking multimodal long-term memory in LVLMs. |
| Multi-Domain Audio Question Answering Benchmark toward Acoustic Conten (15 cites) | llm_reasoning | llm_evaluation | medium * | Multi-domain audio QA benchmark for acoustic reasoning (was reasoning). |
| MMOU: A Massive Multi-Task Omni Understanding and Reasoning Benchmark  (15 cites) | llm_reasoning | llm_evaluation | medium * | MMOU: omni-modal understanding & reasoning benchmark (was reasoning). |
| Test-Time Scaling for World Action Models via Zero-Shot Geometric Eval (8 cites) | llm_reasoning | llm_embodied_robotics | medium * | Test-time scaling for world action models - robot-control FMs (was reasoning). |
| Emotional Damage: Investigating Safety Vulnerabilities of Large Audio- (7 cites) | llm_reasoning | llm_safety_security | high | Safety vulnerabilities of large audio-language models (was reasoning). |
| Look Before You Leap: Distilling Tree Search into Action Evaluation fo (7 cites) | llm_multimodal | llm_embodied_robotics | high | Tree-search distillation into frozen VLA models. |
| GRPO with State Mutations: Improving LLM-Based Hardware Test Plan Gene (6 cites) | llm_reasoning | llm_alignment_post_training | high | GRPO (RL post-training) for LLM hardware test-plan generation (was reasoning). |
| Contrastive Distribution Matching for Amortized Sequential Monte Carlo (4 cites) | llm_alignment_post_training | llm_reasoning | medium * | Discrete-diffusion sampling via amortized SMC; language-model generation method - keep direct, subcategory reasoning/inference-time computat |
| Audio-Visual Flamingo: Open Audio-Visual Intelligence for Long and Com (2 cites) | llm_reasoning | llm_multimodal | high | Audio-Visual Flamingo: audio-visual LLM (was reasoning). |
| GeomVLA: Unifying Scene, Motion, and Action in 3D (2 cites) | llm_reasoning | llm_embodied_robotics | high | GeomVLA: unifying scene, motion, action in 3D - VLA model. |
| Spatial-IQ: Deconstructing Spatial Intelligence via Hierarchical Capab (0 cites) | llm_reasoning | llm_evaluation | medium * | Spatial-IQ: hierarchical capability tests for MLLM spatial reasoning (was reasoning). |
| Enterprise AI Agents: From Prototypes to Production (0 cites) | llm_reasoning | llm_agentic | medium * | Enterprise AI agents: prototypes to production (was reasoning). |
| PMKS: Co-Designing Distributed Networking and Multi-Tier Storage for U (0 cites) | llm_rag_retrieval | llm_efficient_inference | high | PMKS: networking+storage co-design for ultra-long-context LLM inference (was rag). |
| Listen to the Latents: Self-Correcting Speech Recognition in Large Aud (0 cites) | llm_general | llm_multimodal | medium * | Self-correcting ASR in large audio language models via hidden states (was general). |
| Fast Recovery for LLM Serving via Decoupled Device Memory Lifetime in  (0 cites) | llm_general | llm_efficient_inference | high | Fast recovery for LLM serving in Dynamo - serving-systems research (was general). |
| NV-Reason-CT: 3D Visual Language Model for CT Analysis (0 cites) | llm_reasoning | llm_multimodal | medium * | NV-Reason-CT: 3D vision-language model for CT analysis - medical VLM (was reasoning). |
| Humanize MLE Agents: Multi-Agent Session Alternation Beyond Single-Age (0 cites) | llm_reasoning | llm_agentic | medium * | Humanize MLE Agents: multi-agent session alternation (was reasoning). |
| FORGE: Procedural Weight Generation for Sparse MoE Inference (0 cites) | llm_alignment_post_training | llm_efficient_inference | high | FORGE: procedural weight generation for sparse MoE inference (was alignment). |
| Encoder-Free Multimodal LLMs Learn Implicit Encoders (0 cites) | llm_reasoning | llm_multimodal | high | Encoder-free multimodal LLMs study (was reasoning). |
| VLALagBench: Understanding When and Why VLA Inference Latency Matters (0 cites) | llm_multimodal | llm_evaluation | medium * | VLALagBench: when/why VLA latency matters - benchmark. |

\* = medium confidence, flagged for human review.

## How the audited figures are used

The revised PDF and PowerPoint report **both** figures wherever the direct-LLM count appears: 'rule-based classifier: 360; audited: 325 (21.3% of 1,527 works)'. The original deliverables remain unchanged. Records with `needs_human_review` are listed in `classification_changes.json` for follow-up.

## Representative audit rationale (worked examples)

1. **Evo 2** (575 cites, Nature) - original: direct/alignment. Abstract: 'biological foundation model trained on 9 trillion DNA base pairs'. A genomic sequence model is not a language model; 'alignment' matched generic fine-tuning vocabulary. Audited: indirect, scientific computing (high confidence).
2. **FlashAttention-4** - original and audited: direct/efficient-inference. Abstract explicitly targets 'the bottleneck for large language models and long-context applications' - genuine LLM-systems research; kept.
3. **GPU-Initiated Networking for NCCL** - original: direct/evaluation (mixture-of-experts keyword). Abstract: communication library where MoE is the motivating workload. Audited: indirect, networking (high confidence).
4. **DeSTA2.5-Audio** - original: direct/alignment ('alignment' matched cross-modal alignment). Abstract: Large Audio Language Model research - genuine (audio-)language-model work; audited: direct, multimodal (subcategory corrected, high confidence).

## Limitations of this audit

- Semantic judgments were made from titles/abstracts only; full texts were not read.
- 30 medium-confidence changes need human confirmation.
- The random-sample stratum (50 records) found no additional systematic error classes beyond those corrected, but a full manual review of all 325 remaining direct records was not performed.
- Boundary between 'audio-language models' (kept direct) and 'audio foundation models' (indirect) is judged per record from language-interface evidence in the abstract.