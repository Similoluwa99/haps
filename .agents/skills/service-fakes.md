---
name: service-fakes
description: Use When building or testing payments, sign-in codes sent by text message, email, travel time, AI calls, or the monthly spend alert. Keywords: Paystack, Termii, Resend, Google Maps, Claude, fake, test mode, webhook, SERVICE_MODE, spend ceiling. Folders: src/lib/, src/features/planner/, src/features/accounts/.
---
Load When: a piece calls, or tests code that calls, an outside service from the PRD Technology choices.
Skip When: the piece changes only screens, copy or database files, and calls no outside service.

# Service fakes

## Purpose
Give every outside service a pretend version, so code and tests run with no real key and no paid call.
Serves: F9, F36, F37, Quality rules (Cost), Technology choices.
Plain words: a race is two things happening at the same moment. A payment reference is the code that names one payment.

## Steps
1. Name the service and find its row under the PRD Technology choices. If it is not there, stop and ask.
2. Create `src/lib/<service>/<service>-client.ts`: a TypeScript interface with only the calls this piece needs, and one function that returns the fake. The real client belongs to the feature piece. Until then the real mode throws "not configured".
3. Create `<service>-fake.ts` beside it. Script success, declined, cancelled and every outcome in the failure table, each chosen by name from the test.
4. Choose the client with `SERVICE_MODE`: `fake` (the default) or `test`. Add the name with an empty value to `.env.example`. Unit tests always use `fake`.
5. Allow `test` only for a service with a free test environment and a key that `.env.example` marks as a test key. A service without one (the AI model, maps, text messages) stays on `fake` until the owner sets the paid-call cap and says go.
6. Make the app refuse to start in production mode when `SERVICE_MODE` is `fake`. Add a test for it.
7. Build one fake clock on Vitest fake timers, and share it between all fakes.
8. Payments: send the customer's return and the provider's confirmation as two separate events, so the PRD Security (payments) test can run.
9. Text and email: keep sent messages in memory, so a test can read the code or receipt. Send nothing.
10. Maps: return driving times from a fixtures file (fixed sample data), keyed by pair of venues and time of day.
11. AI: return canned replies from `src/lib/ai/fixtures/`. Count the calls.
12. Spend alert: write a fake billing meter with a ceiling the test can set. Push spend past the alert point and check the alert fires.
13. Write one test per outcome, beside the fake.

## Failure paths
Each row is an outcome the fake can produce, and a test of what the code does.
| Outcome | Moment | Code must | Test |
|---|---|---|---|
| `never_confirm` | The confirmation never arrives | Keep the payment pending. Later ask the provider for its status by reference. Open access if paid, otherwise list it for the admin (F37, edge case 15) | Move the clock past the wait. Check the lookup and the list entry |
| `confirm_twice` | The confirmation arrives twice | Open access once | Count access records |
| `confirm_parallel` | Two confirmations at the same moment (race) | One access record. Use a database rule or lock, never check-then-write. The rule is a database change, so ask the owner first | Fire both with `Promise.all`. Repeat 20 times with seeded random delays |
| `confirm_early`, `confirm_late` | Confirmation before the customer returns, or after they gave up | Same end state as the normal order. Late: open access and send the receipt | Compare end states |
| `bad_confirmation` | Wrong amount, wrong reference or invalid signature | Refuse. Nothing opens | Send each variant (the security skill judges the refusal) |
| `drop_request` | The network drops before the request leaves | Nothing is charged. The user can try again | No charge record exists |
| `drop_reply` | The network drops after the request left | Never charge again. Retry with the same payment reference. If still unknown, show "checking" and look up by reference | Count charges after three retries |
| `slow` | The reply arrives after the PRD timeout | Stop waiting. Show the message. Keep the reference | Move the clock |
| `error_then_ok`, `error_always` | The provider errors, then recovers, or never | Retry a limited number of times with a growing wait, then show the message | Count the calls |
| `sms_late`, `sms_never`, `sms_old_after_new` | The code is late, never comes, or an old code comes after a new one | Only the newest code works. Offer a new code after the wait | Read the in-memory messages |
| `email_bounce` | The receipt email bounces | Access stays open. Record the failure for the admin | Check access and the record |
| `maps_no_route`, `maps_rate_limited` | Maps has no route, or refuses | Report travel time as unknown. Never invent one | Check the returned value |
| `ai_empty`, `ai_cut_off`, `ai_invalid`, `ai_rate_limited` | The AI reply is empty, stops midway, has the wrong structure, or is refused | Hand it to the caller unchanged | Check each reaches the caller |
| `meter_twice`, `meter_late` | The billing report arrives twice or late | The alert fires once. Spend is counted once | Count alerts |

## Done checklist
- [ ] Each service used has an interface and a fake. The real mode throws "not configured".
- [ ] The default is `fake`, `.env.example` lists `SERVICE_MODE` empty, and the production-mode refusal has a test.
- [ ] `test` mode is used only where a free test environment exists.
- [ ] Every outcome above that the piece can meet has a test.
- [ ] Every retry loop has a limit, and a test shows the limit stops it.
- [ ] Unit tests need no network and no key.

## Example
Piece: planner payment. Files: `src/lib/payments/payments-client.ts` and `payments-fake.ts`. The test chooses `confirm_twice` and expects one planner access record.
