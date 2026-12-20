<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light-v2.svg" />
    <img src="./assets/hero-dark.svg" alt="ceylan — backstage AI execution and local-first safety systems" width="100%" />
  </picture>
</div>

<br />

### Flagship — [WishGhost](https://github.com/wonceylan-cmd/WishGhost)

> **Make a wish. A ghost does it on your phone — without touching your screen.**

An AI agent executor for Android built around three non-negotiable boundaries: **invisible execution**, **zero-trust transport**, and **deterministic on-device safety**.

<div align="center">
  <br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/wishghost-arch-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/wishghost-arch-light.svg" />
    <img src="./assets/wishghost-arch-dark.svg" alt="WishGhost architecture: AI brain to blind relay to Android virtual display and safety gate" width="100%" />
  </picture>
  <br />
</div>

| Pillar | Mechanism | Guarantee |
| :--- | :--- | :--- |
| **Virtual Second Display** | Background display, isolated input focus | Agents operate backstage; your main screen and keyboard stay untouched, even screen-off. |
| **Blind E2E Relay** | Outbound WSS from device, end-to-end encrypted payload | No PC or ADB tether required; the relay forwards ciphertext only and sees nothing. |
| **On-Device Safety Gate** | Four-tier local policy: allow · confirm · handoff · refuse | Payment, banking, OTP, password and privilege escalation are blocked in the phone — not the prompt. |
| **Event-Driven Control** | Accessibility tree + on-device OCR + UI-change events, exposed over MCP | Signal-driven rather than polling; any MCP-compatible brain can drive it. |

<br />

### Engineering Principles

```text
01 / Backstage over interruption   — Automation should never hijack focus or flash the user's glass.
02 / Ciphertext over trust         — Transport relays are untrusted pipes; keys never leave endpoints.
03 / Phone gates over prompt hope  — High-risk actions fail closed locally, regardless of what an LLM asks.
```

<br />

### Stack & Primitives

<kbd>Android Internals</kbd> &nbsp; <kbd>VirtualDisplay</kbd> &nbsp; <kbd>AccessibilityService</kbd> &nbsp; <kbd>Shizuku</kbd> &nbsp; <kbd>On-Device OCR</kbd> &nbsp; <kbd>WSS / E2EE</kbd> &nbsp; <kbd>MCP</kbd> &nbsp; <kbd>Python / SQL</kbd>

<br />

---

<div align="center">
  <sub><code>ceylan</code> · <a href="https://github.com/wonceylan-cmd/WishGhost">WishGhost</a> · Built for quiet execution.</sub>
</div>
