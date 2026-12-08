# Agent instructions

## Skills are self-contained

Each skill works on its own once installed: everything it needs lives in its own folder. Users install skills one by one with `npx skills add`, so any other skill, from this repo or elsewhere, may be absent on their machine.

- Describe what a skill needs as a **capability** of the environment (a connector, a CLI, subagents, a place to publish a page) and say what to do when it is missing.
- Keep the skill's scope inside its own text: describe what it does, and leave neighbouring tasks unmentioned.
- Name another skill only when the user explicitly asks for that link.
