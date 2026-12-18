# Agent Skills

Portable skills for coding agents.

## Skills

- **approach-review** — challenges a proposed technical approach before implementation.
- **auditing-disk-space**: finds where disk space went on a Mac with measured evidence, then removes only the paths the user explicitly authorizes.
- **babysit-pr** — monitors a pull request through CI and review bots, fixing real findings until it is ready to merge.
- **broaden-layout-range** — explores structurally distinct directions for a screen or flow and renders them on one board to pick from, before polishing any one.
- **claude-instance-topology** — maps and safely changes how Claude Desktop and CLI instances on macOS share accounts, configuration, and history, including switching between accounts.
- **codex-image** — creates and edits images through the official Codex plugin, on request or autonomously as part of ongoing work, with Claude-owned art direction, acceptance, and integration.
- **cold-read**: has a fresh reader with none of the author's context read a draft before it goes out, settles every guessed fact against real sources, and revises the text so it stands on its own.
- **council** — brings in delegates from different model providers to review or give feedback, scoring each review round until they are satisfied.
- **dev-handoff**: hands a design or prototype to developers, choosing between an HTML handoff page built from Figma, real screens captured from a running build into annotated Figma, or both, with every unsettled item in a drafts table.
- **full-auto** — takes a change end to end while the user is away, ending with the PR merged ("full send") or ready for the user to merge ("full stop").
- **implementation-review** — inspects the technical aspects of a completed implementation before acceptance or shipping.
- **leaving-pr-comments** — formats GitHub comments an agent posts on the user's behalf, opening with a callout that names the agent, the user, and the agent's role.
- **project-coordinator** — keeps one persistent coordinator per project that delegates to workers, verifies their results, and survives session changes and context compaction.
- **prompt-writing**: writes one-off prompts that ask a subagent, another agent, or another model for a specific output.
- **unhobble** — updates and simplifies context engineering for new, stronger models.

Each skill is independently installable and self-contained within its folder.

## Install

Install with the open Agent Skills CLI:

```bash
npx skills add joaorrios/agent-skills
```

Choose the skills you want when prompted. The CLI handles each supported coding agent's skill location.

```text
skills/
  approach-review/
    SKILL.md
    reviewer-models.md
    agents/
      intent-extractor.md
      intent-reviewer.md
      reviewer.md
  auditing-disk-space/
    SKILL.md
  babysit-pr/
    SKILL.md
    LICENSE
    scripts/
  broaden-layout-range/
    SKILL.md
  claude-instance-topology/
    SKILL.md
    references/
    scripts/
  codex-image/
    SKILL.md
  cold-read/
    SKILL.md
    agents/
      reader.md
  council/
    SKILL.md
    LICENSE
  dev-handoff/
    SKILL.md
    references/
  full-auto/
    SKILL.md
    LICENSE
    agents/
      uat-tester.md
    references/
      uat.md
  implementation-review/
    SKILL.md
    reviewer-models.md
    agents/
      reviewer.md
  leaving-pr-comments/
    SKILL.md
    LICENSE
    agents/
      openai.yaml
  project-coordinator/
    SKILL.md
    agents/
      openai.yaml
    references/
    scripts/
  prompt-writing/
    SKILL.md
    references/
  unhobble/
    SKILL.md
```

The two technical-review skills dispatch a fresh isolated reviewer using their bundled `agents/reviewer.md`; `approach-review` can also run an intent check with its extractor and intent reviewer. They work best in runtimes that can spawn an isolated subagent and optionally enforce a read-only boundary.

`codex-image` requires Claude Code with Agent and visual inspection, the `openai/codex-plugin-cc` plugin, and authenticated Codex with `image_gen` and access to the same files.

