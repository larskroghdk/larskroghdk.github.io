---
title: "Introducing development-templates: Tested Starting Points for Scripts, Packages and Infrastructure"
description: "A collection of copy-and-adapt templates for PowerShell, cmd, Bash, POSIX sh, Python, .NET, Terraform, Packer and cloud-init, each with its own tests and validated in CI."
date: 2026-12-03
draft: false
tags: ["templates", "powershell", "python", "terraform", "packer", "github-actions", "devops"]
categories: ["Developer Tooling"]
keywords: ["development-templates", "powershell script template", "powershell module template", "terraform azure module template", "packer azure template", "reusable powershell validation workflow"]
---

[development-templates](https://github.com/larskroghdk/development-templates)
v0.0.1 is released: a set of templates for scripts, packages and
infrastructure. PowerShell, cmd, Bash, POSIX `sh`, Python, .NET, Terraform,
Packer and cloud-init. Each one is small, comes with its own tests and is
validated in CI, so you copy something that already works and change it
from there.

<!--more-->

## 💡 Why templates

Most of what I write starts the same way: a script, a module, a Terraform
module or a Packer template, with the same error handling, the same
analyzer rules and the same tests. Starting from an empty file means
making the same decisions again, and getting a few of them slightly
different each time.

These templates write those decisions down once. Every template does one
trivial thing, greeting a name, so the interesting part is everything
around it: strict mode, exit codes, input validation, packaging, linting
and tests that pass on the runtimes listed.

## 🧰 The catalogue

| Template | Use it for | Runtime |
| --- | --- | --- |
| `powershell/script` | A standalone automation script | Windows PowerShell 5.1, PowerShell 7 |
| `powershell/module` | Functions shared by several scripts | Windows PowerShell 5.1, PowerShell 7 |
| `cmd` | Starting a PowerShell script from Task Scheduler, a shortcut or a double-click | Windows PowerShell 5.1 |
| `shell/bash` | A Linux script that needs Bash features | Bash 5 |
| `shell/sh` | A script that must run under any POSIX `sh`, such as dash or BusyBox | dash |
| `python/script` | A single-file tool with no dependencies | Python 3.11, 3.14 |
| `python/package` | An installable package with a command-line entry point | Python 3.11, 3.14 |
| `dotnet/library` | A C# class library published as a NuGet package | .NET 10 |
| `terraform/module` | A reusable Terraform module for Azure | Terraform 1.7, 1.17, azurerm 5.x |
| `terraform/environment` | Deploying modules to an environment, with state in Azure Storage | Terraform 1.7, 1.17, azurerm 5.x |
| `packer/windows` | A Windows Server image built in Azure | Packer 1.16, azure plugin 2.x |
| `packer/linux` | An Ubuntu image built in Azure | Packer 1.16, azure plugin 2.x |
| `cloud-init` | Unattended Ubuntu installation for Packer ISO builds | cloud-init |

The runtime column lists exactly what CI runs. Other versions may work, but
they aren't tested.

## 🚀 Getting started

Pick a template, copy its folder including `tests/` into your repository,
and make a note of the commit you copied from. Copies are independent:
updating this repository doesn't update them.

The placeholder names are consistent, so renaming is a find and replace:

| Placeholder | Used in |
| --- | --- |
| `Example.Template` | PowerShell module, .NET namespace and package |
| `ExampleTemplate` | PowerShell command nouns |
| `example_template` | Python modules |
| `example-template` | Shell, cmd and Python command names, Packer templates, Terraform test values |
| `example` | Terraform environment workload name and state storage |

Then replace the greeting with your code, update the tests to assert what
your code should do, and keep them passing. After renaming the PowerShell
module, give its manifest a new GUID with `New-Guid`.

A few templates belong together. The cmd launcher runs the PowerShell
script next to it, and the Terraform environment calls the module in a
sibling folder, so copy both.

## 🔍 Decisions worth copying

Some of the choices in the templates are easy to get wrong, so here are
the ones I care about most.

**PowerShell.** Scripts set `$ErrorActionPreference = 'Stop'` and strict
mode, so an unhandled error ends the script and `powershell.exe -File`
returns exit code 1 to the scheduler. Module functions deliberately don't
set `$ErrorActionPreference`, because that would override the caller's
`-ErrorAction`. The module loads every `.ps1` file below its folder, and
exports are listed once, in the manifest.

**cmd.** The launcher calls `powershell.exe` by full path, because cmd.exe
looks in the current directory before `PATH`. It doesn't forward its own
arguments: cmd.exe expands `%*` before parsing the line, so an argument
containing `&` or `|` would run as a separate command. It also doesn't add
`-ExecutionPolicy Bypass`; the machine's policy applies.

**Shell.** Exit code 0 is success, 1 a runtime failure and 2 a usage error,
with errors on stderr. `shell/sh` uses only POSIX features and is tested
under dash.

**Python.** The script uses only the standard library. Invalid input goes
through `argparse`, so you get a usage line and exit code 2 instead of a
traceback. The package is checked with ruff, mypy and pytest, and CI
builds and installs the wheel to check that the entry point really works.

**.NET.** Warnings are errors, so NuGet audit warnings about vulnerable
packages fail the build. Tests use xUnit v3 on Microsoft.Testing.Platform.

**Terraform.** State lives in Azure Storage with Entra ID authentication
instead of storage account keys. In GitHub Actions it uses OIDC, so there's
no client secret. Tests use mocked providers and need no cloud credentials.

**Packer.** Both images authenticate through the Azure CLI session, with
no credentials in the template. The Windows template ends with a
provisioner that waits for the Azure agents and runs Sysprep, with a
timeout so a stuck build VM isn't left running.

## 🔁 A reusable PowerShell workflow

One piece isn't copied but called: `powershell-validation.yml` runs Pester
on both Windows PowerShell 5.1 and PowerShell 7, and PSScriptAnalyzer on
PowerShell 7, for any folder in your repository. Pin it to a commit SHA:

```yaml
jobs:
  powershell:
    permissions:
      contents: read
    uses: larskroghdk/development-templates/.github/workflows/powershell-validation.yml@<commit-sha>
    with:
      path: scripts
```

It reads `PSScriptAnalyzerSettings.psd1` from the root of the calling
repository, so copy this repository's file or pass another path as
`settings-path`. A breaking change to the workflow's inputs or behavior
means a new major version.

## 🤖 CI

Every template is validated on GitHub-hosted `windows-latest` and
`ubuntu-latest` runners. Pull requests only run the template families they
touch, while pushes to `main` run everything, and a final job fails if any
selected job failed or was cancelled. Workflows are also checked with
actionlint and zizmor, and the history with gitleaks. Tool downloads are
pinned by version and SHA-256, and Dependabot keeps the actions, NuGet,
Python and Terraform dependencies current.

The infrastructure checks have limits, and the repository says so.
Terraform validation uses mocks, Packer validation doesn't build an image,
and the cloud-init schema test doesn't cover every installer setting. Real
deployments and builds are integration tests you still need to run
yourself.

## 🔗 Links

- 📂 [GitHub repository](https://github.com/larskroghdk/development-templates)
- 🏷️ [Releases](https://github.com/larskroghdk/development-templates/releases)
- 🚀 [Getting started](https://github.com/larskroghdk/development-templates/blob/main/docs/getting-started.md)
- ✅ [Validation](https://github.com/larskroghdk/development-templates/blob/main/docs/validation.md)
- ⚙️ [Repository tooling](https://github.com/larskroghdk/development-templates/blob/main/docs/repository-tooling.md)
- 🐛 [Issues](https://github.com/larskroghdk/development-templates/issues)
