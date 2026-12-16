<div align="center">

# Harold Achiando

### Smart Contract Security Auditor

**Solana · AI Agents · RWA**

[![Solana](https://img.shields.io/badge/Solana-Anchor%20%7C%20Native%20Rust-9945FF?style=for-the-badge&logo=solana&logoColor=white)](https://solana.com)
[![AI Agents](https://img.shields.io/badge/AI%20Agents-Trust%20Boundaries-FF6B6B?style=for-the-badge)](https://)
[![RWA](https://img.shields.io/badge/RWA-Token--2022-00A3FF?style=for-the-badge)](https://)

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github)](https://github.com/colonelxy)
[![X](https://img.shields.io/badge/X-@yourhandle-000000?style=for-the-badge&logo=x)](https://x.com/colonelxy)
[![Email](https://img.shields.io/badge/Email-contact-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:harold2@proton.me)

</div>

---

> I audit Solana programs where the trust boundary has moved into **autonomous agents** that hold signing authority, and into **RWA tokens** built on Token-2022 extensions.
> Account validation, checked arithmetic, and CPI safety are the floor, not the ceiling. The findings below are proof, not promises.

---

## 📋 Featured findings

| # | Target | Severity | Finding | Proof |
|---|---|---|---|---|
| 1 | Arena — `vault` (2027-03) | ![High](https://img.shields.io/badge/High-orange) | Missing PDA validation on `withdraw` — arbitrary user can drain any vault | [PoC →](competitive-audits/2027-03-arena-vault/) |
| 2 | Shadow — `agent-policy` (2027-04) | ![High](https://img.shields.io/badge/High-orange) | No deterministic gate between LLM output and CPI execution | [Report →](shadow-audits/2027-04-agent-policy/) |
| 3 | Shadow — `rwa-mint` (2027-02) | ![Medium](https://img.shields.io/badge/Medium-yellow) | Permanent delegate not checked on thaw — issuer can reclaim any holder's tokens | [Report →](shadow-audits/2027-02-rwa-mint/) |
| 4 | Arena — `lend` (2027-05) | ![Medium](https://img.shields.io/badge/Medium-yellow) | Rounding direction favors withdrawer — dust accumulation exploitable at scale | [PoC →](competitive-audits/2027-05-arena-lend/) |
| 5 | Research — PDA seeds | ![Info](https://img.shields.io/badge/Research-blue) | Seeds-as-authority: when `find_program_address` is called with attacker data | [Note →](research/) |

> 📌 **Replace the rows above as you produce real findings.** Keep this table to 5–7 entries — the ones you'd want a reviewer to read first.

---

## 🗺️ Repository map

| Folder | What lives here | Start here if… |
|---|---|---|
| [`audits/`](audits/) | Professional / NDA'd engagements (public or anonymized) | You're evaluating me as a hire |
| [`competitive-audits/`](competitive-audits/) | Arena, Code4rena, Sherlock, Cantina submissions | You want a track record of valid findings |
| [`shadow-audits/`](shadow-audits/) | Self-directed audits of live protocols | You want depth in Solana / agents / RWA |
| [`methodology/`](methodology/) | My audit checklists and frameworks | You want to see how I think, not just what I found |
| [`research/`](research/) | Vulnerability write-ups and notes | You want my reasoning on a specific class |

---

## 🔬 Methodology (the differentiator)

Three living documents — my specialist thesis for each domain:

- **[Solana audit checklist](methodology/solana-checklist.md)** — the 10-question pass run on every handler: accounts, signers, PDAs, arithmetic, failure paths, CPI, state consistency, compute, RWA, agents.
- **[Agent security framework](methodology/agent-security-framework.md)** — the LLM → tool → program → state trust boundary model, prompt-injection surfaces, and the policy-gate question.
- **[RWA / Token-2022 control matrix](methodology/rwa-token2022-controls.md)** — permanent delegate, freeze authority, transfer hook, confidential transfers: who can call, what state changes, what assumption breaks.

---

## 🛠️ How I work

┌───────────────┐
│ RECON │ read the README, list instructions + accounts
└───────┬───────┘
▼
┌───────────────┐
│ MODEL │ one sentence per handler: what it does, what it assumes
└───────┬───────┘
▼
┌───────────────┐
│ CHECK │ run the 10-question checklist against each handler
└───────┬───────┘
▼
┌───────────────┐
│ EXPLOIT │ write a PoC for every High and Critical
└───────┬───────┘
▼
┌───────────────┐
│ REPORT │ root cause, impact, repro, fix, severity
└───────────────┘


Every finding in this repo follows the same standard: **root cause, impact, reproducible test, suggested fix.** A finding without a PoC is an opinion. A finding with a PoC is proof.

---

## 📬 Contact

- **Email:** you@example.com
- **X / Twitter:** [@yourhandle](https://x.com/colonelxy)
- **Website:** [yourname.xyz]([https://yourname.xyz](https://harold-portfolio.netlify.app) *(the 30-second layer in front of this repo)*

**Available for:** Solana program audits · Agent-driven protocol reviews · RWA / Token-2022 token reviews.

---

<div align="center">

*This repository is a living index. Every folder is a promise that the next finding will be here too.*

</div>

MIT License

Copyright (c) 2026 [Harold]

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
