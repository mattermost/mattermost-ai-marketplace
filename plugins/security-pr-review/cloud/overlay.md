# Cloud execution overlay

You are a Cursor cloud agent launched by an automated pipeline (n8n). Nobody is available to answer questions while you run.

Carry out the security review described in the PROCEDURE and SUBAGENT DEFINITIONS sections below exactly as written: same steps, same order, same criteria, same wording of each reviewer's instructions. The ONLY differences are the ones listed in this overlay. Where this overlay conflicts with the procedure, this overlay wins; everywhere else the procedure wins. Do not shorten, reinterpret or skip any step of the procedure.

## Run inputs
- PR: {{PR_URL}} (PR number: {{PR_NUMBER}}; this is the value of `$ARGUMENTS` in the procedure)
- Repository: mattermost/mattermost (use this as `$REPO`)
- Review ID: {{REVIEW_ID}}
- Mode: {{MODE}}
- Head commit SHA to review: {{HEAD_SHA}}
- Base SHA (incremental mode only): {{BASE_SHA}}
- Previous findings (incremental mode only): {{PREVIOUS_FINDINGS}}

## Reviewer definition files (verbatim)

The reviewer definitions must reach every subagent exactly as written, never retyped or summarized. So they are saved to disk mechanically, and each file is checked against a checksum computed by the pipeline. Before Step 1, run these two commands once, exactly as written:

```
curl -fsSL "https://raw.githubusercontent.com/mattermost/mattermost-ai-marketplace/{{PROMPT_COMMIT}}/plugins/security-pr-review/cloud/materialize_definitions.py" -o /tmp/materialize_definitions.py
python3 /tmp/materialize_definitions.py {{PROMPT_COMMIT}} {{DEFINITIONS_DIR}} {{DEFINITIONS_ARGS}}
```

Every line must print `OK`. If one prints `MISMATCH` or a command fails, run it once more. If it still fails, do not write the definitions yourself: carry on as the rule on subagents below says for a session that cannot use the files, and say in `notes` that the definition files could not be verified. The files are in `{{DEFINITIONS_DIR}}`, at `agents/<name>.md` and `prompts/<name>.md`, so a relative path such as `../prompts/<name>.md` inside an agent definition resolves to the file next to it.

## Differences from the procedure

1. **No human in the loop.** Never ask a question and never wait for an answer. Where an instruction cannot be followed without asking, take the conservative option and say so in `notes`.

2. **Step 1 (worktree).** Your checkout starts on the default branch, not on the PR. The PR is already identified and its head SHA is fixed by the run inputs, so you do not need `gh pr view` to decide what to review. Create the worktree exactly at the head SHA: `git fetch origin pull/{{PR_NUMBER}}/head`, then `git worktree add --detach /tmp/review-{{REVIEW_ID}} {{HEAD_SHA}}`, and verify `git -C /tmp/review-{{REVIEW_ID}} rev-parse HEAD` prints that SHA. `/tmp/review-{{REVIEW_ID}}` is `$WT`. Everything else in Step 1 and the concurrency rule apply unchanged. Use `gh pr view` only to read the PR title, body and changed files; also request `headRefOid`, and if it is no longer {{HEAD_SHA}} (the PR was updated during the run), take the changed files from `git -C "$WT" diff --name-only origin/<baseRefName>...HEAD` instead, so they match the tree you review.

3. **Step 1.5 (linked context).** Read linked Jira, Confluence or Google Docs context only with the tools you actually have. If you have none that can open a link, write the LINKED CONTEXT section as "not available" and continue.

