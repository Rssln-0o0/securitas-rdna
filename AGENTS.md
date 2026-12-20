# Securitas-RDNA

Apply all three skill sets to every addition or change in this project, including code, tests, configuration, and documentation. Start each task by reading the following project skills. If the skill picker omits one, open its file directly.

1. [Caveman](.agents/skills/caveman/SKILL.md). Keep replies brief and precise. Write normal prose in code and documentation. Do not use Superpowers or its workflows.
2. [Karpathy guidelines](.agents/skills/karpathy-guidelines/SKILL.md). State assumptions that affect the result, define a check for success, and limit edits to the requested scope.
3. [Stop Slop](.agents/skills/stop-slop/SKILL.md). Review new prose, including comments, documentation, commit messages, and progress reports. Keep technical names and measured results precise.

Follow the user's current instructions and the host's permission rules. Consult the private local PLAN.md when available. Use the benchmark route for performance claims and distinguish build checks from gameplay results.

## Pull request and release workflow

- Keep main as the sole permanent development branch. Create a short-lived feature or fix branch from the current main for each focused change.
- Check existing code and upstream contributions for overlap. Document the source revision and retain attribution when porting.
- Submit a pull request to main. Require CodeRabbit review and applicable GitHub CI checks. Address actionable findings, request another review after corrections and resolve review conversations before merging.
- Merge only after review and verification. Delete the feature branch after merging. Preserve the local private PLAN.md outside Git tracking.
- Build and playtest the combined changes at the milestone boundary. Publish a stable release from main only after the batch meets the performance, visual quality and stability goals.

## Milestone workflow

- Group related fixes and refactors into a named milestone in the private local plan when available. Keep each change reviewable and reversible. Record upstream revisions, behavior changes and rollback controls.
- During implementation, review source and diffs, write regression tests and record checks still pending. Do not rebuild the runtime, launcher or shaders after individual edits. Run a targeted compilation or test only when explicitly requested or technically necessary. A no-build instruction rules out compilation, including Cargo checks and test builds.
- At the milestone boundary, review the combined changes and build the affected components once. Build the launcher last when its changes warrant testing. Avoid packaging or installing intermediate builds.
- Preserve the last working executables, saves and compatible caches. Keep scheduling and UI options out of shader and pipeline keys. Invalidate only affected entries when compatibility requires it.
- Benchmark the combined release against the previous working build. Use individual switches to isolate regressions. Report source review, compiled tests and gameplay measurements separately.

## Skill sources

Keep these revisions together with their supporting files when updating the skills.

| Source | Installed scope |
| --- | --- |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman/tree/c5fea1e0b4f1a619f1c92f0ca5faa78d746bff97/skills/caveman) | Caveman and its [license](.agents/LICENSE-caveman) |
| [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop/tree/8da1f030185bdfe8471220585162991eaeb970e9) | Root skill, references, and [license](.agents/skills/stop-slop/LICENSE) |
| [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills/tree/2c606141936f1eeef17fa3043a72095b4765b9c2/skills/karpathy-guidelines) | karpathy-guidelines |
