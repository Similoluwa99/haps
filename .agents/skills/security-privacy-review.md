---
name: security-privacy-review
description: Use When a piece touches sign in, sign-in codes, payments, planner chats, shared plan links, organiser views, account deletion, consent, or builds a database query from user text (search, filters, forms, chat). Keywords: privacy, security, lockout, session, shared link, delete account, payment confirmation, SQL, script injection. Folders: src/features/accounts/, src/features/planner/, src/features/organiser/, src/features/admin/, src/features/discovery/.
---
Load When: a piece handles private user data, money, who can see what, or text that a user typed.
Skip When: the piece shows fixed public content and takes no text from users and runs no sign in, payment, chat or shared link.

# Security and privacy review

## Purpose
Try to break each protected behaviour on purpose, and record the result of each try.
Serves: F9, F10, F15, F17, F35, F36, Quality rules (Security, Security (payments), Security (AI), Privacy).
Plain words: a lockout is a block after repeated wrong tries. A race is two things at the same moment.

## Steps
1. Take the rows that AGENTS.md names for this piece type, and list them in the plan.
2. Create test accounts through the fakes (see service-fakes): a user, an organiser, an admin and a signed-out visitor.
3. Run each row's "How to test" text as an automated test beside the feature code, with these tries:
   - Sign in: wrong codes until the lockout applies, then an expired code. Both are refused.
   - Payment: ask for planner access with an unconfirmed payment. It fails.
   - Organiser view: sign in as the organiser and ask for a user's plan, budget and chat by direct address. Each is refused.
   - Shared plan: open the link signed out and search the page for the creator's name, phone number, email and budget range.
   - Stopped sharing: switch the link off and open it again.
4. Text attacks: put quote marks, database commands and a script tag into every text field the piece accepts. The text must be stored and shown as plain text, and every query must pass user text as a parameter.
5. Deletion: for a test account, move the fake clock past the deletion limit, run the deletion job, and check that profile, plans, chats and consent records are gone.
6. Fix every failed try and run it again. Never change a test to make it pass.
7. Add a table to the report: PRD row, what you tried, result. Mark "passed" only when a test ran.
8. List rows that need a person or a live service as left for the owner.

## Failure paths
| Moment | Must happen | Test |
|---|---|---|
| A burst of wrong codes at the same moment (race) | The lockout still applies | Send the burst in parallel |
| A correct code used twice, or an old code after a new one | Refused | Reuse the code |
| Unknown number and wrong code | Same message and same wait, so no one learns which accounts exist | Compare the replies |
| Forged, repeated or wrong-amount payment confirmation | Nothing opens. The log holds the reference only | `bad_confirmation`, `confirm_twice` |
| A card-like number in the provider's message | Not stored, not logged | Search stored records and logs |
| Another user's plan, chat or payment, by changing the address | Refused, and the reply looks like "not found" | Change the number in the address |
| Another organiser's listing, by changing the address | Refused | Same |
| A share link guessed, or opened after sharing stopped or expired | The "no longer shared" page. No data, even from a saved copy | Reopen after each change |
| The session ends during a payment or a plan edit | Sign in again, return to the same place, nothing paid twice | Expire the session |
| The deletion job stops halfway, or runs twice | It resumes. The second run is harmless. No leftovers | Stop it after each step |
| A payment confirmation arrives after the account is deleted | Left for the owner: the PRD does not say what is kept | List under questions |
| A code is requested again and again for one number | Left for the owner: the PRD sets no limit, and every text costs money | List under questions |
| An admin signs in without the second step | Refused | Skip the step |
| The clock is moved | Lockout and expiry follow the server clock | Move the fake clock |
| Onboarding opened without consent | Sent back to the consent screen. Nothing saved | Open the address directly |
After each run, search the log output for the test phone number, email, message text and key. None may appear.

## Done checklist
- [ ] Every row from step 1 has a test or a "left for the owner" note.
- [ ] Every try in step 3 that applies to the piece has a test.
- [ ] The text attacks ran on every text field the piece accepts.
- [ ] No row is marked passed without a test run.
- [ ] The deletion check used the fake clock, not a real wait.
- [ ] Every failure moment above that applies is tested, and the logs were searched.

## Example
Piece: share link. The test opens the link signed out and finds "Tolu" in the page source. The test fails. The page is changed to show stops only, and the same test passes.
