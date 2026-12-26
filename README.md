<div align="center">

# whynotopen-tools

### Official tool registry for [whynotopen.com](https://whynotopen.com)

[![Website](https://img.shields.io/badge/catalog-whynotopen.com-b5f23d?style=flat-square&logo=cloudflarepages&logoColor=black)](https://whynotopen.com)
[![Platform](https://img.shields.io/badge/platform-whynotopen.com-18181b?style=flat-square&logo=github)](https://github.com/TRUCE-and-PEACE/whynotopen)
[![Zero Sudo](https://img.shields.io/badge/sudo-never%20required-2f7d14?style=flat-square)](#)

</div>

<br/>

```text
  +-----------------+     +------------------+     +------------------+
  |  Open PR with   | --> |  Auto-Validate   | --> | Maintainer Merge |
  |  <tool-slug>/   |     |  (Zero-Sudo CI)  |     |  (No Auto-Merge) |
  +-----------------+     +------------------+     +--------+---------+
                                                            |
                                                            v
                                                   +------------------+
                                                   |     Live on      |
                                                   |  whynotopen.com  |
                                                   +------------------+
```

---

> [!TIP]
> **Free One-Line Installer for Your CLI Tool:** Built a developer tool and don't want to buy a domain or maintain hosting? Add 1 folder here and share `curl -sSL whynotopen.com/<your-tool> | sh` and `irm whynotopen.com/<your-tool> | iex` for free.

---

## Install Any Tool

```sh
# macOS / Linux (sh, bash, zsh)
curl -sSL whynotopen.com/<tool> | sh

# Windows PowerShell
irm whynotopen.com/<tool> | iex
```

---

## Add Your Tool in 60 Seconds

Every tool lives in **one folder** at the root of this repository:

```text
<tool-slug>/
├── README.md       # YAML frontmatter (title, homepage, tagline, version, tags, npm/pip/uv/cargo/go/brew) + cheat sheet
├── releases.conf   # github_sources = owner/repo, tag_prefix = v
├── install.sh      # POSIX installer (overrides pkg_install / pkg_post_install)
└── install.ps1     # Windows PowerShell installer (overrides Pkg-Install / Pkg-PostInstall)
```

### Steps

1. Fork this repository and copy `_example/` into `<tool-slug>/`.
2. Fill in `README.md`, `releases.conf`, `install.sh`, and `install.ps1`.
3. Open a Pull Request against `main`.
4. CI automatically validates your folder structure, metadata, and zero-`sudo` rules.
5. Once reviewed and merged by a maintainer, `https://whynotopen.com/<tool-slug>` and the one-line installers go live in ~30 seconds.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for the full checklist and rules.
