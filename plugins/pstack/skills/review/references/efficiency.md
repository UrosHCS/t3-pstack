# Efficiency

Walk one typical input and one reachable edge case through changed loops, branches, retries, subscriptions and handlers. Trace each update through its consumers. Identify the step where the result is already decided and any work after it that can no longer affect the outcome.

Look for discarded work before guards, repeated computation with unchanged inputs, eager loading on rarely used paths, needless serialization of independent I/O, repeated copies and nested scans. Include how often the path runs and what grows with input size.

For wasted work, show the input, the step and why its result cannot matter. For useful but expensive work, establish a hot path or meaningful data volume. Skip tiny savings that require more machinery. Leave query plans to Data access.
