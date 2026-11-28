# Content representations for music indexing and recommendation (state of the art, as of 2026-11-28)

Scope: audio foundation models and embeddings, text–audio joint embeddings, lyrics, structural features, benchmarks, evidence that content helps recommendation, and on-device feasibility. The use case is a personal library of local FLACs plus streamed tracks that may only have metadata or previews.

## Audio foundation models: architecture, data, embedding size, cost, licence

### Takeaway
In late 2026 the strongest open music encoders are the self-supervised 24 kHz transformer/conformer family: MuQ (Tencent, 310M), MusicFM (~330M), MERT-v1 (95M/330M), and the new MERT-v2 (632M, Sept 2026). For joint text–audio work, MuQ-MuLan (512-d) is the open leader, with CLaMP 3 as the multilingual option. Nearly all of the best weights are non-commercial (CC BY-NC / CC BY-NC-SA). That is fine for a personal library but blocks a commercial product.

### Cited Findings
**MuQ / MuQ-MuLan (Tencent AI Lab + SJTU, arXiv 2501.01108, Jan 2025)**
- Self-supervised training predicts targets from "Mel-RVQ", a single-layer residual VQ tokenizer on Mel spectrograms (8 codebooks × 1024). The authors say it gives more stable targets than BEST-RQ random projection and extracts faster than Encodec — [MuQ paper](https://arxiv.org/html/2501.01108v1)
- Input is 24 kHz audio with a 128-bin Mel spectrum, pooled to 25 Hz frames before the Conformer. MuQ has 310M params and trains on 160K h. MuQ-MuLan has a 512-d joint embedding and trains on 130K h of music–text data — [MuQ paper](https://arxiv.org/html/2501.01108v1)
- MuQ beats earlier SSL models while using only 0.9K h of open data. Scaling to 160K h plus iterative training ("MuQ-iter") improves it further — [arXiv abstract](https://arxiv.org/abs/2501.01108v1)
- Licensing: the code is MIT and the weights (OpenMuQ/MuQ-large-msd-iter, OpenMuQ/MuQ-MuLan-large) are CC-BY-NC 4.0 — [HF model card](https://huggingface.co/openmuq/muq-large-msd-iter); [GitHub](https://www.github.com/tencent-ailab/MuQ)

**MERT (m-a-p, ICLR 2024) and MERT-v2 (2026)**
- MERT-v1 comes in 95M (768-d) and 330M (1024-d) sizes, both at 24 kHz — [clap.cpp README](https://github.com/gorse-io/clap.cpp); original paper [arXiv 2306.00107](https://arxiv.org/pdf/2306.00107v1)
- MERT-v2-30s has 632M params, 24 layers, 1024-d features at 25 Hz, and takes 24 kHz mono input. The weights are CC BY-NC 4.0. The model card cites the YuE2 paper (arXiv 2609.33757, Sept 2026) — [MERT-v2-30s card](https://huggingface.co/m-a-p/MERT-v2-30s)
- MERT-v2-FullSong continues pretraining from MERT-v2-30s for complete songs of 30–360 s and keeps the same feature interface — [MERT-v2-FullSong card](https://huggingface.co/m-a-p/MERT-v2-FullSong)

**MusicFM**
- About 330M params, trained on MSD audio (as listed in the MuQ comparison table) — [MuQ paper](https://arxiv.org/html/2501.01108v1)

**Jukebox / JukeMIR**
- The embedding is 4800-d. Tamm & Aljanaki suggest this large size may be why Jukebox under-performed in hot-start recommendation — [Tamm & Aljanaki 2026](https://arxiv.org/pdf/2604.23077)

**Essentia / MTG models (UPF)**
- Feature extractors:
  - Discogs-EffNet, with embedding variants trained on base, artist, label, multi, release and track targets. It runs at 16 kHz and the TF graph has a fixed batch size of 64.
  - MAEST, a PaSST-based transformer with 5/10/20/30 s inputs. Its output is [batch, 1, tokens, dim], where tokens 0 and 1 are CLS and DIST.
  - MSD-MusiCNN.
  - AudioSet-VGGish.
  - OpenL3 (music/env × mel128/mel256 × emb512/emb6144). — [Essentia models](https://essentia.upf.edu/models.html)
- Classifier heads:
  - Discogs400 genre (400 styles), MTG-Jamendo genre, and MTG-Jamendo mood/theme.
  - Approachability, engagement and danceability.
  - Moods: aggressive, happy, party, relaxed, sad.
  - Arousal/valence on DEAM, emoMusic and MuSe (on VGGish and MusiCNN).
  - Voice/instrumental and other instrumentation heads, which were listed in the page's table of contents. — [Essentia models](https://essentia.upf.edu/models.html)
- Formats: TF `.pb` + JSON, with some models also in TF.js and ONNX. The MTG models are CC BY-NC-SA 4.0, and a proprietary licence is available on request — [Essentia models](https://essentia.upf.edu/models.html); MAEST HF card CC-BY-NC-SA-4.0 — [HF MAEST](https://huggingface.co/mtg-upf/discogs-maest-30s-pw-73e-ts/blob/main/README.md)
- MusiCNN/VGG-architecture models derive from ISC-licensed work, while TempoCNN models are AGPL-3.0 — [Essentia LICENSE](https://essentia.upf.edu/models/LICENSE)
- MusiCNN is supervised on 50 crowd-sourced tags and produces a 200-d embedding (as used in the recsys study) — [Tamm & Aljanaki 2026](https://arxiv.org/pdf/2604.23077)

**CLAP family and multilingual retrieval**
- LAION CLAP (HTSAT): 512-d embedding at 48 kHz. CLAP2 comes in Large/Medium/Small/XS/XXS sizes with 960/640/512/320/224-d embeddings at 32 kHz. CLaMP3 is 768-d at 24 kHz. MuQ-MuLan is 512-d at 24 kHz — [clap.cpp](https://github.com/gorse-io/clap.cpp)
- CLaMP 3 (ACL Findings 2025) puts sheet music, MIDI-like performance signals, audio and multilingual text in one space. It was trained on M4-RAG (2.31M music–text pairs, 27 languages) and retrieves in languages unseen during alignment. The weights are public — [CLaMP 3](https://arxiv.org/html/2502.10362v3); [ACL](https://aclanthology.org/2025.findings-acl.133)

**Other 2025–2026 models found**
- HeartCLAP, from the HeartMuLa family (arXiv 2601.10547), is initialised from MuQ-MuLan — [HeartMuLa](https://arxiv.org/pdf/2601.10547)
- M2D-CLAP is compared in the FIGMA paper (see benchmarks) — [FIGMA](https://arxiv.org/pdf/2606.06615)
- LCO-Embedding-Omni-7B, an omni-modal LLM-derived embedder, tops MAEB overall but is 7B params — [MAEB](https://arxiv.org/pdf/2602.16008)
- The EmbeddingGemma 2 audio tower appears in an Apple coreai-models request (see on-device) — [GitHub issue](https://github.com/apple/coreai-models/issues/448)

### Inferences
- For a personal, non-commercial library, MuQ (audio-only, 1024-d) plus MuQ-MuLan (512-d, text-queryable) is the best open pair. Both run at 24 kHz with the same front end, so you can decode a FLAC once and feed both.
- Essentia Discogs-EffNet/MAEST plus the classifier heads are the cheapest way to get interpretable mood, energy, danceability and genre scalars at 16 kHz, and they already ship in TF.js/ONNX.

### Gaps
- No verified parameter counts or FLOPs for Discogs-EffNet, or for MusicFM's exact training hours.
- I found no music encoder released by Meta or ByteDance in 2025–26 with open weights for representation learning. I did not search this exhaustively.
- MuLan (Google) weights are not public. Its 370K h training size comes from the MuQ paper's table, and I found no further specs.
- Microsoft CLAP specs and licence were not fetched.

## Benchmarks: who wins what (MARBLE, MTG-Jamendo, MTT, GTZAN, retrieval)

### Takeaway
On MARBLE-style linear probes, MERT-v2-30s (2026) leads MuQ-iter, MuQ, MusicFM and MERT-330M on most tasks. MuQ beats MERT-v1 and MusicFM on average. For text-to-music retrieval, MuQ-MuLan beats LAION-CLAP and MS-CLAP, but M2D-CLAP and HeartCLAP beat MuQ-MuLan in some 2026 comparisons. Every music-text model still shows bag-of-words weaknesses.

### Cited Findings
- **MARBLE** (Yuan et al., NeurIPS D&B 2023) started with 14 tasks on 8 datasets and later expanded to 18 tasks on 12 datasets. The leaderboard is at marble-bm.shef.ac.uk — [MARBLE arXiv](https://arxiv.org/abs/2306.10548); [leaderboard](https://marble-bm.sheffield.ac.uk/leaderboard). The cached leaderboard averages show MERT-v1-330M at 64.2 and MERT-v1-95M at 63.3 on the constrained track — [leaderboard](https://marble-bm.sheffield.ac.uk/leaderboard)
- **MuQ paper linear-probe table** (GTZAN acc / GS key / EMO valence R² / EMO arousal R² / MTT ROC / MTT AP / NSynth instrument / Avg) — [MuQ paper](https://arxiv.org/html/2501.01108v1):

  | Model | GTZAN acc | GS key | EMO valence R² | EMO arousal R² | MTT ROC | MTT AP | NSynth instr. | Avg |
  |---|---|---|---|---|---|---|---|---|
  | MERT-330M | 78.6 | 65.6 | 61.2 | 74.7 | 91.3 | 40.2 | 72.6 | 74.4 |
  | MusicFM | 83.8 | 63.9 | 60.3 | 76.3 | 91.3 | 40.0 | 76.2 | 75.4 |
  | MuQ (310M, 160K h) | 85.5 | 63.5 | 60.9 | 75.4 | 91.4 | 40.3 | 79.2 | 76.7 |
  | MuQ-iter | 85.6 | 65.0 | 62.8 | 76.1 | 91.4 | 40.1 | 79.7 | 77.0 |

  The Avg column covers all 11 tasks in the paper. Four of them are left out above: Singer, Tech, HX Struct and NSynth pitch. MERT-330M wins NSynth pitch with 94.4.
- **MERT-v2-30s card**, vs MERT-Large, MuQ and MusicFM — [MERT-v2-30s](https://huggingface.co/m-a-p/MERT-v2-30s):

  | Task | MERT-v2-30s | MERT-Large | MuQ | MusicFM |
  |---|---|---|---|---|
  | MTT ROC | 91.91 | 90.6 | 90.5 | 90.9 |
  | GTZAN genre | 91.72 | 77.6 | 83.8 | 84.1 |
  | GiantSteps key | 66.97 | 64.1 | 63.2 | 63.0 |
  | GTZAN beat F1 | 90.59 | 86.8 | 90.1 | 90.2 |
  | EmoMusic arousal R² | 80.01 | 76.1 | 76.4 | 74.4 |
  | MTG-Jamendo genre ROC | 88.01 | 86.1 | 85.4 | 85.3 |

  The baseline numbers on this card differ slightly from the MuQ paper, so the two evaluation protocols differ.
- **Zero-shot MagnaTagATune tagging, ROC-AUC/PR-AUC** — [MuQ paper](https://arxiv.org/html/2501.01108v1):

  | Model | ROC-AUC | PR-AUC |
  |---|---|---|
  | LAION-CLAP | 73.9 | 25.0 |
  | MS-CLAP 2023 | 75.9 | 28.9 |
  | MuLan (370K h) | 78.2 | — |
  | MERT-MuLan | 75.5 | 24.6 |
  | MusicFM-MuLan | 76.2 | 27.1 |
  | MuQ-MuLan | 79.3 | 29.3 |

- **WikiMT-X text→music retrieval, R@1 / R@10 / mAP@10** (in the HeartMuLa paper) — [HeartMuLa](https://arxiv.org/html/2601.10547v1):

  | Model | R@1 | R@10 | mAP@10 |
  |---|---|---|---|
  | LAION-CLAP | 0.71 | 6.92 | 2.17 |
  | MuQ-MuLan | 2.24 | 12.11 | 4.70 |
  | HeartCLAP | 4.37 | 16.80 | 7.59 |

  The absolute numbers are low on this hard benchmark.
- FIGMA (2026) reports MuQ-MuLan trailing M2D-CLAP on most music retrieval settings. It also says general CLAPs (LAION, MS) often underperform on music-specific retrieval — [FIGMA](https://arxiv.org/pdf/2606.06615)
- "Don't CLAP: Are Music-Text Models Bag-of-Words?" (2026): on role-swap probes only MuQ-MuLan (0.642) and MS-CLAP are above chance. A text-only baseline shows that caption plausibility drives some apparent audio understanding — [Don't CLAP](https://arxiv.org/pdf/2609.30540)
- MUUNRiver-Bench (2026): text-aligned encoders like MuQ-MuLan lead some relation-dependent retrieval tasks, while acoustic encoders (MERT, MuQ) lead others — [MUUNRiver-Bench](https://arxiv.org/pdf/2609.16090)
- MAEB (Feb 2026, MTEB ecosystem) has 30 tasks and 50+ models. No universal model exists. AST leads the music domain of MAEB+ (71.6). CLAP variants score about 30–32% overall, and their audio–text retrieval is weak (about 8–14%). larger_clap_general ranks 4th and larger_clap_music_and_speech 6th overall. The authors note that models struggle with "abstract musical concepts" — [MAEB](https://arxiv.org/pdf/2602.16008)
- A permissively licensed fine-grained MIR benchmark (IncompeBench, 2026) and AllMusicCaps (album reviews as CLAP supervision, 2026) also exist — [IncompeBench](https://arxiv.org/pdf/2602.11941); [AllMusicCaps](https://arxiv.org/pdf/2608.25244)
- Foundation models have also been evaluated on non-Western corpora (Greek, Turkish, Indian classical) — [Universal Music Representations?](https://arxiv.org/pdf/2506.17055)

### Inferences
- Text queries like "rainy Sunday evening, mellow jazz" are exactly the abstract-concept, compositional case where current CLAP-style models are weakest (MAEB, Don't CLAP). Expect retrieval of "jazz + mellow" by bag-of-words rather than true scene understanding. A hybrid works better: an LLM parses the query into tags and mood/energy targets, then filters on Essentia/LLM tags and re-ranks with MuQ-MuLan similarity.
- The GTZAN numbers are inflated or unstable across protocols (77.6 vs 78.6 for the same MERT-Large). Treat GTZAN as a weak signal and prefer MTG-Jamendo and MTT.

### Gaps
- I did not retrieve the live MARBLE v2 leaderboard. No MuQ or MusicFM entries were visible on the cached page.
- HEAR benchmark music numbers were not collected.
- GTZAN's known caveats (duplicates, mislabels, artist leakage) were not sourced in this pass.

## Do content embeddings help recommendation?

### Takeaway
Yes, but mainly for cold-start and when fused with collaborative signals. Raw embedding KNN carries little preference information: HitRate is about 10× lower than hybrid models. MIR benchmark rank does not predict recommendation rank. MuQ/MuQ-MuLan are the most consistently good across hot and cold settings, and the old supervised MusiCNN is surprisingly competitive.

### Cited Findings
- Tamm & Aljanaki, "Adopting State-of-the-Art Pretrained Audio Representations for Music Recommender Systems", ACM TORS 2026 (arXiv 2604.23077, CC BY 4.0) — [paper](https://arxiv.org/pdf/2604.23077):
  - Setup: 10 frozen representations (MFCC baseline, MusicFM, Music2Vec, MERT, EncodecMAE, Jukebox, MusiCNN, MULE, MuQ, MuQ-MuLan), evaluated on Music4All-Onion with five recommenders (KNN, Shallow Net, Bimodal contrastive, Hybrid, BERT4Rec). The hot and cold tests use a natural cold test month of 589 items.
  - KNN on raw embeddings gives HitRate@50 between 0.0147 (MFCC) and 0.0370 (MusicFM). Ranked: MuQ 0.0169, MERT 0.0171, Jukebox 0.0195, Music2Vec 0.0218, MusiCNN 0.0275, MULE 0.0282, MuQ-MuLan 0.0289, EncodecMAE 0.0317. Other recommenders score about 10× higher, which "highlights the importance of combining content and collaborative information".
  - Hot-start: the best overall is MusiCNN + BERT4Rec at HitRate@50 0.4722. MuQ and MuQ-MuLan are consistently in the top 4, with BERT4Rec scores around 0.44. MuQ-MuLan's text enrichment does not reliably beat MuQ. Caveat: MuQ saw Music4All during pretraining.
  - Cold-start: the Bimodal net is almost always best. The top models are Jukebox, MusicFM, MuQ-MuLan, MERT and MuQ. MFCC does relatively better in cold than in hot.
  - Conclusion: there is a "significant performance disparity between traditional MIR tasks and both hot and cold music recommendations", and cold recommendations align better with MIR results.
- An earlier comparative study (arXiv 2409.08987, 2024) found EncodecMAE, MERT and MusiCNN performed well for music recommendation — [paper](https://arxiv.org/pdf/2409.08987)
- CLAP embeddings as node features in graph recsys significantly beat traditional features, especially with more GCN layers (arXiv 2409.09026, 2024) — [paper](https://arxiv.org/pdf/2409.09026); [CEUR](https://ceur-ws.org/Vol-3787/paper2.pdf)
- MusicRec (arXiv 2606.00125, IEEE BigData 2026; UMass, Dolby, Adobe, Cisco) — [paper](https://arxiv.org/html/2606.00125):
  - Data: LastFM-1K sessions, 814 users, 4.2M events. Approach: E4SRec LLM recommender plus audio, lyric and metadata features.
  - In zero-shot audio comparison MERT is 2nd with Recall@20 0.108, vs CLAP at 0.085. The main experiments use EnCodec.
  - Fine-tuned LLaMA-2-13B + SASRec goes from 0.398 Recall@20 (ID only) to 0.404 (with audio + lyrics + metadata). Qwen2.5-7B + SASRec goes from 0.346 to 0.398 with audio.
  - The gains are largest when the ID baseline is weak: up to +95% Recall and +79% NDCG. Naive multimodal fusion is not additive, and cross-attention or FiLM can hurt.
- Cold-start via artist catalogs (arXiv 2604.07090, 2026) is another recent cold-start approach — [paper](https://arxiv.org/pdf/2604.07090)

### Inferences
- For a single-user personal recommender with little interaction data, the regime looks like cold-start or a weak ID baseline everywhere. Content embeddings should therefore carry most of the signal, which is where they help most.
- Suggested design: use content KNN for "sounds like", then personalise with a small learned projection of user history (play and skip counts) on top of frozen embeddings, which is the Shallow or Bimodal-style approach.
- The supervised tag models' strength (MusiCNN, and by extension Essentia's Discogs-EffNet heads) suggests tag-predictive embeddings are good recommendation features and cheap to compute.

### Gaps
- van den Oord, Dieleman & Schrauwen (NeurIPS 2013, "Deep content-based music recommendation") and Spotify/Deezer cold-start papers were not fetched in this pass, so I have no verified numbers.
- I found no study on single-user personal-library recommenders specifically.

## Lyrics: embeddings, themes and mood, multilingual (French), sources

### Takeaway
LRCLIB is a free, MIT, no-key source of synced lyrics with about 3M entries and a 19 GB SQLite dump for self-hosting. Its coverage is weak for non-hits. For embeddings, general sentence encoders work and the choice matters: MPNet beat MiniLM, BGE-M3 and BERT in MusicRec. For French and other languages, CLaMP 3's multilingual text tower or a multilingual sentence encoder plus LLM tagging is the practical route.

### Cited Findings
- LRCLIB:
  - Open-source with about 3M lyrics (not deduplicated), aimed at free synced lyrics for FOSS players.
  - The API needs no registration, and `/api/get` prefers synced lyrics.
  - A ~19 GB SQLite dump is available.
  - Users report gaps for non-radio-hit songs. — [LRCLIB docs](https://docsearch.algolia.com/mcp/docs/repo/tranxuanthang/lrclib); [lrclib-api npm](https://www.npmjs.com/package/lrclib-api); [Spotube issue](https://www.Github.com/KRTirtho/spotube/issues/1491)
- In MusicRec, the lyric encoder choice mattered more than modality. MPNet gave the best NDCG/MRR, MiniLM had high recall@10 but weaker ranking, and BGE-M3 and BERT were near zero at tight cutoffs in that setup — [MusicRec](https://arxiv.org/html/2606.00125)
- CLaMP 3's multilingual text encoder lets text retrieval work in languages unseen during alignment, using training pairs across 27 languages — [CLaMP 3](https://arxiv.org/html/2502.10362v3)
- MusicRec found LLM-generated metadata (MGPHot-style) outperformed Spotify audio attributes as features — [MusicRec](https://arxiv.org/html/2606.00125)

### Inferences
- BGE-M3's poor result is surprising given its strong multilingual reputation, and may be setup-specific. For French lyrics, test BGE-M3 against multilingual MPNet (paraphrase-multilingual-mpnet) on your own library rather than trusting one paper.
- LLM tagging of lyrics (themes, mood, language, explicitness) into a fixed vocabulary is likely more useful for text queries than raw lyric vectors.

### Gaps
- I found no dedicated benchmark of lyric-mood or theme classifiers, multilingual or French. The search returned nothing on LLM-based lyric mood tagging evaluation.
- Lyrics licensing and copyright for local caching were not researched.

## Structural features for transitions (BPM, key, energy, intro/outro)

### Takeaway
Classical DSP plus small CNNs remain the right tools here, and they are cheap and permissively usable:
- Essentia RhythmExtractor2013 for beats and tempo.
- Essentia key profiles, including "edma" for electronic music.
- madmom for beats, key and DBN.
- Beat This! (ISMIR 2024) for state-of-the-art beat tracking without DBN.

Foundation models encode key and beat too (MERT-v2: GS key 67%, GTZAN beat F1 0.906), but dedicated tools give explicit timestamps.

### Cited Findings
- Beat This! "Accurate Beat Tracking Without DBN Postprocessing" (Foscarin, Schlüter, Widmer, ISMIR 2024) has a pip package and CLI, with optional madmom DBN postprocessing — [PyPI beat-this](https://pypi.org/project/beat-this/)
- The Essentia beat tutorial recommends RhythmExtractor2013 for beat and BPM — [Essentia tutorial](https://essentia.upf.edu/tutorial_rhythm_beatdetection.html). Key estimation profiles include `edma` (electronic), `krumhansl` and `temperley` — [Essentia Python examples](https://essentia.upf.edu/essentia_python_examples.html)
- madmom includes `features.key` and global key evaluation alongside beat, tempo and onset — [madmom](https://pypi.org/pypi/madmom/)
- Essentia TempoCNN models are AGPL-3.0 — [Essentia LICENSE](https://essentia.upf.edu/models/LICENSE)
- Key accuracy for MERT/MuQ probes on GiantSteps is about 63–67% — [MuQ paper](https://arxiv.org/html/2501.01108v1); [MERT-v2 card](https://huggingface.co/m-a-p/MERT-v2-30s)

### Inferences
- Per track, store BPM, beat grid, key/mode with confidence, mapped to Camelot (e.g. 8A = A minor), integrated loudness (LUFS), and an energy curve. Also store embeddings of the first and last ~30 s, so transitions compare the end of A to the start of B rather than full-track means. MuQ/MERT give 25 Hz frames, so segment embeddings cost nothing extra.

### Gaps
- No accuracy numbers were found for Essentia or madmom key detection, and no tools were found for automatic intro/outro or cue detection.
- The Camelot wheel and harmonic-mixing rules were not sourced in this pass (domain convention).

## On-device feasibility: CoreML/ONNX/GGML, sizes, speed, vector index

### Takeaway
CLAP audio towers already have CoreML conversions: int8, ~61 MB for a music CLAP, validated at cosine ≥0.9995 against PyTorch. MERT, MuQ, MuQ-MuLan and CLaMP3 run in pure C++/GGML (clap.cpp, Apache-2.0 code), which makes a Mac or home server straightforward. iPhone speed for music encoders is unpublished. The one data point is about 60 ms per 30 s window on an iPhone GPU for the EmbeddingGemma 2 audio tower. For indexing, a personal library of 10^4–10^5 tracks is small enough for sqlite-vec brute force or a USearch HNSW.

### Cited Findings
- CoreML CLAP conversions:
  - gridshiftstudio/clap-general-coreml: 10 s at 48 kHz in, 512-d L2-normalised out, int8. Validated at audio cosine ≥0.9995 and text cosine ≥0.999 vs transformers ClapModel.
  - gridshiftstudio/clap-music-coreml: music audio encoder, int8, 60.9 MB.
  - masahiroid/clap-htsat-fused-coreml: F32, iOS 17 / macOS 14.
  - arnbrst/mothor-sound-model (macOS): graph rewrites (bicubic resize as a matrix, rank-5 window partition) were needed to convert. — [clap-general-coreml](https://huggingface.co/gridshiftstudio/clap-general-coreml); [clap-music-coreml](https://huggingface.co/gridshiftstudio/clap-music-coreml/tree/main); [masahiroid](https://huggingface.co/masahiroid/clap-htsat-fused-coreml); [mothor](https://huggingface.co/arnbrst/mothor-sound-model)
- clap.cpp (gorse-io) does GGML/GGUF inference for CLAP, CLAP2 (5 sizes), CLaMP3, MERT v1/v2, MuQ and MuQ-MuLan. It supports quantised GGUF, e.g. q4_k_m, and a MERT-v2-30s GGUF exists. No speed benchmarks are published — [clap.cpp](https://github.com/gorse-io/clap.cpp); [blog](https://gorse.io/posts/clap-cpp); [MERT-v2 GGUF](https://huggingface.co/gorse-io/MERT-v2-30s-GGUF)
- EmbeddingGemma 2 audio tower: 40.02 ms per 30 s window on M4 Max GPU and 59.60 ms on iPhone 18 Pro GPU. These are self-reported in a feature request (Oct 2026) — [apple/coreai-models #448](https://github.com/apple/coreai-models/issues/448)
- Essentia models partly ship in TF.js and ONNX — [Essentia models](https://essentia.upf.edu/models.html)
- Vector indexes:
  - sqlite-vec: pure C, no dependencies, MIT/Apache-2.0, successor to sqlite-vss — [Mozilla Builders](https://builders.mozilla.org/project/sqlite-vec/)
  - USearch HNSW on iOS via expo-vector-search, reporting sub-millisecond matching — [expo-vector-search](https://awesome.ecosyste.ms/projects/github.com%2Fmensonones%2Fexpo-vector-search)
  - sqliteai/sqlite-vector claims iOS support with ~30 MB default memory and benchmarks 1M×768 — [sqlite-vector](https://github.com/sqliteai/sqlite-vector)
  - Apple's MicroNN: top-100 ANN at 90% recall in under 7 ms with ~10 MB memory at million scale — [MicroNN](https://arxiv.org/html/2504.05573v1)

### Inferences
- Rough sizes: MuQ is 310M params, about 620 MB at fp16 or ~160–200 MB at 4-bit. MERT-v2 at 632M is about double. These are feasible on a Mac or home server for batch precomputation of a FLAC library, and borderline but possible on an iPhone if done overnight while charging.
- The pragmatic split is to precompute on Mac or server, then sync only vectors and tags to the phone.
- Storage: 20k tracks × (1024 + 512 floats) × 4 B ≈ 123 MB in fp32, or about 31 MB at int8. Brute-force cosine over 20k vectors takes milliseconds, so ANN is optional.
- Streamed tracks with only 30 s previews can still be embedded, since most models use 10–30 s windows. Tracks with no audio need LLM or metadata tags.

### Gaps
- No measured per-track latency for MuQ, MERT or CLAP on iPhone, M-series or CPU.
- Apple's own on-device music-understanding features (Apple Music, MusicKit, SoundAnalysis) were not researched.
- I found no head-to-head sqlite-vec vs USearch iOS benchmark.

## LLM / text tagging from metadata as a cheap alternative

### Takeaway
LLM-generated metadata tags are a real, cheap signal. In MusicRec they beat Spotify's audio attributes, but stacking more metadata sources did not help. They are the only option for streamed tracks without audio, and they suit the "rainy Sunday" style of query.

### Cited Findings
- MusicRec: LLM-generated MGPHot metadata outperformed Spotify audio attributes. Combining both sources was worse than MGPHot alone — [MusicRec](https://arxiv.org/html/2606.00125)
- A text-only baseline explains a notable share of apparent music-text model "understanding", meaning caption plausibility alone carries signal — [Don't CLAP](https://arxiv.org/pdf/2609.30540)

### Inferences
- Use a three-layer index:
  1. LLM tags from metadata (genre, era, mood, context or occasion, language) for every track, including streamed ones.
  2. Essentia heads (mood, danceability, arousal/valence, genre) plus DSP features (BPM, key, LUFS) for tracks with audio or previews.
  3. MuQ (sounds-like) and MuQ-MuLan or CLaMP3 (text search) vectors.
- Text queries get parsed by an LLM into structured filters, and the remainder is embedded with the joint text tower for re-ranking.

### Gaps
- I found no rigorous accuracy study of LLM metadata tagging vs audio tagging (e.g. on MTG-Jamendo moods), and the risk of hallucination for obscure or French artists is unquantified.
