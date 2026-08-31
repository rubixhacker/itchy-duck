# Issue tracker: GitHub

Issues for this repository live on GitHub. Use the `gh` CLI and infer the repository from the local `origin` remote.

## Publishing and reading

- Create an issue with `gh issue create`.
- Read an issue and its discussion with `gh issue view <number> --comments`.
- Comment with `gh issue comment <number> --body "<answer>"`.
- Close with `gh issue close <number>`.
- Apply labels or assignees with `gh issue edit`.

## Wayfinding operations

- The canonical map is the issue labelled `wayfinder:map`.
- Decision tickets are GitHub sub-issues of the map and carry exactly one of `wayfinder:research`, `wayfinder:prototype`, `wayfinder:grilling`, or `wayfinder:task`.
- Claim a ticket before working it by assigning it to the driving developer. Open, unassigned tickets are unclaimed.
- Use GitHub's native issue dependencies for blocking. Add an edge with `gh api --method POST repos/rubixhacker/itchy-duck/issues/<blocked>/dependencies/blocked_by -F issue_id=<blocker-database-id>`.
- The frontier is the map's open, unassigned sub-issues with no open blockers, in map order.
- Resolve a ticket by posting its answer as a resolution comment, closing it, and appending a linked one-line gist to the map's `Decisions so far` section.
- Refer to every map and ticket by its linked title in human-facing text, never by a bare issue number.
