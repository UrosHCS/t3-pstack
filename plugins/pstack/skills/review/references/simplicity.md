# Simplicity

Read comparable implementations in the affected subsystem before widening the search. Cite the existing helper, library or platform feature that already does the job. Check the manifest for a dependency used for a single trivial operation.

Look for unused flexibility, impossible states, redundant guards, wrappers that only forward calls, repeated parameter groups, branching on the same type in several places and logic that belongs with the data it repeatedly reaches into. Check dead paths, debugging leftovers and duplicate implementations. Show the smaller equivalent and what it removes. Keep safety checks intact.

A local convention takes precedence over a repo-wide majority. Cite two comparable examples when available. A migration or concrete constraint can explain a departure. Mixed precedents alone support no finding. Treat a code smell as a clue and name the cost before recommending a restructure.
