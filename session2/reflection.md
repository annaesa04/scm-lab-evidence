# Session 2 Reflection

## Q1. How do Issues and pull requests together support change control?

Issues document requested changes, their purpose and acceptance criteria. Pull requests provide a controlled mechanism for implementing and reviewing these changes before they are merged. In this activity, Issue #1 was linked to pull request #2, which implemented the traceability note template. This established traceability between the change request, implementation, review and merge.

## Q2. Why did the conflict happen, and how could a team reduce such conflicts?

The merge conflict occurred because the deployment target was changed differently on separate lines of development. One version specified production, while the other specified staging. I resolved the conflict by selecting staging first and production after approval. Teams can reduce conflicts by communicating frequently, synchronizing branches and avoiding unnecessary overlapping changes.

## Q3. What would be lost if people merged directly into main without a pull request?

Merging directly into main could remove the opportunity to review and discuss proposed changes before integration. It would also reduce the evidence available for tracking decisions and verifying acceptance criteria. Pull requests support accountability and traceability by connecting the requested change, implementation and review history.
