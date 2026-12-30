# BashSupport Pro
**This is the public issue tracker of [BashSupport Pro](https://www.bashsupport.com/), the plugin for Bash, Zsh and POSIX shell scripts in JetBrains IDEs.**

[Install from JetBrains Marketplace](https://plugins.jetbrains.com/plugin/13841) · [What's new in 6.0](https://www.bashsupport.com/news/bashsupport-pro-6.0/) · [Changelog](https://www.bashsupport.com/manual/changes/)

- **English**: [Manual](https://www.bashsupport.com/manual/) · [Quick start](https://www.bashsupport.com/manual/quick-start/) · [Features](https://www.bashsupport.com/features/) · [Free licenses](https://www.bashsupport.com/pricing/#open-source-and-academia)
- **Deutsch**: [Handbuch](https://www.bashsupport.com/de/manual/) · [Schnellstart](https://www.bashsupport.com/de/manual/quick-start/) · [Funktionen](https://www.bashsupport.com/de/funktionen/) · [Kostenlose Lizenzen](https://www.bashsupport.com/de/preise/#open-source-and-academia)
- **简体中文**: [帮助手册](https://www.bashsupport.com/zh-cn/manual/) · [快速入门](https://www.bashsupport.com/zh-cn/manual/quick-start/) · [功能特性](https://www.bashsupport.com/zh-cn/features/) · [免费许可证](https://www.bashsupport.com/zh-cn/pricing/#open-source-and-academia)
- **日本語**: [マニュアル](https://www.bashsupport.com/ja/manual/) · [クイックスタート](https://www.bashsupport.com/ja/manual/quick-start/) · [機能](https://www.bashsupport.com/ja/features/) · [無料ライセンス](https://www.bashsupport.com/ja/pricing/#open-source-and-academia)
- **한국어**: [매뉴얼](https://www.bashsupport.com/ko/manual/) · [빠른 시작](https://www.bashsupport.com/ko/manual/quick-start/) · [기능](https://www.bashsupport.com/ko/features/) · [무료 라이선스](https://www.bashsupport.com/ko/pricing/#open-source-and-academia)

## Get Help

- **Report a bug or request a feature**: [create an issue](https://github.com/BashSupport-Pro/bashsupport-pro/issues)
- **Ask a question or discuss an idea**: [GitHub Discussions](https://github.com/BashSupport-Pro/bashsupport-pro/discussions)
- **Licenses, invoices or private data**: [mail@bashsupport.com](mailto:mail@bashsupport.com)

When you report a bug, please include:

- the versions of your IDE ("Help > About") and of BashSupport Pro ("Settings > Plugins")
- your operating system and the version of your shell, e.g. Bash 5.2 in Ubuntu with WSL 2 on Windows 11
- the steps and, if possible, a small script to reproduce the problem

Issues are public. Please remove confidential data such as usernames, paths and project data.
Send log files by email instead of attaching them to an issue.

## Features

- **Debugger**: Debug Bash, Zsh and POSIX scripts on macOS, Linux and Windows ([manual](https://www.bashsupport.com/manual/debugger/)).
- **AI agents**: Agents like Claude Code, Codex and Junie can use BashSupport Pro with the MCP server of your IDE ([manual](https://www.bashsupport.com/manual/ai-agents/)).
- **bats-core test runner**: Run tests with the bundled bats-core and jump from a failed test to its source line ([manual](https://www.bashsupport.com/manual/bats-core/)).
- **Run configurations**: Run script files, snippets and the shell code blocks of Markdown files ([manual](https://www.bashsupport.com/manual/run/)).
- **Remote development**: Edit, run and debug scripts in WSL, in Docker and Dev Containers and on remote hosts ([manual](https://www.bashsupport.com/manual/remote-development/)).
- **Navigation and refactorings**: Go to Declaration, Find Usages and [Rename](https://www.bashsupport.com/manual/refactoring/rename/) follow sourced files ([manual](https://www.bashsupport.com/manual/navigation/)).
- **Code completion**: Completes functions and variables which are valid at the current position, and commands with their subcommands and options ([manual](https://www.bashsupport.com/manual/editor/code-completion/)).
- **Quick documentation**: Shows the documentation of your functions and variables, builtins, operators and commands, with the bundled [tldr pages](https://tldr.sh/) ([manual](https://www.bashsupport.com/manual/editor/documentation/)).
- **ShellCheck**: [ShellCheck](https://github.com/koalaman/shellcheck) is bundled, and many of its messages have a quick fix ([manual](https://www.bashsupport.com/manual/editor/shellcheck/)).
- **Formatter**: Format Bash and Zsh scripts with the native formatter or the bundled [shfmt](https://github.com/mvdan/sh) ([manual](https://www.bashsupport.com/manual/editor/formatter/)).
- **Inspections and intentions**: Find and fix problems such as unresolved references, unused variables and duplicate functions ([manual](https://www.bashsupport.com/manual/inspections/)).
- **Google Shell Style Guide**: Inspections, quick fixes and a formatter preset help you follow the [style guide](https://google.github.io/styleguide/shellguide.html) ([manual](https://www.bashsupport.com/manual/google-style-guide/)).
- **Zsh**: Editor support, formatter and debugger for Zsh ([manual](https://www.bashsupport.com/manual/zsh/)).
- **Shell code in other files**: Supports scripts in GitHub Actions, GitLab CI, Forgejo and Gitea files, Makefiles and Dockerfiles ([manual](https://www.bashsupport.com/manual/installation/system-requirements/#optional-requirements)).

See [all features](https://www.bashsupport.com/features/).

## Requirements

BashSupport Pro 6.x needs a JetBrains IDE, version 2026.1 or later.
[Older versions of BashSupport Pro](https://www.bashsupport.com/manual/installation/system-requirements/) are available for older IDEs.

The plugin is available in English, Simplified Chinese, Japanese and Korean, and uses the language of your IDE.
