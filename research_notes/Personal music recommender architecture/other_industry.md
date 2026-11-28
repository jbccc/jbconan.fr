# Music and media recommendation science at industry players other than Spotify (2016–2026)

Note on provenance: items marked **[fetched]** were read this session, either on the primary page or as an abstract. Items marked **[prior-knowledge]** come from well-known primary papers that were not re-fetched this session. Their URLs are the primary sources, and their numbers should be spot-checked before anyone quotes them. Third-party summaries are flagged where they were used.

---

## Q1. Deezer: how Flow works, cold start, carousel bandits, moods, Track Mix, 2023–2026 papers

### Takeaway
Deezer has never published one end-to-end "Flow" paper. What it has published is a series of components:
- **Flow Moods (2022):** collaborative filtering (CF), audio-based mood classification and curator labels.
- **Semi-personalized cold start (2021):** cluster-level recommendations for new users.
- **Carousel contextual bandits (2020):** with a public dataset.
- **Track Mix (2023):** a Transformer that generates a mix from a seed track, trained on playlist sequences.
- **Session and repeat modelling (2023–2025):** repeat-aware session models grounded in cognitive psychology (ACT-R), namely PISA and REACTA.
- **Language-based recommendation (2024–2026):** a recent turn towards LLMs and text (Text2Playlist, JAM, LLM taste profiles, playlist captioning).

For a "Flow is boring" complaint, the most relevant pieces are the explicit repeat-versus-discovery modelling in PISA and REACTA and the seed-track mix generation in Track Mix.

