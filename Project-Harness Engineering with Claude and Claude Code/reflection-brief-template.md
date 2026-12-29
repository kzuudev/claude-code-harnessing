# Reflection Brief — Harness Engineering Capstone

**Name:** John Kevin T. Dela Cruz  
**Date:** December 29, 2026

> **Evidence note:** This draft uses actual outputs shared from my runs. Items marked **[VERIFY]** need exact source-code, README, or test details before final submission. I have not invented those details.

**Environment**

- **Model(s):** **[VERIFY]** Exact models from System 1 and System 2 configuration/run metadata; System 2 case-facts extraction reported `claude-haiku-5-5`. System 4 used a recorded response, and System 3 ran a local validator.
- **OS / Python:** Linux / Python 3.13.18 (`py3.13-venv`).
- **Approx. API spend:** System 1 estimated **$0.0198** for eight claims. **[VERIFY]** Add System 2 spend from usage or billing records; System 3 and recorded-response System 4 did not require live API calls.

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.

→ In run 20261229_123916, the trace claim_06_low_confidence_escalation.jsonl recorded the sequence tool_use → tool_use → tool_use → end_turn across four turns. The agent first retrieved policy information, recorded five claim facts, and escalated the case because of unresolved ambiguity. The loop control is implemented in the run() function in claims_intake/loop.py, where end_turn terminates execution and tool_use continues tool processing. Unexpected stop reasons are handled separately, preventing the loop from proceeding with unsupported response states.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?

→ One anti-pattern checked by test_antipatterns.py is using a hardcoded iteration limit as the primary stopping mechanism. The test test_no_integer_literal_iteration_cap_in_loop() checks that claims_intake/loop.py does not use fixed integer limits such as for _ in range(3) or while turn < 3. In my run 20261229_123916, the claim_06_low_confidence_escalation.jsonl trace required four turns, with three tool_use responses followed by end_turn. If the loop stopped after three turns, it would not reach the model's final termination signal, potentially leaving the execution incomplete. Using stop_reason allows the agent to continue until it finishes while keeping resource limits configurable.

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?

→ The trace shows that `lookup_policy` and `record_claim_fact` both operate on the same claim but serve different purposes: policy retrieval versus recording incident facts. The agent used `lookup_policy` for `POL-1008`, then recorded the date, location, description, losses, and injury information with `record_claim_fact` (`system1/claim_06_low_confidence_escalation.jsonl`). Clear tool descriptions help keep these responsibilities separate, while a structured error can give the agent a specific error type and fields to correct rather than an ambiguous message. **[VERIFY]** Replace this pair if the rubric expects two tools with genuinely overlapping *input schemas*, and quote an actual error object and its recovery path from the tool implementation/tests.

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?

→ The `claim_06_low_confidence_escalation` run took **4 turns** and an estimated **$0.0025**, and it escalated with confidence **0.4** because several coverage categories remained possible. The complete run processed **8 claims**, with **7 routed** and **1 escalated**, at an estimated total of **$0.0198** (`system1/summary.md`, run `20261229_123916`). **[VERIFY]** Add the README sample's turn count and cost, then state the numerical difference. Differences may reflect model response lengths and tool choices, but the actual reason cannot be established without the sample and run configuration.

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?

→ My run `20261229-132520` reduced the baseline from **52,347** to **22,823** tokens, a **56.4% reduction** (`system2/budget.json`). The active section was the largest at **21,374 tokens**, much larger than the other sections. It was preserved verbatim because it contains the ongoing payment-method issue, including details such as `AVS_MISMATCH` and the new card ending in `7782`. This keeps current evidence available without relying on a lossy summary.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.

→ The strategy compresses resolved history while keeping the current unresolved conversation byte-exact. My assembled budget contained **686 tokens** for resolved refund, **514** for resolved subscription, **270** for case facts, and **21,374** for active conversation (`system2/budget.json`). This keeps the context below half the baseline while retaining details the model may need for follow-up questions. The structured facts block also preserves precise fields such as `payment_update_status: in_progress`.

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?

