Question	My decision	Why I chose it
Node.js version	The current long-term support version. The agent will tell me the exact number when it installs it, and I will approve it before it is written down.	Long-term support versions get security fixes for years. I want my laptop and the agent to use the same version.

Package manager	npm	It is the one I picked. It comes with Node.js, so there is nothing extra to install.

Framework	Next.js with the App Router	It is already named in the PRD.

TypeScript strict mode	On, and the loose type called any is not allowed	Strict mode catches mistakes with money and dates before users see them.

ORM	None. The app will talk to PostgreSQL directly with plain SQL, through a basic database driver. The agent asks me before installing it.	The PRD does not list one. The Supabase library needs the Supabase service, which I am not running locally, whereas plain SQL works on my laptop and later on Supabase's hosted PostgreSQL.

Where the database runs	On my own laptop, in the PostgreSQL I already use. I am not using Docker.	I do not want a hosted database yet. Running it locally costs nothing and puts nothing live at risk.

What this means for sign-in and file storage	They will not work locally the way they will online, because the Supabase local setup is not used. I will decide how to test sign-in on my laptop before the sign-in piece is built.	The Supabase sign-in and storage need their own local setup, which I am skipping. The agent will not guess a workaround.

Unit testing tool	Vitest	It works with TypeScript without extra setup.

End-to-end testing tool	Playwright, with axe to check accessibility	One tool covers the full user journey and accessibility.

Linting	ESLint, plus Prettier for formatting. No warnings allowed.	If warnings are allowed, they pile up and nobody reads them.

Test coverage	At least 80 percent on the core logic only. There is no target for screens.	The core logic is money in kobo, Lagos time, the rules for a Verified listing, the budget and clash checks in plans, and the spending limit. A mistake there costs users money or sends them to the wrong event. Screens change often as the design changes, and chasing a percentage on them produces tests that break for no useful reason. Screens are checked by the browser tests and the accessibility check instead.

Database changes: who creates them	The agent writes the change file, but only after I approve a plan that names it.	Any database change is something I want to see first.

Database changes: who runs them	I do. The agent never runs a reset or anything that deletes data.	I read the change before it touches any data.

Database changes: after I approve one	It is never edited. A mistake gets a new change file.	The history stays reliable.

Git: what the agent may commit	It may commit on its own branch, never on main. Each message names one PRD ID. The secret scan must show zero findings before every commit.	I get a clean trail and an easy way to undo one piece.

Git: may the agent push	No. Pushing, merging and any forced action need my approval each time.	Once something is pushed it is hard to take back quietly.

Plan approval rule	The agent writes a plan of at most 10 lines, then waits for me to say "go". It runs no command before that.	I want to know what will happen before it happens.

Maximum task size per step	5 files and about 200 changed lines, covering one clause of one "Done when" in the PRD. This is a starting size that I may change.	It is small enough for me to review properly.