### Cited Findings
**Flow Moods**
- *Flow Moods: Recommending Music by Moods on Deezer*, by Bontempelli, Chapus, Rigaud, Morlon, Lorant and Salha-Galvan, RecSys 2022 (industry track). **[fetched]** [arXiv 2207.11229](https://arxiv.org/abs/2207.11229) · [Deezer Research](https://research.deezer.com/publication/2022/07/01/recsys-gsalhagalvan.html)
  - It upgrades Flow, which previously ignored mood.
  - It combines collaborative filtering, audio content analysis and mood labels from professional curators to build mood-specific personalized streams.
  - Released in 2021, it has been used by millions of users daily.
- The six Flow moods are Chill, Focus, Melancholy, Motivation, Party and "You & Me." [Content-driven Music Recommendation survey, arXiv 2107.11803](https://arxiv.org/pdf/2107.11803)

**Track Mix (seed-track mix generation)**
- *Track Mix Generation on Music Streaming Services using Transformers*, by Bendada, Bontempelli, Morlon, Chapus, Cador, Bouabça and Salha-Galvan, RecSys 2023 (industry track). **[fetched abstract]** [arXiv 2307.03045](https://arxiv.org/abs/2307.03045)
  - Released on Deezer in 2022, it generates "mix" playlists from an initial track.
  - The model is a Transformer trained on millions of track sequences taken from user playlists.
  - The paper compares the approach with a traditional CF approach and discusses its advantages, drawbacks and technical challenges.
  - It serves millions of users daily.
  - The abstract gives no quantitative online lift.

**Automatic playlist continuation**
- *A Scalable Framework for Automatic Playlist Continuation on Music Streaming Services*, by Bendada, Salha-Galvan, Bouabça and Cazenave, SIGIR 2023. [Deezer Research](https://research.deezer.com/publication/2023/06/02/sigir-bendada.html)
- *On the Consistency of Average Embeddings for Item Recommendation*, RecSys 2023. [Deezer Research](https://research.deezer.com/publication/2023/08/28/recsys-bendada.html)
- **[prior-knowledge]** Both papers concern representing a playlist or user by averaging item embeddings, which is the mechanism behind fast, scalable seed-based continuation.

**User cold start**
- *A Semi-Personalized System for User Cold Start Recommendation on Music Streaming Apps*, by Briand, Salha-Galvan, Bendada, Morlon and Tran, KDD 2021 (Applied Data Science track). **[prior-knowledge]** [arXiv 2106.03819](https://arxiv.org/abs/2106.03819)
  - Warm users' CF embeddings are clustered into segments.
  - For a new user, a neural network predicts an embedding (and hence a segment) from onboarding and registration signals plus early interactions.
  - The new user gets that segment's precomputed recommendations, with personalization refined as data arrives.
  - The system is deployed on Deezer.

**New releases**
- *Let's Get It Started: Fostering the Discoverability of New Releases on Deezer*, by Briand et al., ECIR 2024. [Deezer Research](https://research.deezer.com/publication/2024/03/28/ecir-lbriand.html) (item cold start and new releases).

**Carousel bandits**
- *Carousel Personalization in Music Streaming Apps with Contextual Bandits*, by Bendada, Salha and Bontempelli, RecSys 2020, Best Short Paper candidate. **[fetched abstract]** [arXiv 2009.06546](https://arxiv.org/abs/2009.06546)
  - It models the carousel as a contextual multi-armed bandit with multiple plays, cascade-based updates and delayed batch feedback.
  - It is evaluated on large-scale playlist recommendation.
  - Deezer released the industrial data and an open-source simulation environment.
  - **[prior-knowledge, verify]** The repo ([github.com/deezer/carousel_bandits](https://github.com/deezer/carousel_bandits)) releases about 974,960 users and 862 playlists.
  - **[prior-knowledge, verify]** The policies compared are ε-greedy, Explore-then-Commit, KL-UCB and Thompson sampling, in semi-personalized (user-cluster) and personalized variants.
  - **[prior-knowledge, verify]** The cascade assumption is that only the first few visible slots count as "seen" unless the user swipes. Semi-personalized Thompson sampling with cascade updates performed strongly.

**Session, repeat and memory modelling (most relevant to "repetitive")**
- *Attention Mixtures for Time-Aware Sequential Recommendation*, SIGIR 2023. [Deezer Research](https://research.deezer.com/publication/2023/06/01/sigir-tran.html)
- *Transformers Meet ACT-R: Repeat-Aware and Sequential Listening Session Recommendation* (PISA), by Tran, Salha-Galvan, Sguerra and Hennequin, RecSys 2024. [arXiv 2408.16578](https://arxiv.org/pdf/2408.16578)
  - **[prior-knowledge]** A Transformer session model guided by ACT-R memory dynamics (frequency and recency of past exposures). It explicitly models when a user repeats a track versus explores.
- *"Beyond the past": Leveraging Audio and Human Memory for Sequential Music Recommendation* (REACTA), by Tran, Sguerra, Meseguer-Brocal, Briand and Moussallam, RecSys 2025. **[fetched snippet]** [arXiv 2507.17356](https://arxiv.org/abs/2507.17356)
  - It addresses the weakness of memory-based models at recommending tracks the user has never heard.
  - It blends audio embeddings with ACT-R memory modelling.
- *Ex2Vec: Characterizing Users and Items from the Mere Exposure Effect*, RecSys 2023. [Deezer Research](https://research.deezer.com/publication/2023/08/27/recsys-sguerra.html)
- *Discovery Dynamics: Leveraging Repeated Exposure…*, RecSys 2022. [Deezer Research](https://research.deezer.com/publication/2022/07/01/recsys-bmassonisguerra.html)
- **[prior-knowledge]** Both papers model the inverted-U "mere exposure" curve, in which liking rises and then falls with repetition. This is directly relevant to fatigue in Flow.
- *Uncertainty in Repeated Implicit Feedback as a Measure of Reliability*, UMAP 2025. [Deezer Research](https://research.deezer.com/publication/2025/06/16/umap-sguerra.html)

**Discovery, context and diversity**
- *Familiarizing with Music: Discovery Patterns for Different Music Discovery Needs*, UMAP 2025. [Deezer Research](https://research.deezer.com/publication/2025/06/16/umap-moscati.html)
- *Modeling Musical Genre Trajectories through Pathlet Learning*, EXUM 2025. [Deezer Research](https://research.deezer.com/publication/2025/06/16/umap-marey.html)
- *Modeling Activity-Driven Music Listening with PACE*, CHIIR 2024. [Deezer Research](https://research.deezer.com/publication/2024/03/10/CHIIR-marey.html) (context and activity).
- *Do Recommender Systems Promote Local Music?*, RecSys 2024. [arXiv 2408.16430](https://arxiv.org/pdf/2408.16430)
- *Understanding Individual and Collective Diversity…*, CHR 2023. [Deezer Research](https://research.deezer.com/publication/2023/12/07/CHR-lee.html)
- *Of Spiky SVDs and Music Recommendation*, RecSys 2023. [Deezer Research](https://research.deezer.com/publication/2023/08/26/recsys-afchar.html)

**LLM and natural-language turn (2024–2026)**
- *Text2Playlist: Generating Personalized Playlists from Text on Deezer*, ECIR 2025. [Deezer Research](https://research.deezer.com/publication/2025/04/10/ecir-mdelcluze.html)
- *Just Ask for Music (JAM): Multimodal and Personalized Natural Language Music Recommendation*, RecSys 2025. [arXiv 2507.15826](https://arxiv.org/pdf/2507.15826)
- *Biases in LLM-Generated Musical Taste Profiles for Recommendation*, RecSys 2025. [Deezer Research](https://research.deezer.com/publication/2025/09/07/recsys-sguerra.html)
- *Harnessing High-Level Song Descriptors towards Natural Language-Based Music Recommendation*, NLP4MusA 2024. [Deezer Research](https://research.deezer.com/publication/2024/11/15/NLP4MusA-eepure.html)
- *Beyond Musical Descriptors: Extracting Preference-Bearing Intent in Music Queries*, NLP4MusA 2026. [Deezer Research](https://research.deezer.com/publication/2026/03/27/nlp4musa-mbaranes.html)
- *Music Playlist Captioning at Scale with Large Language Models*, ECML-PKDD 2026. [Deezer Research](https://research.deezer.com/publication/2026/06/21/ECML-PKDD-mdelcluze.html)
- All of the above were taken from the Deezer Research publications list. [research.deezer.com](https://research.deezer.com/)

### Inferences
- Flow appears to be a candidate mix of familiar (heavy-rotation) tracks and CF-similar tracks, filtered or conditioned by mood. Deezer's own research agenda on repeated exposure and the "beyond the past" problem suggests it sees over-weighting of familiar, memory-predicted tracks as a known failure mode. That matches the user's complaint, but it is an inference, not a published diagnosis of Flow.
- Track Mix is the closest published analogue to a "flow from a seed track" feature: a Transformer trained to continue playlist-like sequences.

### Gaps
- There is no public paper on the full Flow ranking pipeline: candidate sources, the familiar/new ratio, or the objective. These remain unknown.
- Track Mix's architecture specifics (layers, loss, sampling or temperature) and online numbers were not read in full this session.
- The meta-learning cold-start work named in the question was not located. The KDD 2021 paper is clustering plus a supervised mapping, not meta-learning in the strict sense.
- No Deezer lyrics-based recommendation paper was found for 2022–2026 on the publications page.

---

## Q2. YouTube, YouTube Music and Google: two-stage deep models, RL, multitask ranking, semantic-ID generative retrieval, LLMs

### Takeaway
YouTube's line of work runs from:
- two-tower and softmax candidate generation plus a watch-time-weighted ranker (2016);
- to off-policy REINFORCE over candidate generation and slate RL (2019);
- to MMoE multi-objective ranking (2019);
- to semantic-ID generative retrieval (TIGER 2023, then PLUM 2025, which builds on a pre-trained LLM);
- and to LLM-driven exploration and novelty (2024–2026).

YouTube Music specifically distils from the 100x larger YouTube ranker, and since 2026 it has shipped Gemini-generated "discovery profiles" with rationales on the "Your Daily Discover" shelf.

### Cited Findings
**Deep candidate generation and ranking (2016)**
- *Deep Neural Networks for YouTube Recommendations*, by Covington, Adams and Sargin, RecSys 2016. **[prior-knowledge]** [Google Research](https://research.google/pubs/deep-neural-networks-for-youtube-recommendations/)
  - **Candidate generation** is extreme multiclass classification over millions of videos with sampled softmax, served by approximate nearest-neighbour search. Its inputs are:
    - an average of watched-video embeddings;
    - search-token embeddings;
    - geography, age and gender;
    - an "example age" feature to model freshness.
  - **Ranking** is a deeper network with hundreds of features. It is trained with weighted logistic regression, where positives are weighted by watch time, so the odds approximate expected watch time.
  - Training predicts the next or held-out watch rather than a random masked one, to avoid leaking the future.

**Off-policy REINFORCE (2019)**
- *Top-K Off-Policy Correction for a REINFORCE Recommender System*, by Chen, Beutel, Covington, Jain, Belletti and Chi, WSDM 2019. **[prior-knowledge]** [arXiv 1812.02353](https://arxiv.org/abs/1812.02353)
  - The candidate generator is a softmax policy over a corpus of millions, with an RNN user state, trained with REINFORCE.
  - Importance weighting corrects for the logged behaviour policy, which is itself estimated by a separate head.
  - A top-K correction handles recommending K items at once.
  - Variance is controlled with weight capping, normalized importance sampling and TRPO-style constraints.
  - It was deployed on YouTube with reported gains in viewing time. The exact percentage was not re-verified this session.

**Slate RL (2019)**
- *SlateQ: A Tractable Decomposition for Reinforcement Learning with Recommendation Sets*, by Ie et al., IJCAI 2019. **[prior-knowledge]** [arXiv 1905.12767](https://arxiv.org/abs/1905.12767)
  - It assumes the user picks at most one item and that reward and transition depend only on the chosen item.
  - Under those assumptions, the slate's long-term value decomposes into item-level Q-values weighted by a user choice model, which makes the problem tractable.
  - It was tested live on YouTube.
  - The companion simulator is RecSim. [github.com/google-research/recsim](https://github.com/google-research/recsim)

**Multitask ranking (2019)**
- *Recommending What Video to Watch Next: A Multitask Ranking System*, by Zhao et al., RecSys 2019. **[prior-knowledge]** [ACM DL](https://dl.acm.org/doi/10.1145/3298689.3346997)
  - It uses Multi-gate Mixture-of-Experts (MMoE) across engagement objectives (clicks, watch time) and satisfaction objectives (likes, ratings, dismissals).
  - A shallow "position or selection-bias" tower is added during training and dropped at serving.
  - Final scores are a weighted combination of task predictions.

**Semantic-ID generative retrieval (TIGER, 2023)**
- *Recommender Systems with Generative Retrieval* (TIGER), by Rajput et al., NeurIPS 2023. **[prior-knowledge]** [arXiv 2305.05065](https://arxiv.org/abs/2305.05065)
  - Item content embeddings (Sentence-T5) are quantized with an RQ-VAE into hierarchical "Semantic IDs": a tuple of codewords, plus an extra token to break collisions.
  - A T5-style encoder-decoder autoregressively generates the next item's Semantic ID from the history's Semantic IDs.
  - It beat SASRec and similar baselines on Amazon review datasets and enables cold-start item generalization.

**PLUM (2025)**
- *PLUM: Adapting Pre-trained Language Models for Industrial-scale Generative Recommendations*, by He, Heldt, Hong, …, Chi, Goodrow, …, Yi et al. (23 authors, Google/YouTube), arXiv October 2025. **[fetched abstract]** [arXiv 2510.07784](https://arxiv.org/abs/2510.07784)
  - The pipeline has three stages:
    1. Semantic ID tokenization;
    2. continued pre-training of an LLM on domain data;
    3. fine-tuning for generative retrieval, which generates item Semantic IDs from user context.
  - It reports "substantial improvements for retrieval" over a heavily optimized production model that uses large embedding tables.
  - It includes a scaling study and deployment to YouTube.
  - A third-party review says PLUM introduces "SID-v2", improving Semantic ID uniqueness and Recall@10, and lists ranking as future work. **[secondary]** [Moonlight review](https://www.themoonlight.io/en/review/plum-adapting-pre-trained-language-models-for-industrial-scale-generative-recommendations)

**LLM-driven exploration (2024–2025)**
- *LLMs for User Interest Exploration in Large-scale Recommendation Systems*, Google DeepMind and Google, arXiv May 2024. **[fetched snippet]** [arXiv 2405.16363](https://arxiv.org/abs/2405.16363)
  - It is a hybrid hierarchical design. Interest clusters are described in language, and a fine-tuned LLM generates the next *novel* interest, constrained to those predefined clusters.
  - A classic recommender then retrieves items within that cluster.
  - Live experiments on a platform with billions of users showed significant increases in novel-interest exploration and in overall enjoyment.
- *User Feedback Alignment for LLM-powered Exploration in Large-scale Recommendation Systems*, arXiv April 2025 (YouTube affiliation). **[fetched snippet]** [arXiv 2504.05522](https://arxiv.org/abs/2504.05522)
  - It decouples novelty from user alignment by training separate LLMs for each.
  - It reports gains in watch activity, active users and exploration diversity.

**YouTube Music-specific work**
- *Zero-shot Cross-domain Knowledge Distillation: A Case study on YouTube Music*, by Ranganathan, Khani, Andrews, Lo, Wei, Varady, Klingenhoefer, Steele, Cunha, Nath and Song, arXiv March 2026. **[fetched abstract]** [arXiv 2603.28994](https://arxiv.org/abs/2603.28994)
  - Multi-task ranking knowledge is distilled from YouTube, which has 100x the traffic, into two ranking models on the much lower-traffic music app.
  - It reports positive offline and live results, but the abstract gives no numbers.
  - One search snippet suggested a RecSys venue, but the arXiv page lists none. This is unconfirmed.
- *Explainable Recommendations at Scale: LLM Rationales for YouTube Music Artist Discovery*, by Liu, Song, Ranganathan, Chen, Feng, Steenburgh, Klingenhoefer, Lasche, Varady and Steele (Google), arXiv September 2026. **[fetched]** [arXiv 2609.23877](https://arxiv.org/html/2609.23877v1)
  - **Offline:** Gemini reads the user's full listening history, clusters it into taste clusters, nominates undiscovered artists and writes a rationale for each. This runs on demand on off-peak or preemptible compute.
  - **Quality judge:** an LLM-as-judge (Gemini 3.1 Pro) scores cluster cohesion and candidate fit from 1 to 5. Prompt tuning raised the pass rate from 64.8% to 74.4%.
  - **Grounding:** every candidate must map to a knowledge-graph entity, which removes hallucinations. A familiarity filter removes already-consumed artists.
  - **Serving:** cached profiles add a candidate source alongside CF retrieval and attach rationales on the "Your Daily Discover" shelf.
  - **Two-week A/B results:**
    - shelf engagement +22.43% (95% CI 16.93–27.93%);
    - discovery retention +8.07% (95% CI 0.90–15.24%);
    - +0.3% mean latency.
  - A holdback found that the rationales drove most of the gain. The new nominator alone was engagement-neutral.

### Inferences
- The progression points to a clear pattern: a cheap, wide retrieval stage (two-tower, softmax or generative Semantic IDs), then multi-objective ranking (MMoE) with separate engagement and satisfaction heads, plus RL or bandit-style correction for long-term value and exploration.
- YouTube is now using LLMs mainly as an *exploration and novelty proposer* constrained to a known space (interest clusters, KG entities), not as the ranker. That is a cheap, transferable pattern for a personal engine: an LLM proposes "adjacent but new" artists or interests offline, and a conventional scorer serves them.

### Gaps
- No YouTube Music paper on radio or "Up Next" from a seed song (the YouTube Music analogue of Flow or Track Mix) was found.
- Exact online lift numbers for REINFORCE, SlateQ and PLUM were not verified this session.

---

## Q3. Meta: HSTU and generative recommenders

### Takeaway
HSTU reframes recommendation as sequential transduction over a user's interleaved stream of items and actions. It unifies retrieval and ranking in one generative model. It shows power-law scaling of quality with compute up to about 1.5 trillion parameters, with a 12.4% online gain at Meta. Apache-2.0 code is available.

### Cited Findings
**The paper**
- *Actions Speak Louder than Words: Trillion-Parameter Sequential Transducers for Generative Recommendations*, by Zhai et al. (Meta), ICML 2024. **[fetched snippet]** [arXiv 2402.17152](https://arxiv.org/abs/2402.17152) · [PMLR](https://proceedings.mlr.press/v235/zhai24a.html)
  - It outperforms baselines by up to 65.8% NDCG on synthetic and public datasets.
  - It is 5.3x to 15.2x faster than FlashAttention2-based Transformers at sequence length 8192.
  - A 1.5-trillion-parameter generative recommender improves online A/B metrics by 12.4% and is deployed on multiple surfaces.
  - Quality scales as a power law of training compute across three orders of magnitude.
  - M-FALCON inference serves models 285x more complex with a 1.5x to 2.99x speedup, within the same budget as a traditional deep learning recommendation model (DLRM).
- **[prior-knowledge]** Architecture details:
  - Attention is pointwise and aggregated (SiLU-gated, with no softmax normalization), so the intensity of a user's preference is preserved.
  - It uses relative position and time biases.
  - Categorical features are folded into the action sequence rather than kept as hundreds of dense features.
  - It trains with stochastic sequence length for efficiency.
  - Ranking is done by predicting the action token that follows an item token.

**Open-source code**
- The repository is [github.com/meta-recsys/generative-recommenders](https://github.com/meta-recsys/generative-recommenders), Apache-2.0. **[fetched]**
  - It includes HSTU and M-FALCON, Triton, CUDA (FlashAttention-3 on H100) and AMD kernels, FP8, and a DLRM-v3 and "HSTU Ultra" stack.
  - Datasets: ML-1M, ML-20M, Amazon Books, synthetic ML-3B and KuaiRand-1K.
  - Reported results against SASRec:

| Dataset | Metric | SASRec | HSTU-large | Gain |
|---|---|---|---|---|
| ML-1M | HR@10 | 0.2853 | 0.3294 | +15.5% |
| ML-20M | HR@10 | 0.2889 | 0.3556 | +23.1% |
| Amazon Books | HR@10 | 0.0306 | 0.0478 | +56.7% |
| Amazon Books | NDCG@10 | 0.0164 | 0.0262 | +60.7% |

  - It is tested with CUDA 12.4 and Python 3.10. A GPU with 24 GB or more suffices for public datasets.

### Inferences
- For a single heavy listener, trillion-parameter scaling is irrelevant. The transferable ideas are:
  - treating the listening log as a token stream of (track, action), where the action is play, skip, like or repeat, with timestamps;
  - using a single autoregressive model that can both propose and score candidates;
  - sampling from that model with temperature, which gives stochasticity naturally.
- An HSTU or SASRec-style model is trainable on one person's history plus public data. That last point is speculation and was not tested.

### Gaps
- No Meta music-specific deployment was found. Meta's surfaces are feeds and reels.

---

## Q4. Pandora and SiriusXM: Music Genome Project, thumbs and stations

### Takeaway
Pandora's distinctive asset is expert-annotated content: trained musicologists score songs on up to about 450 attributes. Stations are seeded by an artist or song and steered by thumbs feedback, combined with collaborative filtering and other methods. Pandora has published little academic work on its modern station engine.

### Cited Findings
- **Attributes:** musicology-trained staff tag songs with up to 450 traits. These cover lyrical emotion, instruments (and whether synthesized or acoustic), vocal nasality, sound effects, and range of notes and vocals, plus sub-genre and liner-note metadata. [IEEE Spectrum, 2017](https://spectrum.ieee.org/how-machine-learning-is-reinventing-the-way-we-discover-music)
- **Thumbs:** a thumbs-down skips the song and makes that track or similar ones unlikely to recur. Stations play similar artists and influences; for example, an Adele station also plays artists who influenced her. [IEEE Spectrum, 2017](https://spectrum.ieee.org/how-machine-learning-is-reinventing-the-way-we-discover-music)
- **Scale:** Pandora's own blog says about 2.2 million songs have been analysed over 20 years. Older sources cite 400–450 attributes rated on 1–5 scales, plus quantitative measures such as BPM. [Pandora Community blog](https://community.pandora.com/t5/Community-Blog/What-is-the-Music-Genome-Project/ba-p/116426) · [Pandora policy blog](https://policy.pandora.com/love-your-spotify-apple-music-recommendations-thank-a-pandora-music-analyst)
- **Hybrid engine:** a former engineering presentation (Eric Bieschke) describes combining many recommendation techniques, with genome content-based analysis as one component alongside collaborative filtering. [SlideShare](https://www.slideshare.net/slideshow/eric-bieschke-slides/28431664)
- Caveat: most of these sources are marketing material or 2006–2017 articles. Current figures may differ.

### Inferences
- Pandora's station model is the classic "seed plus content similarity plus feedback-weighted attributes" radio. For a personal engine, a seed track's attribute vector (now derivable from audio embeddings or tags rather than human analysts) with thumbs re-weighting is a well-tested design for flow.

### Gaps
- Claims about an ensemble of many algorithms and about bandits at Pandora were not verified with primary sources this session. Pandora's academic publications 2016–2026 (for example, RecSys papers by Pandora or SiriusXM staff) were not located.

---

## Q5. Apple Music, Amazon Music, SoundCloud and Napster

### Takeaway
Published recommendation science from these companies is sparse.

### Cited Findings
- **Amazon Music:** Lichtenberg et al. (2024) proposed "multinomial blending" for recommending across content types (music and podcasts). This comes from a survey's citation, and the paper title and venue are unverified. [Survey, arXiv 2509.06002](https://arxiv.org/html/2509.06002v1)
- A reference fragment mentions *"Early Test of MEAD at Amazon Music and Universal Music Group…"* (about 2025). It is unverified. [Same search, ACM/Unpaywall entry](https://unpaywall.org/10.1145/3640457.3687097)
- **Apple Music:** no RecSys 2024–2025 paper was found in the searches. [Search results context: MuRS workshop](https://dl.acm.org/doi/10.1145/3705328.3748000)

### Gaps
- Apple ML Research (machinelearning.apple.com) was not searched in depth. No Apple Music recommendation paper was confirmed.
- No SoundCloud or Napster recommendation papers were located in this session's budget.

---

## Q6. ByteDance/TikTok, Tencent Music and NetEase Cloud Music: real-time and sequential models

### Takeaway
ByteDance's key published idea is real-time online training: Monolith, with collisionless, expiring embeddings, so the model tracks drifting interest within minutes. NetEase Cloud Music publishes multimodal sequential audio recommendation across songs, podcasts and playlists. No Tencent Music (QQ Music) industry paper was found.

### Cited Findings
- *Monolith: Real Time Recommendation System With Collisionless Embedding Table*, by Liu et al. (ByteDance), arXiv September 2022, ORSUM@RecSys 2022. [arXiv 2209.07663](https://arxiv.org/abs/2209.07663)
  - It uses a collisionless hash embedding table with dynamic feature eviction, expirable embeddings and frequency filtering.
  - A training–serving loop feeds user feedback back into the model in near real time to counter concept drift.
  - Target uses are short-video ranking and ads. It is integrated into BytePlus Recommend.
  - **[prior-knowledge]** The code was later released at github.com/bytedance/monolith. This was not verified this session.
- **NetEase Cloud Music:** *Multi-Modal Causal Disentanglement for Multi-Domain Sequential Audio Recommendation* (CAMAR), arXiv 2026. [arXiv 2611.33628](https://arxiv.org/pdf/2611.33628)
  - It has NetEase co-authors.
  - Online A/B results: +1.0% play duration for songs, +1.6% for podcasts and +3.0% like rate for playlists.
  - The venue was not confirmed.

### Inferences
- Monolith's lesson for a one-user engine is that per-session, real-time updates matter more than model size. Skips and likes should update the scoring state immediately, through online updates or bandit posterior updates.

### Gaps
- No Tencent Music or QQ Music industry paper was found in this session. The Tenrec dataset (Tencent, 2022) exists but is not music. A targeted search is still needed.
- Other notable TikTok and Kuaishou generative models (for example, Kuaishou's OneRec) were outside this session's verified scope.

---

## Q7. What is common across leaders

### Takeaway
Every documented large system uses a funnel: several cheap candidate sources, then a multi-objective learned ranker, then re-ranking for diversity, freshness and business rules. Explore/exploit is handled with bandits (Deezer carousels), off-policy RL (YouTube REINFORCE and SlateQ) or, increasingly, LLM-proposed novelty constrained to a grounded space (YouTube 2024–2026).

### Cited Findings
- **Funnel:** candidate generation, then ranking. [Covington 2016](https://research.google/pubs/deep-neural-networks-for-youtube-recommendations/)
- **Multi-objective ranking** with engagement and satisfaction heads. [Zhao 2019](https://dl.acm.org/doi/10.1145/3298689.3346997)
- **Exploration:**
  - bandits with cascade feedback [Bendada 2020](https://arxiv.org/abs/2009.06546);
  - off-policy RL [Chen 2019](https://arxiv.org/abs/1812.02353);
  - slate RL [Ie 2019](https://arxiv.org/abs/1905.12767);
  - LLM novelty [arXiv 2405.16363](https://arxiv.org/abs/2405.16363) and [arXiv 2609.23877](https://arxiv.org/html/2609.23877v1).
- **Generative unification** of retrieval and ranking: [HSTU](https://arxiv.org/abs/2402.17152), [TIGER](https://arxiv.org/abs/2305.05065), [PLUM](https://arxiv.org/abs/2510.07784).
- **Context and mood:**
  - Flow Moods (audio mood classifiers, curators and CF) [arXiv 2207.11229](https://arxiv.org/abs/2207.11229);
  - activity-driven listening (PACE) [Deezer](https://research.deezer.com/publication/2024/03/10/CHIIR-marey.html).
- **Music-specific repetition and familiarity modelling** (ACT-R and mere exposure): [PISA](https://arxiv.org/pdf/2408.16578), [REACTA](https://arxiv.org/abs/2507.17356), [Ex2Vec](https://research.deezer.com/publication/2023/08/27/recsys-sguerra.html).

### Inferences (design implications for a personal "what now" engine; speculative)
- **Candidate sources:**
  - seed-track neighbours (audio embeddings and playlist co-occurrence, Track Mix-style);
  - the user's familiar catalogue, weighted by an ACT-R recency/frequency activation;
  - an "adjacent novelty" source (LLM-nominated artists grounded to a catalogue, as in YouTube Music).
- **Score** with explicit separate heads for "likely to enjoy" and "novelty" (decoupled, as in arXiv 2504.05522).
- **Re-rank** for transitions (flow) and diversity.
- **Sample stochastically** with Thompson sampling or temperature over scores.
- **Update in real time** on skips and likes (Monolith-style).
- **Penalize over-exposure** using the inverted-U exposure curve (Ex2Vec) to fight repetitiveness.

### Gaps
- No company has published a quantified, music-specific optimal familiar/novel ratio for radio-style streams.
