<p align="center"><img src="https://raw.githubusercontent.com/mockarty/mockarty-cli/main/logo.svg" width="200" alt="Mockarty CLI"></p>

# Installation

This guide covers all methods for installing Mockarty CLI, configuring it for first use, and keeping it up to date.

---

## Table of Contents

- [Quick Install (curl)](#quick-install-curl)
- [Homebrew](#homebrew)
- [Go Install](#go-install)
- [Docker](#docker)
- [Manual Binary Download](#manual-binary-download)
- [Verify Installation](#verify-installation)
- [Shell Completions](#shell-completions)
- [First Configuration](#first-configuration)
- [Updating](#updating)
- [Uninstalling](#uninstalling)

---

## Quick Install (curl)

The recommended way to install on macOS and Linux:

```bash
curl -sSL https://mockarty.ru/install.sh | sh
```

**What the installer does:**

1. Detects your OS (`darwin` / `linux`) and architecture (`amd64` / `arm64`)
2. Downloads the latest release binary from GitHub Releases
3. Verifies the SHA256 checksum
4. Places the binary in `/usr/local/bin/mockarty-cli` (or `~/.local/bin/mockarty-cli` if no root access)
5. Makes it executable (`chmod +x`)
6. Prints the installed version

**Custom install directory:**

```bash
curl -sSL https://mockarty.ru/install.sh | INSTALL_DIR=~/bin sh
```

**Install a specific version:**

```bash
curl -sSL https://mockarty.ru/install.sh | VERSION=1.2.0 sh
```

---

## Homebrew

```bash
brew install mockarty/tap/mockarty-cli
```

This installs from the official Mockarty Homebrew tap. Updates are available via:

```bash
brew upgrade mockarty-cli
```

---

## Go Install

Requires Go 1.21 or later:

```bash
go install github.com/mockarty/mockarty-cli@latest
```

The binary will be placed in your `$GOPATH/bin` directory (usually `~/go/bin`). Make sure this directory is in your `PATH`.

**Install a specific version:**

```bash
go install github.com/mockarty/mockarty-cli@v1.2.0
```

---

## Docker

Run any Mockarty CLI command via Docker:

```bash
docker run --rm mockarty/cli version
```

**Mount local files** (mocks, collections, specs):

```bash
# Serve mocks from local directory
docker run --rm -v $(pwd)/mocks:/data -p 8080:8080 mockarty/cli serve -f /data --port 8080

# Run test collections
docker run --rm -v $(pwd)/tests:/data mockarty/cli run -f /data/collection.json

# Fuzz with an OpenAPI spec
docker run --rm -v $(pwd):/data mockarty/cli fuzz --target http://host.docker.internal:3000 --spec /data/openapi.yaml
```

**With network access to host services:**

```bash
docker run --rm --network host mockarty/cli health --server http://localhost:5770
```

**Docker Compose service example:**

```yaml
services:
  mockarty:
    image: mockarty/cli
    command: serve -f /mocks --port 8080
    volumes:
      - ./mocks:/mocks:ro
    ports:
      - "8080:8080"
```

---

## Manual Binary Download

Download the appropriate binary for your platform from [GitHub Releases](https://github.com/mockarty/mockarty-cli/releases).

### Platform Matrix

| OS | Architecture | Binary |
|----|-------------|--------|
| macOS | Intel (x86_64) | `mockarty-cli-darwin-amd64` |
| macOS | Apple Silicon (M1/M2/M3) | `mockarty-cli-darwin-arm64` |
| Linux | x86_64 | `mockarty-cli-linux-amd64` |
| Linux | ARM64 | `mockarty-cli-linux-arm64` |
| Windows | x86_64 | `mockarty-cli-windows-amd64.exe` |

**Example (Linux x86_64):**

```bash
# Download
curl -L -o mockarty-cli https://github.com/mockarty/mockarty-cli/releases/latest/download/mockarty-cli-linux-amd64

# Make executable
chmod +x mockarty-cli

# Move to PATH
sudo mv mockarty-cli /usr/local/bin/

# Verify
mockarty-cli version
```

**Example (macOS Apple Silicon):**

```bash
curl -L -o mockarty-cli https://github.com/mockarty/mockarty-cli/releases/latest/download/mockarty-cli-darwin-arm64
chmod +x mockarty-cli
sudo mv mockarty-cli /usr/local/bin/
mockarty-cli version
```

---

## Verify Installation

After installing, verify that the CLI is working:

```bash
mockarty-cli version
```

Expected output:

```
Mockarty CLI v1.x.x
```

Check the full help:

```bash
mockarty-cli --help
```

---

## Shell Completions

Mockarty CLI supports autocompletion for bash, zsh, fish, and PowerShell.

### Bash

```bash
# Add to current session
source <(mockarty-cli completion bash)

# Persist across sessions
mockarty-cli completion bash >> ~/.bashrc

# Or for macOS with bash-completion
mockarty-cli completion bash > $(brew --prefix)/etc/bash_completion.d/mockarty-cli
```

### Zsh

```bash
# Add to current session
source <(mockarty-cli completion zsh)

# Persist across sessions
mockarty-cli completion zsh > "${fpath[1]}/_mockarty-cli"

# Or add to .zshrc
echo 'source <(mockarty-cli completion zsh)' >> ~/.zshrc
```

### Fish

```bash
mockarty-cli completion fish > ~/.config/fish/completions/mockarty-cli.fish
```

### PowerShell

```powershell
mockarty-cli completion powershell | Out-String | Invoke-Expression

# Persist across sessions
mockarty-cli completion powershell >> $PROFILE
```

---

## First Configuration

After installation, connect the CLI to your Mockarty server:

### Interactive Setup

```bash
mockarty-cli config
```

This launches an interactive wizard that asks for:
- Server URL (e.g., `http://localhost:5770`)
- API token (optional, for authenticated access)
- Default namespace

### Manual Setup

```bash
# Set server connection
mockarty-cli config set --server http://localhost:5770 --token mk_your_token_here

# Verify connectivity
mockarty-cli health
```

### Login to a Server

```bash
mockarty-cli login --server http://localhost:5770
# Enter credentials when prompted
```

### Multiple Contexts

You can configure multiple server connections and switch between them:

```bash
# Add contexts
mockarty-cli config set --name staging --server http://staging.example.com --token mk_staging_token
mockarty-cli config set --name local --server http://localhost:5770

# Switch context
mockarty-cli config use local

# List contexts
mockarty-cli config list
```

### Standalone Mode

The CLI works without a server for many features:

```bash
# Mock server from local files (no server needed)
mockarty-cli serve -f mocks/ --port 8080

# Run test collections (no server needed)
mockarty-cli run -f collection.json

# Generate mocks from spec (no server needed)
mockarty-cli generate openapi spec.yaml -o mocks/
```

---

## Updating

### Self-Update

```bash
mockarty-cli update
```

This checks for the latest version and downloads it automatically.

### Check for Updates

```bash
mockarty-cli update --check
```

### Homebrew

```bash
brew upgrade mockarty-cli
```

### Go

```bash
go install github.com/mockarty/mockarty-cli@latest
```

---

## Uninstalling

### curl / Manual Install

```bash
sudo rm /usr/local/bin/mockarty-cli
```

Remove configuration files:

```bash
rm -rf ~/.mockarty
```

### Homebrew

```bash
brew uninstall mockarty-cli
```

### Go

```bash
rm $(which mockarty-cli)
```

### Configuration Cleanup

Mockarty stores configuration in `~/.mockarty/`. Remove this directory to clean up all settings, cached credentials, and contexts:

```bash
rm -rf ~/.mockarty
```

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `MOCKARTY_SERVER` | Default server URL |
| `MOCKARTY_TOKEN` | API token for authentication |
| `MOCKARTY_LICENSE_KEY` | PRO license key |
| `MOCKARTY_NAMESPACE` | Default namespace |
| `MOCKARTY_CONFIG_DIR` | Custom config directory (default: `~/.mockarty`) |
| `NO_COLOR` | Disable colored output |

---

## Troubleshooting

**"command not found: mockarty-cli"**

Ensure the binary is in your `PATH`:

```bash
echo $PATH
which mockarty-cli
```

If installed to `~/.local/bin`, add to your shell profile:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

**Permission denied**

```bash
chmod +x /usr/local/bin/mockarty-cli
```

**macOS Gatekeeper warning**

If macOS blocks the binary, remove the quarantine flag:

```bash
xattr -d com.apple.quarantine /usr/local/bin/mockarty-cli
```

---

<p align="center"><sub>&copy; 2026 Mockarty. All rights reserved.</sub></p>
