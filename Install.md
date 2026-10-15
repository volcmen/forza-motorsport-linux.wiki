[Home](https://github.com/volcmen/forza-motorsport-linux/wiki/Home) · **Install → [Play and verify](https://github.com/volcmen/forza-motorsport-linux/wiki/Play-and-verify)** · [Troubleshooting](https://github.com/volcmen/forza-motorsport-linux/wiki/Troubleshooting) · [Recovery](https://github.com/volcmen/forza-motorsport-linux/wiki/Recovery)

**Fresh v0.2.0 installation is currently blocked.** The downloaded stock
GE-Proton11-3 archive lacks required Forza Wine core fixes. The maintainer's
historical working custom build does not prove this fresh-download path works.
See [#7](https://github.com/volcmen/forza-motorsport-linux/issues/7) and
[#8](https://github.com/volcmen/forza-motorsport-linux/issues/8).

Current `main` stops a fresh Prepare before downloading this known incomplete
base. The old `v0.2.0` tag does not contain that protection. Contributor fixes in
[PR #9](https://github.com/volcmen/forza-motorsport-linux/pull/9) repair specific
extraction, retry, and runtime-mode defects; a complete custom Proton artifact
and the whole-tree fingerprint problem still need work. Do not change accepted
hashes, remove journals, or use an unreviewed binary mirror to force installation.

Already playing successfully? Keep your current tool and recovery records.
For inspection, use `./setup status` and your installed `forza-doctor`. For an
interrupted bootstrap, start with [Recovery](https://github.com/volcmen/forza-motorsport-linux/wiki/Recovery).
The [advanced workflow](https://github.com/volcmen/forza-motorsport-linux/wiki/Advanced-setup)
still requires its exact reviewed local builds; it does not manufacture a missing
custom Proton tool.

**Steam Deck / SteamOS:** read the [current support status](https://github.com/volcmen/forza-motorsport-linux/wiki/Steam-Deck).
The new read-only `./setup platform-check` works without `uv`; it does not install
components or certify gameplay.

<details>
<summary>Historical v0.2.0 workflow and checkpoint reference — not a fresh-install recommendation</summary>

The steps below describe the shipped v0.2.0 workflow so existing installation
and recovery records remain understandable. They do not resolve the blockers above.

## 1. Check the requirements

| Requirement | Check before continuing |
| --- | --- |
| System | Arch Linux, x86_64, a working user systemd session |
| Game | Licensed Steam edition, AppID `2440510`, installed in native Steam's primary library |
| Tools | Python 3.11 or newer, `uv`, and `zstd` |
| Native libraries | Arch packages `gtk4`, `libadwaita`, `sdl3`, and `webkit2gtk-4.1`, with dependencies |
| Credential storage | KDE Wallet providing `org.freedesktop.secrets` in your user session |
| Microsoft runtime | Your own licensed `xgameruntime.dll`, available at a known absolute path |

The installer does not support Flatpak Steam or additional Steam libraries.
It does not install system packages. The bundle needs the native libraries above;
it is not a self-contained AppImage. Do not install GNOME Keyring just for this
workflow or add a second Secret Service daemon alongside KDE Wallet.

**Microsoft binaries are not distributed.** Obtain the runtime from your own
licensed Windows installation, not a DLL download site. Do not attach it to an issue.

## 2. Get a separate checkout

Run without `sudo`:

```bash
git clone --branch v0.2.0 --depth 1 https://github.com/volcmen/forza-motorsport-linux.git forza-motorsport-linux-v0.2.0
cd forza-motorsport-linux-v0.2.0
./setup bootstrap --check
```

**Checkpoint:** required system packages must be installed before continuing;
bootstrap does not install them. Project components may still be absent on a
fresh setup. Resolve an unsupported host or an existing recovery problem first.
Keep an existing working installation and its recovery records.
The tag's bundled documentation is a historical snapshot; this wiki explains the workflow.

## 3. Start bootstrap and follow its Steam checkpoint

```bash
./setup bootstrap
```

Bootstrap acquires the pinned Proton base, prepares a dedicated
`GE-Proton11-3-FM`, and verifies the component bundle. Public bundle downloads
do not require a GitHub login. Review the printed plan before confirming it.

When prompted:

1. Restart Steam so it discovers the new compatibility tool.
2. Open **Forza Motorsport → Properties → Compatibility** and select `GE-Proton11-3-FM`.
3. Leave Steam launch options empty for this prefix-creation launch. Save any
   existing custom line before clearing it.
4. Start and close the game to let Steam create its Windows environment (the prefix).

**Checkpoint:** complete the steps requested by bootstrap, then resume in the
same checkout. A stop at a manual checkpoint is not a completed installation.
If this handoff fails, see [Troubleshooting](https://github.com/volcmen/forza-motorsport-linux/wiki/Troubleshooting#find-the-symptom).

## 4. Supply the licensed runtime and finish

Replace the example path with the location of your own DLL:

```bash
./setup bootstrap --threading-dll /absolute/path/to/licensed/xgameruntime.dll
```

Bootstrap copies the supplied licensed DLL to the required prefix location and
coordinates the recoverable installation and exact-build patches. You do not need
to copy or rename it yourself in this workflow. Its destination is
`steamapps/compatdata/2440510/pfx/drive_c/windows/system32/xgameruntime.dll.threading`
beneath the Steam root. Keep that proprietary file out of public evidence.

**Checkpoint:** setup must finish without an unresolved failure. If a command is
cancelled, run `./setup bootstrap --check` before resuming; cancellation does not
undo completed stages. Do not remove journals or backups to force a retry.

## 5. Configure Steam, then play

After bootstrap reports **READY TO ATTEMPT**, print the launch options:

```bash
./setup steam-options
```

Paste the generated line into **Properties → General → Launch Options**.
Keep `GE-Proton11-3-FM` selected and disable Steam Input for the tested controller path.
Use the generated line without extra Proton or hardware-profiler flags.

Setup does not edit Steam, launch the game, or sign in to Microsoft for you.
**READY TO ATTEMPT** means the setup checks passed. Continue with
[Play and verify →](https://github.com/volcmen/forza-motorsport-linux/wiki/Play-and-verify) to check the actual game session.

## Other ways to acquire the bundle

Have the release archive already?

```bash
./setup bootstrap --bundle /absolute/path/to/forza-bootstrap-bundle-v1.tar.zst
```

Only the archive matching the shipped trust manifest is accepted. This does not
make the whole installation offline: an uncached Proton base still needs downloading.

To build the open-source bundle yourself:

```bash
./setup bootstrap --build-from-source
```

This requires rootless Docker on x86_64. Source and dependency acquisition use the
network; compilation runs offline with read-only source mounts. Build workspaces
and caches are retained for diagnosis, and their locations are printed. This path
still enforces the approved artifact hashes.

Need to undo bootstrap? Use [the bootstrap recovery path](https://github.com/volcmen/forza-motorsport-linux/wiki/Recovery#undo-bootstrap).

</details>
