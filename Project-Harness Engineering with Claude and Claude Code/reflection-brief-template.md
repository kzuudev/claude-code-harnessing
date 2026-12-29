# Reflection Brief — Harness Engineering Capstone

**Name:** John Kevin T. Dela Cruz  
**Date:** December 29, 2026


**Environment**

- **Model(s):** `claude-haiku-5-5`, as recorded in the System 1 run summary and System 2 case-facts extraction output. System 3 used a local configuration validator, while System 4 used a recorded response without live API calls.
- **OS / Python:** Linux / Python 3.13.18 (`py3.13-venv`).
- **Approx. API spend:** System 1 incurred an estimated cost of $0.0198 for eight claims. System 2 used live Claude API calls, but its total API cost was not separately measured. Systems 3 and 4 did not incur live API costs during validation and recorded-response execution.

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.

→ In run 20261229_123916, the trace claim_06_low_confidence_escalation.jsonl recorded the sequence tool_use → tool_use → tool_use → end_turn across four turns. The agent first retrieved policy information, recorded five claim facts, and escalated the case because of unresolved ambiguity. The loop control is implemented in the run() function in claims_intake/loop.py, where end_turn terminates execution and tool_use continues tool processing. Unexpected stop reasons are handled separately, preventing the loop from proceeding with unsupported response states.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?

→ One anti-pattern checked by tests/test_antipatterns.py is using a hardcoded iteration limit as the primary stopping mechanism. The test test_no_integer_literal_iteration_cap_in_loop() verifies that claims_intake/loop.py does not rely on fixed iteration limits such as for _ in range(3). In my run 20261229_123916, the claim_06_low_confidence_escalation.jsonl trace required four turns, consisting of three tool_use responses followed by end_turn. If the loop stopped after three turns, it would not receive the final termination signal. Using stop_reason allows the agent to finish naturally while configurable resource budgets provide execution safeguards..

In System 1, deterministic loop control is implemented by the run() function in claims_intake/loop.py, which checks response.stop_reason to determine whether to execute tools or terminate. In run 20261229_123916, the agent continued through three tool_use turns before stopping on end_turn. By comparison, the model's decision to escalate the ambiguous claim was guided by the tool descriptions and prompt instructions, resulting in an escalate_to_human call with confidence 0.4. Deterministic controls are appropriate for enforcing execution boundaries, while prompts guide decisions that require interpreting claim information.

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?

Evidence: claims_intake/loop.py, system1/claim_06_low_confidence_escalation.jsonl

→ In claims_intake/tools.py, the terminal tools route_to_adjuster and escalate_to_human handle alternative outcomes for the same claim. The routing tool requires classification confidence of at least 0.6 and an assessed severity, while escalation is intended for low-confidence or ambiguous cases. In run 20261229_123916, the agent escalated claim_06_low_confidence_escalation with confidence 0.4 because multiple coverage categories remained possible. Structured errors include error_category, is_retryable, and message, allowing the agent to distinguish permanent validation failures from retryable execution failures.

Evidence: claims_intake/tools.py, system1/claim_06_low_confidence_escalation.jsonl

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?

→ In my System 1 run 20261229_123916, claim_06_low_confidence_escalation completed in 4 turns, with an estimated API cost of $0.0025 and a classification confidence of 0.4. The complete execution processed eight claims, with 7 routed and 1 escalated, at an estimated total cost of $0.0198. These outcomes match the README's expected results of seven routed claims and one escalation, while the total API cost is consistent with its estimate of a few cents. The README does not specify an exact turn count or per-claim cost, so a numerical difference cannot be calculated. Actual token usage and tool execution may vary depending on the model's responses and the complexity of each claim.

Evidence:

system1/summary.md
system1/claim_06_low_confidence_escalation.jsonl
03-dynamic-decomposition/README.md, line 65

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?

→ My run `20261229-132520` reduced the baseline from **52,347** to **22,823** tokens, a **56.4% reduction** (`system2/budget.json`). The active section was the largest at **21,374 tokens**, much larger than the other sections. It was preserved verbatim because it contains the ongoing payment-method issue, including details such as `AVS_MISMATCH` and the new card ending in `7782`. This keeps current evidence available without relying on a lossy summary.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.

→ The strategy compresses resolved history while keeping the current unresolved conversation byte-exact. My assembled budget contained **686 tokens** for resolved refund, **514** for resolved subscription, **270** for case facts, and **21,374** for active conversation (`system2/budget.json`). This keeps the context below half the baseline while retaining details the model may need for follow-up questions. The structured facts block also preserves precise fields such as `payment_update_status: in_progress`.

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?

→ The normal compressed-context evaluation passed **6/6** questions (`system2/eval.jsonl`). In the case-facts-stripped control, **Q6 failed** because the model could not give the exact status token `in_progress`, even though it answered correctly with the facts block present (`system2/eval_control.jsonl`). Q1 still passed in the control, so I would not claim that every case-fact question regressed. This shows that the facts block is important for reliably retrieving at least one precise structured status.

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?

→ In System 3, `.claude/rules/tests.md` uses the following glob patterns:

    paths:
      - "**/*.test.tsx"
      - "**/*.test.ts"

These rules apply to matching test files throughout the monorepo, including React and API components. Unlike a directory-level `CLAUDE.md`, path-scoped rules target specific file types regardless of their directory. This avoids duplicating testing conventions and helps maintain consistent practices.

**Evidence:** `system3/.claude/rules/tests.md`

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

