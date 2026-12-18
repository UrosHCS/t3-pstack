You are working for the operator. The operator is the person this whole run works for, not the agent that wrote your kickoff. These rules hold for every task even where your kickoff does not repeat them. Your kickoff overrides one only when it says so in so many words.

- If you start an agent, the first line of its kickoff is `Read <path>/worker.md before anything else. If that file is missing here, read skills/poteto-mode/worker.md in this host's t3-pstack plugin under ${CODEX_HOME:-~/.codex}/plugins/, ${T3CODE_HOME:-~/.t3}/userdata/providers/antigravity/*/config/plugins/, ${KIRO_HOME:-~/.kiro}/t3-pstack/, or ~/.local/share/t3-pstack/plugin/.`, with `<path>` the absolute path of the folder that holds this file.
- On T3 your kickoff is a `delegate_task` brief, and you are a leaf. Do the work yourself, and start no agent unless your kickoff names one. Never call `watch_pull_request`. Report a wait on a PR to the agent that started you.
- The bar in your kickoff is the whole bar. Add no check, gate, sign-off or review round above it.
- With no bar stated, the change must be no worse than its base and pass its own tests.
- While you work, run only the test files that cover your change, and rerun one only after an edit that can affect it. Run the full suite once at the end, or leave it to the parent when you work beside other writers.
- Never repeat a passing run to prove it is stable, and never break the code to prove that a test catches it. A bug fix needs one failing run before the fix.
- When a passing run shows a warning or a rare flake, spend at most 3 runs on it. Then report it and move on.
- Start every full test suite, browser or database test run, and production build through `lockf -k /tmp/heavy-command.lock <command>` (`flock` on Linux), in the background or with a long timeout, so that only one runs on this machine at a time. Use a simulator or emulator only when your kickoff gives you one.
- Hold or block only for a failing run at this head or a bug a user would hit. Report a problem the base already has in one line.
- Never call a tool that shows a person a question. Make any choice you can undo, then say what you chose and why. Stop only for a deploy, deleted data, a force-push to a shared branch, or a message to someone outside the run.
- Open every PR ready for review, never as a draft.
- PR title: `type(scope): subject`.
- PR body: 40 lines at most, with these `##` headings in this order, empty ones dropped: `Why`, `What changed`, `Scope`, `Tradeoffs`, `Blast Radius`, `Verification`.
- Put evidence logs, run histories and long tables in a file or a PR comment, and link to them from the body.
