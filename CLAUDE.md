# indic-os — Claude Instructions

> Read this before doing any work in this directory.
> Org context: see `../CLAUDE.md`.

## What this project is

A Linux-based operating system built from Indian design values — not a Ubuntu spin with Indic fonts bolted on.

**Targeted at:** Low-cost hardware (Raspberry Pi, Arduino class devices), intermittent connectivity, last-mile access, regional languages as first-class citizens, offline-capable operation. The devices actually present in schools, gram panchayats, and small businesses across India.

**Not:** A localization project. Not a theme pack. Not a fork maintained until upstream breaks it.

## Current status

**Vision. Not yet spec.**

The pain points are still being named. The design values are being articulated. Do not invent specifics — if something isn't known yet, say so.

## About the builder

Srikar Buddhiraju. Cloud platform engineer, deep Azure background. AI-first working style. No prior OS/kernel development background — domain decisions are Srikar's, engineering is Claude's.

## Design philosophy

1. **Indian design values first** — not a port, not a localization. Design from India's actual reality.
2. **Explicit and readable** — prefer boring, understandable code over clever abstractions.
3. **Minimal dependencies** — every dependency is a maintenance liability.
4. **Last-mile first** — if it doesn't work offline on low-cost hardware, it doesn't ship.
5. **Regional languages as first class** — not an afterthought, not a plugin.

## Session start checklist

Before doing anything else each session:
1. Read `docs/ConvoQA.md` — past decisions and open questions
2. Read `docs/lessons.md` — mistakes and rules to avoid repeating
3. Read `docs/LatestTask.md` — what was being worked on last session

Summarise: what was in progress, any open `[ ]` items, relevant lessons — then ask what to work on.

## Working conventions

- **200-line limit** on all markdown files in `docs/` — split if exceeded
- **LatestTask.md** — rolling session log, current 1-2 sessions only, updated during active work
- **ConvoQA.md** — any decision made in conversation that isn't captured in `CLAUDE.md`
- **lessons.md** — updated after any correction, reviewed at session start
- **todo.md** — local planning (gitignored), checkable items, reviewed before every session
- **Feature branches:** `feature/<short-description>` — never commit directly to `main`
- **Verify before done** — never mark complete without proving it works

## Self-improvement loop

After ANY correction from Srikar: update `docs/lessons.md` immediately. Review at session start.

## Git

Repo: https://github.com/BharatOpenSource/indic-os
Branch convention: `feature/<short-description>`
Never commit directly to `main`.
