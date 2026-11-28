# Spotify's published music recommendation science and engineering (2018–2026)

Scope note: Research cut-off is 2026-11-28. Sources were read in full where possible: the Anderson et al. WWW'20 PDF, the CoSeRNN (RecSys'20) and WSDM'21 diversity papers via Christian Hansen's PhD thesis PDF, and the Calibrated Contextual Bandits HTML paper. Others are arXiv abstracts, Spotify research or newsroom pages, and talk summaries. Anything marked "(memory, unverified)" is the researcher's prior knowledge and was **not** confirmed by a source in this session.

## 1. Home: BaRT, contextual bandits, explore/exploit and calibration

### Takeaway
Spotify Home has used contextual bandits since at least 2018. The first system was BaRT, which ranks cards within shelves and then ranks shelves. The newest published work (Sept 2025) is a production contextual bandit that chooses each user's content-type mix per context. It uses a small MLP reward model, ε-greedy exploration at ε = 1.5% sampled *near* the user's interests, and greedy slate construction under a relevance-minus-KL-calibration objective. Against history-based calibration it beat the baseline by +36.6% on podcast impression-to-stream and +3.93% on overall impression-to-stream.

### Cited Findings
- **BaRT** ("Explore, Exploit, and Explain: Personalizing Explainable Recommendations with Bandits"):
  - Authors: McInerney, Lacker, Hansen, Higley, Bouchard, Gruson, Mehrotra. RecSys 2018, pp. 31–39, DOI 10.1145/3240323.3240354.
  - It is a contextual-bandit framework for recommendations *with explanations*. Its core argument is that collaborative filtering has two modes (exploit or ignore an item), while bandits add a third: explore.
  - Tests on logged data and on live production traffic showed a "significant improvement in user engagement". — [BaRT PDF](https://static1.squarespace.com/static/5ae0d0b48ab7227d232c2bea/t/5ba85dac7817f764cdda68f4/1537760712983/bart_recsys.pdf); [bibsonomy](https://bibsonomy.org/bibtex/28398b26af8d86e48cb457e0931a8c1f7/brusilovsky)
- Secondary Spotify talks describe Home as using BaRT to rank playlist cards within each shelf and then to rank the shelves. — [Semerci, "Homepage personalization at Spotify" slides](https://de.slideshare.net/OguzSemerci/homepage-personalization-at-spotify); [Lalmas slides](https://www.slideshare.net/mounialalmas/recommending-and-searching-spotify)
- Spotify holds patents titled "Personalizing explainable recommendations with bandits" (US11301513B2, US11977577B2). — [Google Patents](https://patents.google.com/patent/US11977577)
- **Calibrated Recommendations with Contextual Bandits** (Feijer et al., Spotify with Uber and NYU co-authors). arXiv 2509.05460, 5 Sep 2025, presented at the RecSys 2025 CONSEQUENCES workshop. — [arXiv HTML](https://arxiv.org/html/2509.05460v1); [Spotify RecSys 2025 overview](https://research.atspotify.com/2025/9/beyond-the-next-track-spotify-research-at-recsys-2025)
  - **Problem:** Home mixes music, podcasts and audiobooks, and the logged data is heavily skewed toward music. Classic calibration (Steck) matches a user's historical content mix over a fixed window.
  - **Action:** A content-type distribution p chosen from a discrete set. The slate is then built greedily to maximise (1−λ)·relevance − λ·KL(calibration), because exact optimisation is NP-hard.
  - **Reward:** Binary. It is 1 if the user streams from any shelf in the slate.
  - **Model:** An MLP with layers of 256 and 64 units, ReLU, dropout 0.1 and BCE loss.
  - **Features:**
    - user demographics
    - past consumption by content type over several windows
    - content representations
    - device type
    - country, as a learned embedding
    - time of day and day of week, encoded with sine and cosine
  - **Exploration:**
    - ε-greedy with ε = 1.5%.
    - The exploration distribution is a truncated Gaussian centred on the user's target mix. It beat uniform exploration because exploring near the user's interests yields more positive samples.
    - No Thompson sampling. UCB is listed as future work.
  - **Offline off-policy evaluation:**
    - Method: IPS with capped ratios, 2 weeks of training data and 1 week of evaluation.
    - Podcast precision@1: +35% vs SC-7d, +25.6% vs SC-90d, +16.6% vs multinomial blending.
    - Overall accuracy: +10.2%, +7.2% and +2.8% against the same baselines.
    - Music performance was neutral.
  - **Online A/B test vs SC-90d:**
    - +36.6% podcast impression-to-stream (i2s)
    - +3.93% overall i2s
    - +1.28% consumption
    - +1.54% activity
    - Deployed as of March 2025.
  - Contradiction to note: one search summary called it a "90-day A/B test". The paper's HTML gives no test duration; "90-day" refers to the baseline's history window. — [arXiv HTML](https://arxiv.org/html/2509.05460v1)

### Inferences
- The design lessons transfer directly to a single-user engine:
  - Explore with a small ε.
  - Sample exploration candidates from a distribution centred on current taste, not uniformly.
  - Treat "what mix of modes or genres" as the action, then fill the slate greedily under a relevance-vs-calibration trade-off.
- Spotify encodes time cyclically (sin/cos). This is a cheap, proven context encoding.

### Gaps
- Exact BaRT model details (the per-arm reward model, Thompson vs ε-greedy, and how explanation strings act as the context of the action) were not extracted from the full PDF in this session. The researcher recalls epsilon-greedy with logistic-regression or factorisation-machine reward models (memory, unverified).
- No published numbers for current shelf-ranking models on Home after BaRT were found.

## 2. Sequential and session models, familiarity vs novelty, skips

### Takeaway
CoSeRNN (RecSys 2020) shows three things:
- Session-level context (time of day, day of week, device) and the most recent session predict what a user streams far better than a static average taste vector.
- Tracks far from a user's average taste get skipped more.
- A long-term vector plus a context- and sequence-dependent *offset* beats the state of the art by more than 10% on ranking metrics, with the biggest gains in rare contexts.

Separately, Spotify's own A/B tests show:
- Relevance-based ranking wins in the short term, especially for specialists.
- Satisfaction-optimised rankers are biased toward popular tracks and tracks close to the user's history.
- Diversity has to be explicitly encoded, best via RL reward shaping.

### Cited Findings
- **CoSeRNN: "Contextual and Sequential User Embeddings for Large-Scale Music Recommendation"** (Casper Hansen, Christian Hansen, Lucas Maystre, Rishabh Mehrotra, Brian Brost, Federico Tomasi, Mounia Lalmas). RecSys 2020, pp. 53–62, DOI 10.1145/3383313.3412248. Code: github.com/spotify-research/cosernn. — [Hansen PhD thesis containing the paper](https://arxiv.org/pdf/2109.06736)
  - **Data:**
    - 200,000 premium users over two months, ending 31 May 2019.
    - A session is the set of tracks separated from the next by at least 20 minutes of inactivity.
    - The average user has 220 sessions in the period. The average session has 10 tracks.
    - Only the first 10 tracks of a session are modelled. — [thesis](https://arxiv.org/pdf/2109.06736)
  - **Context:**
    - Day of week and time of day (morning, afternoon, and so on).
    - Device: mobile, desktop, and others.
    - 88.3% of sessions are on mobile and 8.6% on desktop.
    - Only 76.5% of users ever have a night session. — [thesis](https://arxiv.org/pdf/2109.06736)
  - **Findings before modelling:**
    - A user's sessions in the same context are more similar to each other than to sessions in other contexts.
    - The more a session deviates from the user's average preference, the higher its skip rate. User-session cosine similarity is negatively correlated with skip rate. — [thesis](https://arxiv.org/pdf/2109.06736)
  - **Architecture:**
    - Inputs: a pre-trained 40-dimensional track embedding space, in which tracks are close if they are likely to be listened to in succession.
    - Each session is represented by three unit-norm embeddings: all tracks, played only, and skipped only.
    - Two LSTM pathways, one for play behaviour and one for skip behaviour, take the current context and features of the last session (number of tracks, time since last session, stream source).
    - The output is a session-level preference vector: a long-term, context-independent vector fused with a sequence- and context-dependent offset.
    - It is trained to maximise cosine similarity to the tracks in the session. Retrieval is approximate nearest-neighbour search. — [thesis](https://arxiv.org/pdf/2109.06736)
  - **Results:**
    - More than 10% better than the state of the art (JODIE) on session-ranking and track-ranking metrics (mAP, recall@10, MRR).
    - The largest relative gains come in infrequent contexts such as web.
    - The simple "last session, any context" baseline is strong, which shows how much recency matters.
    - In ablation, the *current context* gives the biggest gain in cosine similarity, and *previous-session* information helps most for track ranking.
    - Knowing the current session's stream source (a hypothetical input) increases performance "substantially". — [thesis](https://arxiv.org/pdf/2109.06736)
- **"Shifting Consumption towards Diverse Content on Music Streaming Platforms"** (Christian Hansen, Rishabh Mehrotra, Casper Hansen, Brian Brost, Lucas Maystre, Mounia Lalmas). WSDM 2021, DOI 10.1145/3437963.3441775. — [thesis](https://arxiv.org/pdf/2109.06736); [Spotify research blog](https://research.atspotify.com/2021/03/shifting-consumption-towards-diverse-content-via-reinforcement-learning)
  - **Diversity definitions:**
    - Taste-similarity diversity: distance from the user's historical listening.
    - Popularity diversity: the long tail.
  - **Rankers compared:** two standard rankers, a feedback-aware neural attention ranker, and a REINFORCE-trained RL ranker. The RL ranker uses binary reward (not skipped = relevant), a −c penalty for irrelevant tracks with c = 0.1, and logged data as a simulator.
  - **Finding:** More complex rankers gain satisfaction but *lose* diversity.
  - **Diversification methods compared:** interleaving, submodular, interpolation, and RL reward modelling. RL reward modelling gave the best satisfaction/diversity trade-off.
  - **Setting:** A user picks a playlist, and the system sequences tracks from it.
  - **Data:** 2 months of Spotify listening, split 85/7.5/7.5.
  - Reported gains in the thesis tables are about +2% to +4.5% on satisfaction metrics, alongside about −8% to −11% changes on diversity metrics. The exact row labels were not extracted. — [thesis](https://arxiv.org/pdf/2109.06736)
- **Music Streaming Sessions Dataset (MSSD)** (Brost, Mehrotra, Jehan), arXiv 1901.09851, Dec 2018.
  - 160 million listening sessions with user actions such as skips.
  - Audio features and metadata for about 3.7M tracks.
  - Used for the Spotify Sequential Skip Prediction Challenge (WSDM Cup 2019; memory, unverified link). — [arXiv](https://arxiv.org/abs/1901.09851)
- **"Generalized User Representations for Large-Scale Recommendation and Downstream Tasks"** (RecSys 2025 industry poster). A two-stage framework for shared user embeddings, giving better cold start, discovery and efficiency. — [Spotify RecSys 2025 overview](https://research.atspotify.com/2025/9/beyond-the-next-track-spotify-research-at-recsys-2025)
  - The 2026 talk says these are autoencoder-style user vectors (reconstruction objective), generated **daily for more than 1B users**. — [Verma, AI Engineer talk](https://ai.engineer/talks/personalization-in-the-era-of-llms)

### Inferences
- For a "what now" engine, the CoSeRNN recipe is a good fit:
  - a session boundary at 20 minutes of inactivity
  - session vectors split into played and skipped
  - a long-term taste vector plus a learned context and recency offset
  - ANN retrieval in a co-listening track space
- Spotify's own data says the last session and the current context dominate.
- The finding that skips rise with distance from average taste means novelty must be injected carefully. Exploring *near* taste, as in Section 1, is consistent with this.

### Gaps
- The winning approaches and feature-importance findings of the Sequential Skip Prediction Challenge were not retrieved. The researcher recalls that the top solutions were sequence models using the first half of the session's skip pattern, and that skip behaviour earlier in the session was the dominant predictor (memory, unverified).
- No Spotify paper on repeat consumption ("familiar vs discovery" ratios) was retrieved in this session.

## 3. Playlist continuation and generation: MPD, Text2Tracks, semantic IDs, LLMs, AI DJ, Prompted Playlist

### Takeaway
Classic playlist continuation was won in the 2018 challenge by two-stage retrieve-then-rank: WRMF retrieving 20K candidates, then an XGBoost re-ranker. Spotify's 2025–2026 direction is generative retrieval over **semantic IDs**: tracks are quantised into short hierarchical token sequences (RQ-KMeans) that an LLM such as Llama or Qwen generates directly. Users are conditioned in as projected "soft tokens". The system is in production for podcast next-episode recommendations, with positive but unquantified early results. Prompted Playlist, launched Dec 2025 to Apr 2026, is the consumer surface for prompt-to-playlist. Diffusion models for prompt-to-slate generation gave A/B wins on engagement and diversity.

### Cited Findings
- **RecSys Challenge 2018 / Million Playlist Dataset** (Zamani, Schedl, Lamere, Chen, arXiv 1810.01520):
  - 113 teams submitted 1,228 runs to the main track; 33 teams submitted 239 runs to the creative track.
  - Best main-track scores: R-precision 0.2241 and NDCG 0.3946.
  - Most top teams used two stages, with learning-to-rank in the second stage. — [arXiv](https://arxiv.org/pdf/1810.01520)
- **Winner vl6** (Volkovs et al., Layer6, "Two-stage Model for Automatic Playlist Continuation at Scale"):
  - WRMF retrieves 20K candidates per playlist, then an XGBoost re-ranker orders them.
  - Cold-start playlists (title only) are handled with matrix factorisation over title text.
  - First place in both tracks. — [Volkovs PDF](https://www.cs.toronto.edu/~mvolkovs/recsys2018_challenge.pdf); [project page](https://www.cs.toronto.edu/~cheng/projects/recsys_challenge_2018/)
- **Text2Tracks: Prompt-based Music Recommendation via Generative Retrieval** (Palumbo, Penha, Damianou, Redondo García, Heath, Wang, Bouchard, Lalmas), arXiv 2503.24193, Mar 2025. — [arXiv](https://arxiv.org/abs/2503.24193)
  - Maps a natural-language request directly to track IDs.
  - Motivation: LLMs generating track titles suffer from word-oriented tokenisation, need an entity-resolution step, and decode slowly for long titles.
  - The **ID strategy is the most important factor**. Semantic IDs significantly beat title-based IDs, and with good IDs the model beats sparse and dense retrieval baselines.
  - Evaluated on playlists paired with language prompts.
- **Semantic IDs for Joint Generative Search and Recommendation** (Penha, D'Amico, De Nadai et al.), RecSys 2025 late-breaking results. — [Spotify research blog](https://research.atspotify.com/2025/9/semantic-ids-for-generative-search-and-recommendation)
  - Semantic IDs are built with RQ-KMeans over embeddings.
  - Search-tuned IDs help search and hurt recommendation; recommendation (CF) IDs do the reverse.
  - A **multi-task bi-encoder** trained contrastively on query-item and co-occurring item-item pairs gives IDs on the Pareto frontier for both tasks, though still below task-specific IDs on either task alone.
  - Evaluated with Recall@30 on data derived from MovieLens-25M.
- **Production architecture** (Shivam Verma, Spotify ML engineer, "Personalization in the era of LLMs", AI Engineer talk; the summary dates it around Apr 2026). — [AI Engineer talk page](https://ai.engineer/talks/personalization-in-the-era-of-llms)
  - **Pipeline:** action sequences → user vectors → semantic tokens → LLM.
  - **Semantic IDs:** a roughly 1,000-dimensional content vector becomes 4–6 hierarchical tokens. Coarse tokens are shared; for example, two pop artists share their first 2 of 6 tokens.
  - **Base models:** open-weight Llama and Qwen, adapted with continued pre-training and SFT. Catastrophic forgetting is flagged as a risk.
  - **User conditioning:** the user vector passes through a linear projection to the LLM embedding dimension and is prepended as a soft token.
  - **Sequential foundation model:** a transformer over listening activity, request context, query or prompt, surface, and candidate.
  - **Production use:** in production for podcast next-episode recommendations. Results are only described as "positive early results on internal metrics".
  - **Direction:** a unified, steerable LLM-backbone model replacing per-product candidate-generation and ranking pipelines, described as ongoing work.
- **Prompt-to-Slate: Diffusion Models for Prompt-Conditioned Slate Generation** (RecSys 2025, main track): diffusion models generate whole playlists or bundles from prompts, and A/B tests showed higher engagement and diversity. No numbers on the overview page. — [Spotify RecSys 2025 overview](https://research.atspotify.com/2025/9/beyond-the-next-track-spotify-research-at-recsys-2025)
- **"You Say Search, I Say Recs"** (RecSys 2025): an LLM router sends broad or ambiguous queries to search or to recommendation. It showed large discovery gains and positive online results, and is deployed. — [Spotify RecSys 2025 overview](https://research.atspotify.com/2025/9/beyond-the-next-track-spotify-research-at-recsys-2025)
- **Profile-aware LLM-as-a-judge** (RecSys 2025 LBR): natural-language profiles distilled from listening history guide LLM judges of podcast recommendations, which align closely with human judgments. — [same](https://research.atspotify.com/2025/9/beyond-the-next-track-spotify-research-at-recsys-2025)
- **AI DJ** (launched 2023):
  - Spotify describes it as personalization technology, plus generative AI "in the hands of" music editors, plus an AI voice.
  - The voice comes from the Sonantic acquisition.
  - At launch it used an OpenAI model to write scripts. The script turns signals like "a 1990s rock block this user will like" into commentary. — [Fast Company](https://www.fastcompany.com/90891864/spotify-ai-dj-personalization); [TechCrunch](https://techcrunch.com/2023/03/13/spotifys-new-dj-feature-is-the-first-step-into-the-streamers-ai-powered-future)
- **Llama at Spotify:**
  - Llama generates recommendation explanations and DJ narratives in English and Spanish.
  - Users shown *why* something was recommended were "four times more likely to engage" with a creator's content.
  - Domain-aware fine-tuning gave up to 14% improvement over the out-of-the-box model.
  - Refined with editor feedback, instruction tuning and adversarial testing. — [Meta AI blog](https://ai.meta.com/blog/spotify-personalized-recommendations-built-with-llama/)
- **Prompted Playlist:**
  - Beta for Premium users in New Zealand from 11 Dec 2025, then US Premium users in Jan 2026.
  - Podcasts added in Apr 2026 (English; US, CA, UK, IE, AU, NZ, SE).
  - Uses the user's full listening history ("the full arc of your taste") plus real-time trends and charts.
  - Can auto-refresh daily or weekly.
  - Each playlist includes notes on why tracks fit. — [Spotify newsroom Jan 2026](https://newsroom.spotify.com/2026-01-22/prompted-playlists-expansion/); [Apr 2026](https://newsroom.spotify.com/2026-04-07/prompted-playlist-for-podcasts-launch/); [support](https://support.spotify.com/us/article/prompted-playlists/)
- **Taste Profile:** users view inferred preferences and edit them via chat or text, and the edits feed back into the model. In beta in a few markets, with Home recommendations as the target. — [Verma talk](https://ai.engineer/talks/personalization-in-the-era-of-llms); launch timing for the 2026 beta is unconfirmed and comes from a third party: [Nordic Tech News](https://nordictech.news/p/spotify-taste-profile-editor-sxsw-2026)

### Inferences
- The LLM is used as a **steerable conditional generator over a compact, collaborative-aware item vocabulary**, not as a free-text track namer. Track-title generation was explicitly rejected in Text2Tracks.
- For a personal engine, a cheaper version of the same idea would be: a hierarchical quantisation of track embeddings, with an LLM or small sequence model emitting coarse-to-fine tokens, giving natural stochasticity via sampling at the coarse levels.
- How the AI DJ picks tracks is not published. The evidence suggests standard personalization picks thematic "blocks" and the LLM only writes the narration (inference).

### Gaps
- Text2Tracks metrics and semantic-ID construction details were not extracted; the abstract has no numbers.
- No numbers were found for Prompt-to-Slate or the semantic-ID production deployment.
- The paper "Deploying Semantic ID-based Generative Retrieval for Large-Scale Podcast Discovery at Spotify" was seen only as a citation title.
- No primary engineering post on AI DJ track selection was found.
- "AI Playlist" (2024 beta) internals were not covered separately from Prompted Playlist.

## 4. RL for long-term satisfaction, off-policy evaluation, slates

### Takeaway
Spotify's main long-term RL publication (Maystre, Russo, Zhao 2023/2024) is a deployed **podcast** recommender optimised for listening over months. It is framed as a policy-improvement step on one component, with structured value-function and user-state models. These cut data requirements by up to about 120,000× compared with black-box RL, and A/B tests showed substantial long-term gains (no numbers in the abstract). In music, RL appears as reward shaping in REINFORCE-based sequencers for diversity (Section 2). Off-policy evaluation uses IPS with capping (Section 1).

### Cited Findings
- **"Optimizing Audio Recommendations for the Long-Term: A Reinforcement Learning Perspective"** (Lucas Maystre, Daniel Russo, Yu Zhao). arXiv 2302.03561; v1 Feb 2023, v3 Jul 2024.
  - Deployed podcast recommender optimising journeys over months instead of short-term proxies.
  - Policy-improvement update to one component of the existing system.
  - Tailored value-function and user-state representations.
  - Offline: "as much as a factor of 120,000" reduction in data requirements.
  - A/B: substantial long-term improvement, unquantified in the abstract. — [arXiv](https://arxiv.org/abs/2302.03561)
- The WSDM'21 RL sequencer is trained with REINFORCE using logged data as a simulator, because the logs had no propensities for off-policy correction. — [thesis](https://arxiv.org/pdf/2109.06736)
- Calibrated bandits used IPS with probability-ratio capping for offline evaluation. — [arXiv HTML](https://arxiv.org/html/2509.05460v1)

### Inferences
- Spotify's lesson is to keep RL narrow and structured, using a factored value model, rather than end-to-end. This matters even more for a single user, where data is tiny.

### Gaps
- Not retrieved:
  - the numeric A/B results of the long-term paper
  - Spotify slate OPE papers (e.g. on off-policy evaluation of slates or playlist sequences)
  - any Spotify work on "long-term value of user satisfaction" for music specifically

## 5. Context: time, day, device, activity; Daylist

### Takeaway
Spotify's research shows context (time of day, day of week, device) is the single largest contributor to predicting session content (CoSeRNN ablation). Context is also a first-class bandit feature on Home. Daylist, launched Sept 2023, productises this: it refreshes several times a day from the last 24 hours of listening and microgenres tied to times of day and week, with ML-generated descriptive titles. No technical paper on Daylist was found.

### Cited Findings
- In the CoSeRNN ablation, current-session context gives the biggest increase in cosine similarity between the predicted and actual session, and the gains are largest in rare contexts. — [thesis](https://arxiv.org/pdf/2109.06736)
- The Home bandit uses device type, plus time of day and day of week encoded with sin/cos. — [arXiv HTML](https://arxiv.org/html/2509.05460v1)
- **Daylist:**
  - Updates "at multiple points throughout the day" from the last 24 hours of usage.
  - Titles are generated by ML from genres and artist types.
  - Draws on the "niche music and microgenres" a user streams at certain times of day and week.
  - The previous iteration disappears on update. — [Engadget](https://www.engadget.com/spotifys-latest-playlist-auto-adapts-to-your-day-122541712.html); [Tom's Guide](https://www.tomsguide.com/news/spotifys-new-daylist-playlist-is-here-what-it-is-and-how-to-get-it); [TechCrunch](https://techcrunch.com/?p=2597931)
  - A claim of "up to 12 playlists a day" comes from a secondary site and is unverified. — [Weverse Magazine](https://magazine.weverse.io/article/view/1326?lang=en)

### Inferences
- Daylist plus the CoSeRNN findings suggest a cheap, strong baseline: per-user (daypart × weekday) microgenre or cluster profiles, sampled with recency weighting.

### Gaps
- No Spotify publication on activity inference (running, focus, and so on) was found in this session.
- No Daylist technical paper or engineering post was found.

## 6. Content embeddings, audio features, and the Nov 2024 Web API removal

### Takeaway
Spotify's core music similarity space in its published research is a **collaborative, word2vec-style track embedding**: 40-dimensional, trained on more than 850M user playlists, retrained daily. Echo Nest-derived audio features are secondary. On 27 Nov 2024, Spotify cut off *new* Web API apps from Recommendations, Audio Features, Audio Analysis, Related Artists and featured/category playlists. Existing extended-mode apps were nominally unaffected.

### Cited Findings
- Anderson et al.'s song embedding:
  - word2vec-like co-occurrence within playlist context windows
  - trained on more than 850 million mostly user-built playlists, filtered for length and recency
  - 40-dimensional and retrained daily
  - user taste = mean of listened song vectors — [Anderson et al. WWW'20 PDF](https://www.cs.utoronto.ca/~ashton/pubs/alg-effects-spotify-www2020.pdf)
- CoSeRNN uses a 40-dimensional track space in which tracks are close if they are likely to be played in succession. — [thesis](https://arxiv.org/pdf/2109.06736)
- The 2026 LLM stack quantises a roughly 1,000-dimensional content vector into semantic IDs. Tracks, episodes and users share one embedding space. — [Verma talk](https://ai.engineer/talks/personalization-in-the-era-of-llms)
- MSSD shipped audio features for about 3.7M tracks. — [arXiv](https://arxiv.org/abs/1901.09851)
- **Web API changes, 27 Nov 2024:**
  - New use cases lose access to Recommendations, Audio Features, Audio Analysis, Related Artists, Featured Playlists and Category Playlists (and some other endpoints).
  - Apps with existing extended-mode access are unaffected.
  - Developers reported 403s and no prior notice. — [Spotify for Developers blog](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api); [community thread](https://community.spotify.com/t5/Spotify-for-Developers/Changes-to-Web-API/m-p/6543355)

### Inferences
- A personal engine cannot rely on Spotify audio features for new apps. Alternatives are a self-built co-listening embedding from the user's own history, open-source audio embeddings, or third-party services (inference).

### Gaps
- The stated *reason* in Spotify's blog was not captured verbatim in this session. Widely reported, unverified context links it to security and to preventing use of the data for AI model training (memory, unverified).
- No Spotify-published joint audio-text embedding paper (a CLAP-like model) was retrieved.

## 7. Diversity, algorithmic homogenisation: quantitative results

### Takeaway
Anderson et al. (WWW 2020), over more than 100M users, found:
- Algorithm-driven listening is less diverse than organic listening.
- Users who diversify do so by moving *away* from algorithmic listening.
- Generalists churn up to 25 percentage points less and convert up to 35 percentage points more.
- In an A/B test, relevance ranking helped specialists more than twice as much as generalists.

### Cited Findings
- **"Algorithmic Effects on the Diversity of Consumption on Spotify"** (Ashton Anderson, Lucas Maystre, Ian Anderson, Rishabh Mehrotra, Mounia Lalmas), WWW 2020, Taipei. — [PDF](https://www.cs.utoronto.ca/~ashton/pubs/alg-effects-spotify-www2020.pdf); [slides](https://www.cs.toronto.edu/~ashton/slides/anderson-algo-diversity-www2020-slides.pdf)
  - **Diversity measure:** the generalist-specialist (GS) score, the average cosine similarity of consumed songs to the user's centre of mass in the 40-dimensional space. It is activity-adjusted as a percentile rank within activity level, and it is stable year over year (July 2018 → July 2019).
  - **Algorithmic vs organic:** organic (user-driven) listening is more diverse than algorithmic listening. Users who became more generalist over time drifted from algorithmic toward user-driven listening.
  - **Retention and conversion:**
    - Controlling for activity, generalists are up to 25 pp less likely to churn and up to 35 pp more likely to convert to premium.
    - At the highest activity level, extreme generalists convert 38 pp above average versus 3 pp for extreme specialists.
    - Diversity is more associated with retention changes than activity is.
  - **A/B test:** one week, 540,000 free users on "All Out" decade playlists. The ranker picks 70–100 songs from a pool of more than 400.
    - Relevance over popularity: streams +10.03% for generalists vs +25.66% for specialists; skips +4.71% vs +2.89%.
    - Learned ranker over relevance: streams +1.82% vs +1.30%; skips +0.90% vs −9.76% (specialists gain the 9.8% skip reduction).
    - The learned ranker is a 5-layer MLP trained on 6M interactions with a song-completion objective.
    - Conclusion: plain relevance is competitive, and generalists need different strategies.
- The WSDM'21 work found that satisfaction-optimised rankers are biased toward popular tracks and tracks similar to the user's history. RL reward shaping gave the best diversity trade-off. — [Spotify blog](https://research.atspotify.com/2021/03/shifting-consumption-towards-diverse-content-via-reinforcement-learning)
- In RecSys 2025, Prompt-to-Slate diffusion reported higher diversity *and* engagement in A/B tests. The Home bandit explicitly aims to balance intent-matching content with serendipity. — [Spotify RecSys 2025 overview](https://research.atspotify.com/2025/9/beyond-the-next-track-spotify-research-at-recsys-2025)

### Inferences
- For a heavy listener who dislikes predictability (probably a "generalist"), Spotify's own evidence says pure relevance or nearest-neighbour continuation is exactly the strategy that underserves them. Diversity should be an explicit objective or reward term.

### Gaps
- No 2023–2026 Spotify follow-up quantifying homogenisation at platform level was found.

## 8. Surface-by-surface status and what worked or didn't

### Takeaway
Published mechanics exist for Home (bandits and calibration), playlist track ranking (relevance, learned and RL rankers), podcast long-term RL, and the new LLM/semantic-ID stack. Discover Weekly, Release Radar, Daily Mix, Radio/Autoplay and Smart Shuffle have little or no primary technical documentation from 2018 to 2026.

### Cited Findings
- **What worked:**
  - Calibrated contextual bandits on Home: +3.93% overall i2s, deployed. — [arXiv](https://arxiv.org/html/2509.05460v1)
  - RL long-term podcast recommendation: deployed. — [arXiv](https://arxiv.org/abs/2302.03561)
  - LLM query router: deployed. — [RecSys 2025 overview](https://research.atspotify.com/2025/9/beyond-the-next-track-spotify-research-at-recsys-2025)
  - LLM explanations: 4× engagement. — [Meta](https://ai.meta.com/blog/spotify-personalized-recommendations-built-with-llama/)
  - Semantic-ID soft-token LLM for podcast next episode: in production. — [Verma talk](https://ai.engineer/talks/personalization-in-the-era-of-llms)
- **What didn't, or trade-offs:**
  - Task-specific semantic IDs don't transfer between search and recommendation. — [Spotify blog](https://research.atspotify.com/2025/9/semantic-ids-for-generative-search-and-recommendation)
  - Title-based track IDs for LLM generation underperform semantic IDs. — [arXiv](https://arxiv.org/abs/2503.24193)
  - Uniform exploration underperformed Gaussian-near-taste exploration. — [arXiv HTML](https://arxiv.org/html/2509.05460v1)
  - More complex satisfaction rankers reduce diversity. — [thesis](https://arxiv.org/pdf/2109.06736)
- **Smart Shuffle:** adds recommendations matching the "vibe" of a playlist (shown with an Enhance badge). It replaced Enhance, is always on for free mobile users, and Premium users can remove it from the shuffle cycle. Forum complaints about irrelevant picks are anecdotal. — [Spotify support](https://support.spotify.com/us/article/smart-shuffle/); [community](https://community.spotify.com/t5/Your-Library/How-does-Smart-Shuffle-actually-work/m-p/6212916)
- Discover Weekly dates from about 2015 and is described as a "traditional ML" baseline in the 2026 talk. — [Verma talk](https://ai.engineer/talks/personalization-in-the-era-of-llms)
- At the time of the talk, Spotify reported about 750M MAU, more than 100M tracks, 184 markets, and about 400K audiobooks. — [Verma talk](https://ai.engineer/talks/personalization-in-the-era-of-llms)

### Inferences
- Spotify is converging on one steerable generative model, with LLM-as-judge evaluation and user-editable taste profiles. A single-user engine can borrow the steerability idea cheaply: editable taste vectors plus natural-language prompts mapped to embedding regions.

### Gaps
- Not found:
  - primary technical sources on Discover Weekly, Release Radar, Daily Mix clustering, or Radio/Autoplay (2018–2026)
  - the Smart Shuffle insertion rate
  - AI DJ voice requests (2025)
- Recollections of a Daily Mix clustering approach and Discover Weekly's CF-plus-NLP-plus-audio pipeline come from pre-2018 talks (memory, unverified).
