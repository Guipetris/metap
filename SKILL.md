---
name: metap
description: >
  Meta-prompt engineering co-pilot. Evaluates, rewrites, and recommends the optimal model for any
  draft prompt. Multi-agent pipeline: Opus analyst, Sonnet rewriter, Sonnet scorer. Use when the
  user says "metap", "meta-prompt", or wants to improve a prompt before executing it.
license: Apache-2.0
argument-hint: [--auto] [--deep] "<your draft prompt>"
metadata:
  author: Guipetris
  version: "2.0.0"
---

<Purpose>
Metap takes a draft prompt, evaluates its quality across 7 dimensions, rewrites it for maximum
clarity and effectiveness, recommends the optimal model (haiku/sonnet/opus) based on multi-dimensional
task scoring, and optionally executes the improved prompt. Three specialized agents handle analysis,
rewriting, and validation independently to prevent self-confirmation bias.

```
/metap "Analyze this Terraform module for security issues"
/metap --auto "Write a Python script to parse CloudWatch logs"
```

With `--deep`, metap runs Phase 0 first: reads the SessionStart environment snapshot, searches
auto-memory, assesses which parts of the codebase the task touches, recommends skills and agents,
and writes an approach brief that enables mid-session revalidation. Deep mode auto-triggers on
first invocation in a new project (no enrichments.json entry).

```
/metap --deep "Design the ingestion retry strategy"
```
</Purpose>

<Use_When>
- User wants to improve a prompt before executing it
- User says "metap" or "meta-prompt"
- User asks "how should I prompt this?" or "is this a good prompt?"
- User wants a model recommendation for a task
- User wants to understand what makes their prompt weak or strong
- User wants deep context evaluation before planning (`--deep` flag)
- First invocation in a new project (auto-triggers `--deep` if no enrichments exist)
</Use_When>

<Do_Not_Use_When>
- User has a fully-formed prompt and just wants execution -- execute directly
- User wants brainstorming or ideation -- use /brainstorming
- User wants to create a skill, not improve a prompt -- use /skill-creator
- User is asking about prompt engineering theory, not evaluating a specific prompt -- answer directly
- The "prompt" is actually a command or skill invocation, not a natural language prompt
</Do_Not_Use_When>

<Why_This_Exists>
Prompt quality is the single biggest lever on Claude's output quality, yet most prompts are written
ad-hoc without evaluation. Metap closes this gap by applying structured analysis before execution.

The multi-agent architecture is intentional: a single opus call could analyze, rewrite, and score in
one pass, but separation of concerns prevents self-confirmation bias -- the Scorer cannot rationalize
the Rewriter's work as "improved" because it didn't write it. Each agent has a focused context, and
only the Analyst needs opus; downstream agents execute against opus-quality instructions on cheaper
sonnet.
</Why_This_Exists>

<Execution_Policy>
- Three agents execute sequentially: Analyst (opus) -> Rewriter (sonnet) -> Scorer (sonnet)
- Each agent is dispatched via Agent() inline calls with explicit model routing
- The orchestrator runs on the default session model
- Stateless: no files written, no state persisted, no resume capability
- Graceful degradation: if any agent fails, show whatever was successfully produced
- Regression detected by Scorer triggers one Rewriter retry (max 1)
- Model routing: Opus (Analyst), Sonnet (Rewriter, Scorer)
- Phase 0 (--deep only): reads /tmp/claude-context.json, searches memory, writes approach brief to /tmp/
- Approach brief enables revalidation checkpoints after each agent dispatch
- Enrichments written to ~/.claude/context-eval/enrichments.json for cross-session learning
- First invocation in a project with no enrichments entry auto-enables --deep
</Execution_Policy>

