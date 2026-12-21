# AGENTS.md: Haps

## Layer 1: Project summary and context map
You are building Haps, a Lagos events and activities website, for its owner, Simi Adepoyigi.
PRD version in use: 0.3. If the PRD file shows a different version, stop and ask the owner.
If this file and the PRD disagree about the product, the PRD wins. About your own behaviour, this file wins.
Layer numbers in this file name its own sections. The PRD has its own layers, so point to it by heading name and ID, never by line number.
Read these before every piece:
- docs/haps-prd-v0.3.md, headings: Scope, The MVP, Features, Screens, AI behaviour rules, Quality rules, Technology choices, Risks and blockers (Blockers), Assumptions, Edge cases, Open questions, Milestones (optional).
- docs/haps-context.md: decisions, glossary, and the voice for any text a user sees.
- docs/haps-user-research.md: interview notes. Read it if it exists (not created yet).
- reports/: one report per finished piece. Read the latest before planning.

## Layer 2: Tech stack, commands, folder structure
Product services (hosting, sign in, SMS, AI model, maps, payments, analytics, email, uptime, design) come from the PRD, Technology choices. Build, test and database tools are the ones settled below. Do not add, swap or upgrade any tool without asking (Check: package.json and the lockfile change only in an approved plan).
Settled by the owner:
- npm, TypeScript in strict mode, Next.js with the App Router, Tailwind CSS, no component library until the Figma designs exist.
- Tests: Vitest (unit), Playwright (browser), axe through Playwright (accessibility), Lighthouse (speed and page weight), ESLint, Prettier, the TypeScript compiler in check mode.
- Database for now: the PostgreSQL the owner already runs on their own machine (localhost). Docker is not used. No hosted Supabase project exists. Do not create or connect one.
- No object-relational mapper. Talk to PostgreSQL with plain SQL through a database driver (ask before installing it).
- Secret scan: gitleaks.
TO CONFIRM: exact versions of Node (current long-term support release), npm, Next.js, PostgreSQL and gitleaks; the exact gitleaks command; the local database name and port; how sign in and file storage are tested on localhost without Supabase; the Antigravity version and model. The setup piece installs each tool, reports the version it prints, and asks the owner to approve recording it here.
Setup piece (the only piece allowed while PRD Milestone M1 or M2 is open): install the tools, create the scripts below, check the connection to the local database. (Check: every script exits with code 0 on the empty project and the database status script reports connected.)
| Task | Command | Passes when |
|---|---|---|
| Install | `npm install` | exit code 0 |
| Run | `npm run dev` | the home page loads at the local address |
| Build | `npm run build` | exit code 0, zero errors |
| Test | `npm test` | every test passes, none skipped without a note in the report |
| Coverage | `npm run coverage` | at least 80 percent on src/lib and the logic files in src/features; no target for interface files (80 percent is TO CONFIRM) |
| Lint | `npm run lint` | zero errors, zero warnings |
| Format | `npm run format:check` | exit code 0 |
| Types | `npm run typecheck` | zero errors |
| Accessibility | `npm run a11y` | zero violations on every screen changed; the report lists the PRD manual screen reader test as left for the owner |
| Speed | `npm run speed` | Lighthouse throttled to the PRD definition of a 3G connection; report each measured number against the PRD Quality rules for Speed and Lite; the report lists the real phone test as left for the owner |
| Secrets | `npm run secrets` | zero findings |
| Database status | `npm run db:status` | prints connected and the PostgreSQL version |
| New database change | `npm run db:new` | one new SQL file in db/migrations (ask the owner first; the owner runs it) |
Folder structure (proposed; owner approval TO CONFIRM):
- src/app: pages and routes, one folder per screen in the PRD Screens section
- src/features: discovery, accounts, planner, trust-safety, organiser, admin; tests sit beside the code
- src/components: shared interface parts. src/lib: shared helpers for money, time, AI calls and payments
- db/migrations: database changes as plain SQL files, never edited once approved
- docs: the PRD and context files. reports: one report per piece. .env.example: variable names only

## Layer 3: Coding conventions and security
- Use strict TypeScript and never the type any (Check: typecheck passes; a search for any in changed files finds zero type uses).
- No function longer than 40 lines (Check: lint reports zero length warnings).
- No file longer than 300 lines (Check: lint reports zero length warnings).
- Name files in kebab-case, components in PascalCase, functions and variables in camelCase (Check: lint naming rules report zero errors).
- Hold money as whole kobo and add the naira sign only at display (Check: a unit test covers the formatting; a search finds no decimal money values in changed files).
- Show times in Lagos time (Check: a unit test covers an event that ends after midnight).
- Never type a price, time or count into interface code; read it from data (Check: a search for naira amounts in src/components finds zero).
- Handle every failed network, payment or AI call with a visible message and no silent catch (Check: each new call has a test for its failure case).
- Test core logic (money, Lagos time, Verified rules, budget and clash checks in plans, the cost ceiling) to the coverage target; interface files are checked by the browser and accessibility tests (Check: `npm run coverage` meets the target on those folders).
- Remove debug output before finishing (Check: a search for console.log in src finds zero).
- Write user-facing text in English, in the voice set in docs/haps-context.md (Check: the report lists every new string).
- Put each test beside the code it tests (Check: every new file in src has a test file beside it, or the report names why not).
- Commit only on a branch other than main, naming one PRD ID in every message (Check: git log shows an ID in each message and no agent commit on main).
Security and secrets:
- Keep secrets only in .env.local, which git ignores (Check: `git check-ignore .env.local` prints the file name).
- Commit .env.example with names only (Check: every line has an empty value).
- Run `npm run secrets` before every commit (Check: zero findings, output in the report).
- Use only keys the owner marks as test keys. If a service has no test key, stop and ask (Check: .env.example marks each key test or live).
- Never print a key in logs or reports (Check: a search of reports for key-shaped strings finds zero).
- Keep phone numbers, emails and chat text out of logs (Check: a search of logging calls for those fields finds zero).
- Build and keep the hidden-instruction tests for listing text and user messages (PRD AI behaviour rules, rule 17; F30) (Check: the F30 hidden-instruction test passes).
- If a key appears in the repository, stop and tell the owner. Do not rewrite git history (Check: the report names the file and line, never the value).

