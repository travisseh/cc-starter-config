# Claude Code Starter Pack

A collection of configuration files and skills to get the most out of [Claude Code](https://claude.ai/claude-code).

## What's Included

### CLAUDE.md
Project-level instructions that Claude Code reads automatically. Includes:
- Communication preferences (concise, bullet-focused)
- Git safety rules (never auto-commit)
- Stack defaults (Next.js, TypeScript, Tailwind, Supabase)
- Development best practices

### Skills

**`.claude/skills/front-end.md`** - Frontend design principles:
- Typography choices that avoid generic "AI slop"
- Color and theme guidance
- Animation best practices
- How to create distinctive, memorable interfaces

**`.claude/skills/architect.md`** - Software architecture guidance:
- Simplicity-first approach
- Decision documentation format
- Anti-patterns to avoid
- Standard output format for architectural proposals

## How to Use

1. **Copy CLAUDE.md** to your project root
2. **Copy the `.claude/skills/` folder** to your project
3. Customize as needed for your project's specific requirements

Claude Code will automatically read `CLAUDE.md` and can reference the skills when doing frontend or architecture work.

## Customization Tips

- Add project-specific context to CLAUDE.md (your stack choices, deployment targets, etc.)
- Modify the skills to match your team's conventions
- Add more skills for other domains (testing, API design, database modeling, etc.)

## Learn More

These files are from the [Unlock the World: Claude Code Course](https://unlocktheworld.club) - a hands-on course teaching developers how to build with Claude Code effectively.
