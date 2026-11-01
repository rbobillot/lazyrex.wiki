> Generated from [docs/index.md](https://github.com/rbobillot/lazyrex/blob/e86fd2b54d856a344bd84e74b50a2f013c0825db/docs/index.md) at `e86fd2b54d85`: edit the source in the repository, not this wiki.

# lazyrex documentation

> **lazyrex is a terminal UI for the Rex multiplexer, in the style of lazygit and lazydocker.** It shows the sessions, windows, blocks and clients of the local Rex server, of native hosts and of Rex servers over SSH, runs every command through one safety policy, and logs each one. Start with Getting started, then pick the page you need.

## The map

```mermaid
flowchart LR
    start(["👋 New here"]) --> gs["Getting started"]
    gs --> keys["Keys"]
    gs --> actions["Actions"]
    gs --> targets["Targets"]
    targets --> ssh["SSH targets"]
    keys --> config["Configuration"]
    targets --> config
    actions --> safety["🛡️ Safety"]
    ssh --> trouble["Troubleshooting"]
    targets --> trouble
    contrib(["🛠️ Contributor"]) --> arch["Architecture"]
    arch --> dev["Development"]
```

## Pick your page

| If you want to... | Read |
|---|---|
| Install lazyrex, run it, and learn the screen | [Getting started](https://github.com/rbobillot/lazyrex/wiki/getting-started) |
| Reach another Rex server: a native host, `--server`, `--ssh` | [Targets](https://github.com/rbobillot/lazyrex/wiki/targets) |
| Reach Rex on another machine through `ssh` | [SSH targets](https://github.com/rbobillot/lazyrex/wiki/ssh) |
| Look up a key, or bind your own | [Keys](https://github.com/rbobillot/lazyrex/wiki/keys) |
| Run server and client actions, resize panes, use the `:` palette | [Actions](https://github.com/rbobillot/lazyrex/wiki/actions) |
| Know what lazyrex refuses, asks about and hides | [Safety](https://github.com/rbobillot/lazyrex/wiki/safety) |
| Change timeouts, refresh intervals, capture size or targets | [Configuration](https://github.com/rbobillot/lazyrex/wiki/configuration) |
| Understand a status, an error or an exit code | [Troubleshooting](https://github.com/rbobillot/lazyrex/wiki/troubleshooting) |
| See how the code is laid out | [Architecture](https://github.com/rbobillot/lazyrex/wiki/architecture) |
| Build, test and contribute | [Development](https://github.com/rbobillot/lazyrex/wiki/development) |

## Where things live

| What | Where |
|---|---|
| The project overview | [README](https://github.com/rbobillot/lazyrex/blob/main/README.md) |
| A commented config file with every default | [config.example.yml](https://github.com/rbobillot/lazyrex/blob/main/config.example.yml) |
| Rules for coding agents | [AGENTS.md](https://github.com/rbobillot/lazyrex/blob/main/AGENTS.md) |
| The license | [Apache-2.0](https://github.com/rbobillot/lazyrex/blob/main/LICENSE) |

These pages are plain Markdown under `docs/` with relative links, mirrored to the [wiki](https://github.com/rbobillot/lazyrex/wiki) by CI: to change one, edit its source there, never the wiki.
