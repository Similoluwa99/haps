---
name: screen-quality-checks
description: Use When a screen or shared interface part is created or changed. Keywords: page weight, Lighthouse, throttled network, screen width, accessibility, axe, screen reader, 3G, data use, responsive. Folders: src/app/, src/components/.
---
Load When: any file in `src/app/` or `src/components/` changes what a user sees.
Skip When: the change touches only logic, database files or documents, with no visible change.

# Screen quality checks

## Purpose
Measure each changed screen against the PRD and report numbers, not opinions.
Serves: S1 to S18, F6, F14, Quality rules (Speed, Lite, Accessibility, Responsiveness).
Plain words: throttling means slowing the network on purpose. Page weight is the data a page downloads.

## Steps
1. List the changed screens by PRD number (S1 to S18).
2. Read the PRD rows that AGENTS.md names for a screen piece. The limits come from those rows. Copy none into code or comments.
3. Page weight: clear the cache, load the screen once, and record the data downloaded and the size of each image. Write each number next to its limit in the report.
4. Scripted session: keep one Playwright script beside the home page code. It follows the steps in the PRD Lite row and records total data. Run it when Home, search, filters or event detail change.
5. Speed: run the speed command throttled as the PRD defines 3G, the number of times the PRD Speed row asks for. Report every run, never an average.
6. Widths: open the screen at each width in the PRD Responsiveness row. At each, check for sideways scrolling and cut-off text.
7. Accessibility: run the accessibility command on each changed screen and fix every violation. The command already checks names for images and buttons, so write no second script.
8. List under "left for the owner": the real phone test and the screen reader test.
9. Never change a limit to make a number pass.

## Failure paths
Run each row on every changed screen it applies to.
| Moment | Screen must | Test |
|---|---|---|
| The network drops while loading | Show a message and a retry action, never a blank page | Playwright offline mode |
| An image fails to load | Keep the text. The layout does not jump | Block image requests |
| Loading, empty and error states | Pass the accessibility scan in each state, not only the filled one | Scan each state |
| Very long titles, accented names, Pidgin text | Nothing cut off at the narrowest width | Fixtures with long and accented text |
| Text enlarged, or browser zoomed | Still readable, nothing hidden (PRD Accessibility row) | Zoom in the test |
| The device is set to another time zone | Times still show Lagos time | Set the browser time zone to London |
| A double tap on a button that submits or leaves Haps | One action, one new tab | Click twice in a row |
| The script is slow or blocked | Reading screens still show their content (PRD Technology choices, web framework) | Turn JavaScript off for read-only screens |
| Refresh or back button in a multi-step flow | A valid screen, with typed input kept | Refresh at each step |
| My Plans opened offline after a new app version | Still opens (only when the piece touches F14) | Open offline after a rebuild |
| A measurement fails (the tool cannot connect or times out) | The report says "not measured". The failed run is listed, never dropped | Force one failure |
A test that passes only on a second try is a failure. Add no automatic retries.

## Done checklist
- [ ] Every changed screen is named by its PRD number.
- [ ] Measured numbers sit next to their limits in the report.
- [ ] Every speed run is listed.
- [ ] Zero accessibility violations on each changed screen, in every state scanned.
- [ ] No sideways scrolling at any listed width.
- [ ] Every failure moment that applies is tested, and none passes only on a retry.
- [ ] The real phone test and the screen reader test are listed as left for the owner.

## Example
Change: S1 event card gets a larger image. The page weight check shows one image over its limit, so the image is resized and the check runs again.
