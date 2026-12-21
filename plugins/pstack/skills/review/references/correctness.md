# Correctness

Name the input, state or sequence of events that triggers each failure. Trace a real caller to it.

- Walk the normal path, a boundary and a failure. Check predicates, field selection, empty and zero values, time zones and encodings where callers can reach them.
- Interrupt a multi-step operation between steps. Check partial writes, lost errors, retries, cleanup, cancellation and concurrent access to shared state.
- Follow untrusted values across boundaries. Check authorization on the actual operation, validation, escaping, secret exposure and unsafe deserialization.
- Search consumers of changed signatures, return values, defaults and stored formats. Include old clients and existing data.
- Compare what the tests proved before and after. Name the regression a test would still let through. Watch for assertions on mocks, deleted branches and fixtures that bypass the behavior.
