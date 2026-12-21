# Data access

Read the actual schema, migrations, indexes and callers. Identify the repository's query layer and the data volume and frequency this path serves.

- Match indexes to filters, joins and ordering. Check for queries inside loops, unbounded reads, overfetching and missing pagination. Name the input that makes the cost matter.
- Follow the transaction from acquisition to commit. Which writes must succeed together? Can another writer intervene between read and write? Check when locks expire relative to external work, retries and cleanup.
- Check migration locks, backfills, existing rows and clients running during rollout. Trace how old and new versions read and write through the transition.
- Compare placement and query style with nearby code. Check parameter binding and whether dropping to a lower-level API bought anything. Favor readability on rare, bounded paths.
