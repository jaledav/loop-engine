# Loop Engine

Loop Engine is an autonomous document collection system. It works out which documents a project still needs, reads what comes in, and chases the right people by email until the pack is complete. A human approves the steps that matter.

**Live: [loop-engine-chi.vercel.app](https://loop-engine-chi.vercel.app)**

> © 2026 Jack David. Loop Engine is a private product. This page describes it and links to the live app. The source code is not public.

## What it does

Teams that assemble packs of required documents usually chase them by hand: a spreadsheet of who owes what, reading each file to check it is the right one, then reminder after reminder. Loop Engine automates that loop.

You define the set of documents a project needs. As files arrive, uploaded or forwarded in by email, an LLM classifies each one against the required document types, scores how complete it is, and flags gaps, expired files, and mismatches. For anything missing or insufficient, it drafts a follow-up email to the named owner, sends on approval, tracks replies, and repeats on a schedule until every item is in and accepted.

## Who it is for

- **Auditors and assurance teams** collecting evidence packs from many stakeholders
- **Project and programme managers** gathering deliverables and sign-offs across a project
- **Due diligence and deal teams** assembling data-room documents under deadline
- **Onboarding, compliance, and KYC teams** collecting paperwork from clients or vendors

In short, anywhere the job is to collect a defined set of documents from a lot of people and keep chasing until it is complete.

## Why it is useful

- **Removes the manual chase.** The system tracks what is outstanding and follows up automatically, so nobody has to keep a chase spreadsheet alive.
- **Reads the documents, not just the filenames.** LLM classification and a completeness score catch the wrong file, an expired certificate, or a half-finished form before a person wastes time on it.
- **Keeps humans in control where it matters.** It is autonomous except for two checkpoints: confirming a document is acceptable, and approving a follow-up before it sends. Nothing goes out unreviewed.
- **Handles messy inputs.** Documents can be uploaded or emailed in, parsing falls back through three tiers (local, OCR, LlamaParse), and duplicates are caught by content hash.

## Using it

Loop Engine is a hosted web app. There is nothing to install. Try it at [loop-engine-chi.vercel.app](https://loop-engine-chi.vercel.app):

1. Sign up and create a workspace for your project.
2. Define the documents the project needs, or start from a template.
3. Upload files, or forward them in to the workspace by email.
4. The system classifies each document, scores its completeness, and flags gaps.
5. Review anything it is unsure about, and approve the follow-up emails it drafts.
6. It sends and re-sends on a schedule, and the pack fills up until it is complete.

## Tech stack

- **Frontend**: Next.js 14 (App Router), TypeScript, Tailwind CSS
- **UI**: shadcn/ui components, Lucide icons
- **Database**: Supabase (Postgres, auth, storage, pgvector)
- **Parsing**: Modal.com (Python) with 3-tier fallback (local, OCR, LlamaParse)
- **Classification and drafting**: DeepSeek V3 (OpenAI-compatible API)
- **Embeddings**: OpenAI text-embedding-3-small
- **Email**: Resend, plus Gmail and Microsoft Graph for OAuth inbox integration
- **Scheduling**: server-side cron endpoint for the always-on chase

## How it was built

This project was built with an autonomous, completion-driven agent loop in Claude Code, one vertical slice at a time. Each slice had a written spec with a "Definition of Done". The loop implemented it, ran the build and tests, fixed its own errors, and iterated until the criteria passed before moving to the next slice.

That build method is separate from the product. At runtime the app runs on its own, with no dependency on Claude Code or any local tooling.

Document classification started on Anthropic's Claude (Sonnet) in an earlier stage of the build, then migrated to DeepSeek V3 to cut inference cost sharply once the approach was proven. Live classification and follow-up drafting now run on DeepSeek, with OpenAI used for embeddings.

---

Built by Jack David.
