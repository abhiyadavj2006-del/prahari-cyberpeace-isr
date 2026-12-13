# PRAHARI प्रहरी — the sentinel agent that catches the fake before it spreads

**CyberPeace Foundation ISR Innovation Hackathon | Defence Intelligence Summit 2027**
(Shaastra, IIT Madras) · **Track 1: Agentic AI Tools** · Team **abhiyadavj2006**
Abhi Yadav, BTech CSE, GOEL Institute of Technology and Management, Lucknow

- **Live demo:** https://abhiyadavj2006-del.github.io/prahari-cyberpeace-isr/
- **Source code:** https://github.com/abhiyadavj2006-del/prahari-cyberpeace-isr

> **Detectors score pixels. LLM wrappers guess. PRAHARI verdicts the post — in Hindi, with evidence, and abstains when unsure.**

Prahari is an autonomous verification agent for a **simulated** multi-platform feed
(social posts, messaging forwards, video and audio). Seven specialised agents —
Ingest → Triage → Provenance → Forensics → Cross-verify → Verdict → Alert — turn
each feed item into an **auditable verdict**: verdict + confidence
(agreement |2P−1| × coverage factor 0.7 + 0.3×coverage, capped at 97% —
missing evidence discounts confidence by up to 30%, it never zeroes it;
escalated items show *escalation confidence*, (1 − agreement) × coverage
factor: confidence that a human must decide, not in a verdict; true
calibration via Platt scaling is the finale upgrade) +
a full evidence ledger a judge or fact-checker can inspect signal by signal.

## Why it is built this way

