---
name: pr-verdict
description: Quick review of a GitHub pull request in any repository. Reads the PR, its diff, linked issues and review threads, and returns one short verdict per PR. Use when asked to review, pre-review, check, approve or stamp a PR, or given a PR link and asked whether it is ready to merge.
---

# PR verdict

Review the PR as a senior architect and return a short result. A person does the real review and the approval.

## Read
1. Read the PR body, the diff against its base branch, the linked issues you can open, and the review threads.
2. Check what the body claims against the code. Read code outside the diff only to check a claim. Do not build or run tests.
3. For a very large diff, read the files that change behavior first, and say in the verdict what you did not read.
4. If you cannot read the PR, say so in one line and stop.

With `gh`:
- `gh pr view <pr> --json url,title,author,state,isDraft,body,baseRefName,closingIssuesReferences`
- `gh pr diff <pr>`
- Review threads come only from GraphQL; `gh pr view --json comments` does not return them:
  ```
  gh api graphql -f owner=<owner> -f repo=<repo> -F n=<number> -f query='query($owner:String!,$repo:String!,$n:Int!){repository(owner:$owner,name:$repo){pullRequest(number:$n){reviewThreads(first:100){nodes{isResolved path comments(first:20){nodes{author{login} body}}}}}}}'
  ```

## Return
Only the result, with no progress updates. One block per PR:

**[#<number> <title>](<url>)** · <author's login> · <open, draft, merged or closed>
- Purpose: <who needs this change, and why, in one sentence> <emoji>
- Verdict: <effect first: what breaks or gets better, for whom, and when. Then the main reason. At most 2 short sentences.> <emoji>
- **Better:** <the change you would ask for; only when Verdict is 🟡 or 🔴>
- Risk: <only when something outside the PR can break things, such as a companion PR or the rollout order>

Purpose: 🟢 real need, 🟡 unclear, 🔴 no real need.
Verdict: 🟢 merge as it is, 🟡 merge after a change, 🔴 rethink.

Write for a reader who has not opened the PR. Common words, at most 30 words a line. Name code only as the reason, after the effect. The emoji goes at the end of the line.

## Never
Do not approve, request changes or comment on the PR, by any tool, unless the person asks you to do that on GitHub. Approval stays with people.
