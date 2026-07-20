# Meridian Deal Workspace

A working prototype built for the **Platform Product Manager** role at [VectorShift](https://www.vectorshift.ai) — the AI operating system for private market investors.

**Live: https://shanitnagre.github.io/meridian-workspace/**

## What this is

A small deal workspace for a synthetic private equity target, *Project Meridian* (a mid-market 3PL business). It mirrors the core bet VectorShift is built on: **every AI-generated claim is cited to the exact document and page, and every citation is verified before it's shown as fact.**

Four modules:

- **Ask the data room** — Q&A over a synthetic 13-page data room (CIM, financial summary, customer MSA). Click any citation to jump straight to the source page.
- **IC memo draft** — generates a first-pass investment committee memo section by section, live. Gaps the data room can't support become explicit open diligence questions instead of filler.
- **Risk register** — extracts key risks with severity, cited evidence, and the sharpest question to ask management next.
- **Audit log** — every AI action logged: pages retrieved, model, latency, citations verified vs. blocked. If it isn't logged, it didn't happen.

## Why it's built this way

The operating rule behind all of it: **LLMs for judgment, deterministic systems for facts.** The model drafts, classifies, and recommends — it never gets the final word on a number, a date, or a clause. Citations are checked against the actual corpus client-side; anything that doesn't verify is blocked and shown as an unverified flag, not rendered as a source.

This is the same pattern I've shipped in production: an LLM claims processing pipeline in healthcare (deterministic validation gates around model output, golden datasets, audit trails) that cut claim denial rates by ~30% and submission TAT by 45%. Different vertical, same platform problem — extraction accuracy, retrieval quality, and answers a human can trust enough to act on.

## Stack

- Static frontend (GitHub Pages)
- Cloudflare Worker proxy
- Groq (Llama 3.3 70B) for generation
- Retrieval, citation verification, and audit logging run entirely client-side for transparency — view source to see exactly how it works

## More

Full portfolio and other prototypes: [shanitnagre.github.io](https://shanitnagre.github.io)
Resume: [shanitnagre.github.io/Shanit_Nagre_CV.pdf](https://shanitnagre.github.io/Shanit_Nagre_CV.pdf)
LinkedIn: [linkedin.com/in/shanit-nagre-b1060917b](https://www.linkedin.com/in/shanit-nagre-b1060917b)
