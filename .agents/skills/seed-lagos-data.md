---
name: seed-lagos-data
description: Use When the owner types "use seed-lagos-data", for MANUAL runs that need fake Lagos events and test user profiles. Keywords: seed, fixtures, fake events, test profiles, sample data. Folders: src/lib/seed/, db/seed/.
---
Load When: MANUAL only. The owner names this skill. If a piece needs sample events and the owner has not named it, ask first.
Skip When: the owner has not named this skill, or real listings already exist for the piece.

# Seed Lagos data (manual)

## Purpose
Create believable fake events and test profiles, so early pieces and tests run on full shelves.
Serves: F1, F2, F7, F11, F12.
Plain words: fixtures are fixed sample data. A transaction is a group of database changes that all happen or none do.

## Steps
1. Read the PRD features for the piece. The counts and filters come from them.
2. Find the list of Lagos areas. The PRD does not give it. If the owner has not supplied one, stop and ask. Take interests and budget ranges from the PRD onboarding feature, never from memory.
3. Write fixtures in TypeScript in `src/lib/seed/`, for tests. Generate the SQL from them with a script into `db/seed/`, never by hand. Ask the owner before creating `db/seed/`, because it is a new folder. The owner runs the SQL.
4. Make every record obviously fake: invented organisers, invented venues and ticket links on the reserved example domain. Mark each record in text that already exists (the title ends with "(seed)", and the link uses the example domain), so no database change is needed.
5. Cover these cases, one record each at least: free event, event ending after midnight, sold out, cancelled, past event, several price tiers, expected end time.
6. Spread events across every category, every area in the list and every budget range.
7. Create test profiles: one per budget range with different interests, plus one with a very low budget. Give them no real-looking phone numbers or emails. Use the example domain for email and numbers that cannot be dialled.
8. Set dates relative to the day the seed runs, so events stay upcoming. Fix the random seed, so every run gives the same data.
9. Write one test that loads the fixtures and checks the counts and the cases in step 5.
10. Write one test that fails when the app runs in production mode and finds a record with the marker from step 4.

## Failure paths
| Moment | Must happen | Test |
|---|---|---|
| The SQL is run twice | No duplicates. Fixed identifiers and an update-or-insert rule | Run twice, count rows |
| The load stops halfway | Everything rolls back, because the file is one transaction | Break the file at the end |
| The database is not the local one | The first lines of the SQL raise an error unless `current_database()` equals the local name (TO CONFIRM in AGENTS.md) | Run against another database name |
| Seed records reach production | The step 10 test fails | Add a marked record |
| Days pass and the events are in the past | Rerunning refreshes the dates | Move the clock forward by days |
| The run happens near midnight in Lagos | Dates follow Lagos time, not the machine time zone | Set the clock to 23:50 Lagos time |
| Names with accents, apostrophes, ampersands or very long text | Stored and shown intact | Put them in the fixtures |
| Seed rows must be removed | A removal file deletes records that carry both marks. The owner approves and runs it | Run on a local copy |
| The owner declines the new folder | Fixtures only. Tests still run | Skip the SQL step |

## Done checklist
- [ ] The counts match the "Done when" of the piece.
- [ ] Every record carries the marker, and the production-mode test exists.
- [ ] Every case in step 5 exists.
- [ ] The SQL is generated from the fixtures and starts with the database name check.
- [ ] Test profiles hold no real-looking contact details.
- [ ] Every failure moment above is tested, or the owner declined the SQL step.

## Example
Event "Lekki Beach Brunch (seed)": free, area from the owner's list, ends 01:30 the next day, ticket link on the example domain.
