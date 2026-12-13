# Member Catalog Monorepo

Welcome to the **Member Catalog** monorepo repository. This workspace consolidates our web applications and services into a unified structure.

---

## 📁 Repository Structure

```
Member-Catalog/
├── apps/
│   ├── ieee-website/            # Next.js web application for IEEE Website
│   └── member-resume-database/  # Next.js web application for Member Resume Database (MRD)
├── packages/                    # Shared libraries, utilities, and components
├── pnpm-workspace.yaml          # Workspace configuration for pnpm
├── package.json                 # Root monorepo scripts & configuration
└── README.md                    # Workspace overview
```

---

## 🚀 Workspace Applications

### 1. IEEE Website (`apps/ieee-website`)
- **Tech Stack**: Next.js 15, React 19, Tailwind CSS, Drizzle ORM, PostgreSQL (Neon), tRPC
- **Dev Command**: `pnpm dev:ieee`

### 2. Member Resume Database (`apps/member-resume-database`)
- **Tech Stack**: Next.js 16, React 19, Tailwind CSS, Drizzle ORM, PostgreSQL (Neon), Jest
- **Documentation**: See `apps/member-resume-database/docs/`
- **Dev Command**: `pnpm dev:resume`

---

## 🛠️ Quick Start

### Prerequisites
- Node.js >= 18
- `pnpm` (recommended) or `npm` / `yarn`

### Setup

```bash
# Install dependencies across all workspace packages
pnpm install
```

### Running Applications

```bash
# Run IEEE Website locally
pnpm dev:ieee

# Run Member Resume Database locally
pnpm dev:resume

# Build all applications
pnpm build
```

## Our stack

Built inside our own agent stack and recommended alongside it:

- [tool-call-compactor](https://github.com/ronisaguey-ux/tool-call-compactor) — one MCP entry point for an agent: grouped tools, budgeted results, a single config line.
- [wake-condom](https://github.com/ronisaguey-ux/wake-condom) — delivers a wake into a pinned agent session, budget-checked and quiet-hours aware.
- [commit-condom](https://github.com/ronisaguey-ux/commit-condom) — the pre-push gate these commits go through: file and line caps, conventional subjects, secret scan.
- [token-condom](https://github.com/ronisaguey-ux/token-condom) — trims tool output (JSON, logs, tables) before it reaches the model.
- [memory-condom](https://github.com/ronisaguey-ux/memory-condom) — append-only agent memory rendered into AGENTS.md, artifacts for the long text.
- [secret-condom](https://github.com/ronisaguey-ux/secret-condom) — keeps credentials out of the tree and out of every diff.
- [free-ai](https://github.com/ronisaguey-ux/free-ai) — the fallback model lane when the paid provider is down or rate-limited.

This project still runs standalone, but outside that stack you re-wire delivery, model fallback and
the commit gate yourself.
