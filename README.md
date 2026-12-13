# PRAHARI प्रहरी — the sentinel agent that catches the fake before it spreads

**CyberPeace Foundation ISR Innovation Hackathon | Defence Intelligence Summit 2027**
(Shaastra, IIT Madras) · **Track 1: Agentic AI Tools** · Team **abhiyadavj2006**
Abhi Yadav, BTech CSE, GOEL Institute of Technology and Management, Lucknow

- **Live demo:** https://abhiyadavj2006-del.github.io/prahari-cyberpeace-isr/
- **Source code:** https://github.com/abhiyadavj2006-del/prahari-cyberpeace-isr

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

- **No single detector works in the wild.** Open-source detectors lost ~50% AUC on
  video in Deepfake-Eval-2024 vs academic benchmarks; heavy compression cut one
  FaceForensics++ detector from 99.26% to 81.00%. So Prahari fuses independent
  signal families instead of trusting one model.
- **Provenance first, pixels second.** C2PA Content Credentials and AI watermarks
  are checked before forensics — cheap and strong when present. Their absence is
  never treated as proof of a fake (most Indian local media has no credentials).
- **The claim matters as much as the media.** A real photo with a false caption is
  still manipulation. Hindi / Hinglish / English claims are extracted and checked
  against a fact-check knowledge base.
- **Honest uncertainty.** Evidence is fused in log-odds space with reliability
  weights; forensics votes are scaled down when compression has destroyed the
  evidence. Posterior 35–65% (or thin evidence) → **Uncertain — escalate to a
  human**, with the ledger attached. Prahari never forces a verdict. Round-1
  weights are hand-set and labelled as such; the finale build replaces them with
  a learned logistic-regression stacker + Platt calibration, reported with ECE
  (expected calibration error) — published tests show naive majority voting gains nothing and
  Dempster–Shafer fusion more than doubles calibration error, so we use neither.
- **Hindi-first.** Explanations, verdict labels and correction drafts work in
  Hindi and Hinglish, not as an afterthought translation.

## Demo (this folder)

Open `index.html` in any browser — it is a single self-contained file, works
offline, and makes zero external requests.

- **Run Prahari** processes the 12-item simulated feed; **Step** goes one item at
  a time (highest triage risk first); filters, evidence ledgers, Hindi toggle and
  a ground-truth label toggle are built in.
- The feed items, personas and per-signal values are **simulated** to show the
  workflow end-to-end. The triage scoring, evidence fusion, confidence and
  abstention logic are the real design and run live in the browser.
- Sources live in `.src/` (`app.js`, `style.css`, `page.template.txt`);
  rebuild with `python3 .src/build.py`.

## Roadmap to the 3 Jan 2027 finale

1. Plug real detectors into the Forensics stage (pretrained face/voice models,
   lip-sync offset, metadata/encoder checks) behind the same signal interface.
2. Real provenance checks (C2PA verification, watermark detection, earliest-seen
   reverse search) and a live fact-check knowledge base.
3. Evaluate on a held-out simulated feed: per-class precision/recall, abstention
   rate, latency — reported honestly, including failures.
4. Harden the alert layer: risk-ranked queue, Hindi correction drafts, audit log
   export for human reviewers.

## Rules compliance

Simulated feed only · no live scraping · no real personal data · sandbox only ·
original work · ready to open-source if selected.
