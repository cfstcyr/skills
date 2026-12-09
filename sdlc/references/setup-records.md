# Records

The `records` section lists what the lead keeps when a request ends, and where. All other files stay in the temporary folder of the request.

A request produces the scout's report with its proofs, the review reports, the QA reports, the files that a QA report names, such as a log or screenshots, and the plan on large work.

1. Add to your questions which of these the owner wants to keep. Propose the places that the project already has: the pull request when the definition of done has one, the card when there is a board, a folder that already holds such files.
2. Write each `where`:
   - For a place in the repository, say whether the files are committed, and in which commit. QA's files exist only after the commit that QA tested.
   - Name a folder after something that every request has, such as its branch. A request can have no card.
   - A log quotes the data that QA ran on. When the project keeps that data out of the repository, keep the log out of it too.

```yaml
records:
  - what: QA report
    where: a comment on the pull request
  - what: QA report
    where: a comment on the card
  - what: QA report and its log
    where: docs/qa/<branch>/, in a commit of its own after the change
  - what: review and QA reports
    where: .kanban/evidence/<card>/, numbered files, linked from the card, never committed
```