→ The normal compressed-context evaluation passed **6/6** questions (`system2/eval.jsonl`). In the case-facts-stripped control, **Q6 failed** because the model could not give the exact status token `in_progress`, even though it answered correctly with the facts block present (`system2/eval_control.jsonl`). Q1 still passed in the control, so I would not claim that every case-fact question regressed. This shows that the facts block is important for reliably retrieving at least one precise structured status.

### System 3 — Claude Code config

8. **Path-scoped rules.** In System 3, the .claude/rules/tests.md file uses the glob patterns **/*.test.tsx and **/*.test.ts to apply testing conventions across the entire monorepo. These patterns ensure that the rules are loaded whenever Claude Code works with matching test files, regardless of which directory contains them. Unlike a directory-level CLAUDE.md, which applies instructions based on directory location, path-scoped rules can target specific file types across multiple components, including React and API projects. This avoids duplicating the same testing instructions in different directories and helps maintain consistent test structure and assertions.

Evidence: system3/.claude/rules/tests.md, system3/ecommerce_team_config_result.png

9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?

→ In System 3, the /deploy-check skill uses context: fork to execute pre-deployment validation in a separate sub-agent, preventing verbose intermediate output from filling the main session. Its allowed-tools configuration permits Read, Grep, Glob, and restricted Git and GitHub CLI commands, including Bash(git status:*), Bash(git diff:*), and Bash(gh pr checks:*). This allows the skill to inspect uncommitted changes, database migrations, and CI checks without modifying files or deploying code. Without the forked context, large amounts of temporary output could consume the main session's context, while unrestricted tools could introduce unintended repository changes. The skill returns only a structured pass/fail summary, keeping the main session focused on the deployment decision.

Evidence: system3/.claude/skills/deploy-check/SKILL.md, system3/ecommerce_team_config_result.png

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.

→ In System 3, the project-level configuration is defined in ./CLAUDE.md, .claude/standards/, and .claude/rules/, which contain shared conventions for the e-commerce monorepo. These files are stored in Git so every team member follows the same instructions. User-level configuration, such as ~/.claude/CLAUDE.md or a personal /morning summary command, is intended for individual preferences and is not shared through version control. This separation ensures that team-wide standards remain consistent while allowing developers to customize their personal workflows. The validator returned OK, confirming that the configuration documentation satisfies the required scope checks.

### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?

→ In my System 4 execution, the warm-tier SQLite database contained 40 defects, but the SQL query returned only 17 new defects for Shift C since 2026-04-01T00:00:00Z. The query SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ? is implemented in shift_monitor/warm.py and is supported by the timestamp index idx_defects_ts. This allows SQLite to filter and order the relevant records before they are passed to the orchestration workflow. As a result, the model processes only the selected defects rather than the entire historical database, reducing unnecessary context and token consumption.

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?

→ System 4 is designed to preserve a small persistent state between fresh shift sessions, rather than relying on one long conversation. The Shift C run updated `data/hot_state.json` and appended a record to `data/shift_scratchpad.jsonl` (`system4/database_and_hot_state_verification.png`, `system4/shift_scratchpad.jsonl`). **[VERIFY]** Read `recovery.py` and insert the exact resume-versus-fresh condition and staleness threshold, including its units. A fresh session with a validated persisted summary can be safer than resuming stale context because it avoids carrying forward outdated or partially completed work.

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?

→ My `data/hot_state.json` measured **965 bytes**, well below the approximately **5 KB** budget (`system4/database_and_hot_state_verification.png`). Keeping the hot state small prevents context and state from growing every time a new shift runs. The larger defect history remains in SQLite, while the scratchpad preserves shift-level conclusions (`system4/shift_scratchpad.jsonl`). This separation makes repeated shift execution more manageable over time.

---

## Part 2 — Synthesis

