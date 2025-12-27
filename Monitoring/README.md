# Agent-Driven Project Monitoring

A minimal project monitoring system for **agent-based development**.

This project solves a common problem in AI/agent workflows:

> Agents execute tasks well, but project progress is hard to see.

![](./Pic/Screenshot%20from%202025-12-25%2018-56-01.png)

---

## Core Idea

- The dashboard is **pre-built**
- The agent **never touches UI**
- The agent only updates **one JSON file**
- Humans always see:
  - what is done
  - current state
  - next steps

---

## Structure

```

Monitoring/
├── Monitoring.html # Pre-designed dashboard
├── dashboard-data.json # Agent-updated progress state
└── Guidline/
├── monitoring-and-progress.json
└── monitoring-and-progress.toon

```

---

## How It Works

1. Open `Monitoring.html`
2. Agent runs tasks
3. Agent updates `dashboard-data.json`
4. Progress is instantly visible

---

## Why Use This

- Zero UI logic in agents
- Very low token usage
- Deterministic progress reporting
- Works with `spec-kit`, `openspec`, and similar tools

---

Built for developers who want **clear project visibility in agent-driven systems**.
