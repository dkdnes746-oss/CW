# CW repository instructions

These instructions apply to files created or edited anywhere in CW, including `K/` and future subdirectories.

Use [Find Skills](.agents/skills/find-skills/SKILL.md) when the user asks to discover skills or when a task in any folder could benefit from a specialized skill that is not already available. Ask before installing any additional skill that the user has not requested. In the cloud sandbox, pass a writable npm cache such as `--cache /tmp/cw-find-skills-npm` to `npx` if the default cache is unavailable. If `skills.sh` is blocked, list and inspect available skills directly in the relevant upstream GitHub repositories.

Before creating or editing files, check whether the work affects the user experience. For user-facing layouts, components, styles, interactions, copy, accessibility, or design assets, use the repository's [UI/UX Pro Max skill](.agents/skills/ui-ux-pro-max/SKILL.md) and [Impeccable skill](.agents/skills/impeccable/SKILL.md) before implementation. Use Impeccable's relevant playbook for design and review, and apply UI/UX Pro Max's recommendations where they fit the project. Open the skill files directly if they are unavailable through the skill picker. Run their example commands from the CW repository root. For work without a user-facing impact, continue with the project's regular workflow.

If the cloud sandbox prevents Impeccable from writing to its default cache, create a writable cache with `mktemp -d` and pass that path as `IMPECCABLE_HOME` to each Impeccable command in the session.
