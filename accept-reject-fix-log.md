# Week 2 · Accept / reject / fix log

**Name:** Danylo Mintii
**Date:** 2026-09-04

## Issue
- **Issue claimed:** 3, Averages crash for a student with no recorded scores
- **What the fix should change:** line 18, 24, 25.
- **Existing test that confirms it:** <`tests/test_grading.py::test_averages_handle_students_with_no_recorded_scores`
- **Branch:** week02-issue3

---

## Log entries (one per agent action)

### Action 1
- **Agent action:** I described problem and expected behavior, agent provided modifications.
- **Files changed:** `grading.py`
- **Your explanation (teach-back):** Agent added check for empty scores in `student_average` and checks for None score and empty `averages` in `class_averages`.
- **Evidence / test result:** `test_averages_handle_students_with_no_recorded_scores()` pass, output: .  [100%] 1 passed in 0.03s
- **Decision:** accept
- **Follow-up prompt:** "none"

---

## Pull request
- **Pull request URL:** <paste the URL>
- **Visible status:** <open, unmerged, first body line says "Do not merge.">
- **Existing test now passing:** <test name, confirmed pass>

---

## MCP read-back
Read your own pull request back through the connected MCP server, authorize the call, and record what happened.

- **Tool called:** <the tool name your agent reported, e.g. pull_request_read>
- **What you asked for:** <e.g. pull request #3 in my course repo>
- **One field returned:** <state, title, or head branch, copied from the result>
- **Authorized at the prompt:** <yes / no, and what you were asked to approve>

---

## AI-use disclosure
- **Tools / models used:** <coding agent + model label, e.g. <agent> / <model> ; any other tool>
- **What AI contributed:** <e.g. drafted the fix, wrote the branch edits>
- **What I verified myself:** <e.g. read the diff, ran the test, taught back Action N>
