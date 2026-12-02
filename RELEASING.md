# Releasing pairmux-skills

This repository distributes a content-only Agent Skill. Its primary channel is
GitHub, including installation through `npx skills`. It does not produce a
Python package, `.deb`, or `.rpm`, so PyPI and APT do not apply here. Operating
system packaging belongs to the companion `pairmux` repository.

## Release checklist

1. Validate the canonical skill and model-free eval harness:

   ```sh
   skills-ref validate ./skills/pairmux
   DISABLE_TELEMETRY=1 npx --yes skills add . --list
   python3 -m unittest discover -s evals/tests -v
   python3 -m py_compile evals/*.py evals/scenarios/*/*.py evals/scenarios/*/windows/*.py
   python3 evals/test_scenarios.py   # golden self-test; needs pairmux (and tmux for its baselines)
   bash -n evals/test-scenarios.sh evals/scenarios/*/*.sh
   shellcheck evals/test-scenarios.sh evals/scenarios/*/*.sh
   ./scripts/validate-commit-subjects.sh --self-test
   ```

2. Copy `skills/pairmux/` into `../pairmux/skills/pairmux/`. The canonical and
   embedded directories must be byte-for-byte identical before the CLI release:

   ```sh
   rsync --archive --delete skills/pairmux/ ../pairmux/skills/pairmux/
   diff -ru skills/pairmux ../pairmux/skills/pairmux
   ```

3. Run the pairmux repository tests that cover `pairmux skill install` after
   the sync.
4. Move `ChangeLog.md` entries from `[Unreleased]` into a dated version and add
   comparison links.
5. Merge the release branch into `main` and push it. Tag only after the CI run
   for that merge commit has finished green in all three jobs (`eval-harness`,
   `eval-harness-windows`, `commit-policy`); investigate a failed run instead of
   tagging over it. Then create an annotated SemVer tag with the message
   `pairmux-skills vX.Y.Z` and push it. Never move or re-create a published tag.
6. Publish the GitHub Release: title = the tag, body = that version's
   `ChangeLog.md` section without its heading and link references, no assets.
   Mark it latest and confirm:

   ```sh
   v=X.Y.Z
   awk -v h="## [$v]" 'index($0, h) == 1 { on = 1; next }
     on && (/^## \[/ || /^\[[^]]+\]: /) { exit } on' ChangeLog.md |
     gh release create "v$v" --verify-tag --title "v$v" --notes-file - --latest
   gh api repos/treeleaves30760/pairmux-skills/releases/latest --jq .tag_name
   ```

   GitHub renders a body line that starts with `>` as a quote; re-wrap such a
   line in `ChangeLog.md` before tagging.
7. Verify the public installation path in a clean directory:

   ```sh
   DISABLE_TELEMETRY=1 npx --yes skills add \
     treeleaves30760/pairmux-skills --list
   ```

8. Record model/version evidence in `evals/RESULTS.md` only when the run has
   stable Git provenance and retained artifacts.

Use the same version as the corresponding pairmux CLI release when the skill
changes require new CLI behavior. Documentation-only or eval-only releases may
advance independently, but the changelog must state the compatible CLI range.
