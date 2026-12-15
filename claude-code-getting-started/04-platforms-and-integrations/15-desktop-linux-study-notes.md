# Claude Desktop on Linux (beta) — Study Notes

> **Source:** [Claude Desktop on Linux (beta) – Claude Code Docs](https://code.claude.com/docs/en/desktop-linux)
> **Captured:** 2026-12-13
> **Note:** Personal study notes written in my own words. Not a copy of the original page. Read the source for authoritative detail.

## Contents
1. [Summary](#summary)
2. [Key concepts](#key-concepts)
3. [Frameworks and mental models](#frameworks-and-mental-models)
4. [Short quotes](#short-quotes)
5. [Q&A](#qa)
6. [Flashcards](#flashcards)

## Summary

### Overview
Linux support is **beta**. The app offers Chat, Cowork and Claude Code (parallel sessions, diffs, terminal/editor, app preview).

### Requirements
Ubuntu 22.04+ or Debian 12+, on x86_64 or arm64. Other Debian derivatives may work untested. Fedora/Arch users should use the CLI; WSL users should install the Windows app instead.

### Cowork requirements
Cowork runs tasks in a VM using QEMU + KVM. Needs: hardware virtualization on in firmware; QEMU/UEFI packages (`qemu-system-x86`, `ovmf`, `virtiofsd` on x86_64; `qemu-system-arm`, `qemu-efi-aarch64`, `virtiofsd` on arm64) — installed as recommended packages; membership in the `kvm` group (needed for `/dev/vhost-vsock` even if `/dev/kvm` works). Checked once at launch, so restart / re-login after changes. ChromeOS and container Linux often lack the kernel support entirely. Ubuntu 22.04 uses a bundled virtiofsd.

### Install via apt repository
1. Install `curl gnupg` if missing.
2. Download the signing key to `/usr/share/keyrings/claude-desktop-archive-keyring.asc`, verify with `gpg --show-keys` (fingerprint ending `…BAA929FF1A7ECACE`).
3. Add the repo entry in `/etc/apt/sources.list.d/claude-desktop.list`.
4. `sudo apt update && sudo apt install claude-desktop`.
5. Launch from the app launcher or `claude-desktop`; sign in with subscription or SSO (3P providers have a separate guide).

### Install from a downloaded .deb
A one-liner reads the repo's `Packages` index for your architecture and fetches the newest `.deb`. Install with `sudo apt install ./claude-desktop_*.deb`. The package installs the key and, unless `/etc/default/claude-desktop` has `CLAUDE_DESKTOP_ADD_REPO="false"`, registers the repo too.

### Update / uninstall
No self-update: use `sudo apt update && sudo apt upgrade` or your GUI updater. Remove with `sudo apt remove claude-desktop` (also removes the repo entry and key it registered; delete a manually added list file yourself).

### Troubleshooting
- **Unable to locate package:** run `apt update`, check the list file, check `dpkg --print-architecture` is amd64/arm64, look for network/key errors.
- **Unmet dependencies:** `libc6 (>= 2.34)` → OS too old (Ubuntu 20.04 has 2.31); `:amd64`/`:arm64` "not installable" → wrong-architecture `.deb`.
- **Running as root:** not supported — use a normal user.
- **Sign-in not saved:** keyring issue — install `gnome-keyring`, remove it on KDE (conflicts with KDE Wallet), or unlock it.
- **Cowork unavailable:** fix the named requirement; `sudo modprobe vhost_vsock` (persist via `/etc/modules-load.d/vhost_vsock.conf`).

### Not in the beta yet
Computer Use; Quick Entry hotkey on native Wayland needs GlobalShortcuts portal (works on X11); Fedora/RHEL.

> ⚠️ **Source oddity:** in one sentence the architectures appear run together ("amd64arm64"), and a "unmet dependencies / Unsatisfied dependencies" heading looks merged — probably formatting loss in the fetch.

## Key concepts

| # | Concept | Standard definition | Explain like I'm 5 |
|---|---|---|---|
| 1 | Linux beta | Early, still-maturing Linux build | A test version of the toy |
| 2 | Debian-based distro | Ubuntu/Debian family using apt | Same family of computers |
| 3 | Supported versions | Ubuntu 22.04+, Debian 12+ | Old enough to ride |
| 4 | x86_64 / arm64 | Supported CPU types | Two kinds of engines |
| 5 | Cowork | Desktop area for longer agentic tasks | The big-project room |
| 6 | QEMU | Emulator/hypervisor hosting Cowork's VM | A box that pretends to be a computer |
| 7 | KVM | Kernel hardware virtualization | The engine that makes the box fast |
| 8 | Hardware virtualization | CPU feature enabled in firmware | A switch in the basement |
| 9 | OVMF / UEFI firmware | Boot firmware for the VM | The VM's wake-up button |
| 10 | virtiofsd | Shares host files with the VM | A pipe for passing files |
| 11 | `kvm` group | Grants device access | Being on the guest list |
| 12 | `/dev/vhost-vsock` | VM socket device; kvm group only | A private phone line to the VM |
| 13 | `vhost_vsock` module | Kernel module providing vsock | A plug-in part for the engine |
| 14 | Recommended packages | apt extras installed by default | Free accessories in the box |
| 15 | `--no-install-recommends` | Skips extras; can break Cowork | Opting out of accessories |
| 16 | Signing key | GPG key proving packages are genuine | A wax seal on a letter |
| 17 | Fingerprint check | Verifying the key with `gpg --show-keys` | Checking the seal is real |
| 18 | `NO_PUBKEY` error | apt can't verify the repo | "I don't recognize this seal" |
| 19 | apt repository | Source for packages and updates | The shop shelf |
| 20 | `.deb` file | Standalone Debian package | A toy bought outside the shop |
| 21 | `CLAUDE_DESKTOP_ADD_REPO` | Opt out of repo registration | "Don't sign me up for deliveries" |
| 22 | No self-update | Updates come via apt | The shop delivers new versions |
| 23 | `libc6` dependency | Needs glibc ≥ 2.34 | Needs newer batteries |
| 24 | Architecture mismatch | Wrong-arch `.deb` installed | Wrong-size shoe |
| 25 | Root launch block | App refuses to run as root | Grown-up key not allowed |
| 26 | Keyring | GNOME Keyring / KDE Wallet storing sign-in | A locked drawer for your pass |
| 27 | Keyring conflict | Two keyrings on KDE | Two drawers fighting |
| 28 | Wayland GlobalShortcuts | Portal needed for Quick Entry hotkey | A special doorway for shortcuts |

## Frameworks and mental models

**1. Install flow**
```
curl+gnupg → download key → verify fingerprint → add repo list → apt update → apt install → launch
```

**2. Which install path?**

| Situation | Path |
|---|---|
| Normal Ubuntu/Debian | apt repository |
| Can't add repo | Download `.deb` |
| Fedora / Arch | CLI instead |
| Windows + WSL | Windows app with WSL sessions |

**3. Cowork readiness checklist**
```
[ ] Virtualization on in firmware
[ ] QEMU + UEFI + virtiofsd installed
[ ] User in kvm group (logged out/in)
[ ] vhost_vsock module loaded
[ ] App restarted
```

**4. Error → cause**

| Message | Cause |
|---|---|
| Unable to locate package | No `apt update` / missing repo / bad arch |
| libc6 (>= 2.34) | OS too old |
| not installable :amd64 | Wrong-arch .deb |
| Running as root… | Launched as root |
| Sign-in won't be saved | Keyring missing/locked/conflicting |

## Short quotes
1. Linux support "is in beta." — *Intro*
2. "The desktop app doesn't update itself on Linux." — *Update*
3. Join the kvm group "even if /dev/kvm already works for you." — *Cowork requirements*

## Q&A
1. **Which distros are officially supported?** Ubuntu 22.04+ and Debian 12+.
2. **What should Fedora users do?** Use the Claude Code CLI.
3. **What does Cowork use on Linux?** A VM via QEMU and KVM.
4. **Why join the kvm group if /dev/kvm already works?** `/dev/vhost-vsock` is only open to kvm members.
5. **When are requirements checked?** Once at launch — restart after changes.
6. **Why verify the key fingerprint?** A wrong/missing key causes `NO_PUBKEY` failures and risks fake packages.
7. **Why might `apt install` fail to find the package?** You didn't run `apt update` after adding the repo.
8. **How do you install without registering the repo?** Set `CLAUDE_DESKTOP_ADD_REPO="false"` in `/etc/default/claude-desktop` first.
9. **How does the app update?** Through normal apt upgrades.
10. **What does uninstall remove?** The package plus the repo entry and key it registered.
11. **What does a libc6 ≥ 2.34 error mean?** The OS is too old (e.g. Ubuntu 20.04).
12. **Why might sign-in not persist?** No reachable, unlocked keyring.
13. **How do you load vhost_vsock permanently?** Add it to `/etc/modules-load.d/vhost_vsock.conf`.
14. **What's missing in the beta?** Computer Use, full Wayland hotkey, Fedora/RHEL.

## Flashcards

| Front | Back |
|---|---|
| Package name | `claude-desktop` |
| Launch command | `claude-desktop` |
| Keyring path | `/usr/share/keyrings/claude-desktop-archive-keyring.asc` |
| Repo list file | `/etc/apt/sources.list.d/claude-desktop.list` |
| Verify key | `gpg --show-keys <file>` |
| Key ID in NO_PUBKEY | `BAA929FF1A7ECACE` |
| Check architecture | `dpkg --print-architecture` |
| Supported archs | amd64, arm64 |
| Install local .deb | `sudo apt install ./claude-desktop_*.deb` |
| Update | `sudo apt update && sudo apt upgrade` |
| Uninstall | `sudo apt remove claude-desktop` |
| Join kvm group | `sudo usermod -aG kvm $USER` |
| Load vsock | `sudo modprobe vhost_vsock` |
| Ubuntu 20.04 glibc | 2.31 (too old) |
| KDE keyring conflict fix | `sudo apt remove gnome-keyring` |
| Missing keyring fix | `sudo apt install gnome-keyring` |
| Computer Use on Linux | Not available yet |
| Quick Entry on Wayland | Needs GlobalShortcuts portal |
