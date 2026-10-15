[Home](https://github.com/volcmen/forza-motorsport-linux/wiki/Home) · [Install status](https://github.com/volcmen/forza-motorsport-linux/wiki/Install) · [Troubleshooting](https://github.com/volcmen/forza-motorsport-linux/wiki/Troubleshooting) · [Recovery](https://github.com/volcmen/forza-motorsport-linux/wiki/Recovery)

# Steam Deck and SteamOS

**Support is in development. There is no validated Steam Deck installation or gameplay result yet.**
The current work provides safe prerequisite diagnostics and an installed SteamOS
VM test environment. It also identifies blockers that must be fixed before an
installation guide can be recommended.

## Check your system without installing anything

In Desktop Mode, open Konsole and use a separate checkout of current `main`:

```bash
git clone https://github.com/volcmen/forza-motorsport-linux.git forza-readiness
cd forza-readiness
./setup platform-check
```

Run as your normal user. This command needs the system's Python 3.11 or newer;
it does not require `uv`, `sudo`, a container, or system package changes. Start
native Steam first so its library metadata exists. If you have not installed
the game, the report will say so; buying or downloading it solely for this
diagnostic is unnecessary.

The check reports native dependencies, your user systemd session, the current
Secret Service owner, Forza's library and prefix candidates, free space, and
DLL filenames that differ only by case. Additional libraries, including a mounted
microSD library, can be inspected. It does not change Steam settings, create a
prefix, copy DLLs, delete duplicates, or select an ambiguous installation.

For a report you can inspect before sharing:

```bash
./setup platform-check --json
```

`FAIL` means a prerequisite is missing or a layout is ambiguous. Exit status zero
means no diagnostic failed; warnings can remain. Neither result certifies an
installation or gameplay. Private library paths are omitted and nothing is uploaded.

## What currently blocks installation

| Blocker | What it means |
| --- | --- |
| Incomplete fresh Proton download | Stock GE-Proton11-3 lacks the custom Forza Wine core fixes. Current `main` stops this fresh path before downloading. See [#7](https://github.com/volcmen/forza-motorsport-linux/issues/7). |
| Prepare/Finish fingerprint design | Steam and later install stages can change files in the prepared tool. Specific retry fixes are merged, but the broader workflow still needs repair. See [#8](https://github.com/volcmen/forza-motorsport-linux/issues/8). |
| Missing native GUI libraries | On the tested SteamOS 3.8.14 image, the released Xodus login app lacks WebKitGTK 4.1 and the overlay lacks libadwaita. The service's libraries resolve, which does not establish login/UI support. |
| Installer path assumptions | The mutating installer still targets native Steam's primary library on Arch. Diagnostic discovery of another library does not authorize installation there. |

Keep SteamOS read-only mode enabled. A supported solution must package the native
applications for the tested SteamOS environment without relying on mutable system
package changes. Do not add a second credential daemon alongside KDE Wallet,
alter trusted hashes, or use unreviewed mirrors to force installation.

## What virtualization can establish

We installed Valve's SteamOS 3.8.14 recovery image onto a new QEMU/KVM virtual
disk and tested as the unprivileged `deck` user. The system's read-only property
remained enabled. The diagnostic ran from a read-only share, its 15 behavior tests
passed, and the actual released native binaries exposed the missing GUI libraries.
This was a headless installed-system test with serial access, not a completed
graphical Steam onboarding or Forza installation. See the
[dated evidence](https://github.com/volcmen/forza-motorsport-linux/blob/main/evidence/steamos-2026-10-15.md)
for the image hashes, versions, setup, and limits.

A complete custom Proton test build has since passed **26 Wine API regression
checks in the installed SteamOS guest**, with the optional invite-relay test
skipped. It also fixes a reproduced crash when async tracing is enabled. The test
used a fresh prefix and raw Wine; Steam onboarding, account sign-in, and the game
were not involved. The [build record](https://github.com/volcmen/forza-motorsport-linux/blob/main/evidence/custom-proton-build-2026-10-15.md)
identifies the candidate and remaining acceptance work. It is not yet a published
or trusted installer artifact.

Use containers for isolated compilation and dependency checks. Use QEMU for the
installed OS, user services, paths, and recovery behavior. Neither reproduces a
Deck's GPU, controller, power management, or game performance. Valve also distinguishes
[VM-based development from device validation](https://partner.steamgames.com/doc/steamhardware/steamdeck/faq?l=english).

## Before we call Steam Deck supported

The remaining work is to qualify the custom Proton candidate as a trusted artifact,
complete a recoverable installation that tolerates the real Steam checkpoint,
and package the native GUI dependencies in user space. After those pass in the VM,
a physical Deck must establish:

- Desktop Mode Microsoft sign-in and KDE Wallet persistence.
- Launch and clean shutdown in Gaming Mode.
- Controller navigation, driving, and Steam Input behavior.
- Internal storage and actual microSD placement/removal behavior.
- Suspend/resume, graphics stability, and measured game performance.
- The ordinary [first-session and Invite/Join checks](https://github.com/volcmen/forza-motorsport-linux/wiki/Play-and-verify).

Reports should identify the SteamOS version, Deck model, storage location, selected
Proton build, and exact step attempted. A startup screenshot or successful VM test
alone is insufficient evidence of gameplay. Never attach licensed Microsoft DLLs,
credentials, account identifiers, or unredacted authentication logs.
