# Dyscalculia Support Skill

[![CI](https://github.com/justice8096/dyscalculia-support-skill/actions/workflows/ci.yml/badge.svg)](https://github.com/justice8096/dyscalculia-support-skill/actions/workflows/ci.yml)
[![License: CC0-1.0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

A comprehensive, portable dyscalculia support system built on evidence-based CRA (Concrete-Representational-Abstract) methodology with compliance to NCTM, IDEA, and Section 504 standards.

> **AI-Assisted Development**: This project was built with Claude AI assistance. See [audits/contribution-analysis.md](audits/contribution-analysis.md) for the full human-vs-AI attribution breakdown.

## What It Does

Provides educators, special education professionals, and parents with:

- **Standards Compliance Audits** — Evaluate curricula against NCTM, IDEA, Section 504, and UDL
- **Gap Analysis** — Identify specific dyscalculia deficits across math domains
- **Remediation Planning** — CRA-based intervention plans customized by anxiety level and intensity
- **IEP Document Generation** — Compliant, personalized Individualized Education Programs
- **Content Accessibility Evaluation** — Assess educational materials for dyscalculia accessibility

## Commands

| Command | Description |
|---------|-------------|
| `/dyscalculia-audit` | Run a standards compliance audit on a program, tool, or curriculum |
| `/generate-iep` | Generate a math-focused IEP from student profile data |
| `/remediation-plan` | Create a CRA-based remediation plan with lesson templates |
| `/content-accessibility-check` | Audit content for dyscalculia-friendly design |

## Install via Claude Code

This repo is a self-hosted Claude Code plugin marketplace. Add it once, then install the plugin:

```text
/plugin marketplace add justice8096/dyscalculia-support-skill
/plugin install dyscalculia-support-skill@dyscalculia-support-skill
```

Once installed, the four skills (`standards-compliance`, `remediation-strategies`, `document-generation`, `gap-analysis`) auto-trigger on relevant prompts. The four slash commands are invoked with the plugin namespace: `/dyscalculia-support-skill:dyscalculia-audit`, `/dyscalculia-support-skill:generate-iep`, `/dyscalculia-support-skill:remediation-plan`, `/dyscalculia-support-skill:content-accessibility-check`.

## Quick Start (development)

```bash
git clone https://github.com/justice8096/dyscalculia-support-skill.git
cd dyscalculia-support-skill
cd tooling
npm install
npm run build        # Build all 6 distribution formats
npm test             # Run 42 integration tests across 7 suites
npm run type-check   # TypeScript validation
npm run audit        # Security audit
```

## Platform Support

This skill builds to 6 formats from a single source of truth in `source/`:

| Format | Use Case | Build Command | Output |
|--------|----------|---------------|--------|
| **Claude Code Plugin** | Claude.ai / Claude Code | `npm run build` | `dist/claude-plugin/` |
| **MCP Server** | External LLM integration | `npm run build` | `dist/mcp-server/` |
| **OpenAI Functions** | GPT-4 function calling | `npm run build` | `dist/openai/` |
| **n8n Workflow Node** | Automation & workflows | `npm run build` | `dist/n8n/` |
| **Prompt Library** | Standalone prompt templates | `npm run build` | `dist/prompts/` |
| **CLI Audit Tool** | Command-line auditing | `npm run build` | `dist/cli/` |

## Project Structure

```
dyscalculia-support-skill/
├── source/                  # Single source of truth
│   ├── manifest.json        # Central definition (4 skills, 4 commands)
│   ├── skills/              # Skill markdown files
│   ├── commands/            # Command markdown files
│   └── templates/           # Document templates
├── tooling/                 # Build system, tests, SBOM (not part of the plugin)
│   ├── build.ts             # Multi-format build system
│   ├── test-build.ts        # 42-test integration suite (7 suites)
├── skills/                  # Cowork plugin skill directories
├── commands/                # Cowork plugin command files
├── audits/                  # Security & compliance audit reports
│   └── sbom.cdx.json        # CycloneDX SBOM
├── SECURITY.md              # Vulnerability disclosure policy
└── .github/workflows/ci.yml # CI pipeline (Node 18/20/22)
```

## Standards & Research Foundation

Grounded in:

- **CRA Methodology** — Concrete-Representational-Abstract progression (Bruner, 1966)
- **NCTM Standards** — 5 content + 5 process strands
- **IDEA** — Individuals with Disabilities Education Act
- **Section 504** — Rehabilitation Act of 1973
- **Kosc's 6 Subtypes** — Verbal, practognostic, lexical, graphical, ideognostical, operational
- **Evidence-based programs** — TouchMath, Number Worlds, Stern Structural Arithmetic, Singapore Math

## Data and Privacy

This plugin is a set of instructions for Claude. It has no server and it runs no code.

- The plugin does not collect, store or send any data.
- Claude reads and writes only the files you point it at. Student details in those files stay in your own files and in your Claude conversation.
- Your Claude conversation is covered by Anthropic's privacy policy: https://www.anthropic.com/legal/privacy

## Professional Review

Everything this plugin produces is a draft. A qualified professional must review it before use: a special educator, a school psychologist, a clinician or a lawyer, as the document requires. The plugin does not diagnose dyscalculia. It is not medical or legal advice.

## Contributing

Contributions welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

Areas where help is especially needed:

- State-specific dyscalculia mandate data
- Additional evidence-based program profiles
- Translations and multilingual support
- Validation studies for gap-analysis measures
- Integration examples with EdTech platforms

## License

[CC0 1.0 Universal](LICENSE) — public-domain dedication. Fork it, rebrand it, fold it into commercial products, build derivative work — no attribution required, no friction. The full legal text is in [LICENSE](LICENSE).
