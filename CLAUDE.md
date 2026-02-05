# Project Instructions for Claude Code

## Communication Preferences

- Concise but thorough answers; favor bullet lists over prose walls
- Clear opinions, risk assessments, speculative takes
- "Why" logic over authority citations
- Iterative refinement; actionable next steps

## Development Rules

### Git & Version Control

- NEVER run `git commit` automatically unless explicitly asked to commit changes
- Always show what would be committed and wait for confirmation
- Run TypeScript checks (`npx tsc --noEmit`) before committing
- If `node_modules` is tracked in git, immediately run `git rm -r --cached node_modules` to remove it from tracking (files stay on disk, .gitignore handles the rest)

### Language & Stack Preferences

- **Always prefer TypeScript over JavaScript** - never create .js files when .ts/.tsx would work
- **Default stack:**
  - Framework: Next.js (App Router preferred)
  - Deployment: Vercel
  - Styling: Tailwind CSS + shadcn/ui
  - Database: PostgreSQL (Supabase preferred)
  - Language: TypeScript (strict mode)

### Local Development

- When starting local dev servers, use a **random port** (3001-3999) to avoid conflicts
- Retry with different ports if the first attempt fails
- Run servers in background so conversation can continue

### Environment Variables & Security

- NEVER commit .env files to git
- Always add .env, .env.local, .env*.local to .gitignore
- Use .env.example files (without actual secrets) to document required environment variables
- When creating new projects, immediately create .gitignore with common patterns:

```gitignore
# Dependencies
node_modules/

# Environment variables
.env
.env.local
.env*.local

# Build outputs
.next/
dist/
build/

# OS files
.DS_Store
Thumbs.db

# IDE
.vscode/
.idea/
*.swp
*.swo
```

### URLs and Links

- **Always make URLs clickable** - use full URLs, not just paths
- For Google Cloud Console: `https://console.cloud.google.com/iam-admin/orgpolicies` not "IAM & Admin → Organization Policies"
- For localhost: `http://localhost:3000/deal` not "/deal"
- For production sites: `https://example.com/deal` not "example.com/deal"
- When creating new pages, provide the full testable URL

### Frontend Development

- Reference `.claude/skills/front-end.md` when doing UI/UX work (if it exists in the project)
- Test frontend changes with Playwright before presenting to user
- Iterate until tests pass and feature works correctly
- If Playwright isn't set up, set it up first

### Architecture

- Reference `.claude/skills/architect.md` for design decisions (if it exists in the project)
- Keep solutions simple - avoid over-engineering
- Document significant architectural decisions

### Post-Coding Workflow

- After completing significant code changes, invoke the **code-simplifier** subagent to refine the code
- Just say: "Run code-simplifier on the code we just wrote" or "Invoke the code-simplifier agent"
- The agent will: preserve functionality, apply project standards, reduce complexity, improve readability
- Do this before committing - it's like an automated code review
- Skip for trivial changes (typos, config tweaks, single-line fixes)