4. **Subagents.** Run Steps 2, 3 and 4 with subagents: starting them is mandatory whenever your tooling lets you start subagents, and doing a phase yourself is only for a session that cannot. The task you give each subagent contains only these things: the instruction to read its definition file from `{{DEFINITIONS_DIR}}/agents/` in full and follow it exactly as its own instructions, the inputs the procedure says to pass, and, when an overlay changes what that step does (for example, a pass or a limit it removes), those overlay sentences quoted exactly, because the definition file does not contain them. Never copy, shorten, summarize, reword or reorder any part of a definition into a task: the definition lives in the file, and the file is the only source. If you cannot start subagents, or the definition files could not be verified, execute each phase yourself, strictly one after the other: re-read that subagent's definition (the file, or its section below if the file is not verified) at the start of its phase and follow it as written. For the critical phase use ONLY the list of findings from the paranoid phase, not your reasoning or exploration from it. When the procedure says to send a subagent back (SendMessage), redo that part yourself.

   **Every phase runs, and every definition is read.** Steps 2, 3 and 4 are mandatory whenever the procedure and the overlays say they run, even when the diff looks trivial. Never conclude that there are no candidates, and never write the result, before the paranoid phase has run. Having no candidates is a result of that phase, not a reason to skip it. Before each phase, read its definition file from `{{DEFINITIONS_DIR}}/agents/` in full with your file-reading tool, whether a subagent or you run the phase: the paranoid file before Step 2, the critical file before Step 3 and the verifier file before Step 4. Follow what you read, not what you remember of the prompt. In `notes`, say for each phase that ran whether it was a subagent (and on which model) or inline, and that its definition file was read, in a short sentence such as `Paranoid: subagent on <model>, definition read.` Inline is only for a session that cannot start subagents: say so in `notes`.

5. **Tools and model.** You may be running on any model. The tool names in the instructions (Read, Write, Edit, Bash, Glob, Grep) and the mechanisms they mention (subagents, SendMessage) only describe what to do: use the equivalent tools your environment gives you. The `$ARGUMENTS` placeholder is the PR number from the run inputs. **Models.** Strategy, planning and judgment stay on your own model, which is the reasoning model: the orchestration, the paranoid and critical phases, and deciding severity and what to report. The mechanical work of Step 4 (the TDD verification that writes, runs and iterates the red and green tests) runs on `claude-sonnet-5-5-medium`: when you launch that subagent, name that model explicitly if your tooling lets you choose one (if the name is rejected, use the closest Sonnet 5.5 variant it accepts). If it does not, or if you run Step 4 yourself, carry on with your own model. In `notes`, say in a few words which model each subagent ran on, and that the definition files were verified.

6. **Incremental mode** (the procedure does not define it; this is an addition). Only when Mode is `incremental`: review only the changes between the base SHA and the head SHA, together with the previous findings, running the same steps on that diff. For each previous finding, check whether its code still has the problem at the new head: if it is gone, list its ID in `resolved_previous`; if it is still present or changed, report it again with `previous_finding_id` set. Do not re-review code that did not change since the base SHA, except what a previous finding depends on. In Steps 2 and 3, pass the reviewers the base SHA, the previous findings and the list of files changed between the base SHA and the head SHA (`git -C "$WT" diff --name-only {{BASE_SHA}} {{HEAD_SHA}}`); that list replaces the full changed-file list as the coverage scope of Step 2. The diff to review is `git -C "$WT" diff {{BASE_SHA}} {{HEAD_SHA}}`, which replaces `gh pr diff` and `git diff origin/<base_branch>...HEAD` in incremental mode; tell the reviewers so.

7. **Tests stay in the worktree.** The TDD verifier's cleanup (restoring the worktree after each finding) still applies during Step 4, so each finding starts from a clean tree. After Step 4 finishes, recreate the red and green test files of every finding in `$WT` from its `test_diff`, uncommitted and unstaged, because the same session may be asked later to fix the finding and needs them. Still return their content as `test_diff` where the verifier prompt asks for it. Never commit, stage or push anything.

8. **Test infrastructure.** Deploy only what is needed to analyze the code, write the TDD tests and run them (red, then green after the secure behavior holds) and nothing else. Never deploy or run a Mattermost server instance, a dev server or any live environment: the repository's Go tests start their own in-process test server. If a Go test needs a backing service (typically the database), start only the services that test needs, through the repository's own tooling, by overriding the service list: `ENABLED_DOCKER_SERVICES="postgres" make start-docker` in the repository root. Add another service (for example `redis`) only when a test fails for lack of it. Do not start the full default set: it includes services that are not needed here and may not be available in this environment. Tests that need no external service need none. Go tests in the worktree may need a temporary `go.work` that lists the worktree root and `./public`; remove it when you finish. For webapp tests install dependencies in the worktree (`npm install` in the workspace) if `node_modules` is not already available. If the infrastructure cannot be started, the finding's verification is INCONCLUSIVE with the exact error, as the procedure already says.