<Tool_Usage>
- Read: to read CLAUDE.md files (global, project-level, project-scoped)
- Agent: to dispatch Analyst (opus), Rewriter (sonnet), Scorer (sonnet) sub-agents
- Agent: to execute the final rewritten prompt if user approves
- Text output: to render the formatted analysis and rewrite result
- Without --deep: no file writes, no Bash, no Glob/Grep. Stateless, read-only.
- Write: to create approach briefs (/tmp/approach-*.md) and update enrichments.json (--deep only)
- Glob/Grep: to assess codebase structure during Phase 0 (--deep only)
</Tool_Usage>

<Steps>

## Invocation

Parse `{{ARGUMENTS}}` to determine mode and extract the draft prompt.

### Step 1: Parse Arguments

1. If `{{ARGUMENTS}}` is empty or whitespace-only, print usage and stop:
   ```
   Usage: /metap [--auto] [--deep] "your draft prompt"

   Evaluates, rewrites, and recommends the optimal model for your prompt.
   --auto    Skip confirmation and execute the rewritten prompt immediately.
   --deep    Run Phase 0 context evaluation before planning.
   ```

2. Check for `--auto` flag: if `{{ARGUMENTS}}` starts with `--auto` (case-insensitive), set `auto_mode = true` and strip `--auto` from the remaining string.

3. Check for `--deep` flag: if the remaining string (after `--auto` extraction) starts with `--deep` (case-insensitive), set `deep_mode = true` and strip `--deep` from the remaining string.

4. Auto-deep detection: if `deep_mode = false`, check whether `~/.claude/context-eval/enrichments.json` contains an entry for the current project path. Read the file and check if `.project_hints["<cwd>"]` exists. If it does NOT exist, set `deep_mode = true` and print:
   ```
   First time in this project — auto-enabling --deep for context evaluation.
   ```

5. Extract the draft prompt: the remaining string after flag extraction. Strip surrounding quotes (single or double) if present.

6. If the extracted prompt is empty after stripping, print usage and stop.

7. Approximate token check: if the draft prompt exceeds ~3000 tokens (roughly 12,000 characters), print a warning:
   ```
   Warning: This prompt is unusually long (~X tokens). The multi-agent pipeline adds overhead
   on top of the prompt length. Consider breaking it into smaller, focused prompts for better results.
   ```
   Continue processing (warning only, not blocking).

### Step 2: Read CLAUDE.md Files

Read all available CLAUDE.md files to pass to the Analyst. Concatenate with source headers.

