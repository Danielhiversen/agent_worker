# Install agent-worker and enable it for your coding agent

For agents responding to `Install https://github.com/Danielhiversen/agent_worker`:
complete both binary installation and agent setup below. The executable is named
`agent-worker`.

## Download and install the matching binary

Run this in Bash with Git, curl, and either `sha256sum` or `shasum` installed.
It pins the binary repository's `main` to one commit so the binary and checksum
come from the same build.
Linux binaries use glibc and are built on Ubuntu 24.04; older distributions may
lack the required runtime. Windows and musl Linux builds are not published.

```bash
set -euo pipefail

REPO="Danielhiversen/agent_worker"
BINARY="agent-worker"
REVISION="$(git ls-remote --exit-code "https://github.com/${REPO}.git" refs/heads/main | awk '{print $1}')"
[[ "$REVISION" =~ ^[0-9a-f]{40}$ ]] || { echo "Cannot resolve main" >&2; exit 1; }

case "$(uname -s)" in
  Linux)
    case "$(uname -m)" in
      x86_64) TARGET="x86_64-unknown-linux-gnu" ;;
      aarch64|arm64) TARGET="aarch64-unknown-linux-gnu" ;;
      *) echo "Unsupported Linux architecture: $(uname -m)" >&2; exit 1 ;;
    esac
    ;;
  Darwin)
    case "$(uname -m)" in
      x86_64) TARGET="x86_64-apple-darwin" ;;
      arm64) TARGET="aarch64-apple-darwin" ;;
      *) echo "Unsupported macOS architecture: $(uname -m)" >&2; exit 1 ;;
    esac
    ;;
  *)
    echo "Unsupported OS: $(uname -s)" >&2
    exit 1
    ;;
esac

URL="https://raw.githubusercontent.com/${REPO}/${REVISION}/bin/${TARGET}"

install_tmp="$(mktemp -d)"
trap 'rm -rf "$install_tmp"' EXIT
(
cd "$install_tmp"

curl -fsSL -o "$BINARY" "${URL}/${BINARY}"
curl -fsSL -o checksum.sha256 "${URL}/${BINARY}.${TARGET}.sha256"

if command -v sha256sum >/dev/null 2>&1; then
  sha256sum -c checksum.sha256
else
  shasum -a 256 -c checksum.sha256
fi
)

if [ -d /usr/local/bin ] && [ -w /usr/local/bin ]; then
  install -m 0755 "$install_tmp/$BINARY" "/usr/local/bin/$BINARY"
else
  sudo mkdir -p /usr/local/bin
  sudo install -m 0755 "$install_tmp/$BINARY" "/usr/local/bin/$BINARY"
fi

export PATH="/usr/local/bin:$PATH"
hash -r
command -v agent-worker
agent-worker capabilities --json
```

Stop on a download, checksum, or execution failure; do not bypass verification.
Request any required elevated access through the agent's normal permission
mechanism. If system-wide installation is blocked, report that; a user-wide
installation in `~/.local/bin` is an alternative when authorized.

Ensure `/usr/local/bin` is also on the persistent `PATH` used by the agent and
future shells. The export above only affects that Bash process. From the agent's
normal command runner, verify `command -v agent-worker` resolves to the installed
binary, resolving any older binary shadowing it before continuing.

## Enable usage in the current project

Check the guidance in the working project with `agent-worker guidance --check --project .`.
Use `agent-worker guidance --print` to preview the managed text. Apply a deliberate
project setup with `agent-worker guidance --update --project .`. The update preserves
instructions outside the managed markers. Follow the project's shell prefix.

## Routing for future sessions

> Use agent-worker in the task worktree. For a known file, use slice, and add
> --lines A:B for a range. Use outline for symbols, search for exact text and
> inspect for discovery. Check scope, completion and omitted ranges. Pass the
> exact worktree and task to children. Use a bounded native read when the edit
> guard requests it. Look up unfamiliar syntax with capabilities --command NAME.
> Follow the project's shell-prefix and graph rules.

## Verify by using it

In the working project, choose an existing symbol or distinctive term relevant
to the user's task and run a bounded query. Replace the placeholder below with
that term:

```bash
agent-worker inspect --query "<project symbol or term>" --budget-tokens 1500
```

Check completion and truncation status; an empty or incomplete result is not proof
that code is absent. Narrow the query or use `slice` on a known file as needed.
Report the architecture, installation path, build identity from `capabilities`,
instruction files updated, and verification result.
