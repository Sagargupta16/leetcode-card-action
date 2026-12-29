# CLAUDE.md

> Stacks on the workspace root `CLAUDE.md`, which loads by itself. Only what the code does not show.

Public composite GitHub Action ("LeetCode Card" on the Marketplace) that renders a LeetCode contest rating card as an SVG into the caller's repo. Outsiders use it as `Sagargupta16/leetcode-card-action@v1`. The script came from the profile README's renderer (`Sagargupta16/Sagargupta16`).

## Run and check

```
uvx ruff@0.17.1 check .
uv run --no-project --with pytest==9.1.1 pytest -v
```

Tests never touch the network. `LEETCODE_USERNAME=<user> python leetcode_card.py` writes `assets/leetcode.svg` (gitignored) from the live API. `python scripts/render_examples.py` regenerates every preview under `examples/` from one live fetch and prints the numbers for the alt text; `--flat` re-renders only `examples/flat/`, so the classic previews keep their date.

CI (`.github/workflows/ci.yml`) has `lint`, `test` and `action`, the only job that loads `action.yml`. `action` calls the real LeetCode API, so an outage turns it red while the other two stay green.

## Not visible in the code

- A release is: merge the PR, tag `vX.Y.Z` on the merge commit, move `v1` to it (`git tag -f -a v1 -m v1 <sha>`, `git push -f origin v1`), publish the GitHub release from the CHANGELOG entry, then copy `leetcode_card.py` into `Sagargupta16/Sagargupta16/scripts/vendor/` and record the revision in its README.
- 1.3.0 (the `style` and `layout` inputs) is merged but not released (checked 2026-12-29: newest release v1.2.0), so `@v1` does not have those inputs yet although README shows them.
- The profile README does not `uses:` this action: it imports an unmodified copy of `leetcode_card.py` from that vendor folder, so a card change reaches it only when the file is copied there again.
- `ruff` and `pytest` are pinned inline in `ci.yml`, which Renovate does not read. Bump them by hand after `uvx ruff@<new> check .` passes. There is no `ruff.toml` on purpose, so the full default rule set applies.
- `action.yml` installs Python 3.15 while the `test` job stops at 3.14.
- The GraphQL API is unofficial. A missing user returns `matchedUser: null` with an error, a user with no contests `userContestRanking: null`, a user without a badge `badge: null`.

## Rules here

- Keep the script stdlib-only: `action.yml` has no install step, so a third-party import breaks every consumer.
- Classic cards must not change: a test pins the sha256 of the 1.2.0 output, and a change to it is a breaking change for every `@v1` user.
- The SVG stays self-contained (CSS and SMIL only, no scripts, external fonts or images), because GitHub shows README images through `<img>`.
- `html.escape` every string that reaches the SVG; the accent is regex-validated instead, because it lands in attributes raw.
- `fetch` refuses anything outside `ALLOWED_HOSTS`; keep `# nosec B310` on the `urlopen` line.
- Every text color reaches 4.5:1 and chart marks 3:1, in every theme and accent. Check a card change with svg-forge's `validate_svg.py --strict-contrast`.
- A new input touches three places: `inputs` in `action.yml`, the step's `env` block, and the `os.environ` read in `main()`. A new output needs `value: ${{ steps.card.outputs.<name> }}` in `action.yml`, or it silently resolves to an empty string.
- The default title lives in `action.yml` and in `DEFAULT_TITLE`; keep them identical.
- Identical data gives identical bytes (no trailing newline), so a quiet day leaves nothing to commit, except for a heatmap card, whose window ends today (UTC) and so changes daily.
