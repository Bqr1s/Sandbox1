# AGENTS.md

Guidance for AI agents working in this repository.

## Repository status

As of the initial environment setup, this repo contains only `.gitignore` (Visual Studio / .NET template). There is no solution, project, README, CI config, or application source. Lint, test, build, and run commands cannot be defined until code is added.

Remote: `https://github.com/Bqr1s/Sandbox1` (single branch: `main`).

## Cursor Cloud specific instructions

### What runs here

There are no services to start. The inferred stack (from `.gitignore` only) is likely **.NET / Visual Studio**; Node and Python entries in that file are standard template lines, not evidence of an active polyglot app in this tree.

### VM tooling (pre-installed)

- Git, Node.js (via nvm), npm, pnpm, Python 3.12
- **Not** pre-installed: .NET SDK (`dotnet`), Docker

When .NET projects appear, install the SDK version from `global.json` or the project's `TargetFramework`, then use `dotnet restore`, `dotnet build`, and `dotnet run` (or the solution’s documented commands).

### Update script behavior

The VM startup update script is intentionally minimal and guarded: it only runs dependency installs when matching manifest files exist (e.g. `package.json`, `requirements.txt`, `*.sln`). On an empty tree it is a no-op.

### After application code is added

Re-scan the repo for:

| Artifact | Typical commands |
|----------|------------------|
| `package.json` | `npm ci` or `pnpm install`; `npm run lint`, `npm test`, `npm run dev` |
| `*.sln` / `*.csproj` | `dotnet restore`, `dotnet build`, `dotnet test`, `dotnet run` |
| `docker-compose.yml` | Docker may need to be installed in the VM first |
| `.github/workflows/` | CI steps often document the canonical lint/test/build flow |

Update this section with concrete commands once manifests exist.