`full-auto` triggers only when the user says "full send", "full stop", or "full auto" (which takes full stop). It needs a GitHub repository and an authenticated `gh` CLI allowed to push, and to merge for full send. It reviews and tends the PR with whatever review and PR-monitoring skills the environment offers, so it installs and runs on its own. It is adapted from `full-send` and `full-stop` in [t3dotgg/tstack](https://github.com/t3dotgg/tstack) at commit `1085050`, MIT © Theo Browne; its folder carries that license.

`babysit-pr` needs an authenticated `gh` CLI, and its `pr-wait` watcher needs Python 3.9+ on a POSIX system. It is adapted from `babysit-pr` in [t3dotgg/tstack](https://github.com/t3dotgg/tstack) at commit `1085050`, MIT © Theo Browne; its folder carries that license.

`project-coordinator` is invoked by the user only. It runs in Claude Code or Codex inside a git repository, and its reload hook needs a POSIX shell. Workers that outlive the coordinator's session need a runtime such as Paseo. In Cursor, Cursor Projects covers the same need.

`dev-handoff` reads and writes Figma through the Figma MCP server and needs a place to publish an HTML page the team can open. It also offers a checklist pass over states, edge cases, and accessibility as a complement.

`leaving-pr-comments` needs an authenticated GitHub CLI (`gh`). It is adapted from `leaving-pr-comments` in [t3dotgg/tstack](https://github.com/t3dotgg/tstack) at commit `1085050`, MIT © Theo Browne; its folder carries that license.

`council` triggers only when the user says "council". It works best with a way to start agents on other model providers, such as a multi-agent orchestrator or provider CLIs: it draws from up to three providers, with two delegates from Claude and one from each other provider, and two delegates from the same provider when only one is reachable. It is adapted from `council` in [t3dotgg/tstack](https://github.com/t3dotgg/tstack) at commit `1085050`, MIT © Theo Browne; its folder carries that license.

`broaden-layout-range` publishes its board as an HTML page, publishing it where the environment allows (an artifact or similar) or saving it as a local file, or building it in Figma when the user asks. When a connector for searching real app screens is available, it uses it to ground ideas.

`auditing-disk-space` targets macOS. It measures completely only when the app or terminal running the agent has Full Disk Access.

`unhobble` requires access to read and edit the target material and an independent reviewer.

`claude-instance-topology` targets macOS with Claude Desktop and/or the Claude Code CLI. Its scripts need Python 3; the icon script also needs Pillow, and the menu bar plugin needs SwiftBar. It changes only where configuration and history live: every login goes through Anthropic's own sign-in flows in the unmodified apps, and it never reads, copies, or alters the credentials the apps store, in line with Anthropic's [terms for credential use](https://code.claude.com/docs/en/legal-and-compliance#authentication-and-credential-use).

`cold-read` dispatches a fresh reader using its bundled `agents/reader.md` and only the draft text. It works in any runtime that can spawn a fresh subagent or separate agent, and works best when the reader has no access to workspace files or prior conversation.

## Tools

Machine tools live in `tools/` and install once per machine, apart from any skill.

- **uat-lock** — one queue per machine for local UAT and Electron test runs; see [`tools/uat-lock/README.md`](tools/uat-lock/README.md) to install and use it.

## Technical review independence

The reviewer receives the artifact and coordinates needed to investigate the real system, not the author's reasoning, defenses, suspected weaknesses, or expected conclusions.

Written requirements and prior technical decisions are evidence of intent, not authority over technical correctness. A review may identify a defect even when the artifact faithfully follows what was written.

## Versioning

Agent Skills follows Semantic Versioning for the collection as a whole. Changesets records the intended bump for future changes:

```bash
npm run changeset
npm run version
```

Release tags use `vMAJOR.MINOR.PATCH`. Versioning is independent from installation: `npx skills` installs and updates skills from the repository, while SemVer tags and releases identify published collection states.

## License

MIT. `skills/babysit-pr`, `skills/council`, `skills/full-auto`, and `skills/leaving-pr-comments` are adapted from t3dotgg/tstack, MIT © Theo Browne; see each folder's `LICENSE`.
