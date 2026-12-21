Questions 1st set

Layer 1: Product Snapshot

Who owns this PRD, and what version is it?
Why: the snapshot needs named owners so decisions in Layer 5 have someone to go to.
Default: Simi as Product Owner and Product Designer; version 1.0; dated 30 November 2026.
What numbers would make the first launch a success?
Why: every metric needs a target and a time frame, and I should not invent ambitions for you.
Default: 5,000 unique visitors, 1,000 ticket purchases or ticket link clicks, and 50 organisers with at least one listing, between 15 December 2026 and 5 January 2027.
How does Haps make money?
Why: it decides whether featured listings, commissions and organiser accounts are in scope.
Default: no revenue in the first version; a 5% commission per ticket and paid featured placements in a later version.

Layer 2: Who

What age range are you targeting, and are diaspora returnees part of the audience?
Why: people flying in for December plan differently (earlier, from abroad, with foreign cards) from people already in Nigeria.
Default: ages 18 to 35, covering both Nigerians at home and diaspora returnees.
Which cities are covered at launch?
Why: each extra city multiplies the work of finding and verifying listings.
Default: Lagos only.

Layer 3: What

Does Haps sell tickets itself, link out to the organiser or another ticketing site, or both?
Why: this is the biggest scope decision in the PRD. Selling tickets brings payments, refunds, ticket scanning and fraud handling. Linking out removes all of that, but Haps then cannot fully guarantee a ticket is genuine.
Default: the first version links out, and only to listings the Haps team has verified, marked with a "Verified" badge. Haps-issued tickets come in a later version.
Where do event listings come from, and how is an event confirmed as real?
Why: "genuine tickets" depends on how verification works, and an aggregator with no supply has nothing to show.
Default: organisers submit events through a form, and the Haps team checks each one (organiser identity, venue, previous events) before it goes live.
Which one sensitive feature is the main focus for version 1?
Why: the idea note lists six. The PRD needs one area that gets the strictest rules and the most detail.
Default: private user data (location, interests and budget), since the default in question 6 removes payment from version 1.
How does Haps know a user's budget?
Why: inferring someone's spending power from their behaviour is a privacy risk and can feel insulting if it is wrong.
Default: the user picks a budget range themselves (for example, under ₦10,000, ₦10,000 to ₦30,000, above ₦30,000). Haps never infers it.
What does the AI do?
Why: recommendations only is a much smaller and cheaper build than a chat assistant that plans a whole week.
Default: personalised recommendations, plus a single search box that understands natural requests such as "chill hangout under ₦20k this Saturday in Lekki". A full chat planner comes later.
Can people browse without an account, and how do they sign in?
Why: forcing sign up too early loses users; never asking for it removes personalisation and saved events.
Default: anyone can browse. Sign in is required to save events, get personalised recommendations and buy tickets. Sign in is by phone number with a one-time code, or with Google.

Layer 4: How

Which payment methods and provider should be used?
Why: this only matters if Haps sells tickets (question 6), but it shapes checkout if it does.
Default: card, bank transfer and USSD through Paystack, with Flutterwave as the alternative.
What are your team size and monthly budget for hosting and AI usage?
Why: it sets the cost limits in Layer 4 and how much fits into version 1.
Default: one designer and one developer, building with AI tools; ₦150,000 per month for hosting and AI combined.
Are there files to link, such as a brand guide, research notes, a competitor list or designs?
Why: Layer 4 needs links to the context files.
Default: none yet; I will add marked placeholders.

Layer 5: When and What if

Are you launching a cut-down version this December or a full version for December 2027? What is the launch date?
Why: Detty December is already starting. A version for this month has to drop most features, while a 2027 launch can include ticketing, payments and a fuller AI layer. Every priority in the PRD changes based on this answer.
Default: a pilot goes live on 15 December 2026 with discovery, verified listings that link out, and recommendations. The full version, with Haps-issued tickets, launches on 1 December 2027.

Reply with your answers by number. You can also say "use your defaults" for any or all of them, and I will mark those as assumptions in the PRD.

Answers

1. Use the default. But the name should be Simi Adepoyigi
2. User Default
3. 5% Commission per ticket and the paid featured placements in a later version.
4. use the default 
5. Lagos for now with plans to expand to Abuja
6. use the default
7. use default 
8. use default
9. when users are onboarding, they get to enter the sensitive information required e.g location, interests, and budget range
10. use default
11. Use default 
12. default 
13. I am the only one currently building the product and 1 dev ops
14. none yet. generate one for this project 
15. Default

