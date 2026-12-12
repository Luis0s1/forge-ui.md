<div align="center">
  <img src="https://raw.githubusercontent.com/Luis0s1/forge-ui-md/main/assets/logo.svg" alt="forge-ui-md Logo" width="60" height="60" />
  <h1>forge ui .md</h1>
  <p><strong>Modular Design Engineering, Optical Liquid Glass SDF, Virtual OS 3D &amp; Anti-AI System (60-30-10) for AI Coding Agents.</strong></p>
  <p>
    <a href="https://luis0s1.github.io/forge-ui-md/"><img src="https://img.shields.io/badge/live_demo-GitHub_Pages-38BDF8?style=flat-square" alt="Live Demo" /></a>
    <img src="https://img.shields.io/badge/version-1.3.0-10B981?style=flat-square" alt="Version 2.0.0" />
    <img src="https://img.shields.io/badge/palette-60--30--10_Obsidian-09090B?style=flat-square" alt="Palette 60-30-10" />
    <img src="https://img.shields.io/badge/agents-Claude_%7C_Codex_%7C_Cursor_%7C_Gemini-27272A?style=flat-square" alt="Agents" />
  </p>
</div>

---

#### About
## Sobre o `forge ui .md`

O **forge ui .md** elimina a estética genérica de "site feito por IA" (*anti-AI slop*) e transforma qualquer agente de código (**Claude Code**, **OpenAI Codex**, **Cursor**, **Windsurf** ou **Gemini**) em um **Principal Design Engineer & Full-Stack Architect**.

Em vez de dezenas de arquivos espalhados, o sistema funciona de forma enxuta: a IA lê `design-instruction.md` primeiro, faz a descoberta rápida antes de codar, aplica a proporção visual **60-30-10** e consulta `MEU-DESIGN-SYSTEM.md` sob demanda.

---

## Ecossistema Oficial (@luis0s1)

| Projeto | Logo | Site | Repositório |
| :--- | :---: | :--- | :--- |
| **forge ui .md** | <img src="https://raw.githubusercontent.com/Luis0s1/forge-ui-md/main/assets/logo.svg" width="22" height="22" alt="forge-ui-md" /> | [abrir↗](https://luis0s1.github.io/forge-ui-md/) | [Repositório↗](https://github.com/Luis0s1/forge-ui-md) |
| **PlayHub** | <img src="https://raw.githubusercontent.com/Luis0s1/forge-ui-md/main/assets/logo-playhub.svg" width="22" height="22" alt="PlayHub" /> | [abrir↗](https://luis0s1.github.io/playhub/) | [Repositório↗](https://github.com/Luis0s1/playhub) |
| **Xadra** | <img src="https://raw.githubusercontent.com/Luis0s1/forge-ui-md/main/assets/logo-xadra.svg" width="22" height="22" alt="Xadra Chess Web" /> | [abrir↗](https://luis0s1.github.io/xadra-offline/) | [Repositório↗](https://github.com/Luis0s1/xadra-offline) |
| **PulseChat** | <img src="https://raw.githubusercontent.com/Luis0s1/forge-ui-md/main/assets/logo-pulsechat.svg" width="22" height="22" alt="PulseChat" /> | [abrir↗](https://luis0s1.github.io/pulsechat/) | [Repositório↗](https://github.com/Luis0s1/pulsechat) |

---

#### Architecture
```text
forge-ui.md/
├── index.html                    # Main entry, 3D stage, Web App Studio, and modals
├── 404.html                      # Custom fallback route for GitHub Pages
├── README.md                     # Repository showcase and ecosystem index (v1.0.3)
├── CREDITS.md                    # Full attributions for authors, libraries, and tools
├── GITHUB_SETUP.txt              # Ready-to-copy GitHub About description, topics & release tag
├── design-instruction.md         # MASTER ORCHESTRATOR (read first by every agent)
├── CLAUDE.md                     # Mandatory first-read bridge for Claude Code
├── AGENTS.md                     # Mandatory first-read bridge for Codex and other agents
├── .cursorrules                  # Mandatory first-read bridge for Cursor, Windsurf, Antigravity
├── llms.txt / sitemap.xml        # Semantic index for search engines and LLMs
├── assets/
│   ├── logo.svg                  # 32x32 isometric monogram, fill="currentColor"
│   ├── css/
│   │   ├── minimal-core.css      # 60-30-10 Obsidian design tokens and core layout
│   │   └── virtual-os.css        # 3D Laptop/Phone volumetric stage and full-screen styles
│   └── js/
│       ├── virtual-os.js         # 3D engine, native OS apps, ZipForge, and Web App Studio
│       ├── projects-hub.js       # @luis0s1 ecosystem hub and responsive previewer
│       ├── seo-code-auditor.js   # Local SEO + 60-30-10 design auditor
│       ├── files-explorer.js     # Local repository file tree reader
│       └── privacy-terms.js      # Factory-off consent and granular permissions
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
```

---

#### Quick Setup
##### 1. Clone or copy into your project root
```bash
git clone https://github.com/Luis0s1/atelier-forge.git
```
Keep `design-instruction.md`, `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, and the `.skills/` folder at the root of your project. Any compatible agent will automatically follow:
* **Discovery Before Coding:** Asks about goal, audience, colors (60-30-10), and hosting before generating code.
* **Surgical Edit Mode:** Never deletes working code, copy, or routes without explicit permission.
* **Real Modularity:** Separates HTML, CSS, and JS cleanly and loads skills selectively to save tokens.

##### 2. Install complementary skills and plugins
```bash
# Design engineering and motion (Emil Kowalski)
npx skills@latest add emilkowalski/skills

# TypeScript architecture and best practices (Matt Pocock)
npx skills@latest add mattpocock/skills

# Cloudflare security audit
npx skills add cloudflare/security-audit-skill

# Smooth scroll (Lenis)
npm i lenis
```

---

#### Slash Commands
| Command | Action performed by the agent |
| :--- | :--- |
| `/test.dg` | Design audit: surgical typography, optical geometry, anti-AI scan (60-30-10) |
| `/test.gm` | Motion audit: 60/120fps budget, compositor-only animation, mobile performance |
| `/test.ui` | Break-UI test: giant text, narrow screens, interrupted motion |
| `/create.btn` | Generates a 4-layer tactile button with controlled top light |
| `/create.logo` | Creates 3 original SVG logo concepts with the 16x16 stress test |
| `/create.mascot` | Creates a mascot in 3 questions using the 4-point appearance rule |
| `/theme.glass` | Enables subtle translucent surfaces and continuous corners (squircle) |
| `/no-ai` | Applies the strict lock against AI visual clichés |
| `/opt` | Enables fast hydration, static blur baking, and offline cache |

---

#### Credits and License
See [CREDITS.md](./CREDITS.md) for the complete list of authors, repositories, and libraries referenced. Distributed under the **MIT** license.