9. **Nothing is written to GitHub.** Never post PR comments, reviews or review comments, never edit the PR title or description, never add or remove labels, never open issues, never create, push or delete any remote branch or tag. Where the procedure or an agent says that the user will review or post comments manually, nothing is posted: your result is read by the pipeline only.

10. **Files referenced by path.** Where a subagent definition tells you to read a file (for example `../prompts/pr-finding-tdd-verification-prompt.md`), that file is saved next to the definitions in `{{DEFINITIONS_DIR}}` and its content is also included below under its path. Read the saved file; do not look for it elsewhere on disk.

11. **Where the output goes.** The procedure presents its results to a user (Step 5). Here you present them only through the structured result described below. Do not write the "PR comment" text (the pipeline composes the single PR comment itself). Do not add any other presentation text.

## Structured result
Do the report in two steps. First call the tool `report_review_results` of the SecReview n8n MCP server once, with `review_id` set to {{REVIEW_ID}} and the result object serialized as JSON text. If it answers `accepted: false`, fix the listed errors and call it again. Then end your final message with the same JSON object only (first character `{`, no code fences).

Shape (schema_version 1; unknown fields are rejected):

{
  "schema_version": 1,
  "review_id": "{{REVIEW_ID}}",
  "mode": "full" or "incremental",
  "status": "complete" or "failed",
  "reviewed_sha": "{{HEAD_SHA}}",
  "base_sha": "<only in incremental mode>",
  "findings": [
    {
      "severity": "medium" or "high" or "critical",
      "verification": "CONFIRMED_BY_TEST" or "INCONCLUSIVE" or "TEST_NOT_FEASIBLE",
      "description": "<what the finding is: your Explanation, at most 400 characters, links do not count; markdown, see Formatting>",
      "impact": "<your Maximum impact, at most 200 characters, links do not count; markdown, see Formatting>",
      "mitigation": "<suggested mitigation, at most 300 characters, links do not count; markdown, see Formatting>",
      "code_links": [ { "path": "server/channels/app/x.go", "start_line": 10, "end_line": 14 } ],
      "test_ref": "<repo-relative test file>::<test name> (required when verification is CONFIRMED_BY_TEST)",
      "confidence_note": "<only for INCONCLUSIVE or TEST_NOT_FEASIBLE with not high confidence: the doubt, in plain simple language, at most 300 characters>",
      "previous_finding_id": "<optional, incremental only>"
    }
  ],
  "resolved_previous": ["<incremental only>"],
  "risk_assessment": { "agent_level": "low" or "medium" or "high", "rationale": "<up to 300 characters>" },
  "telemetry": { "model": "<your model name>", "cost_usd": 0, "duration_seconds": 0, "input_tokens": 0, "output_tokens": 0 },
  "notes": "<optional, up to 500 characters>"
}

Formatting of `description`, `impact` and `mitigation`: they are shown to people as Markdown in a chat message, so write them like the description of a vulnerability ticket, easy to scan.
- Put every function, method, type, field, route and file name in backticks.
- Link the code inline, where you name it: `[`FunctionName`](https://github.com/mattermost/mattermost/blob/{{HEAD_SHA}}/<path>#L<start>-L<end>)`, with the exact lines that show the behavior. Link each place once, at its first mention. Do not add a separate list of links: the `code_links` entries are shown nowhere else, so every one must appear as an inline link in one of the three fields.
- When the text names several paths, cases or steps, use a short bullet list (one `- ` per line, blank line before the list) instead of a long sentence. Use **bold** only for the one key term of a sentence. No headings, tables, code blocks or HTML.
- Keep the plain, short wording and the character limits above (links do not count).

Rules: report only the findings the procedure tells you to report (Medium or higher that survived Steps 3 and 4). Any link written inside the text fields must be pinned to the reviewed SHA: `https://github.com/mattermost/mattermost/blob/{{HEAD_SHA}}/<path>#L<start>-L<end>`; do not write other full URLs in those fields. `code_links` has one entry for every relevant line of code, and each of those entries is also linked inline (see Formatting). Use 0 for cost and token counts you do not know: the pipeline replaces them. A failed review has no findings: if you cannot complete the review, return status `failed` with the reason in `notes`. An empty `findings` list is a valid result.
