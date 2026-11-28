# Context-aware, LLM/conversational, and knowledge-graph methods for a personal music recommender

Scope note: about 20 search and fetch calls. Items marked **[unfetched]** come from prior knowledge, with canonical URLs that were not opened in this session. The report writer should treat them as lower confidence and verify before quoting any numbers.

## 1. Context-aware music recommendation (time, day, location, activity, device)

### Takeaway
Listening changes in strong, measurable ways with time of day and day of week. Spotify data shows five stable diurnal "blocks" that shift between workdays and weekends. Context can be inferred from passive signals such as device, network and phone motion sensors. Industrial work (Deezer) finds this feasible, but performance drops for new users, new tracks, and larger numbers of context classes. I found no recent, reliable headline figure for how much accuracy context adds.

### Cited Findings
- Survey anchor: Marius Kaminskas & Francesco Ricci, "Contextual music information retrieval and recommendation: State of the art and challenges," *Computer Science Review* 6(2–3):89–119, 2012. It moves from classical MIR and RS techniques to context-aware music applications and then to affective and social approaches. Its central notion is "contextual music selection": suggesting music for the listener's situation, such as emotional state. — [researchr](https://researchr.org/publication/KaminskasR12); [unibz catalog](https://bia.unibz.it/esploro/outputs/journalArticle/Contextual-music-information-retrieval-and-recommendation/991006493079001241)
- Heggli, Stupacher & Vuust, "Diurnal fluctuations in musical preference," *Royal Society Open Science*, Nov 2021.
  - Data: the Spotify Music Streaming Sessions Dataset (MSSD), with >160M sessions, ~3.7M unique tracks with audio features, sampled over 8 weeks. The analysis covered >2 billion streaming events.
  - Method: k-means on hourly-averaged audio features gives **five time blocks**: morning, afternoon, evening, night, and late night/early morning.
  - The blocks appear in the same order all week, but **their length and start times differ between workdays and weekends**.
  - Tempo and danceability dip in mid-afternoon (~14:00) and peak at night.
  - Sources: [PMC8580447](https://pmc.ncbi.nlm.nih.gov/articles/PMC8580447); [Phys.org summary](https://phys.org/news/2021-11-people-streamed-music-specific-blocks.pdf)
- Older Last.fm-type evidence: a 2010 MTG/UPF thesis applied circular statistics to about 1,000 users of an online radio service. It found that **20% (users) and 40% (artists/genres) of temporal patterns predicted listening above chance**. This means time is a real but partial signal. — [MTG UPF](https://mtg.upf.edu/node/2174)
- Deezer / Télécom Paris: Ibrahim, Epure, Peeters & Richard, "Exploiting Device and Audio Data to Tag Music with User-Aware Listening Contexts," ISMIR 2022.
  - The system infers the user's situation from stream data (device, network) plus profile data (age) to build a situational playlist at a given time. The goal is to remove the need for the user to state the context explicitly.
  - It is "feasible," but performance **decreases for new users, new tracks, or more context classes**.
  - Sources: [arXiv 2211.07250](https://arxiv.org/abs/2211.07250); [Deezer newsroom](https://newsroom-deezer.com/?p=8729)
- Related Deezer dataset: streams labelled with listening situations, from France and Brazil in August 2019. Labels come from keyword matching on playlist titles. Earlier work: "Should We Consider the Users in Contextual Music Auto-Tagging Models?" (ISMIR 2020) and "Prediction of User Listening Contexts for Music Playlists" (2020). — [Zenodo 5552288](https://zenodo.org/records/5552288); [Epure page](https://research.deezer.com/members/eepure.html); [Deezer newsroom 2020](https://newsroom-deezer.com/2020/10/prediction-of-user-listening-contexts-for-music-playlists)
- Phone-sensor activity inference: Xinxi Wang, David Rosenblum & Ye Wang (NUS), "Context-aware mobile music recommendation for daily activities," ACM Multimedia 2012.
  - Model: Adaptive Context-Aware Content Filtering (ACACF). It is a probabilistic model that combines on-device activity classification from phone sensors with music content analysis. Everything runs on the phone.
  - Activities covered: e.g. working, studying, running, sleeping, walking, shopping.
  - The abstract reports "good accuracy and usability." I did not get the exact percentages.
  - Sources: [NUS PDF](https://smcnus.comp.nus.edu.sg/archive/pdf/2012-2013/2012_Context.pdf); [DOI](https://www.doi.org/10.1145/2393347.2393368)
- "Ephemeral Context to Support Robust and Diverse Music Recommendations" (arXiv 1708.02765) is a further example of short-term/session context use in music recommendation. — [arXiv](https://arxiv.org/pdf/1708.02765)
- Time of day is "evidenced to be an important signal" in platform behaviour and is increasingly used in context-dependent recommendation research (Deezer-based affordance paper). — [arXiv 2109.03538](https://arxiv.org/pdf/2109.03538)
- Hausberger et al. (2025) clustered 129 "listening functions" into 32 broader listening intents. This is useful as a taxonomy of situational intents (as cited in Epure et al. 2025). — [arXiv 2511.16478](https://arxiv.org/html/2511.16478v1)

### Inferences
- For a personal engine, a cheap and well-supported context vector is: hour bucket (five diurnal blocks), weekday vs weekend, device (headphones/speaker/car), network or location class (home/work/transit), and motion state (still/walking/running/vehicle). On iOS, CoreMotion's activity classes map directly onto Wang et al.'s activity set.
  - The Deezer result suggests a small number of coarse context classes generalises better than a fine-grained one.
- The workday/weekend shift in block boundaries means "Sunday evening" and "Monday 5pm" should be modelled as separate (day-type × time-block) cells, not as hour of day alone.
- At personal (n=1) scale, a factorization machine or embedding approach is overkill. A good fit is a per-context preference prior, i.e. a context→audio-feature target (energy, tempo, acousticness), learned from the user's own logs with Bayesian smoothing toward population diurnal curves. Context-conditioned sequential models matter only at platform scale. This is an inference, not a sourced result.

### Gaps
- I found no recent quantitative meta-figure (e.g. "context adds X% nDCG") for music. CARS papers report gains per dataset, and none of those were retrieved here.
- ACACF accuracy numbers were not extracted.
- Spotify's internal context features (e.g. "situational" home shelves) and factorization-machine context encodings were not covered by primary sources in this session.
- The Kaminskas & Ricci full text was not retrieved.

## 2. LLM-based and conversational music recommendation, generative retrieval

### Takeaway
Since 2024 the field has moved from "LLM writes artist/title strings" to grounded approaches:
- **generative retrieval over semantic IDs** (Spotify Text2Tracks);
- **LLM token generation over multimodal music tokens** (TalkPlay);
- **tool-calling agents** that combine SQL filters, BM25, dense text-to-audio, and item-to-item retrieval (TalkPlay-Tools, Oct 2025).

The key known failure modes are hallucinated, unresolvable tracks and popularity/recency bias. The 2025 evaluation agenda (Epure, Deldjoo, Schedl et al.) adds groundedness, discovery, and controllability to classic accuracy metrics.

### Cited Findings
- **Text2Tracks** (Spotify; Enrico Palumbo et al.), "Text2Tracks: Prompt-based Music Recommendation via Generative Retrieval," arXiv 2503.24193 (Mar 2025). An earlier version, "Generative Track Retrieval for Prompt-based Music Recommendation," appeared at the RecSys 2024 workshop.
  - Approach: a fine-tuned LM maps a prompt (e.g. "upbeat rock tracks to dance to") directly to track IDs.
  - **ID strategy is the most important design choice.** Semantic IDs significantly beat title-based IDs.
  - About **7.5× fewer decoding steps** than title-based generation, and no separate entity-resolution step.
  - Beats sparse and dense retrieval baselines on a playlist dataset.
  - Uses diversified beam search for diversity.
  - Reported setup: ~1M query–track pairs from playlist titles, tested on 2,500 curated playlists. This setup figure is from a secondary summary.
  - Sources: [arXiv abs](https://arxiv.org/abs/2503.24193v2); [HTML](https://arxiv.org/html/2503.24193v1); [RecSys'24 workshop PDF](https://roegen-recsys2024.github.io/papers/enrico_text2tracks.pdf)
- **TalkPlay** (Seungheon Doh, Keunwoo Choi, Juhan Nam), arXiv 2502.13713 (v4 May 2025).
  - Reformulates recommendation as LLM token generation, using a multimodal tokenizer over audio, lyrics, metadata, semantic tags, and playlist co-occurrence, with vocabulary expansion.
  - Generated music tokens map back to codebook indices and are used as retrieval queries.
  - Reported to significantly outperform text-only and history-only unimodal approaches on recommendation and conversational naturalness. Exact Hit@K was not retrieved.
  - Source: [arXiv HTML v4](https://arxiv.org/html/2502.13713v4)
- **TalkPlay-Tools** (Doh, Choi, Nam), "Conversational Music Recommendation with LLM Tool Calling," arXiv 2510.01698 (Oct 2025), NeurIPS 2025 AI for Music workshop.
  - The LLM plans the **type, order, and arguments** of tool calls from the user profile and dialogue.
  - Tools: SQL boolean filtering over metadata, BM25 sparse retrieval, dense text-to-item and item-to-item retrieval, and generative retrieval with semantic IDs.
  - Each tool narrows the pool, and **tool order significantly affects quality**.
  - Reports improved Hit@K over strong baselines.
  - Sources: [arXiv v3](https://arxiv.org/html/2510.01698v3); [NeurIPS page](https://neurips.cc/virtual/2025/123751)
- 3MToken (hierarchical tokenization of multimodal music for LLM-compatible semantic IDs, NeurIPS 2025 workshop): **+40.0% Precision@k, +43.4% Recall@k, +15.8% Hit@k** over baselines on a 1.6M-track dataset. — [NeurIPS](https://neurips.cc/virtual/2025/loc/san-diego/123762)
- **LP-MusicDialog** (Doh et al., ISMIR 2024; arXiv 2411.07439).
  - Built from the Million Song Dataset with GPT-3.5-turbo, conditioned on the user intents and system actions annotated in the human **CPCD** dialogues plus database-filtered musical attributes.
  - Size: **>288k dialogues, >319k music items**.
  - Compared with CPCD: **313× more dialogues, >10× vocabulary, ~4× more tracks**.
  - Public on Hugging Face (`seungheondoh/lp-music-dialog`).
  - Sources: [arXiv](https://arxiv.org/abs/2411.07439v1); [ISMIR poster](https://ismir2024program.ismir.net/poster_396.html); [HF](https://huggingface.co/datasets/seungheondoh/lp-music-dialog/tree/670e67c8d68dca747feefcd102172ce93723a48a)
- **MusiCRS** (Surana et al., 2025): an audio-centric conversational music recommendation benchmark built from Reddit discussions, with LP-MusicDialog as a synthetic comparison. — [arXiv 2509.19469](https://arxiv.org/pdf/2509.19469v2)
- **"Large Language Models as Zero-Shot Conversational Recommenders"** (He et al., CIKM 2023; arXiv 2308.10053).
  - Introduced the Reddit-Movie dataset (movies, not music).
  - Finding 10: LLM recommendations suffer from popularity bias. E.g. *The Shawshank Redemption* appears ~5% of the time on ReDIAL vs ~1.5% on Reddit.
  - The authors attribute this to training data dominated by English-language content.
  - Sources: [arXiv](https://arxiv.org/pdf/2308.10053); [GitHub data](https://github.com/aaronheee/llms-as-zero-shot-conversational-recsys)
- Contrasting result: "Large Language Models as Recommender Systems: A Study of Popularity Bias" (arXiv 2406.01285) finds an LLM recommender with *less* popularity bias than classical recommenders, even without mitigation (movie domain). — [arXiv](https://arxiv.org/html/2406.01285v1)
- **Epure, Deldjoo, Sguerra, Schedl, Moussallam**, "Music Recommendation with Large Language Models: Challenges, Opportunities, and Evaluation," arXiv 2511.16478 (Nov 2025).
  - Hallucination: zero-shot LLMs "may generate plausible but incorrect recommendations." Proposed mitigation: stricter entity resolution and post-validation against a knowledge base.
  - Popularity/recency bias: new tracks are missing from training data, so models favour older or more popular items.
  - Evaluation risks: output length and format bias scores, LLM judges have position bias, and decoding non-determinism hurts reproducibility.
  - Proposed success dimensions:
    - **G1** Query adherence & groundedness: items exist as resolvable catalog entities.
    - **G2** Discovery quality: novel, diverse, long-tail.
    - **G3** Personalization gain over a profile-agnostic baseline.
    - **G4** Profile fidelity & controllability with an editable natural-language profile.
    - **G5** Cultural/linguistic coverage.
    - **G6** Classic P@k / R@k / nDCG.
  - Source: [arXiv HTML](https://arxiv.org/html/2511.16478v1)
- Charolois-Pasqua et al. (RecSys 2025) evaluated LLMs on playlist generation from titles, both zero-shot and as rerankers of a pre-selected candidate set. — [EURECOM PDF](https://www.eurecom.edu/publication/8304/download/data-publi-8304.pdf)
  - A related non-peer-reviewed slide deck reports a "valid tracks / total" quality score of ~0.72–0.77 for title-only LLM playlist generation. This implies roughly 23–28% invalid or unresolvable outputs, but it is unverified. — [slides](https://docs.google.com/presentation/d/19_xvC7koVu5RhRtII5UlJrd_4xlBV8Nm/htmlpresent)
- SongSage / PlaylistSense (arXiv 2601.01153, Jan 2026): general-purpose LLMs show limitations in playlist comprehension and lyrics understanding. — [arXiv](https://arxiv.org/html/2601.01153v1)
- Playlist captioning at scale with LLMs (arXiv 2606.22460, 2026) is relevant for producing text–track training pairs. — [arXiv](https://arxiv.org/pdf/2606.22460)

### Inferences
- For one user with a personal library, the TalkPlay-Tools pattern is the right template. Fine-tuning a generative retriever is not.
  - The LLM parses "something mellow but not sad for a Sunday evening, no vocals" into structured filters (SQL over the local metadata/feature DB), a dense text-to-audio query (CLAP-style embeddings), and item-to-item seeds.
  - It then *reranks* only candidates that actually exist in the catalog.
  - This satisfies G1 groundedness by construction and avoids hallucinated tracks.
- Context from section 1 can be injected as tool arguments, e.g. a time block mapping to an energy range.
- Semantic IDs (Text2Tracks, 3MToken) matter if you later train your own retriever. At personal scale, dense retrieval plus LLM reranking is enough.
- Popularity bias in LLM priors is a known risk. Don't let the LLM name artists freely. Make it pick from graph- or embedding-generated candidates and verify every ID.

### Gaps
- Exact Hit@K numbers for TalkPlay and TalkPlay-Tools were not retrieved.
- I found no peer-reviewed paper quantifying the hallucination rate of LLM track generation in music. The ~0.72–0.77 validity figure is from slides only.
- Music4All-based conversational recommendation resources and Spotify's production LLM features (AI DJ, AI Playlist) were not covered by primary sources here.
- 2026 developments beyond SongSage and playlist captioning were not systematically surveyed.

## 3. Knowledge-graph and metadata-graph methods (MusicBrainz, Wikidata, ListenBrainz, credits)

### Takeaway
The main KG recommenders (RippleNet, KGAT, KGCN, KPRN) were benchmarked on Last.fm with Freebase or Satori KGs. They model propagation over entity relations. Path-based variants (KPRN, Ekar) give explanations such as user → song → *shared singer* → song.

For a personal engine, MusicBrainz's typed relationship graph (members, producers, instrumentalists, labels, works) plus ListenBrainz's behaviour-derived similarity and LB Radio (easy/medium/hard similarity modes) give an open, explainable "credits graph" for discovery beyond popularity.

### Cited Findings
- **KPRN** (Wang et al., "Explainable Reasoning over Knowledge Graphs for Recommendation," AAAI 2019; arXiv 1811.04540) scores user–item paths with an RNN. Its music example links a user to a song via a shared singer. Tested on movie and music data, it beat CKE and NFM. — [arXiv](https://www.arxiv.org/abs/1811.04540)
- **RippleNet** (Wang et al., CIKM 2018; arXiv 1803.03467) propagates a user's seed interests outward along KG links ("ripple sets") and gives KG-based explanations. The original evaluation was on movie, book, and news data. — [arXiv](https://arxiv.org/pdf/1803.03467)
- **KGAT** (graph attention over a collaborative knowledge graph, modelling high-order connectivity end-to-end) is used as a baseline on a Last.fm music dataset whose KG was built from Freebase. RippleNet is a baseline in the same setup. — [arXiv 2111.02100](https://arxiv.org/pdf/2111.02100)
  - KGAT original: Wang et al., KDD 2019, arXiv 1905.07854 **[unfetched]** — https://arxiv.org/abs/1905.07854
  - KGCN: Wang et al., WWW 2019, arXiv 1904.12575; it uses a Last.fm music KG **[unfetched]** — https://arxiv.org/abs/1904.12575
- **Ekar** (explainable knowledge-aware recommendation via path reasoning) used Last.fm with a Microsoft Satori KG: 1,872 users, 3,846 items, 21,173 events. — [arXiv 1906.09506](https://arxiv.org/pdf/1906.09506)
- A 2026 TU Delft thesis finds that systematic evaluation of explanation quality across KG recommender paradigms, and how it relates to correctness, remains limited. It also analyses how ripple-set size and neighbour sampling affect RippleNet's explanations. — [TU Delft](https://repository.tudelft.nl/record/uuid:419046e8-193f-4bd9-ad11-c7704233d0bd)
- **MusicBrainz relationships** (typed, attributed edges):
  - artist–artist "member of band," with start/end dates and an "original" (founding member) attribute — [MB artist-artist](https://musicbrainz.org/relationships/artist-artist)
  - artist–recording "producer," with attributes co-/executive/associate/additional and a free-text task field — [MB producer](https://musicbrainz.org/relationship/5c0ceac3-feb4-41f0-868d-dc06f6e27fc0); [task attribute](https://musicbrainz.org/relationship-attribute/39867b3b-0f1e-40d5-b602-4f3936b7f486)
  - artist–recording "instrument" with an instrument attribute (session musicians), separate from general "performer," which has guest/solo variants — [instrument attribute](https://musicbrainz.org/relationship-attribute/0abd7f04-5e28-425b-956f-94789d9bcbe2); [vocal](https://musicbrainz.org/relationship-attribute/d92884b7-ee0c-46d5-96f3-918196ba8c5b)
  - Relationship counts by type — [MB statistics](https://musicbrainz.org/statistics/relationships)
  - GraphBrainz offers a GraphQL schema over the MB API — [GitHub](https://github.com/exogen/graphbrainz/blob/master/docs/types.md)
  - Recording→work ("performance of") and label relationships, full JSON/PostgreSQL dumps, and Wikidata URL relationships (P434 artist MBID) **[unfetched]**: https://musicbrainz.org/doc/MusicBrainz_Database/Download
- **ListenBrainz / LB Radio**:
  - Prompts combine terms of type `artist:` (name or MBID), `tag:`, `collection:`, and others, e.g. `tag:(deep house):2:medium` with weights.
  - `nosim` disables similar-artist expansion.
  - Mode **easy** uses the most similar artists, **medium** medium-similar ones, and **hard** the least similar ones. This is a built-in "discovery dial."
  - Sources: [troi LB Radio docs](https://troi.readthedocs.io/en/latest/lb_radio.html); [forum](https://community.metabrainz.org/t/listenbrainz-radio/641544)
  - LB similar-artist scores are computed from listener behaviour and power Fresh Releases and LB Radio. — [MetaBrainz blog](https://blog.metabrainz.org/?p=11350); [Music Neighborhood](https://blog.metabrainz.org/?p=11188)
  - LB Radio now requires login, and API calls need an Authorization header. — [MetaBrainz blog](https://blog.metabrainz.org/?p=11350)
  - MLHD+ is a large open listening-history dataset linked to MusicBrainz IDs. — [MB wiki](https://wiki.musicbrainz.org/MLHD%2B)
- Last.fm `artist.getSimilar` / `track.getSimilar` API (collaborative similarity with a match score) **[unfetched]**: https://www.last.fm/api/show/artist.getSimilar

### Inferences
- **Credits-graph walk design:**
  - Build a heterogeneous graph: artist, recording, release, label, work, person-credit (producer, engineer, instrumentalist), area/scene (MB area plus Wikidata "genre"/"movement"/"record label").
  - From the user's favourites, run typed random walks or meta-paths. Examples:
    - artist → producer → other artist
    - artist → session-instrumentalist → other recording
    - artist → member → side project
    - artist → label (same era) → label-mate
  - Score candidates by path count/specificity × (1 − log popularity), and present the path itself as the explanation, as KPRN and Ekar do.
  - Edge weights should favour rare, specific relations: a session bassist on 3 records is more meaningful than a major label with 10k artists.
- Optional: node2vec or TransE embeddings on this graph can feed dense retrieval in the TalkPlay-Tools-style pipeline. Combine graph proximity (meaning), ListenBrainz similarity (behaviour), and audio embeddings (sound/context fit).
- Use the LB Radio easy/medium/hard modes as a ready-made novelty control, or replicate them by banding similarity scores.

### Gaps
- Coverage and completeness of MusicBrainz credit relationships (e.g. what share of recordings have producer or instrument credits) was not measured. Credits are known to be sparse for niche and electronic releases, but I have no number.
- Wikidata music-property coverage was not investigated.
- No published music-specific evaluation of "credits-graph discovery" vs collaborative filtering was found.
- KGAT and KGCN numbers on Last.fm were not retrieved.

## 4. Popularity bias, fairness, and long-tail discovery

### Takeaway
Popularity bias is well documented in music recommendation. Across six algorithms on Last.fm (LFM-1b), recommendation frequency rises with artist popularity. About one third of users have substantial niche taste, and LLM recommenders bring their own popularity and recency priors. Mitigations include re-ranking, calibration, diversified decoding, and graph- or relationship-based candidate generation.

### Cited Findings
- **Kowald, Schedl & Lex**, "The Unfairness of Popularity Bias in Music Recommendation: A Reproducibility Study," ECIR 2020 (arXiv 1912.04696).
  - Data: LFM-1b, 3,000 users split into three groups of 1,000 (LowMS / MedMS / HighMS by mainstreaminess).
  - Across six algorithms, recommendation frequency correlates with artist popularity.
  - About 1/3 of users (1,000) listen to ≥20% unpopular artists.
  - Unlike the movie-domain original (Abdollahpouri et al.), the authors did *not* find a clear difference in unfairness between user groups for every algorithm. A later cross-study analysis attributes these diverging results to differences in data characteristics.
  - Sources: [arXiv](https://arxiv.org/pdf/1912.04696); [ar5iv](https://ar5iv.arxiv.org/html/1912.04696); [Know-Center PDF](https://www.know-center.at/filemaker/pdf_publikationen/2020ecir_fair.pdf); [CWI comparison](https://ir.cwi.nl/pub/33989/33989.pdf)
- Follow-ups:
  - Kowald and colleagues on popularity-bias amplification across Last.fm, MovieLens, and MyAnimeList — [arXiv 2303.00400](https://arxiv.org/pdf/2303.00400v1.pdf)
  - Gender differences in item popularity bias in music recommendation — [arXiv 2108.06973](https://arxiv.org/pdf/2108.06973)
  - 2025 work on popularity bias measurement — [arXiv 2504.04752](https://export.arxiv.org/pdf/2504.04752)
- LLM-specific bias:
  - CIKM'23 zero-shot conversational recommendation paper shows popularity bias (see section 2) — [arXiv 2308.10053](https://arxiv.org/pdf/2308.10053)
  - Epure et al. 2025 report recency/popularity bias for zero-shot LLM music recommendation, and list "Discovery quality (novel, diverse, long-tail)" and "Cultural/linguistic coverage" as first-class evaluation goals — [arXiv 2511.16478](https://arxiv.org/html/2511.16478v1)
  - Contrasting finding: an LLM recommender with lower popularity bias than classical baselines (movies) — [arXiv 2406.01285](https://arxiv.org/html/2406.01285v1)
- Diversified beam search in Text2Tracks is one concrete generative-retrieval tool for diversity. — [arXiv 2503.24193](https://arxiv.org/abs/2503.24193v2)
- Ibrahim et al. note that context-aware retrieval degrades for new tracks. This is a cold-start dimension of long-tail exposure. — [arXiv 2211.07250](https://arxiv.org/abs/2211.07250)

### Inferences
- A personal engine is free of the platform-level incentives behind popularity bias. Bias still enters through the data sources: Last.fm and ListenBrainz similarity are behaviour-derived and skew toward popular neighbours, and LLM priors skew toward canonical artists.
- Countermeasures:
  1. Generate candidates from relationship graphs (credits, labels, scenes) that are popularity-agnostic.
  2. Apply an explicit popularity penalty or a calibrated "discovery ratio" per session, and expose it as a user dial like LB Radio's easy/medium/hard.
  3. Log novelty, long-tail share, and groundedness, as in G1/G2 from Epure et al.
- Discovery is best in low-stakes contexts (Sunday evening at home). Familiar-heavy mixes suit focus or commute contexts. This is a hypothesis consistent with situational-intent research, not a sourced number.

### Gaps
- Specific debiasing methods (xQuAD, calibrated recommendation, inverse propensity) were not retrieved with music-specific numbers in this session.
- I found no quantitative study of popularity bias in LB Radio or Last.fm similar-artist data.
