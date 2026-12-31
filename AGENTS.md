# AGENTS.md — instructions for AI coding agents

Project: **OmniDocs-template** — a member of the WyattAu Omni template family.

## Non-negotiable contract

1. **Scripts are canonical.** `scripts/*` do the work; `make` wraps them;
   CI runs the same scripts. NEVER add CI-only steps.
2. **One source of truth per concern.** Version pins, lint policy, and
   formatting each live in exactly one file. Never add a parallel config.
3. **Never weaken the gates.** Coverage thresholds, lints, and policy
   checks are lowered only via an ADR (`docs/adr/`) with justification.
4. **Never commit secrets.** Placeholders in `.env.example` style only.
5. **Decisions get ADRs.** Layout, gate, or tooling changes require
   `docs/adr/NNNN-*.md` (Status/Context/Decision/Consequences).

## Stack

- Node 22 + Bun toolchain (`nodejs_22` in the flake dev shell); Astro builds the docs site
- `package.json` scripts are the source of truth for site verbs (`astro dev` / `astro build` / `astro check`)
- Biome for lint/format (`bunx biome check .`); `scripts/*` under GNU `make` as the single entry point

## Commands

- `make build` (`./scripts/build.sh` → `astro build`)
- `make test` (`bun run test` → `scripts/smoke.sh`)
- `make lint` / `make fmt` (`scripts/lint.sh` / `scripts/fmt.sh`)
- `make fmt-check` (`bunx biome check .`)
- `make typecheck` (`./scripts/typecheck.sh` → `astro check`)
- `make contract` (`./scripts/check-contract.sh`)
- - CI gate: `make ci` = `contract fmt-check lint typecheck build`

- `make bench` (perf budget vs committed baseline) / `make bench-update`

- `make repro` (build twice, compare artifact hashes)

## Conventions

- Commits: conventional prefixes (`feat:`, `fix:`, `test:`, `docs:`, `chore:`).
- Requirements are REQ-tagged and traced in `REQUIREMENTS.md`.
- Estate-wide standards: [engineering-standards](https://github.com/WyattAu/engineering-standards)
  and [OMNI-CORE.md](https://github.com/WyattAu/engineering-standards/blob/main/OMNI-CORE.md).
- When unsure, read `ARCHITECTURE.md` — it explains *why*, this file
  explains *what*.
