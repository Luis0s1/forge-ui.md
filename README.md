<div align="center">
  <img src="https://raw.githubusercontent.com/Luis0s1/forge-ui.md/main/assets/logo.svg" alt="forge-ui-md Logo" width="60" height="60" />
  <h1>forge ui .md</h1>
  <p><strong>Modular Design Engineering, Optical Liquid Glass SDF &amp; Anti-AI System (60-30-10) for AI Coding Agents.</strong></p>
  <p>
    <a href="https://luis0s1.github.io/forge-ui.md/"><img src="https://img.shields.io/badge/live_demo-GitHub_Pages-38BDF8?style=flat-square" alt="Live Demo" /></a>
    <a href="https://github.com/Luis0s1/forge-ui.md/releases"><img src="https://img.shields.io/badge/version-1.3.0-10B981?style=flat-square" alt="Version 1.3.0" /></a>
    <img src="https://img.shields.io/badge/color_system-60--30--10_Adaptive-18181B?style=flat-square" alt="Color System 60-30-10" />
    <img src="https://img.shields.io/badge/agents-Claude_%7C_Codex_%7C_Cursor_%7C_Gemini-27272A?style=flat-square" alt="Agents" />
  </p>
</div>

---

## About `forge ui .md`

**forge ui .md** removes the generic *"made by AI"* aesthetic (*anti-AI slop*) and turns any coding agent (**Claude Code**, **OpenAI Codex**, **Cursor**, **Windsurf**, or **Gemini**) into a **Principal Design Engineer & Full-Stack Architect**. 

Instead of dumping thousands of lines into a single, cumbersome prompt, the system works with **on-demand routing**: the AI reads `design-instruction.md` first, performs a quick discovery before coding, applies the **60-30-10** aspect ratio rule (adaptable to light, dark themes or the project's own palette), and loads only the necessary **skills** from `.skills/`. 

---

## Official Ecosystem (@luis0s1)

| Project | Website | Repository |
| :--- | :---: | :---: |
| <img src="https://raw.githubusercontent.com/Luis0s1/forge-ui.md/main/assets/logo.svg" width="22" height="22" alt="forge-ui.md" /> **forge ui .md** | [open ↗](https://luis0s1.github.io/forge-ui.md/) | [Repository ↗](https://github.com/Luis0s1/forge-ui.md) |
| <img src="https://raw.githubusercontent.com/Luis0s1/forge-ui.md/main/assets/logo-playhub.svg" width="22" height="22" alt="PlayHub" /> **PlayHub** | [open ↗](https://luis0s1.github.io/playhub/) | [Repository ↗](https://github.com/Luis0s1/playhub) |
| <img src="https://raw.githubusercontent.com/Luis0s1/forge-ui.md/main/assets/logo-xadra.svg" width="22" height="22" alt="Xadra Chess Web" /> **Xadra** | [open ↗](https://luis0s1.github.io/xadra-offline/) | [Repository ↗](https://github.com/Luis0s1/xadra-offline) |
| <img src="https://raw.githubusercontent.com/Luis0s1/forge-ui.md/main/assets/logo-pulsechat.svg" width="22" height="22" alt="PulseChat" /> **PulseChat** | [open ↗](https://luis0s1.github.io/pulsechat/) | [Repository ↗](https://github.com/Luis0s1/pulsechat) |

---

#### Architecture
~~~~text
forge-ui-md/
├── index.html                    # Main entry
├── 404.html                      # Custom fallback route for GitHub Pages
├── README.md                     # Repository showcase and skills index (v1.3.0)
├── CREDITS.md                    # Full attributions for authors, libraries, and tools
├── design-instruction.md         # MASTER ORCHESTRATOR (read first by every agent)
├── CLAUDE.md                     # Mandatory first-read bridge for Claude Code
├── AGENTS.md                     # Mandatory first-read bridge for Codex and other agents
├── .cursorrules                  # Mandatory first-read bridge for Cursor, Windsurf, Antigravity
├── assets/
│   ├── logo.svg                  # Official SVG monogram
│   ├── css/                      # Modular stylesheets and 60-30-10 design tokens
│   └── js/                       # Modular scripts and interactive components
└── .skills/
    ├── INDEX.md                  # Selective on-demand skill router
    ├── core/                     # memory-map.md, ponytail-ui.md, anti-ai.md, edit-mode.md, arch.md, perf.md
    ├── brand/                    # color-theory.md, logo-craft.md, mascot-craft.md
    ├── motion/                   # scroll-3d-os.md, kowalski.md, glass.md, scroll-3d.md
    ├── pipeline/                 # wireframe-to-code.md
    ├── styles/                   # index.md, editorial.md, brutalist.md, tactile-3d.md, cyber-neon.md
    ├── seo-geo/                  # auditor-rules.md, conversion.md, seo-geo.md
    ├── security-legal/           # hosting-privacy.md, backend-sec.md, lgpd-compliance.md
    └── ecosystem/                # github-skills.md (30+ repos, MCP servers, plugins, apps)
~~~~

---

#### Quick Setup
##### 1. Clone or copy into your project root
~~~~bash
git clone https://github.com/Luis0s1/forge-ui.md.git
~~~~
Keep `design-instruction.md`, `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, and the `.skills/` folder at the root of your project. Any compatible agent will automatically follow:
* **Discovery Before Coding:** Asks about goal, audience, visual direction, optional custom color palette (60-30-10), and hosting before generating code.
* **Surgical Edit Mode:** Never deletes working code, copy, or routes without explicit permission.
* **Selective Skill Routing:** Loads only the exact `.skills/` modules needed for the task to save tokens and keep output consistent.

##### 2. Optional Add-ons & Complementary Skills *(Opcional)*
Install only if your project needs external motion, TypeScript, or security skills:
~~~~bash
# Design engineering and motion (Emil Kowalski)
npx skills@latest add emilkowalski/skills

# TypeScript architecture and best practices (Matt Pocock)
npx skills@latest add mattpocock/skills

# Cloudflare security audit
npx skills add cloudflare/security-audit-skill

# Smooth scroll (Lenis)
npm i lenis
~~~~

---

#### Slash Commands

---

#### Credits and License
See [CREDITS.md](./CREDITS.md) for the complete list of authors, repositories, and libraries referenced. Distributed under the **MIT** license.
