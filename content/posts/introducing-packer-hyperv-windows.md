---
title: "Introducing packer-hyperv-windows: A Windows Image Factory for Hyper-V"
description: "Packer templates and a PowerShell wrapper that build generalized Windows 10 22H2 and Windows 11 24H2, 25H2 and 26H2 VHDX images on Hyper-V, with reports, a manifest and a checksum."
date: 2026-11-24
draft: false
tags: ["packer", "windows", "hyper-v", "automation", "devops"]
categories: ["Infrastructure Automation"]
keywords: ["packer-hyperv-windows", "packer hyper-v windows 11", "windows 11 image factory", "generalized vhdx packer", "windows 11 26h2 packer template"]
---

[packer-hyperv-windows](https://github.com/larskroghdk/packer-hyperv-windows)
v0.1.0 is released: Packer templates and a PowerShell wrapper that build
Windows 10 22H2 and Windows 11 24H2, 25H2 and 26H2 images on Hyper-V. Pro,
Enterprise or Education, from Microsoft volume-license ISO media. The output
is a generalized Generation 2 VHDX with Secure Boot and a virtual TPM, plus
the reports from every step, a JSON manifest and a SHA-256.

<!--more-->

## 💡 Why a factory

This is the desktop sibling of
[packer-hyperv-windows-server]({{< relref "posts/introducing-packer-hyperv-windows-server" >}}).
It keeps the same architecture: one shared ISO source, audited plugins, a
scoped HTTPS WinRM listener, controlled servicing, Sysprep owned by the
builder and a read-only offline check before anything is called a release.

What changes is everything that makes a client OS different from a server:
a virtual TPM for Windows 11, an OOBE that insists on a local account,
consumer apps, Store behavior, desktop policies for new users and release
lifecycles that end much sooner.

## 🪟 Supported releases

| Release | Build | Editions | Notes |
| --- | --- | --- | --- |
| Windows 10 22H2 | 19045 | Pro, Enterprise, Education | End of support must be acknowledged; limited local hardening |
| Windows 11 24H2 | 26100 | Enterprise, Education | Pro servicing has ended, so live Pro builds are rejected |
| Windows 11 25H2 | 26200 | Pro, Enterprise, Education | Hardening baseline available |
| Windows 11 26H2 | 26300 | Pro, Enterprise, Education | Hardening baseline available |

English x64 volume-license media is required. N, LTSC, IoT, Home and ARM64
are out of scope.

## 🏭 The pipeline

One shared HCL2 build covers every release and edition. The steps are:

1. Unattended GPT/UEFI setup from a generated answer CD, with Secure Boot
   and, for Windows 11, a virtual TPM. No hardware bypasses.
2. A scoped HTTPS WinRM listener for the build.
3. Check the installed release, build and edition, then remove PowerShell
   2.0 and optionally install .NET Framework 3.5 from the same ISO
   ([windows-features]({{< relref "posts/introducing-packer-plugin-windows-features" >}})).
4. Install approved software, such as a PowerShell 7 MSI or the Visual C++
   redistributables, then restart.
5. Optimize
   ([windows-optimize]({{< relref "posts/introducing-packer-plugin-windows-optimize" >}})).
6. On Windows 11, harden against the Microsoft baseline in compatibility
   mode
   ([windows-harden]({{< relref "posts/introducing-packer-plugin-windows-harden" >}})).
7. Apply desktop policies for new users.
8. Install approved offline MSU packages, with a restart after each.
9. Windows Update with [rgl/windows-update](https://github.com/rgl/packer-plugin-windows-update)
   0.18.4, then a restart.
10. Read-only optimize and harden passes, to check that updates didn't undo
    anything.
11. Supported cleanup
    ([windows-cleanup]({{< relref "posts/introducing-packer-plugin-windows-cleanup" >}})).
12. Final validation of the release, edition, features, software, updates,
    Defender, the firewall, AppX state, Secure Boot, TPM readiness and
    reboot state.
13. Sysprep, started by the builder's shutdown command.
14. Offline validation of the captured VHDX, then the manifest and checksum.

A successful `packer build` isn't enough. The wrapper only writes the
release manifest after the offline check passes.

## 🚀 Getting started

You need an elevated, dedicated Windows Hyper-V host that can run Windows 11
guests with a virtual TPM, Packer 1.16.2, the Windows ADK Deployment Tools
(`oscdimg` on the PATH), Windows PowerShell 5.1, DHCP and access to an
update source. Plan on at least 4 GB of fixed guest RAM and an 80 GB disk by
default. Use an isolated virtual switch.

The template pins every plugin exactly. The four custom plugins it was
written against are pinned at versions that aren't the published ones, so
for now `packer init` can't install all of them. The repository has a
script that builds them from the sibling source repositories, which needs
Go:

```powershell
./scripts/Install-LocalPlugins.ps1
$env:PACKER_PLUGIN_PATH = "$PWD/.validation/plugins"
./tests/static/Test-Project.ps1
```

Next, copy one of the
[example settings files](https://github.com/larskroghdk/packer-hyperv-windows/tree/main/examples)
to a private location and fill in your own values:

```json
{
  "iso_path": "C:/ISO/Windows-11-26H2-x64-en-US.iso",
  "iso_checksum": "sha256:0000000000000000000000000000000000000000000000000000000000000000",
  "image_name": "Windows 11 Enterprise",
  "edition": "Enterprise",
  "switch_name": "IsolatedImageBuild",
  "winrm_allowed_address": "192.0.2.10/32",
  "image_version": "2026.11.1",
  "enable_netfx3": false,
  "remove_consumer_apps": false,
  "software_packages": [],
  "approved_oob_packages": []
}
```

The all-zero checksum is deliberately unusable. Read the exact image name
with `Get-WindowsImage` instead of guessing an index. No credentials go in
this file. The administrator password comes from
`PKR_VAR_administrator_password`, injected from your secret manager and
unique for each build.

Then validate, and build when you're ready:

```powershell
./scripts/Build.ps1 -Version 11-26H2 -SettingsPath C:/Private/win11.json
./scripts/Build.ps1 -Version 11-26H2 -SettingsPath C:/Private/win11.json -Build
```

Without `-Build`, the wrapper only validates the Packer configuration.
With it, it first checks the ISO checksum and that the image really is the
release, build, edition, architecture and language you asked for, then
creates a newly named VM and disposes of it afterwards. It never reuses or
removes an existing VM, switch or output directory.

## 🗓️ Lifecycle

Client releases go out of support quickly, and the factory refuses to
pretend otherwise. Windows 10 22H2 builds need
`acknowledge_windows10_eol` set to `true`. That accepts the risk, but it
doesn't give you ESU and it doesn't make an empty update scan mean the image
is fully patched. Windows 11 24H2 Pro has reached end of servicing, so live
builds of it are rejected.

Windows 10 also has no hardening baseline in the plugin. It gets a limited
set of local policies instead, and the report says so.

## 🧩 Software and desktop behavior

`software_packages` is an ordered list of approved installers, each with a
path, SHA-256 and the uninstall GUID that proves it installed. MSI packages
are the default. Microsoft-signed Visual C++ redistributables are allowed
with fixed silent arguments. There are no custom arguments, URLs or
package managers, and nothing is downloaded for you. Hashes and signatures
are checked on the host and in the guest.

`remove_consumer_apps` is off by default. When on, it removes only five
provisioned apps: BingNews, BingWeather, GetHelp, Getstarted and XboxApp.
There's no wildcard removal, and the Store, Edge, WebView2 and Defender
stay.

The desktop policies set required diagnostic data, turn off consumer
suggestions and the privacy and welcome screens, hold Store auto-updates
during capture and pin Windows Update to the target release. Review these
when you deploy, and restore Store auto-updates afterwards.

## 🔐 Security choices

WinRM always uses HTTPS with NTLM. The bootstrap creates a short-lived
self-signed certificate, so Packer skips certificate validation. That's why
the guest firewall only allows the host address you configure and why the
build belongs on an isolated network. There's no autologon and no option to
fall back to plain HTTP.

Desktop OOBE won't finish without a local account, so setup creates a
temporary `PackerBuild` account alongside the built-in Administrator that
Packer uses. The answer CD has to contain the temporary password. The
wrapper uses a private, ACL-protected TEMP directory for the build and
removes it afterwards. Don't turn on `PACKER_LOG` or upload caches or VM
working directories; only the reports and the VHDX are meant to leave the
host.

At the end, the finalizer deletes `PackerBuild`, removes the bootstrap
certificate, listener and firewall rule, invalidates the build password and
starts Sysprep. The sealed image keeps no management listener. Deploy from a
copy, in a new Generation 2 VM with Secure Boot and a virtual TPM, with your
own unattend that sets accounts, activation, network and management access.
The virtual TPM state isn't exported with the VHDX, so every deployment
starts with a fresh TPM.

## 🔌 Sysprep and offline validation

Sysprep can't run as an ordinary provisioner, because WinRM drops the moment
generalization starts. The Hyper-V `shutdown_command` schedules a delayed
SYSTEM task and returns while the connection still works. That task does
the cleanup above and runs `sysprep /generalize /oobe /shutdown`. If it
fails, there's no fallback shutdown, so the build times out instead of
capturing a broken image.

After capture, the wrapper checks the VHDX read-only, confirms it's in the
generalized OOBE state and that known build artifacts are gone. The
canonical image is never booted.

## 📦 Output

Each build gets a unique ID:

- `output/win<release>-<edition>-<version>-<id>/Virtual Hard Disks/*.vhdx`
- `reports/<same id>/` with every plugin report, software, desktop policy,
  guest and offline validations, Windows Update evidence, the Packer
  manifest and log, and the release manifest and checksum.

With `-ExternalStorage`, a validated image is copied to an existing mounted
volume or SMB share, into a new directory, and the hash is checked before
the manifest is copied. Existing destinations are never overwritten.

## 📥 Updates and offline packages

The online update stage installs applicable software updates from your
configured Windows Update or WSUS source, excluding previews, and the final
scan fails the build if required updates remain. It doesn't enroll the
guest in Microsoft Update or change WSUS policy.

For out-of-band or checkpoint updates, you list approved MSU files in
`approved_oob_packages` with their path, SHA-256 and KB number, in the order
Microsoft prescribes. Each one is hash checked, installed with WUSA as
SYSTEM and followed by a restart. Nothing is downloaded or approved
automatically.

## 🤖 CI

Two GitHub workflows are included. `validate.yml` runs the static checks on
hosted Windows runners for pushes and pull requests. `build.yml` is manual,
only runs from `main`, requires an explicit authorization input and a
protected environment, and runs on a dedicated self-hosted Hyper-V runner.
Pull requests never get access to the live host or the build secret.

## 🧪 Testing status

The static suite passes 95 checks: PowerShell parsing, answer file XML and
credential escaping, pipeline and security invariants, documentation links,
invalid inputs, the optional software, .NET and MSU blocks and full Packer
schema validation for all twelve release and edition combinations.

No live image has been built yet. That means no Sysprep run, no captured
VHDX, no real ISO and no deployment test. There's an authorized live test
entry point for exactly that. Until those runs have passed, v0.1.0 is a
starting point to build on a disposable host, not certified images.

## 🔗 Links

- 📂 [GitHub repository](https://github.com/larskroghdk/packer-hyperv-windows)
- 🏷️ [Releases](https://github.com/larskroghdk/packer-hyperv-windows/releases)
- 📖 [Operations guide](https://github.com/larskroghdk/packer-hyperv-windows/blob/main/docs/operations.md)
- 📖 [Plugin audit](https://github.com/larskroghdk/packer-hyperv-windows/blob/main/docs/plugin-audit.md)
- 🐛 [Issues](https://github.com/larskroghdk/packer-hyperv-windows/issues)
- 📘 [HashiCorp Packer Hyper-V builder](https://developer.hashicorp.com/packer/integrations/hashicorp/hyperv/latest/components/builder/iso)
