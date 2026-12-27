# Contributing

How we work on this repository, from picking an issue to closing it. The rules come from our [working agreement](https://viniciusevangelist.github.io/Offline-inspection-checklists-with-QRcodes/planning/meetings/).

## 1. Pick an issue

Every task is an issue. Pick an open one or create it from a template, and assign it to yourself before you start.

## 2. Create a branch

| Branch | Purpose |
|---|---|
| `main` | Stable code. Receives `develop` at the end of each milestone, tagged `v0.N`. |
| `develop` | Code integration. Every code pull request targets it. |
| `docs` | Documentation site (MkDocs). Every documentation pull request targets it. It never merges into the code branches. |
| `gh-pages` | The published site, generated from `docs` by CI. Never edit it by hand. |
| `<type>/issue-<N>-<slug>` | Short-lived work branch, one per issue or part of an issue. |

Repository files that GitHub reads only from `main`, such as the issue templates, may go from `develop` to `main` before the milestone ends.

The branch types are `feat`, `fix`, `test`, `refactor` and `chore` for code, and `doc` for documentation.

Branch off `develop` for code:

```bash
git fetch
git switch --no-track -c feat/issue-12-qr-labels origin/develop
```

Branch off `docs` for documentation:

```bash
git fetch
git switch --no-track -c doc/issue-3-product-vision origin/docs
```

Documentation branches start with `doc/`, not `docs/`, because Git cannot have a branch named `docs` and branches under `docs/` at the same time.

## 3. Commit

Write commit messages as `type: summary`, following [Conventional Commits](https://www.conventionalcommits.org/):

| Type | Use it for |
|---|---|
| `feat` | A new feature |
| `fix` | A bug fix |
| `test` | Tests only |
| `refactor` | A code change that does not change behavior |
| `docs` | Documentation (the branch is `doc/`, the commit is `docs:`) |
| `chore` | Configuration, dependencies and other maintenance |

A scope is optional. Examples:

```text
feat(field): queue inspections in IndexedDB
docs: add the product vision
```

### Documentation pages

- Write each page in English and Portuguese, in the same pull request: `vision.md` and `vision.pt-BR.md`.
- Run `mkdocs build --strict` before opening the pull request. The [README of the `docs` branch](https://github.com/viniciusEvangelist/Offline-inspection-checklists-with-QRcodes/blob/docs/README.md) explains the setup.

## 4. Open a pull request

1. Push your branch:

   ```bash
   git push -u origin <your-branch>
   ```

2. Open the pull request on GitHub and choose the base branch: `develop` for code, `docs` for documentation. **GitHub suggests `main`, so change it.**
3. Use the commit format for the title and fill in the template.
4. Write `Refs #N` with the issue number.
5. Request a review from the other team member.

## 5. Review

- The other team member reviews each pull request within 48 hours.
- CI must pass before merging, where the branch has CI.
- If we cannot settle a disagreement in the pull request, we decide at the next meeting. Technical choices become an [architecture decision record](https://viniciusevangelist.github.io/Offline-inspection-checklists-with-QRcodes/decisions/).

## 6. Close the issue

`Closes #N` only works in pull requests into `main`, the default branch. After merging into `develop` or `docs`, check the Definition of Done and close the issue by hand.

## Definition of Done

An issue is closed only when:

- its acceptance criteria are met;
- the pull request was reviewed by the other team member and CI passes, where the branch has CI;
- the documentation is up to date in English and Portuguese;
- for code, tests cover the change.

## Questions

We use WhatsApp for quick questions and answer within 24 hours. Record decisions in the related issue, so they are not lost in the chat.
