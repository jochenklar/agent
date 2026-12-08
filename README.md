# agent

Docker compose setups for various coding agents or harnesses
([Pi](https://pi.dev), [OpenCode](https://opencode.ai),
[Codewhale](https://github.com/codewhale-hq/CodeWhale),
[Claude Code](https://claude.com/claude-code),
[Codex](https://github.com/openai/codex) and Tau). The idea is to use
them with [copier](https://copier.readthedocs.io), e.g.:

```bash
copier copy ~/path/to/this/repo agent
copier copy gh:jochenklar/agent agent
```

Copier asks which agent should be used (`all`, `pi`, `opencode`, `codewhale`,
`claude`, `codex` or `tau`) and renders a ready-to-use project for it. With
`all`, the project is set up for every agent at once: `volumes.yaml` combines
the sections of all agents, all agent specific config files are rendered, and
`AGENT=pi` is active in `.env` (switch it there to use another agent).

## Usage

```bash
make run     # start the agent (default target)
make bash    # open a bash shell in the agent's container
make build   # (re)build the images
make clean   # remove the agent's container and its home volume
make mlx     # start an MLX server on the host at port 4040 (needs mlx_lm)
```

The agent runs in a container based on Alpine with `bash`, `git`, `gh`, `curl`,
`jq`, `yq`, `ripgrep`, `fd`, `make`, Node.js/npm and `uv` (with a Python
3.14 virtualenv in `/opt/env`). The GNU versions of `coreutils`, `findutils`,
`sed`, `grep`, `awk`, `diff` and `ps` replace the BusyBox tools, since agents
usually expect their flags. The workspace is mounted at `/work`. The home
directory of the container is a named docker volume per agent, so logins and
sessions persist between runs until `make clean` is used.

The containers run with all capabilities dropped and `no-new-privileges`, and
the agents are started in their auto-approve modes (`opencode
--auto`, `codewhale --yolo`, `claude --dangerously-skip-permissions`,
`codex --yolo`), since the container is the sandbox. The host is reachable as `host.docker.internal`.

On Linux, the container user gets the UID/GID of the current user, so files in
the workspace have the right owner. On macOS (or as root), `1000:1000` is used.

## Setup

The `.env` file needs at least an
`AGENT=(pi|opencode|codewhale|claude|codex|tau)` variable, which decides which
agent is used. When using `copier copy`, it is created with the selected agent
already set. Other variables in `.env` are passed to the container (e.g. API
keys). The following variables are used by the `Makefile`:

| Variable         | Default  | Description                    |
| ---------------- | -------- | ------------------------------ |
| `AGENT`          | `pi`     | The agent to use.              |
| `WORKSPACE_PATH` | `./work` | Local path mounted as `/work`. |

Local paths (e.g. skills or config files) can be mounted into the containers
using a `volumes.yaml` file, which is merged with `compose.yaml` if it exists.
Since only the service for the selected `AGENT` is started, the sections for
several agents can be combined in this one file.

When running `copier copy`, `volumes.yaml.jinja` is rendered as `volumes.yaml`
into the new project, with the section for the selected agent (or the sections
of all agents for `all`). The agent specific config files (`models.json`,
`opencode.json`, `config.toml`, `catalog.toml`) are rendered from the `.jinja`
files in the root of this repository, but only for the agent which uses them.

Rules which should always be used go into `AGENTS.md`. It is copied for
every agent and mounted as the agent's global instruction file.

Skills are not mounted by default. To use local skills, add a mount for the
`skills` directory (its content is ignored by git) to `volumes.yaml`, e.g. for
Pi `/home/agent/.pi/agent/skills`.

The agent specific config files all use the same local models, served by
an MLX server on the host at port 4040 (start it with `make mlx`):
`mlx-community/gemma-4-E4B-it-qat-4bit` (the default) and
`mlx-community/gemma-4-E2B-it-qat-4bit`. The API keys are dummy values, since
the MLX server does not check them.

Mounting local paths and configuring local models differs by agent:

### Pi

```yaml
# volumes.yaml
services:
  pi:
    volumes:
    - ./AGENTS.md:/home/agent/.pi/agent/AGENTS.md
    - ./models.json:/home/agent/.pi/agent/models.json
```

The rendered `models.json`:

```json
{
  "providers": {
    "mlx": {
      "baseUrl": "http://host.docker.internal:4040/v1",
      "api": "openai-completions",
      "apiKey": "mlx",
      "compat": {
        "supportsDeveloperRole": false,
        "supportsReasoningEffort": false
      },
      "models": [
        { "id": "mlx-community/gemma-4-E4B-it-qat-4bit" },
        { "id": "mlx-community/gemma-4-E2B-it-qat-4bit" }
      ]
    }
  }
}
```

### OpenCode

```yaml
# volumes.yaml
services:
  opencode:
    volumes:
    - ./AGENTS.md:/home/agent/.config/opencode/AGENTS.md
    - ./opencode.json:/home/agent/.config/opencode/opencode.json
```

The rendered `opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "mlx": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "MLX",
      "options": {
        "baseURL": "http://host.docker.internal:4040/v1",
        "apiKey": "mlx"
      },
      "models": {
        "mlx-community/gemma-4-E4B-it-qat-4bit": {
          "name": "Gemma 4 E4B"
        },
        "mlx-community/gemma-4-E2B-it-qat-4bit": {
          "name": "Gemma 4 E2B"
        }
      }
    }
  },
  "model": "mlx/mlx-community/gemma-4-E4B-it-qat-4bit"
}
```

### Codewhale

```yaml
# volumes.yaml
services:
  codewhale:
    volumes:
    - ./AGENTS.md:/home/agent/.codewhale/AGENTS.md
    - ./config.toml:/home/agent/.codewhale/config.toml
```

The rendered `config.toml`:

```toml
provider = "mlx"

[providers.mlx]
kind = "openai-compatible"
base_url = "http://host.docker.internal:4040/v1"
api_key = "mlx"
model = "mlx-community/gemma-4-E4B-it-qat-4bit"
```

Codewhale refuses plain `http://` base URLs which are not on `localhost`.
Therefore, `CODEWHALE_ALLOW_INSECURE_HTTP=1` is set in the `Dockerfile`, so
that `http://host.docker.internal` can be used.

### Claude Code

```yaml
# volumes.yaml
services:
  claude:
    volumes:
    - ./AGENTS.md:/home/agent/.claude/CLAUDE.md
```

### Codex

```yaml
# volumes.yaml
services:
  codex:
    volumes:
    - ./AGENTS.md:/home/agent/.codex/AGENTS.md
```

### Tau

```yaml
# volumes.yaml
services:
  tau:
    volumes:
    - ./AGENTS.md:/home/agent/.tau/AGENTS.md
    - ./catalog.toml:/home/agent/.tau/catalog.toml
```

The rendered `catalog.toml`:

```toml
schema_version = 1

[[providers]]
name = "mlx"
display_name = "MLX"
kind = "openai-compatible"
base_url = "http://host.docker.internal:4040/v1"
api_key_env = "TAU_API_KEY"
credential_name = "mlx"
models = [
    "mlx-community/gemma-4-E4B-it-qat-4bit",
    "mlx-community/gemma-4-E2B-it-qat-4bit",
]
default_model = "mlx-community/gemma-4-E4B-it-qat-4bit"
docs_url = "https://github.com/ml-explore/mlx-lm"
thinking_levels = [
    "low",
    "medium",
    "high",
]
```

Tau reads the key from `TAU_API_KEY`. When using `copier copy`, `.env` already
contains `TAU_API_KEY=tau`; otherwise add it there.