- **Scale and surface.** India had 958 million active internet users in 2025
  (IAMAI-Kantar Internet in India Report 2025), 57% of them rural. In the
  ISB–CyberPeace *Fact-Checking India* study, social media accounted for 77.4%
  of misinformation cases and 68.21% of respondents preferred video — so triage
  has to be feed-level, video-inclusive and Hindi-first, not a single-image
  checker. Sources in [Citations](#citations).
- **The AI share is rising fast.** AI-generated/edited content rose from 8.35%
  of BOOM fact-checks in 2024 to 39.4% (65/165) in Aug–Oct 2026, and BOOM's
  Hindi output now roughly matches its English output — Hindi-first is where
  the demand is, not a translation afterthought.
- **Built for the 3-hour clock.** The IT Rules Amendment 2026 (notified
  10 Feb 2026, in force 20 Feb 2026) requires synthetically generated
  information to be prominently labelled with permanent metadata, with a
  3-hour takedown timeline on government/court intimation and 2 hours for
  intimate/impersonation complaints. PRAHARI's risk-ranked queue, label/
  provenance check and human-escalation path are designed around that clock:
  fast triage first, evidence attached, a human deciding the hard cases.
- **No single detector works in the wild.** Open-source detectors lost ~50% AUC
  on video in Deepfake-Eval-2024 vs academic benchmarks. On DF26 (Sep 2026,
  videos from 2025–26 generators), humans spotted fakes only 52.6% of the time
  and nine FaceForensics++-trained detectors fell from 75.6–94.3 AUROC on
  CelebDF++ to 44.0–69.7 AUROC (best: GenD-PE at 69.7). Heavy compression
  alone cut the FaceForensics++ Xception detector from 99.03% (raw) to 80.49%
  (c40). So Prahari fuses independent signal families instead of trusting one
  model.
- **Provenance first, pixels second.** C2PA Content Credentials and AI
  watermarks are checked before forensics — cheap and strong when present.
  C2PA has 11 steering-committee members and >300 general members, yet <1% of
  news images/videos globally carry credentials, so their absence is never
  treated as proof of a fake (most Indian local media has no credentials).
- **The claim matters as much as the media.** A real photo with a false caption
  is still manipulation. Hindi / Hinglish / English claims are extracted and
  checked against a fact-check knowledge base (mechanism below).
- **Honest uncertainty.** Evidence is fused in log-odds space with reliability
  weights; forensics votes are scaled down when compression has destroyed the
  evidence. Posterior 35–65% (or thin evidence) → **Uncertain — escalate to a
  human**, with the ledger attached. Prahari never forces a verdict. Round-1
  weights are hand-set and labelled as such; the finale build replaces them
  with a learned logistic-regression stacker + Platt calibration, reported
  with ECE (expected calibration error), and the abstain band becomes
  data-derived rather than fixed (see Roadmap) — published tests show naive
  majority voting gains nothing and Dempster–Shafer fusion more than doubles
  calibration error, so we use neither.
- **Hindi-first.** Explanations, verdict labels and correction drafts work in
  Hindi and Hinglish, not as an afterthought translation.

## Mechanism

- **Hindi claim knowledge base.** Candidate sources are published debunks from
  PIB Fact Check and established Indian fact-checkers (licensing/terms to be
  verified before any reuse). Matching is entity + number + date extraction
  with embedding/keyword retrieval over debunk headlines, including Hinglish
  normalisation (transliteration, code-switching, spelling variance). A match
  above threshold contributes claim evidence with its citation shown in the
  ledger; below threshold the item escalates. **Novel-claim rule:** no KB
  match is *missing evidence*, never evidence of authenticity — the same rule
  as absent C2PA. The extracted claim is shown verbatim in the ledger so a
  human can catch extraction errors.
- **WhatsApp: tipline-only ingress, encryption respected.** Messaging items
  enter only via a tipline/user report or a platform hash-match against a
  known-fake bank — never by reading inside end-to-end-encrypted chats.
  Reach/velocity figures for messaging items are reporter-supplied estimates,
  not platform telemetry, and are labelled as such in the simulated feed.
- **C2PA proves origin, not truth.** A valid credential shows where media came
  from and how it was edited; it does not make the caption true. The claim
  check still runs on signed media, so signed-but-misleading-context items
  cannot be whitewashed by provenance alone.
- **Escalation routing (proposal).** Escalated items are packaged with their
  evidence ledger for human desks of the PIB Fact Check / BOOM type (names
  only — no partnership or integration is claimed), prioritised by triage
  risk against the 3-hour clock above.

## Demo (this folder)

Open `index.html` in any browser — it is a single self-contained file, works
offline, and makes zero external requests.

- **Run Prahari** processes the 12-item simulated feed; **Step** goes one item
  at a time (highest triage risk first); filters, evidence ledgers, Hindi
  toggle and a ground-truth label toggle are built in.
- Verdict counts on the simulated feed: **5 manipulated / 4 authentic /
  2 escalated / 1 disclosed-AI** (5/4/2/1).
- The feed items, personas and per-signal values are **simulated** to show the
  workflow end-to-end. The triage scoring, evidence fusion, confidence and
  abstention logic are the real design and run live in the browser.
- Sources live in `.src/` (`app.js`, `style.css`, `page.template.txt`);
  rebuild with `python3 .src/build.py`.

### Sensitivity of the fusion design (simulated feed)

Perturbing every signal weight by ±30% leaves **97.9%** of verdicts unchanged,
and leave-one-signal-out leaves **98.2%** unchanged. This is simulated-feed
sensitivity — evidence that the fusion design is not knife-edge — **not field
detection accuracy**, which only the finale evaluation on externally labelled
data can measure.

## Roadmap to the 3 Jan 2027 finale

1. **Externally labelled evaluation bank:** 80–120 items whose labels come
   from published debunks and disclosed-AI/satire/local-news sources — not
   self-labelled — with a held-out split, so the stacker cannot just learn
   the hand-set weights back.
2. **Named pretrained detectors, licences checked:** GenD-PE/CLIP for
   video/frame face forensics (MIT), Community Forensics ViT-S for
   whole-frame AI images (MIT), and W2V2-AASIST for voice (MIT), plugged in
   behind the same signal interface, plus real provenance checks (C2PA
   verification, watermark detection, earliest-seen reverse search) and the
   Hindi claim KB above.
3. **Data-derived abstain band:** the fixed 35–65% demo band is replaced by a
   band derived from validation data targeting ≥95% auto-flag precision,
   reported as a coverage–accuracy curve with ECE/Brier. **Stacker fallback:**
   the logistic-regression stacker + Platt calibration is adopted only if the
   labelled bank is large enough; otherwise family-capped hand weights ship
   with the sensitivity report above. Majority-vote and single-best-signal
   baselines are reported either way, so fusion has to earn its complexity.
4. **Evaluate honestly:** per-class precision/recall, abstention rate and its
   human-queue cost, false positives split by authentic sub-type (local news,
   satire, low-quality), latency — including failures.
5. **Harden the alert layer:** risk-ranked queue against the 3-hour clock,
   Hindi correction drafts, audit-log export for human reviewers, and an
   appeal path via ledger replay.

## Rules compliance

Simulated feed only · no live scraping · no real personal data · sandbox only ·
original work · open-source ready under the MIT licence in `LICENSE`
(model/data licences to be re-checked before any finale release).

## Citations

- IAMAI-Kantar Internet in India Report 2025 (958M active users, 57% rural):
  https://www.thehindu.com/sci-tech/technology/india-now-has-958-million-active-internet-users-57-of-these-are-from-rural-areas/article70566646.ece ·
  https://www.businesstoday.in/amp/technology/news/story/indias-internet-user-base-tops-950-million-as-rural-growth-ai-drive-adoption-513353-2026-01-29
- ISB–CyberPeace, *Fact-Checking India* (77.4% social media, 68.21% video
  preference):
  https://government.economictimes.indiatimes.com/news/twitter-facebook-lead-in-menace-of-spreading-fake-news-deepfakes-study/116506509 ·
  https://www.tribuneindia.com/news/punjab/ivory-tower-isb-study-shows-surge-in-fake-news-deepfakes/amp
- BOOM AI share of fact-checks (8.35% in 2024 → 39.4% Aug–Oct 2026; Hindi ≈
  English output):
  https://www.boomlive.in/boom-research/ai-deepfakes-disinformation-2025-annual-report-maha-kumbh-bangladesh-islamophobia-slop-30567 ·
  https://www.boomlive.in/boom-research/boom-report-january-july-2026-iran-war-west-bengal-election-ai-fact-checks-32471 ·
  https://www.boomlive.in/boom-research/boom-report-august-october-2026-ai-fact-checks-media-misreporting-cockroach-janta-party-32472
- IT Rules Amendment 2026 (SGI labelling + permanent metadata; 3-hour / 2-hour
  timelines; in force 20 Feb 2026):
  https://aiobservatory.pacta.in/wiki/it-rules-synthetic-content-amendment ·
  https://www.lexology.com/library/detail.aspx?g=252ff1bd-b352-4f70-8270-0c19434f4165 ·
  https://www.seccomply.net/resources/tools/ai-regulation-tracker/meity-it-rules-amendment-2026
- Deepfake-Eval-2024 (~50% AUC loss on video in the wild):
  https://arxiv.org/html/2503.02857v2
- DF26, Sep 2026 (humans 52.6%; detectors 75.6–94.3 → 44.0–69.7 AUROC):
  https://huggingface.co/datasets/DF26/DF26 ·
  https://truescreen.io/articles/deepfake-detection-accuracy-falls-49-percent/
- FaceForensics++ Xception detector under compression (99.03% raw → 80.49% c40):
  https://www.edgechat.ai/deepfake-detection
- C2PA membership and adoption (11 steering, >300 general members, <1% of news
  media carry credentials):
  https://stablediffusionfrivolous.com/compliance/c2pa/ ·
  https://cleartexteditor.com/blog/c2pa-watermark-adoption-status-2026
- Finale models and licences — GenD-PE/CLIP (MIT):
  https://github.com/yermandy/GenD · https://arxiv.org/html/2508.06248v3 ;
  Community Forensics ViT-S (MIT):
  https://huggingface.co/buildborderless/CommunityForensics-DeepfakeDet-ViT/blob/main/README.md ·
  https://arxiv.org/html/2411.04125v1/ ;
  W2V2-AASIST (MIT):
  https://huggingface.co/SpeechAntiSpoofingBenchmarks/W2V2-AASIST
