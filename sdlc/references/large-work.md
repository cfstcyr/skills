# Large work

You plan, brief, check and merge. Builders write the change.

- Write the plan in a temporary folder that the system creates (like `mktemp -d`), named after the work, and keep it current: the parts, the files that each part owns alone, the order, what QA will run to call each part done, and the state of each part. If you lose your context, continue from this file.
- Have a reviewer read the plan before any builder starts.
- Give each part one builder, in its own copy of the code. Start the parts that do not depend on each other at the same time. Start a dependent part from the work of the part it needs, as soon as that part is built.
- When a part is built, start its reviewer and its QA at the same time.
- Merge one part at a time. Run the project's checks after each merge.
- After the last merge, have QA run the whole request on the result. That report goes to the owner.
