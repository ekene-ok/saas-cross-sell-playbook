# Contributing to saas-cross-sell-playbook

## Commit messages

This repo follows [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/). Every commit message and pull request title uses this shape:

```
<type>(<optional scope>)<optional !>: <description>

<optional body>

<optional footers>
```

**Types**

| Type | Use it for |
|---|---|
| feat | A new feature, rule, check or analysis |
| fix | A bug fix |
| docs | README, guides or comments only |
| refactor | Code changes that don't change behaviour |
| test | Adding or fixing tests or fixtures |
| chore | Housekeeping (dependencies, config, file moves) |
| build | Build setup or packaging |
| ci | CI workflows |
| perf | Speed or memory improvements |
| style | Formatting only |

**Rules**

- Write the description in the imperative ("add", not "added"), lower case, no full stop at the end
- Add a scope in brackets when it helps, for example `feat(checks): ...`
- Mark a breaking change with `!` before the colon, or a `BREAKING CHANGE:` footer
- Give every commit its own specific description; never reuse a message across commits or repos
- Prefer "Squash and merge" so the PR title becomes the commit on the default branch

**Examples**

```
feat(checks): flag competitor names in ad copy
fix(model): correct churn rate denominator
docs(readme): explain how to run the dashboard locally
feat(api)!: rename the score endpoint
```
