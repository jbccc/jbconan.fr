# Datasets, open-source tools, self-hosted features and on-device deployment for a personal music recommender

Note on verification: items marked **[verified 2026-11]** were checked against live pages in this session. Items marked **[not re-verified]** come from canonical project URLs I know from before this session; their current status (Nov 2026) was not checked and should be confirmed before relying on them.

## Datasets: what exists, size, licence, availability, signals

### Takeaway
For a V0/V1 personal recommender, the best population-scale sources in late 2026 are **Yambda (Yandex, 2025)**, which has organic vs. recommended flags, likes/dislikes, timestamps and audio embeddings but is licensed for research only, and **ListenBrainz dumps + similarity data**, which are open and keyed to MusicBrainz IDs, so they map onto a real catalogue. **LFM-2b is no longer downloadable.** Music4All-Onion is open on Zenodo but small (109k tracks). Spotify MPD/MSSD are still the classic playlist and skip datasets, but they use restrictive non-commercial challenge licences.

### Cited Findings
**Yambda-5B (Yandex Music, May 2025)** [verified 2026-11]
- About 4.79B interactions from about 1M anonymised users over 9.39M tracks, collected over about 11 months. Event types are listens, likes, dislikes, unlikes and undislikes. — [arXiv 2505.22238](https://arxiv.org/abs/2505.22238); [Yandex news](https://yandex.com/company/news/28-05-2025)
- It ships in three sizes (about 5B, 500M and 50M events) as Parquet on Hugging Face. — [HF yandex/yambda](https://huggingface.co/datasets/yandex/yambda)
- Each event has an `is_organic` flag that separates organic listens from recommendation-driven ones. Precomputed audio embeddings cover about 7.7M tracks. — [arXiv HTML v2](https://arxiv.org/html/2505.22238v2); [AIWeekly summary](https://aiweekly.co/alerts/yandex-opens-479b-interaction-music-dataset-yambda-5b)
- Licence: the sources conflict. The HF card says "exclusively for scientific and research purposes", while AIWeekly reports Apache 2.0. Treat it as research-only until the card's licence tab is checked. — [HF card](https://huggingface.co/datasets/yandex/yambda); contradicted by [AIWeekly](https://aiweekly.co/alerts/yandex-opens-479b-interaction-music-dataset-yambda-5b)
- Track IDs are anonymised (per the paper), so they cannot be joined to MusicBrainz or Spotify IDs. It is useful for training sequence models and testing methods, but not for transferring item embeddings onto a real catalogue. — [arXiv 2505.22238](https://arxiv.org/abs/2505.22238)

**LFM-1b / LFM-2b (JKU Linz)** [verified 2026-11]
- The official page says LFM-2b is "not available for download anymore due to license issues". That covers the full version, the gender-fairness variant and the 2020 RecSys'22 subset. — [cp.jku.at LFM-2b](https://www.cp.jku.at/datasets/LFM-2b/)
- No replacement was found. LFM-1b (1.1B listening events, 120k users) was also pulled earlier [not re-verified]. — [cp.jku.at LFM-1b](http://www.cp.jku.at/datasets/LFM-1b/)

**Music4All / Music4All-Onion (JKU)** [verified 2026-11]
- Onion adds 26 audio, video and metadata features to 109,269 tracks, plus about 253M Last.fm listening records from 119,140 users. The download is 15.0 GB, and the Zenodo record is marked Open. — [Zenodo 6609677](https://zenodo.org/record/6609677)
- Licence is listed as CC BY 4.0 by Papers with Code and the paper. The derived Music4All A+A uses CC BY-NC-SA 4.0. — [PwC](https://cs.paperswithcode.com/dataset/music4all-onion); [CIKM'22 paper](https://hcai.test.cp.jku.at/assets/pdf/2022_cikm_onion.pdf)
- The base Music4All, which includes 30 s audio clips, requires a signed request form [not re-verified]. — [Music4All site](https://sites.google.com/view/contact4music4all)

**ListenBrainz dumps** [verified 2026-11 for schedule]
- Full dumps run on the 1st and 15th of each month and incremental dumps run daily. Artist and track similarity is recalculated every Sunday. Incrementals do not include deletions. — [LB data dumps docs](https://listenbrainz.readthedocs.io/en/latest/users/listenbrainz-dumps.html); [update intervals](https://listenbrainz.readthedocs.io/en/latest/general/data-update-intervals.html)
- Listens are CC0 and keyed to MusicBrainz recording MBIDs, which makes them the most legally clean population signal. Dump byte sizes were not found. — [LB data page](https://listenbrainz.org/data)
- MLHD+ is a MetaBrainz re-release of the Music Listening Histories Dataset (about 27B listens from roughly 580k Last.fm users), mapped to MBIDs. — [MusicBrainz wiki MLHD+](https://wiki.musicbrainz.org/MLHD%2B) (contents not fetched this session)

**MusicBrainz / AcousticBrainz** [not re-verified]
- MusicBrainz offers full PostgreSQL and JSON dumps twice weekly. Core data is CC0, and supplementary data is CC BY-NC-SA. — [MusicBrainz JSON dumps](https://wiki.musicbrainz.org/Development/JSON_Data_Dumps)
- AcousticBrainz stopped accepting data in 2022. It was frozen with about 29M low- and high-level Essentia feature submissions, and the final dumps are still downloadable. It is useful for BPM, key and mood features for MBIDs without processing audio. — [MetaBrainz blog](https://blog.metabrainz.org/tag/bigdata)

**Spotify** [not re-verified]
- Million Playlist Dataset: 1M playlists, 66M track entries, 2.26M unique tracks, created 2010–2017. It is on AIcrowd under a non-commercial research licence that forbids redistribution. It is the classic source for word2vec/item2vec co-occurrence. — [AIcrowd Spotify MPD](https://www.aicrowd.com/challenges/spotify-million-playlist-dataset-challenge)
- Music Streaming Sessions Dataset (Sequential Skip Prediction, 2019): about 160M listening sessions with skip labels, context (shuffle, pause, hour), and acoustic features for about 3.7M tracks. It is also research-only on AIcrowd. — [AIcrowd skip prediction](https://www.aicrowd.com/challenges/spotify-sequential-skip-prediction-challenge); [paper arXiv 1901.09851](https://arxiv.org/abs/1901.09851)

**Other** [not re-verified]
- #nowplaying: tweets with listening events and context. Twitter-based, so its availability has degraded. — [DBIS Innsbruck](https://dbis.uibk.ac.at/node/263)
- 30Music: about 31M plays and 2.7M sessions from Last.fm with session and skip info (2015). — [RecSys 2015 poster](http://recsys.deib.polimi.it/datasets/)
- Deezer carousel bandit dataset (RecSys 2020): 862 playlists and 974,960 users with logged display/stream feedback. It is a benchmark for off-policy evaluation of carousel bandits. — [deezer/carousel_bandits GitHub](https://github.com/deezer/carousel_bandits)
- Million Song Dataset plus Taste Profile (48M user-song-playcount triples) and Last.fm tags. It is dated (2011) but still used. — [MSD](http://millionsongdataset.com/)
- Tencent Tenrec (2022, includes QQ Music) and NetEase "NetEase Cloud Music" datasets exist in the literature. No details were verified this session.

### Inferences
- Yambda is the best modern data for building and benchmarking a sequential model (organic flag, explicit dislikes, timestamps). Its anonymised item IDs mean it cannot provide embeddings for a user's real tracks, and its licence probably rules out commercial shipping.
- For transferable item embeddings that map onto a user's actual songs, ListenBrainz (CC0, MBID-keyed) is the practical choice. MPD co-occurrence (Spotify URIs) is the alternative if licence terms are acceptable for personal use.
- Skip and context signals, which are the most important for music, are present in Yambda (likes/dislikes, organic), MSSD (skips) and the user's own Spotify export (`skipped`, `reason_end`).

### Gaps
- The exact current Yambda licence text was not confirmed.
- ListenBrainz dump sizes and the format and URL of the published similarity datasets (artist and recording similarity) were not found.
- No 2024–2026 large music datasets from Tencent or NetEase were verified. Tenrec and the NetEase datasets are mentioned only from prior knowledge.
- MPD and MSSD availability on AIcrowd in 2026 was not re-checked.

## Open-source recommender libraries and models: maintenance and fit for tiny single-user data

### Takeaway
For one user's data, the heavy frameworks (Merlin/Transformers4Rec, TorchRec, HSTU) are overkill and some are fading. The practical stack is: **implicit** (ALS/BPR) or gensim word2vec to pretrain item embeddings on population data; **gSASRec-pytorch**, or a SASRec from RecBole, for a small sequential model you can export; and a **contextual bandit** (Vowpal Wabbit, mabwiser, or a hand-written Thompson/LinUCB) for online per-user adaptation.

### Cited Findings
- **implicit (benfred)**: actively maintained, tested on Python 3.9–3.14 across Linux, macOS and Windows, with CUDA 13 support for GPU. It provides ALS, BPR and logistic MF. [verified 2026-11] — [implicit README](https://cdn.jsdelivr.net/gh/benfred/implicit@main/README.md)
- **LightFM (lyst)**: the last PyPI release (1.17) is about 2 years old per Snyk. Community forks exist because the original fails to build on Python 3.12+ / Cython 3: `lightfm-next` (a drop-in replacement) and `rectools-lightfm`. That makes it effectively unmaintained upstream. [verified 2026-11] — [lightfm-next PyPI](https://pypi.org/project/lightfm-next/); [Snyk](https://snyk.io/advisor/python/lightfm); [rectools-lightfm](https://pypi.org/project/rectools-lightfm/1.17.1)
- **NVIDIA Merlin / Transformers4Rec**: no official deprecation was found. A third-party tracker (Aug 2026) classifies the repo as "dying", with shrinking contributors and slowing commits. This is weak evidence, but it is consistent with Merlin releases being pinned to the 23.x line. — [beamforai status](https://www.beamforai.com/tools/2287/status); [NVIDIA session-based page](https://developer.nvidia.com/session-based-recommenders)
- **gSASRec-pytorch**: the official port, validated against the TF original. It includes a MovieLens-1M checkpoint, and setting `negs_per_pos=1, gbce_t=0` gives plain SASRec. On ML-1M it reports Recall@10 of 0.3003 vs 0.2392 for SASRec. The gBCE loss fixes the overconfidence caused by negative sampling (RecSys 2023). [verified 2026-11] — [GitHub asash/gSASRec-pytorch](https://github.com/asash/gSASRec-pytorch); [arXiv 2308.07192](https://arxiv.org/abs/2308.07192)
- **RecBole**: a PyTorch library with more than 90 models (SASRec, BERT4Rec, GRU4Rec, LightGCN, and others). It is good for benchmarking. [not re-verified for 2026 activity] — [RecBole GitHub](https://github.com/RUCAIBox/RecBole)
- **Microsoft Recommenders**: now under the Linux Foundation AI & Data. It is mainly notebooks and utilities (evaluation metrics, SAR, and others). [not re-verified] — [recommenders-team/recommenders](https://github.com/recommenders-team/recommenders)
- **Meta generative-recommenders (HSTU, 2024)**: trillion-parameter-scale research code aimed at large GPU training. [not re-verified] — [facebookresearch/generative-recommenders](https://github.com/facebookresearch/generative-recommenders)
- **TorchRec**: built for sharded embedding tables at datacenter scale. It is irrelevant for a single user. [not re-verified] — [pytorch/torchrec](https://github.com/pytorch/torchrec)
- **Vowpal Wabbit** (contextual bandits `--cb_explore_adf`), **mabwiser** (Fidelity; LinUCB, Thompson, and others) and **river** (online learning in Python) are all candidates for online adaptation. [not re-verified for 2026 maintenance] — [VW](https://github.com/VowpalWabbit/vowpal_wabbit); [mabwiser](https://github.com/fidelity/mabwiser); [river](https://github.com/online-ml/river)

### Inferences
- A single user produces roughly 10^3–10^5 events. That is too few to train a SASRec from scratch, but enough to fine-tune or condition a model pretrained on Yambda, ListenBrainz or MLHD+. It is also enough for a bandit or logistic re-ranker over pretrained embeddings.
- None of these Python libraries runs on iOS. A model must be exported (PyTorch → Core ML via coremltools, or → ONNX), or the online learner (LinUCB/Thompson) must be re-implemented in Swift. That is about 100 lines of linear algebra.

### Gaps
- No 2026 maintenance evidence was gathered for RecBole, Microsoft Recommenders, VW, mabwiser or river. VW's release cadence slowed after Microsoft's reorganisation (prior knowledge, unverified).
- No independent benchmarks compare these open models with industry production systems. Published comparisons are academic (e.g., gSASRec vs SASRec on ML-1M).

## Self-hosted and existing music recommendation features: how they work and what users think

### Takeaway
Self-hosted recommendation falls into three families. The first is **collaborative/metadata-based**: ListenBrainz (LB Radio, weekly recommendations) and Last.fm similar artists. The second is **audio-embedding "sonic similarity"**: Plex Sonic Analysis, and the open-source AudioMuse-AI, which now powers Navidrome's similar-song endpoints. The third is **simple genre and similar-artist mixing**: Jellyfin/Navidrome "Instant Mix". The audio-embedding approach is the most reused and the most praised in the self-hosted world.

### Cited Findings
- **LB Radio prompt language**: a prompt is weighted terms with an entity, a weight, a mode and options, for example `artist:(pretty lights):3:easy tag:(trip hop):2 artist:morcheeba:1:nosim`. Entities include artist, tag (AND by default, with a `::or` form), collection, playlist, user stats and recommended recordings. Mode is easy, medium or hard, where easy is familiar and hard is less familiar music. Artists can be given by MBID. "LB Radio Local" supports artist and tag elements only. The engine is implemented in troi. [verified 2026-11] — [troi LB Radio reference](https://troi.readthedocs.io/en/latest/lb_radio.html); [MetaBrainz forum](https://community.metabrainz.org/t/listenbrainz-radio/641544)
- **AudioMuse-AI (NeptuneHub)**: a self-hosted service that analyses the audio itself with Librosa and ONNX models, locally with no external APIs, and stores results in PostgreSQL. It supports Jellyfin and Navidrome through plugins, and from v3.0.0 one deployment can serve several servers at once (Navidrome, Jellyfin, LMS/Lyrion, Emby, Plex). It runs in Docker, Podman or Kubernetes, is CPU- and RAM-heavy, and is licensed AGPL. Navidrome's docs say its similar-song and related-artist endpoints can be served by AudioMuse-AI. [verified 2026-11] — [GitHub NeptuneHub/AudioMuse-AI](https://github.com/NeptuneHub/AudioMuse-AI); [Navidrome docs](https://navidrome.org/docs/usage/integration/audiomuse/); [dev.to intro](https://dev.to/neptunehub/audiomuse-ai-sonic-analysis-for-jellyfin-and-navidrome-5hd)
- **Plex Sonic Analysis / Plexamp**: every track, album and artist is placed in an N-dimensional "Musical Universe", and that space drives sonically-similar radio and DJ modes. It works only on local files, is not supported on ARM servers, and is slow (one user reported 4 days on a 2018 Mac mini). User sentiment: one user with about 10k albums called it accurate and good at picking tracks "in a small bandwidth"; another was more impressed by the transitions than by the similarity matching. [verified 2026-11] — [Plex blog Super Sonic](https://www.plex.tv/en-au/blog/super-sonic-get-closer-to-your-music-in-plexamp/); [Roon community thread](https://community.roonlabs.com/t/can-roon-analyse-sonic-similarity-like-plex-super-sonic/169372)
- Roon users explicitly ask for Plex-style sonic similarity. That suggests Roon Radio, which is metadata and collaborative based (Valence), does not offer sonic similarity. — [Roon community thread](https://community.roonlabs.com/t/can-roon-analyse-sonic-similarity-like-plex-super-sonic/169372)

### Inferences
- AudioMuse-AI is the closest open reference design for "sonic analysis → embedding → similarity → playlist". Its ONNX models could in principle run on device, although its pipeline is server-side Python.
- LB Radio's prompt language (entity:weight:mode) is a good, proven UX template for an LLM-to-query layer in a personal app.

### Gaps
- Not covered with sources this session: Navidrome/Jellyfin Instant Mix internals, beets plugins, Lidarr (a library manager rather than a recommender), Music Assistant, Strawberry, Last.fm and Apple Music Autoplay quality. No Reddit sentiment was retrieved.
- No quantitative quality comparisons between these tools were found.

## On-device deployment on iPhone

### Takeaway
Apple's Foundation Models framework (iOS 26+) gives a free, private, roughly 3B on-device LLM, but it has a hard **4,096-token context per session** shared by input and output. That suits parsing prompts like "chill French jazz for working" into structured filters through guided generation and tool calling. It does not suit reasoning over a large library. Vector search on device is well covered by USearch (Swift, 100M+ entries claimed) and sqlite-vec Swift wrappers.

### Cited Findings
- **Foundation Models context**: 4,096 tokens per `LanguageModelSession`, shared by input and output. The framework does not truncate silently, so overflow is the developer's job. Tool definitions and tool outputs consume context. Apple recommends short `@Guide` descriptions, at most 3–5 tools, and splitting work across sessions. [verified 2026-11] — [Apple TN3193](https://developer.apple.com/tutorials/data/documentation/technotes/tn3193-managing-the-on-device-foundation-model-s-context-window.md)
- Guided generation constrains tool arguments to the schema, but tool calling is non-deterministic, so arguments should be validated. — [Apple Dev Forums 833642](https://developer.apple.com/forums/thread/833642)
- A beta-era report on iOS 27 says tool-calling behaviour differs between iPhone 16 and iPhone 17 Pro Max, with some runs exceeding the context window. This is a single community report. — [Apple Dev Forums 843063](https://developer.apple.com/forums/thread/843063)
- A WWDC26 session describes a Private Cloud Compute route with a 32k-token window. — [WWDC26 session 241](https://developer.apple.com/videos/play/wwdc2026/241/?time=539)
- The model is about 3B parameters with 2-bit quantisation-aware training, per Apple's tech report. — [arXiv 2507.13575](https://arxiv.org/html/2507.13575v1); [WWDC25 session 286](https://developer.apple.com/videos/play/wwdc2025/286/)
- **USearch**: Swift package with index save and load, no GPU. The SwiftSemanticSearch demo runs on-device search, and the author claims it scales to 100M+ entries on an iPhone. [verified 2026-11] — [ashvardanian/SwiftSemanticSearch](https://github.com/ashvardanian/swiftsemanticsearch); [Apple forum 736543](https://developer.apple.com/forums/thread/736543)
- **sqlite-vec on iOS**: Swift wrappers include SQLiteVecKit (vector, BM25 and hybrid search on iOS and macOS) and SQLiteVec (`vec0` virtual table). — [SQLiteVecKit](https://swiftpackageindex.com/carlosypunto/SQLiteVecKit); [Get-Pally/SQLiteVec](https://github.com/Get-Pally/SQLiteVec)
- Other options: ObjectBox (commercial, HNSW) and the MediaPipe Semantic Retriever for iOS. — [ObjectBox](https://objectbox.io/category/mobile-database/swift/); [MediaPipe](https://developers.google.com/edge/mediapipe/solutions/retrieval/semantic_retriever/ios)
- Runtimes [not re-verified]: Core ML via coremltools (PyTorch export), [MLX Swift](https://github.com/ml-explore/mlx-swift) and [mlx-swift-examples](https://github.com/ml-explore/mlx-swift-examples) (runs Gemma, Qwen and Llama small LLMs), and [ONNX Runtime Mobile for iOS](https://onnxruntime.ai/docs/get-started/with-obj-c.html). Core ML "updatable models" allow on-device training of the last layers (nearest-neighbour or neural network) via `MLUpdateTask`. — [Apple docs: Personalizing a model with on-device updates](https://developer.apple.com/documentation/coreml/personalizing-a-model-with-on-device-updates)

### Inferences
- The scale is favourable. 100k tracks × 128-dimensional float16 embeddings is about 25 MB, so brute-force cosine search even without ANN takes milliseconds on an A-series chip. A V0 does not need ANN at all; sqlite-vec or USearch become useful at 1M+ tracks.
- A small SASRec (2 layers, 64–128 dims) exports easily to Core ML and is only a few MB. Per-user adaptation is simpler and cheaper with a Swift bandit or logistic re-ranker over frozen embeddings than with Create ML updatable models, which are limited to specific layer types.
- Use Foundation Models only for natural-language intent → structured query (a DSL in the style of LB Radio), to stay under 4k tokens.

### Gaps
- No measured battery or latency figures for on-device recommendation inference were found this session.
- MLX Swift, ONNX Runtime Mobile and Create ML updatable model status in iOS 26/27 was not re-verified.

## Bootstrapping a single user: transfer from population data plus personal exports

### Takeaway
Bootstrap with pretrained item embeddings (item2vec/word2vec on ListenBrainz or MPD co-occurrence, implicit ALS factors, or audio embeddings à la AudioMuse) and seed the user with their GDPR export. The Spotify Extended Streaming History is the richest export, with per-play `ms_played`, `reason_end`, `skipped` and `shuffle`, so it gives real skip and complete labels. Deezer's export is less documented.

### Cited Findings
- **Spotify Extended Streaming History**: includes `ms_played` (integer milliseconds), `reason_end` (e.g., "trackdone", "fwdbtn"), `skipped` (boolean), `shuffle` (boolean), plus timestamp, platform and track URI. It ships with a "Read Me First" file defining the fields. Some rows have null track metadata. `ms_played=0` usually means skipped (community answer). Delivery can take up to 30 days (Spotify support) [delivery time not re-verified]. — [Spotify Understanding your data](https://support.spotify.com/us/article/understanding-your-data/); [schema reference (scotty)](https://beta.pkg.go.dev/go.uploadedlobster.com/scotty/internal/backends/spotifyhistory); [Spotify community](https://community.spotify.com/t5/Other-Podcasts-Partners-etc/Extended-Streaming-History-missing-track-metadata/td-p/6269152); [freeyourmusic blog](https://freeyourmusic.com/blog/spotify-extended-streaming-history)
- **Deezer**: the privacy page lists listening data, search history, coarse IP location and user content as collected. A third-party guide says the export contains favourites, playlists and full listening history with timestamps and IPs, as JSON or CSV, requested by email with up to 30 days to deliver. A 2020 community anecdote says history was delivered as an Excel file. Official format documentation is missing. — [Deezer personal data](https://www.deezer.com/legal/personal-datas); [takeoutday guide](https://takeoutday.org/guides/how-to-export-deezer-data); [Deezer community idea 3802](https://en.deezercommunity.com/ideas/provide-user-listening-history-create-playlists-as-a-csv-file-google-sheets-excel-file-3802)
- **ListenBrainz** offers CC0 dumps keyed to MBIDs (see section 1). Users can import Spotify history into LB, so LB can also serve as a normaliser from Spotify URIs to MBIDs. — [LB dumps docs](https://listenbrainz.readthedocs.io/en/latest/users/listenbrainz-dumps.html)
- **Yambda** includes precomputed audio embeddings (about 7.7M tracks), but its IDs are anonymised. — [arXiv 2505.22238](https://arxiv.org/html/2505.22238v2)

### Inferences
- A suggested pipeline:
  1. Resolve the user's Spotify or Deezer history to MBIDs or ISRCs.
  2. Look up pretrained ALS or item2vec vectors trained on LB/MLHD+ for those tracks, with audio embeddings as a cold-start fallback.
  3. Build a user taste vector as a recency-weighted mean, with negative weight for `skipped`/`fwdbtn` events.
  4. On device, rank candidates by cosine similarity plus a Thompson or LinUCB re-ranker updated by live skip/complete feedback.
- V1: fine-tune or condition a gSASRec pretrained on Yambda-50M or LB sequences (if licences allow), export it to Core ML, and keep the bandit layer on top.
- Privacy: all personal history stays on device, and only the population-pretrained artefacts (embeddings, model) are downloaded.

### Gaps
- No public, ready-made pretrained item2vec or ALS embeddings for ListenBrainz or MPD were confirmed. They would likely need to be trained.
- The official Deezer export schema is unconfirmed. The Last.fm export path (API `user.getRecentTracks`, no skip data) was not verified this session.
