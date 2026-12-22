# Environment

- You run in a container without `sudo`. Install Ubuntu packages with `apt-install <name>...`; that is fine to do.
- `docker` talks to a separate rootless daemon. It can only bind-mount paths under `/workspace`, which includes Paseo worktrees. Published ports are on `localhost`.
- `perf` can profile your own processes in user space, not the kernel or the whole system.
- To use a browser, use the `playwright` MCP tools. Paseo's `browser_*` tools are not available here.
