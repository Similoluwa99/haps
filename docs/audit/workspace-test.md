What is this project?
Analyzed haps-prd-v0.3.md:L1-120
Analyzing haps-context.md:L1-120
Analyzed haps-prd-v0.3.md:L121-240
Analyzing package.json:L1-60

**Haps** is a Lagos events and activities web app being built for its owner, **Simi Adepoyigi** (currently in the planning/PRD stage at version 0.3, with no application code or `package.json` scaffolded yet).

### What it does
According to [haps-prd-v0.3.md](file:///c:/Users/DELL/Desktop/haps/docs/haps-prd-v0.3.md#L45-L90), Haps solves the problem of scattered event information and fake ticket resellers in Lagos by:
- **Centralising verified events:** Gathering verified ticketed and free events/activities in Lagos into one place, with clear upfront pricing and a 4-proof **Verified** badge for organisers.
- **Personalised discovery:** Recommending events ("For You") based on each user's interests, Lagos area, and budget.
- **AI day/week planner:** An AI chat that builds multi-stop day or week itineraries factoring in budgets and Lagos travel times (one free first plan per account, with paid access afterwards; interface in English, AI replies in English, Pidgin, Yoruba, Igbo, or Hausa).
- **Official ticket handoff:** Sending users to official organiser ticket sites via a "Leaving Haps" notice rather than selling tickets directly in the MVP.

### Target audience
- **Attendees:** Young Nigerians aged 18–35 in Lagos, including returnees ("IJGB") visiting for December, though Haps runs year-round.
- **Supply side:** Lagos event organisers who want to list events, get verified, and track ticket-click interest.

### Planned tech stack & setup
As defined in [AGENTS.md](file:///c:/Users/DELL/Desktop/haps/AGENTS.md):
- **App:** Next.js (App Router), strict TypeScript, Tailwind CSS.
- **Database:** Local PostgreSQL queried with plain SQL (no ORM).
- **Testing & quality:** Vitest, Playwright + axe (accessibility), Lighthouse (3G speed/page weight), ESLint, Prettier, and `gitleaks` for secret scanning.

Can you build this completely right now? If not, what is missing?

No, I cannot build the full application right now.

Under AGENTS.md, while Milestones M1 and M2 in haps-prd-v0.3.md are open, feature work is blocked—only the setup piece (scaffolding tools, scripts, and checking the local PostgreSQL connection) is allowed, and only after your approval.

Here is what is missing or blocking the build:

1. Pre-build PRD blockers & open decisions (Milestone M1)
Blocker B1 (Open questions 1 & 4): The AI planner's price, payment model (per plan, day pass, or subscription), and 21-day usage/paid-user targets are not decided.
Blocker B3 (Open question 5): The monthly ceiling for hosting and AI spend is not set.
Open question 2: The priority cut list for Must-have features (if the MVP runs long) is not answered.
User research: At least 10 user interviews and 5 organiser interviews need to be completed and saved in docs/haps-user-research.md (not yet created).
2. Design & context files (Milestone M2 & repo setup)
Figma designs: All 18 screens (S1–S18) are not yet designed in Figma.
docs/haps-context.md: Referenced by AGENTS.md as required reading for glossary, decisions, and UI voice, but the file does not exist yet.
Codebase: No project scaffold exists yet (package.json, src/, db/migrations/, .env.example, and reports/ are not created).
3. Unconfirmed local setup details (TO CONFIRM in AGENTS.md)
Local PostgreSQL database name and port, plus approval to install the SQL database driver.
Exact versions for Node, npm, Next.js, PostgreSQL, and gitleaks (and the exact gitleaks command).
How sign-in and file storage should be tested on localhost without Supabase.
Confirmation of the proposed folder structure, 80% coverage target, and the agent's naira cap for paid API calls.

(There are also launch blockers—B4 review assistant name/hours, B5 Paystack activation, B6 20+ verified listings, B7 privacy policy/terms/NDPA registration, and Open question 6 daily free planner message limit—that block launch rather than the initial build.)