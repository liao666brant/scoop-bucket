# scoop-bucket

Personal Scoop bucket for installing and auto-updating Windows CLI tools that are not yet available in official Scoop buckets.

[中文文档](README.zh-CN.md)

## Add this bucket

```powershell
scoop bucket add liao666brant https://github.com/liao666brant/scoop-bucket
```

## Install packages

| Package | Version | Description | Source |
|---|---|---|---|
| browserskill | [View manifest](bucket/browserskill.json) | Connect shell-capable AI agents to a real, logged-in Chromium browser. | [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill) |
| fastsh | [View manifest](bucket/fastsh.json) | Windows command runner and MCP server for AI coding agents. | [QwinkleTee/fastsh](https://github.com/QwinkleTee/fastsh) |
| luvus | [View manifest](bucket/luvus.json) | Mission control for your AI agents. | [RizRiyz/luvus](https://github.com/RizRiyz/luvus) |
| nub | [View manifest](bucket/nub.json) | The fast all-in-one Node.js toolkit. | [nubjs/nub](https://github.com/nubjs/nub) |

### browserskill

```powershell
scoop install browserskill
```

`browserskill` connects shell-capable AI agents such as Codex, Claude Code, and Cursor to a logged-in Chrome or Edge browser. The Scoop package installs the `bsk` CLI; install the [BrowserSkill extension](https://chromewebstore.google.com/detail/hhcmgoofomhgciiibhipgmgkgnoenaoi) separately.

After installation:

```powershell
bsk install-skill
bsk status
```

### fastsh

```powershell
scoop install fastsh
```

Scoop installs the CLI for x64 or ARM64. To preview MCP configuration changes for detected clients, run `fastsh install --dry-run`. Run `fastsh install` to apply them.

### nub

```powershell
scoop install nub
```

`nub` is a fast all-in-one Node.js toolkit (runtime, package manager, script runner, and version manager). Homepage: [nubjs.com](https://nubjs.com). Source: [nubjs/nub](https://github.com/nubjs/nub).

### luvus

```powershell
scoop install luvus
```

`luvus` is a terminal workspace for AI coding agents, managing sessions, workspaces, tabs, panes, and agents from one TUI. Source: [RizRiyz/luvus](https://github.com/RizRiyz/luvus).

## Auto update

This bucket uses GitHub Actions to run Scoop `checkver.ps1 -Update` every day.

You can also trigger it manually from:

`Actions` → `Update Scoop manifests` → `Run workflow`
