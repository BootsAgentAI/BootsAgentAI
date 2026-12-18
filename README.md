![BootsAgentAI banner](./assets/banner.jpeg)

I'm a Principal AI Engineer who builds production AI systems on governed infrastructure.  Over the last year I architected and shipped three production multi-tenant AI systems (askboots.com, myboots.ai, agentboots.ai) on Postgres row-level security, pgvector, queue-backed workers, and blocking CI — 300+ structural commits in a 90-day window without loosening the gate. 

Before that, I was senior technical lead and architect on McHire at McDonald's, the conversational AI hiring platform serving 14,000 restaurants and 200,000 annual hires, across engineering, vendor, and operations teams.

I build guardrails as engineering, not as afterthoughts. My bilingual voice + RAG system treats an empty retrieval as a bug (full-text fallback, org-scoped cosine similarity, source-traceable chunks), and every one of its 37 tables ships RLS through a single reviewable pattern with server-side identity resolution. I wrote the post-incident voice audit that now governs that surface — prompt-injection defense and behavioral guardrails for agentic workloads are problems I've already debugged in production, not slideware. I triaged 27 dependency alerts to zero and closed the queue with a grouped Dependabot config so it cannot silently rebuild; I operate Sentry across runtimes with fail-loud entrypoints and a documented incident-response path. My agent pipeline runs on a separate orchestrator service with internal auth and SSRF protection, typed handlers, retries, timeout handling, a kill switch, and per-job audit logging — lineage-stamped traces are how I already think.

I raise the bar with safe AI: one house pattern on every authenticated route (session → parse → validate → rate limit → org-scoped query → audit entry), branch-per-change, lint/typecheck/RLS/build/audit all blocking, and handoff docs bundled in the same commit so the receiving team can own and operate what I ship.

— Damara Carlentine · damaracarlentine@gmail.com · damara@bootsagentai.com . 630.449.9288 · linkedin.com/in/bootsonthegroundai · bootsai.app

