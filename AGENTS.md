# travelprep-mcp — Agent Instructions

## Stack
- FastMCP 3.4.x (dual transport stdio + HTTP)
- Python 3.12+, uv package manager

## Build & Run
```powershell
uv sync --extra dev
just run          # stdio mode (default)
just run-http     # HTTP mode on :11099
```

## Ports
- Backend MCP HTTP: 11099
- Frontend (Vite): 11100 (scaffold only, no pages yet)

## Testing
- `just test` — offline destination tests
- `just test-live` — full live test suite (hits real APIs/networks)

## Key Constraints
- No paid API keys required
- All accommodation data comes from subprocess-wrapped npx packages (MIT)
- Booking.com account scraping uses isolated Playwright profile, not live browser
- No booking-execution capability (deliberate — see budget.py)


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