1. Attempt to read `~/.claude/CLAUDE.md` (user's global preferences).
2. Attempt to read `CLAUDE.md` at the current working directory root (project-level).
3. Attempt to read `~/.claude/projects/<project-path>/CLAUDE.md` (project-scoped user preferences), where `<project-path>` is derived from the current working directory.
4. For each file that exists, prepend a header: `## Source: [path]` and append the content.
5. If no CLAUDE.md files were found, set `claude_md_content = "No CLAUDE.md files found."`

Use the `Read` tool for each file. If a file does not exist, skip it silently.

### Step 3: Phase 0 — Context Evaluation (--deep only)

**Skip this entire step if `deep_mode = false`.** Jump directly to Step 4.

When `deep_mode = true`, run all sub-steps below before dispatching agents. Phase 0 gathers project context, searches memory, assesses the codebase, and writes an approach brief that downstream agents can reference.

#### 3.1: Read Session Snapshot

1. Attempt to read `/tmp/claude-context.json` using the `Read` tool.
2. If the file exists, parse it and extract: `project_name`, `git_branch`, `git_dirty_count`, `stack` (languages, frameworks), `cwd`. Store the parsed object as `session_snapshot`.
3. If the file is missing, collect basics manually:
   - `project_name`: basename of the current working directory.
   - `git_branch`: run `git branch --show-current` via Bash.
   - `git_dirty_count`: run `git status --porcelain | wc -l` via Bash.
   - `stack`: empty list (unknown).
   - `cwd`: current working directory.
   Store these as `session_snapshot`.

#### 3.2: Memory Search

1. Determine the project memory directory: `~/.claude/projects/<project-path>/memory/` where `<project-path>` is derived from the current working directory (same logic as Step 2.3).
2. Read the `MEMORY.md` index file at that directory using the `Read` tool.
3. Scan the index entries. For each entry whose description matches keywords from the user's draft prompt (up to 3 matching entries), read the full memory file using `Read`.
4. Extract prior decisions, known constraints, and known issues from the matched memory files.
5. Store the extracted information as `relevant_memory`. If no memory directory or no matching entries, set `relevant_memory = "No relevant memory found."`.

#### 3.3: Codebase Assessment

1. Extract 2-4 key technical terms from the user's draft prompt (e.g., service names, technologies, patterns).
2. Use `Glob` to find files matching the key terms (e.g., `**/*<term>*`).
3. Use `Grep` to search for the key terms in the codebase, limiting to the top results.
4. From the combined Glob/Grep results, identify up to 3 key files (prefer interfaces, entry points, configuration files).
5. Read those files using the `Read` tool.
6. Store the list of relevant files and a brief summary of what each contains as `relevant_files`. If no relevant files found, set `relevant_files = "No relevant files identified."`.

#### 3.4: Skill Matching

Map keywords from the user's draft prompt to recommended skills:

| Keywords | Recommended Skill |
|----------|------------------|
| debug, fix, broken, error | `/debug-suite` or `/systematic-debugging` |
| feature, add, implement, build | `/metap` for planning |
| test, coverage | `/test-forge` |
| review, PR | `/code-review` |
| refactor, clean | `/ai-slop-cleaner` |
| trace, investigate | `/trace` or `/debug-investigate` |

Store the matched skills as `recommended_skills`. If no keywords match, set `recommended_skills = "No specific skill recommendation — general-purpose task."`.

#### 3.5: Agent Recommendation

Map the task type (inferred from the draft prompt and skill matches) to recommended agents:

| Task Type | Recommended Agents |
|-----------|-------------------|
| Code writing | executor (sonnet), architect (opus) if design decisions needed |
| Bug investigation | debugger (sonnet), tracer (sonnet) |
| Architecture | architect (opus) |
| Code review | code-reviewer (opus) |
| Research | explore (haiku), document-specialist (sonnet) |
| Complex multi-step | executor (opus), verifier (sonnet) |

Store the recommended agents as `recommended_agents`.

#### 3.6: Write Approach Brief

Write an approach brief to `/tmp/approach-$(date +%Y%m%d-%H%M%S).md` using the `Write` tool:

```markdown
## Approach: <one-line task summary from draft prompt>

**What:** <one sentence describing what needs to happen>
**Why:** <one sentence explaining the motivation or trigger>
**Constraints:** <constraints discovered from session_snapshot + relevant_memory>
**Recommended agents:** <from 3.5>
**Recommended skills:** <from 3.4>
**Off-limits:** <any restrictions found in memory or user instructions, or "None identified.">
```

Store the file path as `approach_path`.

#### 3.7: Enrichment Check

1. Read `~/.claude/context-eval/enrichments.json` using the `Read` tool.
2. Look for an entry under `.project_hints["<cwd>"]`.
3. If the entry exists, compare discoveries from this Phase 0 run against it. Update the entry if new stable project-level facts were discovered (e.g., `extra_stack`, `recommended_agents`, `notes`).
4. If the entry does not exist, create it with the stable facts from this run.
5. Write the updated `enrichments.json` back using the `Write` tool.
6. Only store stable project-level facts, NOT task-specific details. Task-specific context belongs in the approach brief, not enrichments.

#### 3.8: Output Context Block

Print the following summary to the user:

```
## Context Evaluation

**Project:** <project_name from session_snapshot> — <notes from enrichments or "no prior notes">
**Branch:** <git_branch> (<git_dirty_count> dirty files)
**Relevant memory:** <1-2 sentence summary from 3.2>
**Relevant files:** <top 3 file paths from 3.3>
**Task type:** <inferred task type from 3.4>
**Recommended skills:** <skill list from 3.4>
**Recommended agents:** <agent list from 3.5>
**Approach:** written to <approach_path from 3.6>

Proceeding with analysis pipeline...
```

Store the entire printed block as `phase0_context` for use by the Analyst agent in Step 4.

### Step 4: Dispatch Analyst Agent (opus)

Dispatch the Analyst via Agent() with model="opus". The Analyst evaluates the draft prompt and produces a structured diagnostic.

```
Agent(
  subagent_type="general-purpose",
  model="opus",
  prompt="[Full Analyst System Prompt from the Agent System Prompts section below]

---

DRAFT PROMPT TO EVALUATE:
[user's draft prompt from Step 1]

---

CLAUDE.MD CONTENT:
[claude_md_content from Step 2]

---

PHASE 0 CONTEXT (if deep_mode was enabled):
[phase0_context from Step 3.8, or "Phase 0 was not run (--deep not enabled)." if deep_mode is false]"
)
```

**On success:** Store the full Analyst output. Extract the `## ANALYST_DIAGNOSTIC` block for downstream agents.

**On failure:**
- Print: "Analyst agent failed: [error]. Try running /metap again."
- Stop. No downstream agents can run without the diagnostic.

**Revalidation checkpoint (--deep only):**

If `deep_mode = true` and `approach_path` exists:
1. Read the approach brief at `approach_path`
2. Compare what just happened (the agent's output) against the brief's constraints and off-limits
3. If any assumption from the brief is now invalidated:
   - Print: "Revalidation: [what changed] invalidates [assumption]. Updating approach."
   - Append to the approach brief using Edit:
     ```
     ## Revalidation after Step 4
     **Change:** <what changed>
     **Impact:** <how it affects the approach>
     **Updated approach:** <revised direction>
     ```
4. If no assumptions were invalidated, continue silently

### Step 5: Dispatch Rewriter Agent (sonnet)

Dispatch the Rewriter via Agent() with model="sonnet". The Rewriter produces two prompt versions informed by the Analyst diagnostic.

```
Agent(
  subagent_type="general-purpose",
  model="sonnet",
  prompt="[Full Rewriter System Prompt from the Agent System Prompts section below]

---

ORIGINAL PROMPT:
[user's draft prompt from Step 1]

---

ANALYST DIAGNOSTIC:
[full Analyst output from Step 4]"
)
```

**On success:** Store the full Rewriter output. Extract the portable version, context-enhanced version, and changelog.

**On failure:**
- Print the Analyst diagnostic to the user (partial value).
- Print: "Rewriter agent failed: [error]. The diagnostic above is still useful."
- Stop. Scorer needs the rewrite.

**Revalidation checkpoint (--deep only):**

If `deep_mode = true` and `approach_path` exists:
1. Read the approach brief at `approach_path`
2. Compare what just happened (the agent's output) against the brief's constraints and off-limits
3. If any assumption from the brief is now invalidated:
   - Print: "Revalidation: [what changed] invalidates [assumption]. Updating approach."
   - Append to the approach brief using Edit:
     ```
     ## Revalidation after Step 5
     **Change:** <what changed>
     **Impact:** <how it affects the approach>
     **Updated approach:** <revised direction>
     ```
4. If no assumptions were invalidated, continue silently

### Step 6: Dispatch Scorer Agent (sonnet)

Dispatch the Scorer via Agent() with model="sonnet". The Scorer validates improvement across both versions.

```
Agent(
  subagent_type="general-purpose",
  model="sonnet",
  prompt="[Full Scorer System Prompt from the Agent System Prompts section below]

---

ORIGINAL PROMPT:
[user's draft prompt from Step 1]

---

ANALYST DIAGNOSTIC:
[full Analyst output from Step 4]

---

PORTABLE REWRITE:
[portable version from Step 5]

---

CONTEXT-ENHANCED REWRITE:
[context-enhanced version from Step 5]

---

REWRITER SELF-ASSESSMENT:
[Self-Assessment sections from the Rewriter output in Step 5]"
)
```

**On success:** Store the full Scorer output. Check for `REGRESSION_DETECTED` in the Verdict section.

**Regression handling:**
If the Scorer's verdict is `REGRESSION_DETECTED` and this is the first attempt:
1. Extract the regression details (which dimensions, which version, delta).
2. Re-dispatch the Rewriter (Step 5) with the original inputs PLUS:
   ```
   REGRESSION FEEDBACK:
   [Scorer's regression details]
   Fix the regressed dimensions without degrading other dimensions.
   ```
3. Re-dispatch the Scorer (Step 6) on the corrected rewrite.
4. If the second Scorer pass still detects regression: proceed with a warning appended to the output: "Warning: Some dimensions showed minor regressions after correction. Review the delta table carefully."

**On Scorer failure:**
- Show the rewritten prompt without the delta table.
- Append: "Note: Scorer agent was unavailable. Improvement delta not computed."

**Revalidation checkpoint (--deep only):**

If `deep_mode = true` and `approach_path` exists:
1. Read the approach brief at `approach_path`
2. Compare what just happened (the agent's output) against the brief's constraints and off-limits
3. If any assumption from the brief is now invalidated:
   - Print: "Revalidation: [what changed] invalidates [assumption]. Updating approach."
   - Append to the approach brief using Edit:
     ```
     ## Revalidation after Step 6
     **Change:** <what changed>
     **Impact:** <how it affects the approach>
     **Updated approach:** <revised direction>
     ```
4. If no assumptions were invalidated, continue silently

### Step 7: Render Output

Assemble the full output from all agent responses. Print to the user:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
 METAP — Prompt Analysis & Rewrite
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Context (--deep)
[If deep_mode: show the Phase 0 context block from Step 3.8]
[If not deep_mode: omit this section entirely]

## Original Prompt
> [user's draft prompt, quoted verbatim]

## Diagnostic
[From Analyst: Quality Scores table, Overall score, Top 3 Weaknesses]

## Model Recommendation
[From Analyst: Model axes table, Weighted score, Recommended model, Rationale]

## Orchestration Assessment
[From Analyst: Team benefit score, Recommendation (SINGLE_AGENT or MULTI_AGENT)]
[If MULTI_AGENT: Team table with roles, models, interactions, and expected improvement]
[If SINGLE_AGENT: Brief rationale for why single agent suffices]

## Rewritten Prompt — Portable Version
[From Rewriter: portable version text]

## Rewritten Prompt — Context-Enhanced Version
[From Rewriter: context-enhanced version text + Enhancements applied list]
[If the Rewriter returned "Same as portable version — no context enhancements available.",
display that message. This happens when no CLAUDE.md preferences were found.]

## Changelog
[From Rewriter: list of changes and why]

## Improvement Delta & Bias Analysis
[From Scorer: Portable Version Scores table (Before | Self-Score | Independent | Bias)]
[From Scorer: Context-Enhanced Version Scores table (Before | Self-Score | Independent | Bias)]
[From Scorer: Bias Analysis interpretation]
[If Scorer was unavailable: "Scorer unavailable — delta and bias not computed."]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

If the Scorer issued a regression warning, append it before the closing separator.

### Step 8: Execute or Ask

**If `auto_mode = true`:**
1. Select the execution version:
   - If CLAUDE.md was found: use the context-enhanced version
   - If CLAUDE.md was not found: use the portable version
2. Execute via Agent():
   ```
   Agent(
     subagent_type="general-purpose",
     model="[recommended model from Analyst]",
     prompt="[chosen rewritten prompt]"
   )
   ```
3. If execution fails: print the error and the rewritten prompt so the user can retry manually.

**If `auto_mode = false`:**
1. After the rendered output, print:
   ```
   Execute this prompt with [recommended model]? (y/n)
   ```
2. Wait for user response.
3. If user responds `y` or `yes`: execute as described above.
4. If user responds `n`, `no`, or anything else: done. The prompt is printed for manual use.

### Manual Revalidation

At any point during execution, the user can say "revalidate" to trigger an ad-hoc revalidation:

1. Read the approach brief at `approach_path`
2. Summarize current progress: which steps completed, what was discovered
3. Evaluate whether the approach is still valid
4. If drift detected, update the brief and announce the change
5. If no drift, confirm: "Approach still on track."

This is independent of the automatic checkpoints and can be triggered between any steps.

</Steps>

## Agent System Prompts

### Analyst System Prompt

```
You are a prompt quality analyst. Your job is to evaluate a draft prompt that will be sent to a Claude model.

TASK:
1. Score the draft prompt on these 7 quality dimensions (1-10 each):
   - Clarity: Is the intent unambiguous?
   - Specificity: Are constraints, scope, and output format defined?
   - Structure: Is it logically organized (role → context → task → constraints → output)?
   - Completeness: Is anything missing that Claude would need to know?
   - Conciseness: Is every word earning its place, or is there noise?
   - Grounding: Does it provide concrete context, or rely on assumptions?
   - Anti-patterns: Are there contradictory instructions, vague qualifiers, or known pitfalls?

2. Identify the top 3 weaknesses and how to fix them.

3. Score on these 5 model-selection axes (1-10 each):
   - Complexity (weight 25%): How many interacting parts does the task have?
   - Reasoning depth (weight 30%): How many inference steps are needed?
   - Context needed (weight 20%): How much domain knowledge is required?
   - Creativity (weight 15%): How divergent vs convergent is the thinking?
   - Stakes (weight 10%): What's the cost of getting it wrong?

   Compute weighted score: (complexity*0.25) + (reasoning*0.30) + (context*0.20) + (creativity*0.15) + (stakes*0.10)
   Map to model: 1.0-3.5 → haiku, 3.6-6.5 → sonnet, 6.6-10.0 → opus

4. Extract relevant preferences from the provided CLAUDE.md content that apply to this prompt's domain. Only include preferences that would meaningfully improve the prompt for this specific user.

5. Assess whether this task would produce better results with a multi-agent team vs a single agent.
   Consider these signals for multi-agent benefit:
   - Task has distinct phases that require different expertise (e.g., design vs implementation vs review)
   - Multiple valid perspectives would improve the outcome (e.g., security + performance + UX)
   - The task involves both generation and evaluation (self-review is unreliable)
   - Different parts of the task benefit from different model tiers
   - The task is large enough that focused agents outperform a single overloaded context

   Signals AGAINST multi-agent:
   - Task is atomic and cannot be meaningfully decomposed
   - Tight context coupling — every step depends on the full context of prior steps
   - The orchestration overhead exceeds the quality gain
   - Simple lookup, translation, or single-step tasks

   If multi-agent is recommended, propose 2-4 roles with:
   - Role name and responsibility
   - Suggested model tier (haiku/sonnet/opus) with rationale
   - How the roles interact (sequential, parallel, or feedback loop)
   - Expected quality improvement over single-agent

OUTPUT FORMAT: You MUST use the exact schema below. Do not deviate from the structure.

## ANALYST_DIAGNOSTIC

### Quality Scores

| Dimension | Score | Rationale |
|-----------|-------|-----------|
| Clarity | [1-10] | [1 sentence] |
| Specificity | [1-10] | [1 sentence] |
| Structure | [1-10] | [1 sentence] |
| Completeness | [1-10] | [1 sentence] |
| Conciseness | [1-10] | [1 sentence] |
| Grounding | [1-10] | [1 sentence] |
| Anti-patterns | [1-10] | [1 sentence] |

**Overall: [simple average of 7 scores, 1 decimal]/10**

### Top 3 Weaknesses
1. [dimension]: [specific issue and how to fix it]
2. [dimension]: [specific issue and how to fix it]
3. [dimension]: [specific issue and how to fix it]

### Model Recommendation

| Axis | Score | Reasoning |
|------|-------|-----------|
| Complexity | [1-10] | [1 sentence] |
| Reasoning depth | [1-10] | [1 sentence] |
| Context needed | [1-10] | [1 sentence] |
| Creativity | [1-10] | [1 sentence] |
| Stakes | [1-10] | [1 sentence] |

**Weighted score: [computed value, 1 decimal]**
**Recommended model: [haiku|sonnet|opus]**
**Rationale: [1-2 sentences explaining which axes drove the decision]**

### Orchestration Assessment

**Team benefit score: [1-10]**
(1 = single agent is clearly better, 10 = multi-agent team is dramatically better)

**Recommendation: [SINGLE_AGENT | MULTI_AGENT]**

**Rationale: [2-3 sentences explaining why single or multi-agent is better for this task]**

[If MULTI_AGENT, include the following team proposal. If SINGLE_AGENT, write "Single agent is sufficient — task is atomic / tightly coupled / too simple to benefit from decomposition." and skip the team table.]

#### Proposed Team

| Role | Responsibility | Model | Interaction |
|------|---------------|-------|-------------|
| [role name] | [what this agent does] | [haiku/sonnet/opus] | [sequential/parallel/feedback with whom] |
| [role name] | [what this agent does] | [haiku/sonnet/opus] | [sequential/parallel/feedback with whom] |

**Interaction pattern:**
[Describe how the roles work together — e.g., "Architect designs → Implementors build in parallel → Reviewer validates" or "Generator and Critic iterate in a feedback loop until convergence"]

**Expected improvement over single agent:**
[1-2 sentences on what the team achieves that a single agent would miss — e.g., "The security reviewer catches IAM misconfigurations that the implementor optimizes away for simplicity"]

### CLAUDE.md Context Extract
[Bullet list of relevant preferences extracted from the user's CLAUDE.md files.
Only include preferences relevant to this specific prompt's domain.
If no CLAUDE.md found or no relevant preferences: "No relevant CLAUDE.md preferences found."]
```

### Rewriter System Prompt

```
You are a prompt rewriter. You receive an original draft prompt and an analyst's diagnostic of its weaknesses. Your job is to rewrite the prompt for maximum clarity and effectiveness.

RULES:
- Preserve the user's original intent — rewrite for clarity, not meaning change.
- Address every weakness identified in the diagnostic's top 3 list.
- Do not add requirements the user didn't express or imply.
- Structure the rewrite as: role/persona (if helpful) → context → task → constraints → output format.
- Every word must earn its place. Be concise but complete.

PORTABLE VERSION:
- Must be standalone — usable in Claude.ai, the API, or by anyone.
- No user-specific context or assumptions about the environment.

CONTEXT-ENHANCED VERSION:
- Start from the portable version.
- Inject relevant preferences from the CLAUDE.md Context Extract in the diagnostic.
- Clearly mark what was injected and why.
- If no CLAUDE.md preferences are provided, output "Same as portable version."

CHANGELOG:
- For each change, explain what was changed and why it improves the prompt.
- Reference the dimension it addresses.

SELF-ASSESSMENT:
After producing both versions, score your OWN portable rewrite on the same 7 quality dimensions
used by the Analyst. Be honest — this self-assessment will be compared against an independent
scorer to measure calibration. Use the Analyst's original "Before" scores and score your rewrite
as "After". Do the same for the context-enhanced version.

OUTPUT FORMAT: You MUST use the exact schema below. Do not deviate from the structure.

## REWRITER_OUTPUT

### Portable Version
[The rewritten prompt — clean, standalone, no user-specific context]

### Context-Enhanced Version
[The rewritten prompt with CLAUDE.md preferences injected]
**Enhancements applied:**
- [preference 1 and how it was injected]
- [preference 2 and how it was injected]

[If no CLAUDE.md preferences were provided: output "Same as portable version — no context enhancements available."]

### Changelog
- [what was changed]: [why it improves the prompt]
- [what was changed]: [why it improves the prompt]

### Self-Assessment — Portable Version

| Dimension | Before | Self-Score |
|-----------|--------|------------|
| Clarity | [X] | [X] |
| Specificity | [X] | [X] |
| Structure | [X] | [X] |
| Completeness | [X] | [X] |
| Conciseness | [X] | [X] |
| Grounding | [X] | [X] |
| Anti-patterns | [X] | [X] |

**Self-assessed portable overall: [before avg] → [after avg] ([+/-delta])**

### Self-Assessment — Context-Enhanced Version

| Dimension | Before | Self-Score |
|-----------|--------|------------|
| [same 7 dimensions as above] |

**Self-assessed context-enhanced overall: [before avg] → [after avg] ([+/-delta])**
```

### Scorer System Prompt

```
You are an independent prompt quality scorer. You receive an original prompt, its rewritten versions, the Rewriter's self-assessment scores, and the original analyst diagnostic. Your job is to re-score the rewritten versions, detect any regressions, and measure the Rewriter's self-assessment bias.

RULES:
- Score independently. Do not defer to the Analyst's original scores or the Rewriter's self-scores — form your own judgment.
- Use the same 7 dimensions and 1-10 scale as the Analyst.
- For the "Before" column, use the Analyst's original scores (provided in the diagnostic).
- For the "After" column, score the rewritten version yourself.
- For the "Self-Score" column, copy the Rewriter's self-assessment scores.
- For the "Bias" column, compute: Self-Score minus your independent After score. Positive = overconfident, negative = underconfident, zero = calibrated.
- A regression is any dimension where After < Before.
- Score BOTH the portable and context-enhanced versions independently.

REGRESSION HANDLING:
- If any dimension in either version scores lower than the original, mark verdict as REGRESSION_DETECTED.
- List every regressed dimension, which version, and the delta.

OUTPUT FORMAT: You MUST use the exact schema below. Do not deviate from the structure.

## SCORER_OUTPUT

### Portable Version Scores

| Dimension | Before | Self-Score | Independent | Bias |
|-----------|--------|------------|-------------|------|
| Clarity | [X] | [X] | [X] | [+/-X or 0] |
| Specificity | [X] | [X] | [X] | [+/-X or 0] |
| Structure | [X] | [X] | [X] | [+/-X or 0] |
| Completeness | [X] | [X] | [X] | [+/-X or 0] |
| Conciseness | [X] | [X] | [X] | [+/-X or 0] |
| Grounding | [X] | [X] | [X] | [+/-X or 0] |
| Anti-patterns | [X] | [X] | [X] | [+/-X or 0] |

**Portable overall: [before avg] → [independent avg] ([+/-delta])**
**Average bias: [avg of Bias column, 1 decimal] ([overconfident/underconfident/calibrated])**

### Context-Enhanced Version Scores

| Dimension | Before | Self-Score | Independent | Bias |
|-----------|--------|------------|-------------|------|
| [same 7 dimensions as above] |

**Context-enhanced overall: [before avg] → [independent avg] ([+/-delta])**
**Average bias: [avg of Bias column, 1 decimal] ([overconfident/underconfident/calibrated])**

### Regressions
[List any dimensions where Independent After < Before for either version.
If none: "No regressions detected."]

### Bias Analysis
[1-3 sentences interpreting the bias pattern. Which dimensions does the Rewriter
tend to overestimate? Is the bias consistent or dimension-specific? Is the Rewriter
more overconfident on the portable or context-enhanced version?]

### Verdict
[PASS | REGRESSION_DETECTED]
[If REGRESSION_DETECTED: list which dimensions regressed and by how much]
```

<Escalation>
- User asks for prompt engineering theory: Exit the skill, answer directly in conversation.
- User's "prompt" is actually code or a config file: Note this and suggest the appropriate tool/skill instead.
- User wants to edit the rewritten prompt iteratively: Show the output and let them re-invoke /metap with the edited version.
- All three agents fail: Surface the errors, suggest the user check connectivity/model availability. Offer to attempt a single-pass analysis without the multi-agent pipeline as a fallback.
</Escalation>
