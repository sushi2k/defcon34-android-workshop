# 01 — Tools Setup

Install the tooling below ideally **before** the workshop. This file links to the official setup instructions only — follow each project's own docs for your OS.

## Platform Support

| Tool                     | Linux | macOS | Windows | Notes                                          |
|--------------------------|:-----:|:-----:|:-------:|------------------------------------------------|
| jadx                     |  ✅   |  ✅   |   ✅    | Needs Java 11+ (64-bit)                         |
| APKLeaks                 |  ✅   |  ✅   |  ⚠️    | Python 3; uses jadx. Native Windows is flaky (jadx PATH, temp-dir perms) — use WSL2 or Docker |

## Download & Setup Links

### jadx (decompiler)

Installation instructions for macOS/Linux: https://github.com/skylot/jadx#download

Download files for Windows:

- [jadx-gui-1.5.6-with-jre-win.zip](https://github.com/skylot/jadx/releases/download/v1.5.6/jadx-gui-1.5.6-with-jre-win.zip)  - jadx-gui with bundled JRE

Release site: https://github.com/skylot/jadx/releases/tag/v1.5.6

### APKLeaks (secret/endpoint discovery)

- Repository and install instructions: https://github.com/dwisiswant0/apkleaks#installation
