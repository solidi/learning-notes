# Link Context: `mentoring/shared-links.md`

This document explains the *what* and *why* behind [mentoring/shared-links.md](../mentoring/shared-links.md). It is meant to be a living reference that captures the intent of the shared-links collection and guides how it should grow over time.

## Summary

`shared-links.md` is a curated, topically-organized bookmark library of essays, tools, books, and reference material about software engineering, engineering management, and professional craft. It is not prose — it is a categorized list of external links grouped under ~60 headings (Discipline, Testing, Git, Engineering Management, Product Management, Versioning, Career Growth, Security, and many more).

The collection reflects the perspective of an experienced engineer who has moved into (or mentors toward) leadership. It blends deep technical references (Bash pitfalls, CORS, regex tools, testing pyramids) with people-and-process material (1:1s, remote management, onboarding culture decks, career frameworks) and a notably large, almost playful "Versioning" section that shows a taste for the culture and folklore of the craft, not just its mechanics.

## Who it targets

- **Primary audience — mentees and growing engineers.** It lives under `mentoring/`, so its first job is to be a reading list a mentor hands to someone leveling up. It points them toward foundational thinking (discipline, testing, git hygiene, writing) rather than just how-to tutorials.
- **Secondary audience — engineers moving toward leadership.** Heavy coverage of engineering management, managing up, product management, remote work, and career growth targets people transitioning from IC to lead/manager roles.
- **The author themselves.** It doubles as a personal knowledge base / bookmark vault — a place to park links worth revisiting and sharing again.

## What it says (the implicit point of view)

Read as a whole, the file argues a philosophy:

- **Craft and discipline matter more than any single technology.** The top sections are about *how to work* (Zen programmer rules, Boy Scout Rule, AHA/SLAP principles, optimize for simplicity) rather than specific frameworks.
- **Communication and writing are core engineering skills.** Dedicated Writing/Blogging, Documentation, and Reading sections treat learning-in-public and clear expression as part of the job.
- **People systems are engineering systems.** Management, onboarding, remote work, and career growth get as much shelf space as code, signalling that scaling people is treated with the same rigor as scaling software.
- **Curiosity and humor are welcome.** The sprawling versioning list and "Programming Philosophy" (Tao of Programming) entries show that culture and delight are part of a healthy engineering identity.

## Who it is for (one line)

A mentor's shareable reading list for engineers who want to grow from writing good code into thinking well about software, teams, and their own careers.

## Potential branches / additions for the near future

These are candidate sections or expansions that fit the existing spirit of the file and would round out gaps. They are grouped by whether they extend an existing theme or open a new branch.

### Extend existing sections
- **Testing → add** contract testing, property-based testing, and mutation testing references to complement the existing test-pyramid material.
- **System Design → add** classic resources (System Design Primer, "Designing Data-Intensive Applications" companion notes, CAP/PACELC explainers) since the current section is thin relative to its importance.
- **Monitoring → grow into Observability** with SLO/SLI/error-budget material, distributed tracing, and the RED/USE methods alongside the existing Four Golden Signals.
- **Security → expand** with the OWASP Top 10, threat-modeling primers, and secrets-management guidance to match the depth of other sections.
- **Code Review → add** giving/receiving feedback essays to connect it with the management and mentoring themes.

### New branches worth opening
- **AI / LLM-Assisted Engineering.** Given this context file lives in `ai/`, a section on prompting, agentic coding workflows, evaluation, and responsible-use guidance is a natural and timely branch.
- **Incident Response & Postmortems.** Blameless postmortem templates, on-call health, and runbook practices — a clear gap next to Monitoring and Microservices.
- **Data & Analytics Foundations.** SQL craft, data modeling, and metrics literacy to support the KPI and product-management interests already present.
- **Accessibility (a11y).** A companion to the existing Design/UX section, covering WCAG basics and inclusive design.
- **Developer Experience / Internal Platforms.** Tooling, golden paths, and platform-team thinking that bridges the tools, modernization, and management sections.
- **Sustainability of Practice (Wellbeing).** Sustainable pace, focus, and anti-burnout resources to complement the Time Management and remote-work entries.

### How to grow it well
- Keep each entry a single link with a short human-readable title; preserve the numbered-list, topic-heading format.
- Add new topics as new `##` sections rather than overloading existing ones.
- Periodically prune dead links (several entries point at archived or fragile URLs) and note replacements.
- When a section grows past ~10 links, consider splitting it (e.g., Observability out of Monitoring) rather than letting it sprawl.
