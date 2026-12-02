# Discoverability: Manual Test Plan

Checks run by hand for this work item. At closeout each check folds into the project repo `CLAUDE.md` of the lobe it exercises.

## Setup

Signed in to GitHub in a browser, and signed out in a private window for search results as an anonymous visitor sees them.

## Test cases

1. **About boxes** — open each of the four repos and mini-brain-toolkit.
   - **Expected:** the description reads as planned, with no truncation surprise, and the topics show as planned.
2. **Shared topic page** — open github.com/topics/virtual-views.
   - **Expected:** all four repos are listed.
3. **Toolkit topic page** — open github.com/topics/mini-brain.
   - **Expected:** mini-brain-toolkit and virtual-view-brain are listed.
4. **Pinned profile cards** — open the profile page.
   - **Expected:** pinned cards show the new descriptions without awkward cuts.
