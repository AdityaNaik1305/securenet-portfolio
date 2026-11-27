# SecureNet — Cryptography & Network Security Project Portfolio

An integrated intrusion detection, automated firewall response, and tamper-evident audit framework.

## 🌐 Live Portfolio Website
This repository is configured for **GitHub Pages**. 
Visit the published link: `https://<your-username>.github.io/<repo-name>/`

---

## 📖 Portfolio Pages
- **[Home (`index.html`)](index.html)** — Executive summary, core metrics, 20-second pitch, and system capabilities.
- **[Problem Statement (`problem.html`)](problem.html)** — The 3 structural gaps, 7 project objectives, and scope decisions.
- **[Architecture (`architecture.html`)](architecture.html)** — Virtual lab topology, packet pipeline flow, module map, and nftables policy.
- **[Detection Rules (`detection.html`)](detection.html)** — 5 detection algorithms (PS001, SF001, BF001, BF002, RA001), escalation formula, and guard rails.
- **[Cryptography (`crypto.html`)](crypto.html)** — AES-256-GCM, HMAC-SHA-256 audit chain, Argon2id, TLS 1.3, and RBAC matrix.
- **[Results (`results.html`)](results.html)** — Complete experimental results: Live lab, CICIDS2017 dataset (2.1M flows), PCAP replay, and 15/15 security checks.
- **[Limitations (`limitations.html`)](limitations.html)** — Transparent engineering boundaries and key project contributions.

---

## 🛠️ Tech Stack
- **Detection & IDS:** Python, Scapy (sliding-window flow trackers)
- **Firewall & Enforcement:** Linux `nftables` (stateful inspection, dynamic timed sets)
- **Cryptography:** AES-256-GCM, HMAC-SHA-256, Argon2id, TLS 1.3
- **Backend & Data:** FastAPI, PostgreSQL, WebSockets
- **Frontend Dashboard:** React, HTML5/CSS3 (Google Sites-style multi-page architecture)
- **Evaluation Dataset:** CICIDS2017 (Engelen-corrected flows)