Questions 2nd set

Part A: the chat planner (new feature)

When does it ship? (a) pilot, 15 December 2026, as Must have; (b) pilot as Should have, dropped first if time runs short; (c) January 2027 after the pilot; (d) full version, 1 December 2027.
What can it plan with? Only verified Haps events, or also places that have no ticket (restaurants, beaches, markets)? The second option means Haps has to list and check those places too.
Should it allow for travel time between areas? For example, it would not plan Ikeja at 4pm followed by Victoria Island at 5pm. This makes plans realistic but harder to build and test.
Planning for a group: does it plan for one person only, or can a user say "four of us, ₦20,000 each"?
What happens to a finished plan? Saved to My Plans, shareable as a link, editable by chat ("swap Saturday night for something cheaper"), or all three?
Daily limit: each chat costs money. Should there be a limit, for example 20 messages per user per day? If yes, what limit?
Pidgin: should it reply in Pidgin when the user writes in Pidgin, or understand Pidgin but always reply in English? This also settles open question 6.

Part B: the 23 assumptions (current value in brackets)

Snapshot and goals
8. A1: version, date and your title (version 1.0, 30 November 2026, "Product Owner and Product Designer"). Is that title right?
9. A2: pilot targets (5,000 visitors, 1,000 ticket clicks, 50 organisers, 15 December 2026 to 5 January 2027).
10. A3: onboarding target (1,000 users complete onboarding in the same window).
11. A4: fake listings (zero confirmed fake listings stay live more than 4 hours after the first report).
12. A13: dates (pilot 15 December 2026, full version 1 December 2027).
13. A14: pilot revenue (₦0, because commission only starts once Haps sells tickets). Or do you want organisers to pay a referral fee for ticket clicks during the pilot?
14. A15: the problem (event news is spread across Instagram, X and WhatsApp groups). Does this match what you have seen?

Users
15. A5: audience (ages 18 to 35, including people from the diaspora home for December).
16. A20: personas (Tolu, Chidinma, Ifeanyi and Bisi are illustrative). Do you have real interviews or survey data I should build them from instead? If not, I keep them and the label stays.

Product decisions
17. A6: tickets (pilot links out to the official page; Haps-issued tickets in the full version).
18. A7: listings (organisers submit, the Haps team checks each one before it goes live).
19. A8: main sensitive feature (private user data: area, interests and budget).
20. A9: AI scope (recommendations plus search; falls back to keyword search after 5 seconds). This will change with your Part A answers.
21. A10: accounts (browse without an account; sign in by phone code or Google).
22. A16: location (area picked from a list of Lagos areas, not taken from the phone's GPS).
23. A17: review cover (you review listings and reports, 9:00 to 22:00). Who covers when you are unavailable?
24. A18: budget ranges (under ₦10,000; ₦10,000 to ₦30,000; ₦30,000 to ₦75,000; above ₦75,000).
25. A19: the 12 interests (concerts, day parties, nightlife, comedy, art and exhibitions, food and drink, beach and outdoors, fitness, faith and community, film, fashion and markets, workshops and talks). Add or remove any?

How it is built
26. A11: payments in the full version (card, bank transfer and USSD through Paystack, Flutterwave as the alternative).
27. A12: monthly budget (₦150,000 for hosting and AI together). With a chat planner, AI costs go up. Is that ceiling still right?
28. A21: quality targets (Home loads in 3 seconds on 3G, first load 500 KB or less, WCAG 2.2 AA, 320 pixel minimum width, 99.5% uptime). Confirm all of them, or name the ones to change.
29. A22: technology (Next.js, Vercel, Supabase, Termii for SMS, Claude Haiku 5.5, PostHog, Resend, Better Stack, Figma). Has your DevOps engineer already chosen any of these differently?
30. A23: data retention (personal data deleted within 30 days of a deletion request; inactive accounts deleted after 24 months).

Answers

1. date for shipping doesnt matter, we are just going to ship the MVP first
2. Only verified Haps events
3. yes allow for travel time 
4. allow for group planning 
5. all 3
6. to be decided later 
7. should reply in the language the user uses to chat 
8. yes
9. yes
10. yes
11. yes
12. remove dates
13. undecided 
14. yes 
15. yes
16. keep them
17. yes
18. yes
19. yes
20. yes
21. yes
22. area picked from a list 
23. undecided 
24. yes 
25. use it the way it is now, dont add or remove
26. yes, but payment for the Ai chat now
27. undecided 
28. yes
29. yes
30. yes