## Layer 4: Boundaries
Always:
- Run the tests, the linter and the type check before saying "done", and show the output (Check: the report holds the output).
- Name the PRD ID before writing code (Check: every changed file traces to an ID in the report).
- Stop and report after 3 failed attempts at the same failure.
Ask the owner first:
- Deleting any file. Any database change or data deletion, including a database reset and `npm run db:new`. The agent writes a database change file only after approval; the owner runs it.
- Installing, upgrading or removing a dependency.
- Changing build, hosting or sign-in configuration. Any change to payment or sign-in code.
- Any piece that needs sign in or file storage, until the local setup is confirmed (Layer 2, TO CONFIRM).
- The first feature piece, while PRD Milestone M1 or M2 is open.
- git push, merge, or any force option.
- Paid API calls. The agent's development cap in naira is TO CONFIRM and is separate from the PRD monthly ceiling (Open questions, 5). Until the owner sets it, make zero paid calls; run the PRD Cost test with fakes (Check: the report counts zero paid calls).
- Any change to this file outside the Lessons section.
Never:
- Commit or push a secret key, or paste one into chat.
- Use live payment, SMS or production keys, or touch any production system.
- Commit on main.
- Build anything outside the PRD: the Out of scope list under Scope, every feature marked Later, every Open question not marked Answered, and any feature stopped by a blocker. If no PRD ID matches the work, stop and ask.
- Treat a PRD assumption as a confirmed decision.

## Layer 5: Workflow, definition of done, reporting, self-update
Workflow (one piece at a time):
1. Read this file, the PRD header, docs/haps-context.md, the PRD sections for the feature, and the latest report. Run no command while reading.
2. Check Blockers, Open questions and Milestones M1 and M2. If one stops the feature, stop and say which. Blocker status comes only from the PRD in use. If M1 or M2 is open, do the setup piece only. The first feature piece, once the owner says go, is F1 on fake seeded Lagos events.
3. Write a plan of at most 10 lines: PRD ID, the "Done when" clause, files to change, and every command you will run.
4. Wait for the owner's "go". Run no command before it. Run only commands named in the plan; any other command needs a new "go" (Check: every command in the report appears in the plan).
5. Build one piece: at most 5 files and about 200 changed lines, covering one clause of one "Done when" (default size; TO CONFIRM).
6. Run the done loop. 7. Write the report. 8. Stop and wait for the owner's next instruction.
Rules to check by piece type, in the PRD (name each one in the report):
- Screen: its row under Screens, Quality rules for Speed, Lite, Accessibility and Responsiveness, and the Edge cases that name it.
- AI: AI behaviour rules, and Quality rules for Security (AI) and Cost.
- Sign in, payments, chats or shared links: Quality rules for Security and Privacy.
Assumptions: where the PRD marks text with an assumption label, build it as written and name the label in the report.
Done loop: run the commands in the plan. On any failure, fix and run again, and stop at the limit in Layer 4. When all pass, quote the PRD "Done when" clause for this piece word for word and show the evidence. If the clause cannot be met in this piece, say which part is left. For any screen, run the Accessibility and Speed commands before "done".
Report: save reports/<date>-<PRD ID>.md and post a short summary in chat, even when the piece failed. Fields: Piece and PRD ID; Files changed; Commands run with pass or fail; Evidence for the "Done when" clause; PRD assumptions used (labels, or "none"); Not done or blocked (include checks left for the owner); Questions for the owner; Suggested next piece; Lesson proposed (or "none").
Self-update: add one line to Lessons (maximum 10 lines) when a mistake would have been prevented by a rule, and mention it in the report. Never edit the Boundaries section or the secrets rules (Check: the diff of this file shows changes only inside Lessons).

## Lessons
One line per mistake the agent makes and the rule that would have prevented it. Empty at the start.

## Skill Triggers
Skills sit in `.agent/skills/` (TO CONFIRM against the Antigravity version). A skill adds a procedure and never overrides this file or the PRD.
Read each skill's `description` before planning. Name every skill you will use in the plan, with every command it runs (Check: the report lists only skills and commands that the plan named).
| Skill | Load when the piece touches |
|---|---|
| `service-fakes` | payments, text or email sending, maps, AI calls, the spend alert |
| `ai-features` | search, For You, the planner, any AI prompt |
| `security-privacy-review` | sign in, payments, chats, shared links, organiser views, deletion, or a database query built from user text |
| `screen-quality-checks` | any visible change in `src/app/` or `src/components/` |
| `seed-lagos-data` (manual) | only when the owner names it |
Order when several load: service-fakes, ai-features, security-privacy-review, then screen-quality-checks. If the owner has not named the manual skill, ask before creating seed data.