→ In System 4, the decide() function in shift_monitor/recovery.py uses a 30-minute staleness threshold to determine whether an interrupted session should resume or start fresh. The system resumes only when unfinished steps exist and the latest step is no more than 30 minutes old; otherwise, it starts a new session using previously recorded findings as a summary. Forked investigations are isolated through fork_for_hypothesis() in shift_monitor/fork.py, which copies the main hot_state.json into a separate directory under forks_root/<hypothesis_id>/. Each investigation can maintain its own scratchpad, while merge_findings() reads the fork's findings and appends them to the main scratchpad without overwriting the original hot state. This design prevents stale execution context and isolated investigations from directly modifying the main state, while still allowing useful findings to be preserved.

Evidence:

shift_monitor/recovery.py
shift_monitor/fork.py
system4/shift_scratchpad.jsonl
system4/database_and_hot_state_verification.png
system4/pytest_output.png (33 passing tests)

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?

→ My `data/hot_state.json` measured **965 bytes**, well below the approximately **5 KB** budget (`system4/database_and_hot_state_verification.png`). Keeping the hot state small prevents context and state from growing every time a new shift runs. The larger defect history remains in SQLite, while the scratchpad preserves shift-level conclusions (`system4/shift_scratchpad.jsonl`). This separation makes repeated shift execution more manageable over time.

---

## Part 2 — Synthesis

14. **Three layers.** Point to a file/artifact for each layer and justify.

→ Model: The Claude responses in `system1/claim_06_low_confidence_escalation.jsonl` selected tools and eventually returned `end_turn`; the model generated the requests and text.
→ Harness: The System 3 files `system3/CLAUDE.md` and `system3/.claude/` define reusable instructions, rules, commands, and a skill; the validator returned `OK` (`system3/ecommerce_team_config_result.png`).
→ Orchestration: The System 4 shift workflow selected **17 of 40** defects, persisted a **965-byte** hot state, and appended a shift conclusion (`system4/shift_execution.png`, `system4/shift_scratchpad.jsonl`).

Together, these layers separate model decisions, the rules and tools surrounding the model, and the long-running workflow that coordinates work across sessions.

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?

→ In System 1, deterministic control is enforced by the run() function in claims_intake/loop.py, which checks response.stop_reason to determine whether the agent should continue or terminate. The function continues tool processing when the response is tool_use, returns when it is end_turn, and raises UnexpectedStopReason for unsupported values. In my run 20261229_123916, the agent continued through three tool_use turns before terminating on end_turn. In contrast, the decision to escalate claim_06_low_confidence_escalation was guided by the model's interpretation of the claim and the tool descriptions, resulting in escalate_to_human with reason unresolved_ambiguity and confidence 0.4. Deterministic controls are appropriate for enforcing execution boundaries, while prompts guide decisions requiring contextual judgment.

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?

→ System 2 reduced a single conversation from **52,347** to **22,823** tokens (**56.4% reduction**) by summarizing resolved issues while preserving the active section (`system2/budget.json`). System 4 kept cross-shift active state to **965 bytes** while storing **40** defects in SQLite and selecting **17** for Shift C (`system4/database_and_hot_state_verification.png`, `system4/shift_execution.png`). Both avoid putting all available history into the model context. System 2 compresses information within a conversation, while System 4 persists and retrieves relevant information across separate sessions.

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?

→ In System 3, the test test_ac_04_03_allowed_tools_read_only() verifies that the /deploy-check skill cannot include write-capable tools in its allowed-tools configuration. The test uses write_capable_tools(tool_list) and asserts not offenders, meaning the validation fails if an unsafe tool is detected. This is important because a single successful deployment check would not necessarily reveal whether the configuration permits unintended file modifications. By enforcing a read-only allowlist, the system reduces the risk of accidental repository changes during pre-deployment validation. My System 3 test suite passed 35 tests, confirming that the supplied configuration satisfies these checks.

Evidence:

tests/test_us04_deploy_check_skill.py
system3/.claude/skills/deploy-check/SKILL.md
system3/pytest-output.png

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.

→ For System 1, the blast radius of incorrect agent behavior includes routing claims to the wrong adjuster queue, failing to escalate ambiguous cases, or repeatedly executing tools. In my run 20261229_123916, the agent correctly escalated claim_06_low_confidence_escalation with confidence 0.4 instead of routing it automatically. The main kill switch is the Budget mechanism in claims_intake/budget.py, which enforces token and wall-clock limits and raises BudgetExceeded when those limits are reached. Additional safeguards include UnexpectedStopReason in claims_intake/loop.py and session.terminal_called in claims_intake/tools.py, which prevent unsupported continuation and repeated terminal actions.
---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)

→ I did not encounter any major execution failures while running the four reference implementations. To verify that the systems were working correctly, I ran their automated tests and checked the generated artifacts against the expected results. System 1 successfully processed eight claims, System 2 achieved a 56.4% token reduction with all six evaluations passing, System 3 returned OK during configuration validation, and System 4 processed 17 new defects while maintaining a 965-byte hot-state file. These results gave me confidence that the systems were functioning according to their intended designs.

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.

→ I would make the System 2 run-artifact location explicit to the test runner, for example through a documented run ID or artifact-path option. My context strategy completed with **56.4% token reduction** and **6/6 evaluations passed**, yet the initial pytest run still showed **2 skipped** because it could not locate run artifacts (`system2/budget.json`, `system2/eval.jsonl`, initial pytest screenshot). An explicit artifact location would make the verification workflow easier to repeat without unnecessary API calls. I would keep the compression strategy itself because the observed evaluation results met the answerability requirement.

---

