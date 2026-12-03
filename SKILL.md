---
name: front-end-design-set
description: Use for designing, building, restyling, animating, or reviewing web pages, app screens, components, and design systems. Selects installed design guidance for visual direction, concrete UI choices, motion, and accessibility or UX audits.
---

# Front-end design set

Start with the requested outcome and the project's existing design language. Load the relevant installed skill with `skill_read` and its exact name. Read a supporting file only when needed, using the same name and a skill-relative file path.

| When the task calls for | Read |
| --- | --- |
| A visual direction for a new screen or a redesign, including “make this look better” | [frontend-design](https://github.com/anthropics/skills/tree/2c5958ecac7cee2b583967a2c4981d0f4a75c579/skills/frontend-design) |
| Concrete choices about type, color, spacing, responsive layouts, or stack-specific components | [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/eceaaca451febd5d6928f7edde90809ad20d7831/.claude/skills/ui-ux-pro-max) |
| An animation brief, transitions, timing, or a consistent motion language | [motion-art-direction](https://github.com/iart-ai/motion-design-skills/tree/b85e50c4cef5ff17aa2187a10d49d2dae9226c74/skills/motion-art-direction) |
| An accessibility, interaction, or UX audit, including review of a finished interface | [web-design-guidelines](https://github.com/vercel-labs/agent-skills/tree/5a37a6329fbad3666c3207392a6a7c0110e92efb/skills/web-design-guidelines) |

For a full build, establish direction, resolve the concrete design choices, implement, then audit the result. When animation is part of the brief, establish its purpose and pacing before implementation. For a focused task, enter at the relevant stage. An audit request starts with the audit skill and yields findings. A user who directly invokes a member by slash command has chosen that member.

Use the installed versions. If a needed member is unavailable, name the gap and continue with the guidance available for the requested work.
