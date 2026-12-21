1 Quote one line from your PRD that, if deleted, would force the agent to guess. What would it
guess?

Answer -Description: No listing goes live until a Haps admin has checked it. Verified listings carry a badge, with the definition shown in F4.

What it would guess : the agent would have to guess and assume how events that are uploaded are veried. And if event verification fails,the main goal of the app fails. 

2. User JOurney 
User journey 3: Ifeanyi looks for something cheap this week

| Step | What Ifeanyi does | What he feels or thinks |
|---|---|---|
| 1 | Opens Haps from a campus WhatsApp group link | Hopeful, but expects everything to be too expensive |
| 2 | Signs in with his phone number | Worried about how much data this will use |
| 3 | Completes onboarding: Yaba; comedy, concerts, food and drink; under ₦10,000 | Glad he can say "under ₦10,000" without explaining himself |
| 4 | Opens For You and sees events within his budget, free events first | Pleasantly surprised, or let down if the list is empty |
| 5 | Shares one event to his group chat | Proud to be the one who found it |
| 6 | Taps "Get tickets" or, for a free event, reads how to register | Relieved the price was shown up front |

Frustrations: prices hidden behind direct messages; a small data budget.
**Most likely failure point: step 4.** If no events fall within his budget that week, he leaves and does not return.

User Flow:
**User flow A, find an event and get a ticket:** Home (S1) → Search results (S2) → Event detail (S3) → Leaving Haps notice (S4) → organiser's ticket site

The differnce between user journey and user flow, we can see the user journey for Ifeanyi, a proposed user. The user journey explains how he interacts with the app right from him clicking the link on the whatsapp group up until he buys a ticket. we can see how much he enjoyed interacting with the application that he had to share it with his friends as well. User journey is a comprehensive journey of how he interacts with the app but a user flow just shows the clicks and processes a user had to make to comeplete their goal which was to purchase a ticket, as seen in user flow A above. 

3. Pick one must have feature. Quote its done when condition. How would you check it is truly done?

One must have: Event detail page
Done when condition: Every event page shows these 11 items: title, date, start time, end time, venue name, area, map link, price tiers in ₦, organiser name, Verified badge with the date of verification, a "What Verified means" link, and the "Get tickets" button (for a free activity with no tickets, the price shows "Free entry" and the button is replaced by "How to attend", which shows the organiser's instructions). A tester on a 360 pixel wide screen finds all 11 without scrolling more than 3 screen heights. The "What Verified means" link shows this text: "Verified means the Haps team checked the organiser, the venue and the ticket link before this listing went live. Haps does not sell or guarantee the ticket.

To test this, I will have to click on the event in the events page and then go to the event details page and make sure all the items in the checklists are all availble and showing well and lastly click on the get ticket button and test the redirect. 

4. Name two things you kept out of your PRD on purpose. Where does each one live instead, and
why?

* The Stacks to be used: this is kept out of the prd because it is part of the technical documents and its stored in the agents.md file which the coding agent has to read first

* The Skills needed for the project: This is usually kept in the .agents file and for this to be open the skills needs to be triggered from the skill trigger and the reason it is keep serprate is to save tokens and the agents only run them when needed. 

5. Quote your migration rule and your Git rule from agent.md. What could go wrong for your users
without each one?

Migeration rule: Database changes go in db/migrations/ as plain SQL files; never edit an approved migration (AGENTS.md, Layer 2).
npm run db:new creates one new SQL file in db/migrations/ (Layer 2).
Ask the owner first for any database change, data deletion, reset, or npm run db:new. The agent may write the migration file only after approval; the owner runs it (Layer 4).
No ORM; use plain SQL through a database driver (ask before installing) (Layer 2).

Git rule:  Commit only on a branch other than main, and name one PRD ID in every commit message (L3).
- Ask the owner first before git push, merge, or any force option (L4).
- Never commit on main, and never commit/push a secret key (L4).
- If a key appears in the repository, stop and tell the owner; do not rewrite git history (L3/L4).

What could go wrong for the users is that, without this gaurdrails, if a new feature is being tested it might break what is happening on the liveserver and create a bad user experice for the users. 

6. Name one conflict your conflict audit found. Which file owns that topic now, and why that file?

The pricing for the event planner. There was a conflict on the pricing but the confict was resolved by giving the control to prd.   

7. Pick one skill. Explain its load when and skip when lines. What happens to your tokens if those
lines are removed?

Load When: a piece sends text to the AI model, shows AI output, or checks AI output.
Skip When: the piece does not touch an AI call, a prompt or an AI test set.

the load when lines explains to the agent that when a user clicks on the AI chatbot to plan an event.

The skip when tell the agent when to igore that rule and and not load the agent when not nessaccary. 

Removing those lines would make the tokens exhusted so fast becase the agents would be loading the skills even when they are not needed, 

8. Describe the non-happy path your sensitive skill handles. Walk through what the user sees 
Sensitive skill: security-privacy-review (loads for sign-in, payments, chats, shared links, organiser views, deletion, or DB queries built from user text).

Non-happy path: Payment Error
- User enters payment details and click on pay.
- The payment request fails or timesout.
- The user sees the payment error page and then redirected back to the checkout page.
- No charge is treated as successful and nothing is charged or debited from the users account because of the timeout. 
- currently, if this issues happens the issue is reported in the log files.

9. Why is agent.md in the root folder and not in docs?
This is because the agent.md file tell the agent how to behave and go through the files in the projects that way the tokens usuage can be managed. 

10. Use the tailor shop analogy. In your project, what is the customer's order, what are the shop rules, and what is one sewing recipe?

Customer order - A visitor with no account sees at least 20 upcoming verified Lagos events on Home.

Shop rules(agent.md): display all the details of the events including the price and the buy ticket button. 

Sewing recipie(skill.md): the process involved in getting the process which involves the user having to sign in or create an account. 

11. Name one decision where you chose differently from what the AI suggested. Why did you choose that?

The pricing model to use the event planner, the AI suggested that the feature should be paid from the beginning but I suggested to give the user up to 5 messages. 

12. Compare your idea note from Step 1 with your final PRD. Name two things that changed and why.

- At the beginning it was strictly tailoer to just detty december but as I kept building, I decided to expand it to run all year round to be a go to event platform. 

- Also, the launch location wasnt specified at the beginning but later we had to specify that for the MVP launch, let do just lagos and then expand to abuja later that way events verfication can be managed. 