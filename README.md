# paseo-container

A ready-to-use development container for [Paseo](https://paseo.sh), [Claude Code](https://claude.com/claude-code) and the [Antigravity CLI](https://antigravity.google/docs/cli/install) (`agy`).

Run it on a server, open Paseo in your browser or app, and let agents work in your projects.
Your home folder and workspace live on the host, so nothing is lost when the container is recreated.

## Features

- **Always up to date**: Claude Code, Antigravity CLI and Paseo update on every start, or on demand with `update`.
- **No permission hassle**: everything that updates lives in your home folder, owned by your user.
- **SSH access** using the public keys of your GitHub account.
- **Browser automation** for agents through the [Playwright MCP](https://github.com/microsoft/playwright-mcp), with headless Chromium and Firefox.
- **Self-repairing startup**: every start fills in whatever is missing, without touching what is already there.
- **Common dev tools** on Ubuntu 24.04, with passwordless `sudo` for anything else.

## What's included

| Tool | Installed | Updated |
|---|---|---|
| Claude Code, Antigravity CLI, Paseo | In your home folder | On every start, or with `update` |
| Playwright browsers (Chromium, Firefox) | In your home folder | On every start, or with `update` |
| Node.js (LTS), Go, Rust, uv, GitHub CLI | In the image | Weekly image rebuild |
| git, ripgrep, fd, jq, build-essential, Python 3, Xvfb, xdotool, … | In the image | Weekly image rebuild |

## Quick start

1. Copy [`compose.yaml`](compose.yaml) to your server.
2. Create a `.env` file next to it:
   ```
   GITHUB_USERNAME=your-github-username
   PASEO_PASSWORD=a-long-random-password
   ```
3. Set `PUID` / `PGID` in `compose.yaml` to the user and group that own your `home` and `workspace` folders on the host (`id` shows yours).
4. Start it:
   ```
   docker compose up -d
   ```
   > **Note:** the container must start as root. Don't set a user. See [How it works](#how-it-works).
5. Open `http://<server>:6767` and log in with your password.

## Configuration

| Variable | Default | Description |
|---|---|---|
| `GITHUB_USERNAME` | (required) | Your GitHub username. Sets your user name (lowercase), your SSH keys and your default git identity. |
| `PASEO_PASSWORD` | (required) | Password for the Paseo web interface and apps. |
| `PASEO_HOSTNAMES` | | Extra hostnames Paseo accepts, comma-separated. Needed when you reach it by DNS name instead of IP. |
| `PUID` | `1000` | User ID of your user inside the container. |
| `PGID` | `1000` | Group ID of your user inside the container. |

| Mount | Description |
|---|---|
| `/home` | Holds your home folder, `/home/<username>`. Claude Code, Antigravity CLI, Paseo and all settings live here. |
| `/workspace` | Your projects. |

| Port | Description |
|---|---|
| `6767` | Paseo web interface and app connections. |
| `22` | SSH. Map it to something like `2222` on the host. |

Give the container a larger `/dev/shm` (`shm_size: 1gb`), or headless Chromium may crash on bigger pages.

## First start

The first start takes a few minutes while Claude Code, Antigravity CLI, Paseo and the Playwright browsers download.
After that, starts are quick.

1. **Log in to Claude.** SSH in and run `claude`.
2. **Log in to Antigravity** (optional): `agy login --no-browser`, then open the printed URL and paste the code back.
3. **Log in to GitHub** (optional): `gh auth login`, then `gh auth setup-git`.

All logins are stored in your home folder, so you do this once.

## Usage

### SSH

```
ssh -p 2222 <username>@<server>
```

Your keys are fetched from `https://github.com/<username>.keys` on every start.
Add or remove a key on GitHub and restart the container to apply it.
Keys in your own `~/.ssh/authorized_keys` also work.

### Connecting the Paseo app

In the app, go to Settings → Add host → Direct connection. Enter your server and port `6767`, and your password.

To connect from outside your network without opening the port, use the relay. SSH in and run:

```
paseo daemon pair --relay
```

Scan the QR code with the app. Relay traffic is end-to-end encrypted.

### Updating

```
update
```

This updates Claude Code, Antigravity CLI, Paseo and the Playwright browsers, then restarts Paseo.
If you run it from a terminal inside Paseo, that terminal closes during the restart.

Everything else comes with the image, which is rebuilt weekly. Pull the new image to update.

### Browser automation

Paseo's own browser tools need a connected browser host, so they don't work in this container.
Instead, agents get the Playwright MCP, which runs headless Chromium inside the container.
This works from any client, including mobile, and can reach dev servers on `localhost`.

## How it works

On every start, the container:

1. Creates your user with `PUID` / `PGID`.
2. Restores the SSH host keys from your home folder, or creates and saves them on the first start.
3. Fetches your SSH keys from GitHub and starts the SSH server.
4. Switches from root to your user.
5. Copies default dotfiles into your home folder, skipping any that already exist.
6. Sets your git name and email from your GitHub profile, if they aren't set yet.
7. Installs or updates Claude Code, Antigravity CLI, Paseo and the Playwright browsers.
8. Registers the Playwright MCP with Claude Code and Antigravity CLI, if it isn't registered yet.
9. Starts Paseo, restarting it whenever it stops.

## License

[MIT](LICENSE)
