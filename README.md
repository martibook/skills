# skills

Personal agent skills, packaged as one plugin (`my`) in a plugin marketplace (`martibook-skills`).

## Add

- **Claude Code:** `/plugin marketplace add martibook/skills`, then `/plugin install my@martibook-skills`.
- **claude.ai:** Customize → Plugins → Add → Add marketplace → Add from a repository → `martibook/skills`. Needs Settings → Capabilities → code execution on.
- **Any other agent that can read GitHub:** tell it "My skills are in github.com/martibook/skills under `plugins/my/skills/`. When a task matches one, read its SKILL.md first."

## Add a skill

Create `plugins/my/skills/<name>/SKILL.md`, with `name` and `description` in its front matter.
