## Hi, I'm Aditya

**Applied AI student (B.Sc.) at TH Rosenheim, building AI systems that make decisions you can check.**
LLM agents with guardrails, explainable ML for fraud and anti-money-laundering, and tools for EU AI Act compliance. Based in Munich / Rosenheim.

**Open to Werkstudent roles in AI, ML and data.**

[LinkedIn](https://www.linkedin.com/in/aditya-singh-shekhawat) · adityasinghshekhawat000@outlook.com

---

### Projects

| Project | What it does | Result |
|---|---|---|
| [**AI Act Compliance Copilot**](https://github.com/AdityaShekhawat0504/ai-act-compliance-copilot) | Generates EU AI Act Annex IV technical documentation from Hugging Face model cards. Two-pass LLM pipeline: extract, then verify every field against the source. v2 adds an evidence pack that maps a SaaS product to its AI Act role, risk tier and Article 50 obligations. | **0% hallucination** (at 28% field coverage) vs. 37% for a plain LLM baseline, across 10 models. Fills only what it can prove. |
| [**Export Agent**](https://github.com/AdityaShekhawat0504/export-agent) | FastAPI service that classifies shipments into HS codes with an LLM, checks sanctions and returns approve / review / block with a stored reason. | Memory of human-verified answers skips the LLM on repeat products. Uncertain cases go to a human instead of being guessed. |
| [**Privacy-First Banking Compliance Layer**](https://github.com/AdityaShekhawat0504/Privacy-First-Banking-Compliance-Layer) | Lets banks train AML models without exposing personal data: HMAC pseudonymisation, IBAN tokenisation, CTGAN synthetic transactions, SHAP explanations. | Model trained only on synthetic data: **0.806 AUC** (real-data ceiling 0.931). |
| [**Explainable AML on the Elliptic Graph**](https://github.com/AdityaShekhawat0504/elliptic-aml-gnn) | GraphSAGE GNN vs. XGBoost on 203k Bitcoin transactions, with GNNExplainer subgraphs an investigator can read. | Found **16 illicit transactions** the feature-only model missed. |
| [**Veritas**](https://github.com/AdityaShekhawat0504/Veritas) | Turns an investment memo into a structured thesis and its assumptions, checks each assumption against current web sources with citations, keeps an integrity score, and alerts when the evidence turns. | [Live product](https://veritas-rose-beta.vercel.app). Pitched at IDEAchallenge 2026. |
| [**Fraud Detection Dashboard**](https://github.com/AdityaShekhawat0504/Fraud-detection) | Flask app scoring card transactions 0–100 with IsolationForest and a plain-English reason for each flag. Single and batch CSV mode. | **ROC-AUC 0.957** on a held-out test set (Kaggle, 284,807 transactions, 0.17% fraud), trained without labels. |
| [**payeelock**](https://github.com/AdityaShekhawat0504/payeelock) | Verification of Payee for stablecoin payouts: signs only to wallets that are provably bound to the payee, with verifiable receipts. | Replayed **55 real address-poisoning losses** (~$668k): payeelock would have signed **none** of them. |
| [**agent-blackbox**](https://github.com/AdityaShekhawat0504/agent-blackbox) | Tamper-evident flight recorder for LLM agents: hash-chained logs (EU AI Act Art. 12), PII pseudonymisation, deterministic replay and regression tests. | Detects **100%** of 6,000 simulated log tampering attacks with HMAC and an anchored head, at 43.5 µs per logged event (without fsync). |
| [**sortie**](https://github.com/AdityaShekhawat0504/sortie) | Post-flight forensics for PX4 drone logs, with a fault-injection benchmark that measures every check. | Catches **100%** of injected GPS, EKF, vibration and motor faults on real flight logs, with **0** false alarms on healthy manoeuvres. |
| [**RAG Docs Assistant**](https://github.com/AdityaShekhawat0504/rag-docs-assistant) | Answers questions only from your PDFs, with page citations and a grounding check that flags unsupported sentences. | **100% hit@5** retrieval on EU AI Act questions; refused **3 of 3** out-of-scope questions. |
| [**Tiny Diffusion**](https://github.com/AdityaShekhawat0504/Tiny-diffusion) | DDPM trained from scratch on CIFAR-10, plus a DDPM vs. DDIM sampler ablation. | Stochastic DDIM (100 steps) matched DDPM quality at **4× the speed**. |
| [**GenTexLab**](https://github.com/AdityaShekhawat0504/GenTexLab) | Benchmarks Stable Diffusion for seamless, tileable textures with seam, tiling, FFT, CLIP and stability metrics. | Showed that Stable Diffusion textures look realistic but do not tile reliably (seam score 0.80–0.92 by material). |
| [**RoboTank**](https://github.com/AdityaShekhawat0504/robocodedesign) | 1v1 Robocode tank in Java: wave surfing, kNN targeting, energy management. | Wins **73%** of rounds against the strong reference bot Diamond. |

---

### Tech

**Languages and data:** Python (pandas, NumPy), SQL, PostgreSQL, Java, TypeScript
**ML:** scikit-learn, PyTorch, PyTorch Geometric, XGBoost, Hugging Face Diffusers
**LLMs:** OpenAI API, structured outputs (Pydantic), agents with rule layers and memory, RAG
**Explainability and governance:** SHAP, GNNExplainer, EU AI Act, GDPR, BaFin / EBA guidelines
**Apps and tooling:** FastAPI, Flask, Streamlit, Next.js, Docker, GitHub Actions

---

### Also

- Head of the Student Board, **Mind Makers Masterclass** (Gründungshub Oberbayern): real business problems with partner companies.
- Pitched at the **IDEAchallenge**, TH Rosenheim, in 2025 and 2026.
- Languages: English (C1), German (B2, daily at work), Hindi (native).
