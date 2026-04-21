# ShipRepo — GitHub Action

> AI agents that fix bugs and open pull requests. Drop this Action into any workflow.

```yaml
- uses: MeridianOSdev/shiprepo-actions@v1
  with:
    token: ${{ secrets.SHIPREPO_TOKEN }}
    prompt: "fix the memory leak in LiveFeed when the component unmounts"
```

## Example: fix-on-issue-label

Add a `shiprepo` label to any issue — ShipRepo handles the rest.

```yaml
name: ShipRepo fix-on-issue
on:
  issues:
    types: [labeled]

jobs:
  fix:
    if: github.event.label.name == 'shiprepo'
    runs-on: ubuntu-latest
    permissions:
      issues: write
    steps:
      - uses: MeridianOSdev/shiprepo-actions@v1
        id: run
        with:
          token: ${{ secrets.SHIPREPO_TOKEN }}
          prompt: "${{ github.event.issue.title }}. ${{ github.event.issue.body }}"

      - name: Comment PR link on issue
        if: steps.run.outputs.pr_url != ''
        uses: actions/github-script@v7
        env: { PR: "${{ steps.run.outputs.pr_url }}", TASK: "${{ steps.run.outputs.task_id }}" }
        with:
          script: |
            await github.rest.issues.createComment({
              ...context.repo,
              issue_number: context.issue.number,
              body: `🤖 ShipRepo opened [${process.env.PR}](${process.env.PR}). [Task](https://cp.shiprepo.com/result.html?id=${process.env.TASK}).`,
            });
```

## Inputs

| Name | Required | Default | Notes |
|---|---|---|---|
| `token`    | yes | — | ShipRepo PAT. [Get one](https://cp.shiprepo.com/tokens.html). |
| `prompt`   | yes | — | Plain-English task description. |
| `repo_url` | no  | current repo | Target repo. |
| `api`      | no  | prod | Override base URL. |

## Outputs

| Name | Meaning |
|---|---|
| `task_id` | ShipRepo task id for dashboard lookup |
| `pr_url`  | The PR ShipRepo opened (empty if none) |

## Links

- Docs — <https://shiprepo.com/docs.html>
- API — <https://shiprepo.com/api.html>
- OpenAPI — <https://shiprepo.com/openapi-public.yaml>

MIT.
