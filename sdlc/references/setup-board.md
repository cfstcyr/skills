# Board

The `board` section tells the lead where the card of a request is, and when to move it. The board follows the work: a card moves because something happened, and no column starts or stops the work.

1. Find the board and read it with the tools that you have. Get the columns, and what the tool needs to move a card to each one. A column is what the board calls a state: a status in a tracker, a heading in a board file, a `status` field when each card is a file. Write an `id` only when the name is not enough to move a card.
2. Give a `when` to each column that matches a moment of the process, and leave the other columns out. A column for something that the owner does, such as a validation or a release, matches no moment. The moments are:
   - you take the request
   - the scout has reported
   - a builder starts
   - the reviewer and QA start
   - you wait for the owner
   - the definition of done is reached
3. Add to your questions what the lead does when a request has no card: create one, stop and tell the owner, or work without one.
4. For a board in the repository, say in `where` whether its changes are committed, and in which commit.

A tracker, here Jira, where the tool moves a card with the id of a transition:

```yaml
board:
  where: https://example.atlassian.net/jira/software/projects/TAL/boards/12
  no_card: stop and tell the owner
  columns:
    - name: In Progress
      id: "21"
      when: you take the request
    - name: Blocked
      id: "51"
      when: you wait for the owner
    - name: In Review
      id: "31"
      when: the definition of done is reached
```

A board file in the repository, where the columns are its headings:

```yaml
board:
  where: KANBAN.md at the project root, never committed
  no_card: create one under Next
  columns:
    - name: In progress
      when: you take the request
    - name: Needs owner
      when: you wait for the owner
    - name: Done
      when: the definition of done is reached
```

One file for each card, where the columns are the values of its `status` field:

```yaml
board:
  where: .kanban/tickets/<card>.md, committed with the change
  no_card: work without one
  columns:
    - name: doing
      when: you take the request
    - name: review
      when: the reviewer and QA start
    - name: done
      when: the definition of done is reached
```