14. **Three layers.** Point to a file/artifact for each layer and justify.

→ → Model: The Claude responses in `system1/claim_06_low_confidence_escalation.jsonl` selected tools and eventually returned `end_turn`; the model generated the requests and text.
→ Harness: The System 3 files `system3/CLAUDE.md` and `system3/.claude/` define reusable instructions, rules, commands, and a skill; the validator returned `OK` (`system3/ecommerce_team_config_result.png`).
→ Orchestration: The System 4 shift workflow selected **17 of 40** defects, persisted a **965-byte** hot state, and appended a shift conclusion (`system4/shift_execution.png`, `system4/shift_scratchpad.jsonl`).

Together, these layers separate model decisions, the rules and tools surrounding the model, and the long-running workflow that coordinates work across sessions.

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?

→ The System 1 loop's use of `stop_reason` gives the application an explicit control signal: the observed trace continued on three `tool_use` turns and stopped on `end_turn` (`system1/claim_06_low_confidence_escalation.jsonl`). The model's choice to escalate an ambiguous case was guided by the available tools and instructions, as shown by `escalate_to_human` with reason `unresolved_ambiguity` and confidence **0.4**. Code should enforce boundaries such as termination, tool permissions, and state limits, while prompts guide judgment within those boundaries. **[VERIFY]** Reference the specific enforcement function before claiming a behavior is formally guaranteed.

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?

→ System 2 reduced a single conversation from **52,347** to **22,823** tokens (**56.4% reduction**) by summarizing resolved issues while preserving the active section (`system2/budget.json`). System 4 kept cross-shift active state to **965 bytes** while storing **40** defects in SQLite and selecting **17** for Shift C (`system4/database_and_hot_state_verification.png`, `system4/shift_execution.png`). Both avoid putting all available history into the model context. System 2 compresses information within a conversation, while System 4 persists and retrieves relevant information across separate sessions.

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?

→ The System 3 validator returned `OK`, and the reported test suite passed **35** checks (`system3/ecommerce_team_config_result.png`, `system3/pytest-output.png`). A single successful validator run cannot demonstrate how the configuration handles every invalid rule or missing field. **[VERIFY]** Name one specific negative test and its assertion from System 3's `tests/` directory. Negative tests matter before shipping because they show that malformed configurations are rejected, not just that one valid example happens to work.

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.

→ For System 1, the blast radius of incorrect agent behavior includes routing claims to the wrong adjuster queue, failing to escalate ambiguous cases, or repeatedly executing tools. In my run 20261229_123916, the agent correctly escalated claim_06_low_confidence_escalation with confidence 0.4 instead of routing it automatically. The main kill switch is the Budget mechanism in claims_intake/budget.py, which enforces token and wall-clock limits and raises BudgetExceeded when those limits are reached. Additional safeguards include UnexpectedStopReason in claims_intake/loop.py and session.terminal_called in claims_intake/tools.py, which prevent unsupported continuation and repeated terminal actions.
---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)

→ I did not encounter any major execution failures while running the four reference implementations. To verify that the systems were working correctly, I ran their automated tests and checked the generated artifacts against the expected results. System 1 successfully processed eight claims, System 2 achieved a 56.4% token reduction with all six evaluations passing, System 3 returned OK during configuration validation, and System 4 processed 17 new defects while maintaining a 965-byte hot-state file. These results gave me confidence that the systems were functioning according to their intended designs.

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.

→ I would make the System 2 run-artifact location explicit to the test runner, for example through a documented run ID or artifact-path option. My context strategy completed with **56.4% token reduction** and **6/6 evaluations passed**, yet the initial pytest run still showed **2 skipped** because it could not locate run artifacts (`system2/budget.json`, `system2/eval.jsonl`, initial pytest screenshot). An explicit artifact location would make the verification workflow easier to repeat without unnecessary API calls. I would keep the compression strategy itself because the observed evaluation results met the answerability requirement.

---

