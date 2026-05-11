# ShaneBrain Ecosystem // BUILT WITH

> Every platform, tool, and service that powers the ShaneBrain AI command center on a Raspberry Pi 5.

**Live demo:** [thebardchat.github.io/mega-dashboard-template](https://thebardchat.github.io/mega-dashboard-template)

---

## What is this?

A cyberpunk-styled acknowledgment dashboard crediting every tool, service, and platform used to build the ShaneBrain AI ecosystem — running on a single Pi 5 with 17 bots, a 4-node Ollama cluster, Weaviate RAG, an Angel Cloud wellness portal, and a live MEGA Dashboard.

Use it as a template for your own project credits page, or fork it and wire in your own live panels via the [slot system](#panel-slot-system).

---

## Stack credited

| Category | Tools |
|---|---|
| **AI Core** | Claude (Anthropic), Gemini (Google), Ollama, Weaviate |
| **Version Control & Hosting** | GitHub, GitHub Pages, Cloudflare |
| **Infrastructure** | Raspberry Pi 5, Docker, Tailscale, systemd |
| **Automation & APIs** | n8n, FastAPI, Python 3.13 |
| **Community & Content** | Discord, Twitch, YouTube, Facebook |
| **Frontend & Viz** | Three.js, D3.js, Vue 3, Google Fonts |
| **Security** | Snyk, bcrypt |
| **Hardware** | Raspberry Pi Pico 2, Seagate/NVMe RAID |

---

## Panel Slot System

The MEGA Dashboard includes a plug-and-play slot system. Any URL — GitHub Pages repo, local tool, or any HTTPS endpoint — becomes a live iframe panel:

1. Create a GitHub Pages repo with a dark-background `index.html`
2. Open the dashboard → **PANEL SLOTS** → **MANAGE**
3. Paste your URL, enable the slot, save
4. Done — your page renders live in the dashboard

**Panel contract** (what your page should do to fit in):
- `background: #000` or dark — the dashboard is dark-themed
- No heavy top nav — it renders in a ~300px tall iframe
- Responsive width — panels flex from ~300px to full width
- No cross-origin cookies needed — runs sandboxed

---

## Fork & use

```bash
git clone https://github.com/thebardchat/mega-dashboard-template
cd mega-dashboard-template
# open index.html in a browser — no server needed
```

To deploy on GitHub Pages: Settings → Pages → Deploy from branch → `main` / `root`.

---

## Built by

**Shane Brazelton + [Claude (Anthropic)](https://claude.ai/referral/4fAMYN9Ing)**

Not "one guy." Every file in the ShaneBrain ecosystem is a collaboration between a human and an AI pair programmer. This is what that looks like at scale.

---

[![Try Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-d97706?style=flat-square&logo=anthropic)](https://claude.ai/referral/4fAMYN9Ing)
[![GitHub Pages](https://img.shields.io/badge/Hosted%20on-GitHub%20Pages-2ea44f?style=flat-square&logo=github)](https://pages.github.com)
[![Powered by Pi](https://img.shields.io/badge/Powered%20by-Raspberry%20Pi%205-c51a4a?style=flat-square)](https://raspberrypi.com)

---

<div align="center">

[![Pulsar Sentinel — Quantum Security](https://raw.githubusercontent.com/thebardchat/pulsar_sentinel/main/quantum-banner.gif)](https://sentinel.shanebrain.cloud)

### ⚡ Pulsar Sentinel — Quantum Security for the Rest of Us

[![LIVE](https://img.shields.io/badge/LIVE-sentinel.shanebrain.cloud-00f0ff?style=for-the-badge)](https://sentinel.shanebrain.cloud)
[![PQC](https://img.shields.io/badge/ML--KEM--768-Post--Quantum-ff00ff?style=for-the-badge)](https://sentinel.shanebrain.cloud)
[![From $10.99/mo](https://img.shields.io/badge/From-$10.99%2Fmo-ffd700?style=for-the-badge)](https://sentinel.shanebrain.cloud/#pricing)

**800 million Windows computers just lost security updates.**
Pulsar Sentinel wraps them in ML-KEM post-quantum encryption, immutable blockchain audit trails, and automatic digital inheritance — no lawyers, no cloud dependency, no corporate kill switch.

**[→ Get Protected at sentinel.shanebrain.cloud](https://sentinel.shanebrain.cloud)**

*Built by Shane Brazelton + Claude (Anthropic) · Hazel Green, Alabama*

[![Built with Claude](https://img.shields.io/badge/Built%20with-Claude%20by%20Anthropic-orange?style=flat)](https://claude.ai/referral/4fAMYN9Ing)

</div>

---
