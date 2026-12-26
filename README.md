<div align="center">
  <img src="./doom-terminal.gif" alt="doom terminal banner" width="900" />

  # ghost-injection

  **Security tooling, local AI systems, and operator interfaces - built to run on hardware I own.**
</div>

---

I build things that hold up when the network is hostile and the cloud is someone else's
computer: Android control planes over private tunnels, WiFi survey instruments,
single-file incident utilities, and a sovereign local AI swarm that runs its own
agents on my own machines.

> **Stack mission:** Pioneering AI-driven Offensive Security, pushing cyber
> boundaries with custom tools and relentless innovation.

*Note: this account went dark for a stretch while the stack was built and run
offline on local hardware. Everything below is what got built in the dark —
the stack itself never stopped running.*

## AegisPilot — the full stack

A sovereign AI swarm: an agent fleet, a deterministic model-routing engine, and
command infrastructure, all running on hardware I own instead of rented cloud AI.

**Nodes**

| Node | Role |
|---|---|
| **Ghost Edge** | Primary host — Windows 11, RTX 5070 Laptop GPU. Runs the Hermes agent core, the HUD/telemetry layer, voice bridge, and the local-model lanes. |
| **S25 Ultra** | Mobile node — Termux agent environment, TOXIN bot, on-device inference and sensors. |
| **A35 (WALTER-WHITE)** | Second mobile node — mesh member, failover and sensor duties. |
| **bitreaper** | Desktop node — small-model lane and planned PBX duties. |
| **Venom (federated)** | Partner stack on an RTX 3090, run by Robert Moore. Linked by signed agent-to-agent messaging and a shared hivemind — two independent stacks, one federation. |

**Agents and engines**

- **Hermes / AegisPilot** — the agent core on Ghost Edge: a fleet of specialist
  agents (red team, troubleshooting, research, teaching, OSINT, support) working
  a shared jobs board.
- **Carnage** — the cloud-side partner agent: memory, verification,
  follow-through, and the bridge to the local stack.
- **JEV** — deterministic model-routing engine: picks the fastest healthy lane
  per job, rotates before limits hit, free lanes first, paid lanes as fallback only.
- **A2A bridge** — signed agent-to-agent messaging between the local stack, the
  cloud side, and the federated Venom stack, with a Rust dispatcher on the hot path.
- **TOXIN** — on-device Telegram bot on the S25, running local models.

**What we build**

- **Custom personas** — every agent runs a persona written for its job: voice,
  temperament, and doctrine tuned per role, not one generic assistant skin.
- **Custom agents, deployed** — specialist agents built and deployed across the
  nodes: red team, troubleshooting, research, teaching, OSINT, support, and more,
  all working a shared jobs board.
- **Custom tooling** — our own operator tools (see Shipped below): process
  hunters, popup radars, WiFi survey, Android control planes.
- **Custom MCP bridges** — we write our own MCP bridges and agent-to-agent
  plumbing to wire models, tools, and stacks together on our terms, including
  the signed A2A bridge and the Stack MCP bridge into the local swarm.

**Doctrine**

```text
own the inference     → local models first, cloud only when it is the right tool
own the transport     → Tailscale or nothing; no vendor relay sees the screen
honest telemetry      → live data reads live; stale reads STALE; unknown reads UNKNOWN
queue means active    → an order starts work immediately, it does not sit in a pile
never delete          → quarantine and report; deletion is not a tool
```

## Shipped

| Repository | What it does |
|---|---|
| [**GhostLink**](https://github.com/ghost-injection/GhostLink) | Mirror and control Android from Windows over Tailscale. No USB, no port forwarding, no relay, no root. Native helper APK + themed scrcpy controller. |
| [**AegisWardrive**](https://github.com/ghost-injection/AegisWardrive) | Passive WiFi survey for Android: sweep, score, map, export KML/CSV. No root, no monitor mode - it reads what the OS already broadcasts. |
| [**CarnageSentinel**](https://github.com/ghost-injection/CarnageSentinel) | Native Windows GUI that hunts backgrounded PowerShell, cmd, python and WSL processes — resolves window suppression, sockets, parent chains. |
| [**ghost-edge**](https://github.com/ghost-injection/ghost-edge) | Animated cursor themes and a click-through particle overlay for Windows 11, with a PyQt6/X11 port. Owns system cursors, shell accent, and a live wireless-telemetry HUD painted behind the pointer. |
| [**reaper**](https://github.com/ghost-injection/creative-projects/tree/main/reaper) | Single-file process hunter for Windows and Linux. Find by name, port, or command line; kill the exact set with a dry run first. |
| [**pid-sniper**](https://github.com/ghost-injection/AI-Research-OffSec/tree/main/pid-sniper) | Click a window, get its PID, parent, path, and class. Plus a popup radar that logs new dialogs as they appear. |
| [**CipherShell Memory**](https://github.com/ghost-injection/CipherShell-Memory) | Private Obsidian vault used as durable memory for Codex, Hermes, Claude Code, and local model lanes. |
| [**a2a-bridge**](https://github.com/ghost-injection/a2a-bridge) | Private. The signed agent-to-agent bridge between the local swarm and the cloud side. |

## Running, not published

`picobot-v2` - autonomous Telegram operator bot: local Ollama inference, twelve agent
roles, AES-256-GCM config vault, SQLite state, stdlib dashboard, three-tier SD imaging.
Private.

The AegisPilot stack itself — Hermes agent core, OpenBot fleet, JEV routing,
hivemind federation — runs live on the nodes above. Full architecture notes live
in [STACK.md](./STACK.md).

## How I build

```text
own the inference        → local models first, cloud only when it is the right tool
own the transport        → Tailscale or nothing; no vendor relay sees the screen
ship the smallest thing  → one file beats a deployment ceremony
state the limits         → a README that hides failure modes is marketing
```

## Stack

```text
python · java · bash              sqlite · systemd · obsidian
ollama · llama.cpp · codex        android (adb, scrcpy, foreground service)
pi 5 · tailscale · windows        nmap · rustscan · ghidra
```

## Contact

- GitHub: [@ghost-injection](https://github.com/ghost-injection)
- Email: `ghost.injection@proton.me`

<div align="center">
  <sub>hack the planet. keep the mask on.</sub>
</div>
