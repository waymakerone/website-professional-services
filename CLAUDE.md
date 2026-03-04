# Professional Services

A credibility-focused website for consultants, accountants, lawyers, and advisors.

## Build Method

This blueprint supports two build paths:

| Path | Tool | How |
|------|------|-----|
| **IDE** | Claude Code, Cursor, Codex | Clone the template, follow the build prompt, deploy via `waymaker push` or Host |
| **Conversational** | Claude Desktop, Host Direct | Describe your business, AI builds + deploys via MCP `host_app_upload` |

Both paths produce the same output. The build prompt detects your environment and guides you accordingly.

## Documentation

| Folder | Contents |
|--------|----------|
| `docs/01-planning/product-requirements/` | PRD — sections, design spec, content requirements |
| `docs/02-working/prompts/active/` | Build prompt with YAML front matter |
| `docs/02-working/sessions/` | Session briefs as you build |
| `docs/03-knowledge/` | Patterns discovered during the build |

## Build Phases

| Phase | Prompt | Status |
|-------|--------|--------|
| 1 — Build Website | `docs/02-working/prompts/active/phase-1-build-website.md` | todo |

## Sections Quick Reference

| ID | Name | Purpose |
|----|------|---------|
| hero | Hero Banner | Professional headline with value proposition and consultation CTA |
| services | Services | What you offer, organised by practice area or service type |
| team | Team/About | Meet the people — headshots, bios, qualifications |
| credentials | Credentials & Trust | Certifications, memberships, awards, years of experience |
| testimonials | Testimonials | Client success stories and endorsements |
| contact | Contact | Consultation booking form or calendar link |

## Design Tokens

| Token | Value |
|-------|-------|
| Primary | Navy blue / charcoal / slate |
| Background | White / light grey |
| Accent | Gold or teal |
| Headings | Inter / DM Sans |
| Body | Inter / DM Sans |
| Mood | Authoritative, trustworthy, approachable |

## Critical Rules

- Mobile-first responsive design
- Semantic HTML (`nav`, `main`, `section`, `footer`)
- Performance: compress images, lazy load, minimal JS
- Accessibility: proper heading hierarchy, alt text, colour contrast
- SEO: meta tags, structured data, semantic markup
- Single-page layout with smooth scroll navigation
- Primary CTA "Book a Consultation" always visible
- Credentials and testimonials are the most persuasive elements — position them prominently

## How to Build

1. Read the PRD: `docs/01-planning/product-requirements/website-professional-services-prd.md`
2. Open the build prompt: `docs/02-working/prompts/active/phase-1-build-website.md`
3. Follow the instructions for your build path (IDE or Conversational)
4. Update the YAML `status` field as you go: `todo` -> `in-progress` -> `review` -> `done`

## Quick Reference

| What | How |
|------|-----|
| Dev server | Open `index.html` in browser (IDE path) |
| Deploy | `waymaker push` or MCP `host_app_upload` |
| Design spec | See PRD — Design Specification section |
| Content needed | See PRD — Content Requirements section |
