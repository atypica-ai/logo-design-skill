# Logo Design Skill for AI Agents

An AI agent skill that designs professional logos as production-ready SVG code — from brand brief to final delivery. Built for designers, founders, and brand strategists who want AI coding agents to create distinctive, memorable logo marks through a rigorous design process. Works with [Claude Code](https://claude.ai/code), [Cursor](https://cursor.sh), [Windsurf](https://codeium.com/windsurf), and any agent that supports the [Agent Skills spec](https://agentskills.io).

Built by the [Atypica.AI](https://atypica.ai) team. Atypica.AI is a consumer intelligence platform that lets you simulate real user voices — helping marketers, product managers, and founders understand their market deeply without traditional research delays. [Try Atypica.AI →](https://atypica.ai)

Run into a problem or have a question? [Open an issue](https://github.com/atypica-ai/logo-design-skill/issues) — we're happy to help.

## What are Skills?

Skills are markdown files that give AI agents specialized knowledge and workflows for specific tasks. When you add this skill to your project, your agent can recognize when you're working on a logo or brand identity task and apply professional design frameworks and best practices automatically.

## Available Skills

| Skill | Description |
|---|---|
| **logo-design** | Design professional logos as SVG code with browser preview. Follows a 9-phase workflow: discovery, market research, letterform analysis, design direction, color strategy, typography, SVG implementation, delivery (3 concepts), and iterative refinement. Outputs clean, scalable, accessible SVG files with full design rationale. |

## What It Does

This skill turns your AI agent into a logo design partner that follows a professional workflow:

1. **Discovery & Brief** — gathers brand name, industry, values, target audience, and style preferences
2. **Market Research** — searches for industry logo trends, competitor visual strategies, typography and color inspiration
3. **Letterform Analysis** — deep typographic analysis of the brand name: letter anatomy, ligature opportunities, negative-space discoveries, and letter-to-metaphor mapping (the creative engine of the skill)
4. **Design Direction** — selects style (wordmark, abstract, emblem, geometric, etc.) grounded in the analysis
5. **Color Strategy** — applies color psychology, industry differentiation, and contrast requirements
6. **Typography & Lettering** — typeface selection, letter-spacing refinement, and custom letterform modifications
7. **SVG Implementation** — generates clean, accessible, scalable SVG with proper `viewBox`, `aria-label`, and optimized paths
8. **Delivery** — 3 distinct concepts (bold, classic, surprise), auto-opened in browser for instant preview
9. **Iteration** — 2-3 rounds of refinement, converging to a final mark with color, mono, and reversed versions

## Installation

### Option 1: Clone and Copy (Recommended)

```bash
git clone https://github.com/atypica-ai/logo-design-skill.git
cp -r logo-design-skill/skills/* .agents/skills/
```

For Claude Code, also symlink into `.claude/skills/`:

```bash
mkdir -p .claude/skills
cp -r logo-design-skill/skills/* .claude/skills/
```

### Option 2: Git Submodule

Add as a submodule for easy updates:

```bash
git submodule add https://github.com/atypica-ai/logo-design-skill.git .agents/logo-design-skill
```

Then reference skills from `.agents/logo-design-skill/skills/`.

### Option 3: Fork and Customize

1. Fork this repository
2. Customize the skill for your specific design style or brand guidelines
3. Clone your fork into your projects

### Option 4: npx skills (if using Agent Skills CLI)

```bash
# Install the skill
npx skills add atypica-ai/logo-design-skill

# List available skills
npx skills add atypica-ai/logo-design-skill --list
```

## Usage

Once installed, just ask your agent to help with logo and brand identity tasks:

**"Design a logo for Vanta, a cybersecurity SaaS company"**
→ Full 9-phase workflow: research → letterform analysis (V as shield/checkmark, A as upward trust) → 3 SVG concepts → iteration

**"Create a brand mark for my coffee shop called Brew & Co"**
→ Analyzes B+C letterforms, researches cafe/F&B trends, delivers 3 concepts with warm, artisanal feel

**"I need a minimalist wordmark for a tech startup called NexaFlow"**
→ Focuses on typography, explores N-F ligature, delivers clean geometric wordmark variations

**"Design a monogram logo using the letters A and T"**
→ Deep letter-combination analysis, explores interlocking/overlapping forms, negative-space opportunities

You can also invoke the skill directly:

```
/logo-design
```

## Output

- **Format:** SVG vector files (scalable from favicon to billboard)
- **Concepts:** 3 distinct directions per session
- **Preview:** Auto-opens in browser (macOS `open` command)
- **Final delivery:** Full-color, monochrome, and reversed versions with usage notes
- **File location:** `logos/` directory in your current working directory

## Example Output Structure

```
logos/
├── vanta-concept-a-abstract.svg      # Bold / innovative direction
├── vanta-concept-b-wordmark.svg      # Classic / safe direction
├── vanta-concept-c-emblem.svg        # Unique angle direction
├── vanta-final-color.svg             # Final approved version
├── vanta-final-mono.svg              # Monochrome version
└── vanta-final-reversed.svg          # For dark backgrounds
```

## Requirements

- An AI coding agent that supports markdown skills
- A browser for SVG preview (macOS `open` command)
- Internet access for the research phase (`WebSearch`)

## License

MIT — Use this however you want.
