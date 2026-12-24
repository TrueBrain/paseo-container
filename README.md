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
- **Common dev tools** on Ubuntu 26.04, with `apt-install` for anything else.
- **Docker for agents** through a separate rootless daemon, without access to the Docker of your server.
- **No root for agents**: `agy` can use its sandbox (and so Auto mode), and `sudo` is not available.

## What's included

| Tool | Installed | Updated |
|---|---|---|
| Claude Code, Antigravity CLI, Paseo | In your home folder | On every start, or with `update` |
| Playwright browsers (Chromium, Firefox) | In your home folder | On every start, or with `update` |
| Node.js (LTS), Go, Rust, uv, GitHub CLI | In the image | Weekly image rebuild |
| git, ripgrep, fd, jq, build-essential, Python 3, perf, Docker CLI, Xvfb, xdotool, … | In the image | Weekly image rebuild |

## Quick start

1. Copy [`compose.yaml`](compose.yaml) and [`seccomp.json`](seccomp.json) to your server.
   Keep them out of the `home` and `workspace` folders, so agents can't change them.
2. Create a `.env` file next to it:
   ```
   GITHUB_USERNAME=your-github-username
   PASEO_PASSWORD=a-long-random-password
   ```
3. Set `PUID` / `PGID` of both services in `compose.yaml` to the user and group that own your `home` and `workspace` folders on the host (`id` shows yours).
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
| `DOCKER_HOST` | | Where the `docker` command finds its daemon. `compose.yaml` points it to the `docker` service. |
| `DO_NOT_TRACK` | `1` | Asks tools that support it not to send telemetry. Set to `0` to undo. Claude Code itself is exempt, as this would turn off [some of its features](https://code.claude.com/docs/en/env-vars#features-that-need-feature-flag-fetching). To opt out there too, set `DISABLE_TELEMETRY` to `1` under `env` in `~/.claude/settings.json`. |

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

### Installing packages

```
apt-install <package>...
```

This installs packages from the Ubuntu and GitHub CLI repositories. It takes package names only: no options, no local `.deb` files.
Installed packages are gone when the container is recreated.

For anything else that needs root, use `docker exec -it <container> bash` on the server.

### Docker

The `docker` command talks to the `docker` service in `compose.yaml`, which runs a rootless Docker daemon.
Containers started there run as your own user, not as root on your server.

- Bind mounts only work for folders that the `docker` service has too, at the same path. By default that is `/workspace`.
  Paseo worktrees are in `/workspace/.worktrees` for that reason.
  If your `~/.paseo/config.json` is from an older version, archive your worktrees, set `worktrees.root` in it to that folder, and restart Paseo.
  Paseo doesn't manage worktrees outside its current root.
  Don't mount anything from your home folder there. Agents could replace it with a symlink to another folder on your server.
- Published ports are on `localhost` in the Paseo container.

The `docker` service uses the network of the `paseo` service. If you restart only `paseo` with plain `docker restart`, restart `docker` too.

To run without Docker, remove the `docker` service, `DOCKER_HOST` and the `docker-sock` mount.

### perf

`perf` can profile your own processes, if `kernel.perf_event_paranoid` on your server is 2 or lower.

## Security

Root in the Paseo container is the same user as root on your server, so agents must not become root.

- `no-new-privileges` makes sure of that. **Never remove it while keeping the other `security_opt` lines**: together with root, those allow taking over your server.
- `agy` runs commands in a sandbox made with Linux namespaces. Docker blocks those by default; `seccomp.json`, `apparmor=unconfined` and `systempaths=unconfined` allow them.
- The `docker` service needs looser settings than the Paseo container, but its daemon and containers run as your own user.
- Both services expose more of your server's kernel than Docker does by default. Keep that kernel up to date.

Ubuntu 23.10 and later also block these namespaces on the host. There, set `kernel.apparmor_restrict_unprivileged_userns=0` with `sysctl`.

`seccomp.json` is [Docker's default profile](https://github.com/moby/profiles/blob/main/seccomp/default.json) with one rule added. To update it:

```
curl -fsSL https://raw.githubusercontent.com/moby/profiles/main/seccomp/default.json \
  | jq '.syscalls += [{"names":["clone","unshare","mount","umount2","pivot_root","mount_setattr","sethostname","perf_event_open"],"action":"SCMP_ACT_ALLOW"}]' \
  > seccomp.json
```

## How it works

On every start, the container:

1. Creates your user with `PUID` / `PGID`.
2. Restores the SSH host keys from your home folder, or creates and saves them on the first start.
3. Fetches your SSH keys from GitHub, and starts the SSH server and the `apt-install` helper.
4. Switches from root to your user.
5. Copies default dotfiles into your home folder, skipping any that already exist.
6. Sets your git name and email from your GitHub profile, if they aren't set yet.
7. Installs or updates Claude Code, Antigravity CLI, Paseo and the Playwright browsers.
8. Registers the Playwright MCP with Claude Code and Antigravity CLI, if it isn't registered yet.
9. Starts Paseo, restarting it whenever it stops.

## License

[MIT](LICENSE)
