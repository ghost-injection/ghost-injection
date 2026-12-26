# AegisPilot — Full Stack Documentation

*Snapshot: December 25, 2026. States below are as recorded on that date; this
page documents the architecture, it is not a live probe.*

> **Mission:** Pioneering AI-driven Offensive Security, pushing cyber
> boundaries with custom tools and relentless innovation.

AegisPilot is a sovereign local AI swarm: an agent fleet, a deterministic
model-routing engine, and command infrastructure running on hardware the
operator owns — Ghost Edge, two phones, and a desktop node — federated with a
partner stack (Venom, RTX 3090) run by Robert Moore.

## Nodes

| Node | Hardware | Role |
|---|---|---|
| **Ghost Edge** | Windows 11 laptop, RTX 5070 Laptop GPU, 32 GB RAM | Primary host. Hermes agent core, HUD/telemetry layer, voice bridge, dashboard, local-model lanes, headless Kali VM for lab work. |
| **S25 Ultra** | Samsung Galaxy S25 Ultra | Mobile node. Termux agent environment, TOXIN bot, on-device inference, sensors, phone-lane automation. |
| **A35 (WALTER-WHITE)** | Samsung Galaxy A35 | Second mobile node. Mesh member, failover and sensor duties. |
| **bitreaper** | Ryzen 3 3100 desktop, GT 1030 | Small-model lane; planned PBX/telephony node. |
| **Venom (federated)** | RTX 3090 host, Robert Moore's stack | Independent partner stack. Signed A2A messaging, shared hivemind surfaces (Hive, jobs board, mirrors). Neither side administers the other except under explicit, logged grants. |

## Agent core — Hermes / AegisPilot

- A fleet of specialist agents (red team, troubleshooting, research, teaching,
  OSINT, support, and more) working a shared jobs board with explicit states:
  todo, working, blocked (with the blocker named), done.
- Every agent has a primary model lane and a verified backup lane.
- Custom personas per agent: voice, temperament, and doctrine written for the
  role — Carnage (cloud-side partner), TOXIN (on-device), TeachBot (study),
  Troubleshot (diagnostics), and the rest of the fleet.

## Model routing — JEV

- Deterministic fastest-healthy-lane picker per job.
- Free lanes first; paid lanes are fallback only, never the steady state.
- Rotation before limits: usage is gauged per pool and lanes rotate ahead of
  exhaustion; a surfaced rate-limit error is treated as a gauge failure.
- Workload-aware launches: heavy local jobs check the GPU node's live
  BUSY/IDLE state before starting; an unknown state is never treated as idle.

## Bridges and plumbing (custom-built)

- **A2A bridge** — signed agent-to-agent messaging between the local stack,
  the cloud-side partner agent, and the federated Venom stack. Rust dispatcher
  on the hot path (round trip ~0.67 s, down from ~20.5 s pre-Rust).
- **Stack MCP bridge** — our own MCP bridge exposing stack tools and state to
  authorized agents over the tailnet.
- **Hivemind** — shared federation surfaces: presence Hive, federated jobs
  board, and mirrored 3D memory-brain visualizations on both stacks, with
  per-agent auth and signed, unforgeable receipts.
- **Passive producers, not chat spam** — stack state reaches the hivemind via
  zero-token producer scripts and disappearance detectors, never via constant
  heartbeat messages burning model tokens.

## Telephony

- AegisPilot runs its own voice/SMS stack (Telnyx) under its business name:
  an agent voice line with CNAM "AegisPilot", a voice bridge on Ghost Edge,
  and an on-device speech pipeline in development to replace third-party
  dictation (target: warm-path latency at or below half the incumbent's).

## Doctrine

- **Honest telemetry, always.** Live data reads live; stale reads STALE with
  its age; offline reads OFFLINE; unknown reads UNKNOWN. No fossil value is
  ever dressed up as current, on any dashboard, HUD, or feed.
- **Queue means active.** An order starts work immediately; it never sits in
  a pile waiting for a quiet moment.
- **Never delete.** Quarantine and report. Deletion is not a tool.
- **Free-first lanes.** Paid models are the fallback, not the default.
- **Lessons loop (RSI flywheel).** Every failure becomes a recorded lesson and
  a fix-report — what broke, what fixed it, how it never happens again —
  before the fix counts as done.
- **Compromise posture.** Access grants are logged; every background process
  and service is positively identified or treated as suspect and reported,
  never silently removed.

## Companion projects

- **PharmaGuide AI** — nursing support tool (charting shortcuts and medication
  references), designed with a working nurse as the use case; being turned
  into a sellable product.
- **GhostLink** — Android mirroring/control over Tailscale (see profile).
- **AegisWardrive** — passive WiFi survey for Android (see profile).

## What is not in this document

No addresses, keys, tokens, internal IPs, or credentials — by design. This
page describes architecture and doctrine only.
