Rostrum keeps everything in your home folder and never needs root. This page lists every file it
writes, so you can back up, inspect or remove them.

The paths below use the default locations. If you set `XDG_CONFIG_HOME` or `XDG_STATE_HOME`,
Rostrum uses those folders instead of `~/.config` and `~/.local/state`.

## Settings and scenes

| Path | What it is |
| --- | --- |
| `~/.config/rostrum/settings.toml` | General and mixer options, ducking, Studio Voice, the default scene and scene order, your saved headphones and mic (with Mono headphones and the unplugged-mic choice), shortcuts, OBS options and your OBS scene mapping, crash report and update choices, the OpenDeck plugins folder, window size, Compact View and last page. |
| `~/.config/rostrum/scenes/*.toml` | One file per scene, for example `live.toml`. Scenes whose names make the same file name, such as "Live" and "Live!", each get their own (`live.toml`, `live-2.toml`). |
| `~/.config/rostrum/trash/` | Deleted scenes, shown in **Scenes → Recently Deleted**. Each is removed for good after 30 days. |
| `~/.config/rostrum/backups/` | A copy of your setup from just before each **Restore…**, named `before-restore-<time>.toml`. |

All files are plain TOML. **Settings → Application → Advanced → Open config folder** opens this
folder. Loading is
forgiving: an unreadable scene file is skipped, and missing fields take their defaults.

## Back up and restore

**Settings → Application → Advanced → Back Up Settings…** saves your settings, hotkeys, devices and
every scene to one `.toml` file. The save dialog suggests `rostrum-backup-<date>.toml` in your
Documents folder. The backup leaves out your crash report and update choices, your OpenDeck
settings, the window size and Compact View, and when apps were last seen.

**Settings → Application → Advanced → Restore…** reads such a file and asks first:

- Settings, hotkeys and devices are replaced, and take effect at once.
- Scenes with the same name are overwritten. The old versions go to Recently Deleted.
- Other scenes stay, including ones you made after the backup.
- Your current setup is saved to `~/.config/rostrum/backups/` first, and a message names the file.
- **Launch at login** follows the backup.

A scene export or any other file is not a backup: restoring it changes nothing, and Rostrum says
so. To copy scenes only, use **Export…** and **Import…** on the Scenes page; see
[Scenes and Presets](Scenes-and-Presets#import-and-export).

## Logs and crash data

| Path | What it is |
| --- | --- |
| `~/.local/state/rostrum/rostrum.log` | The log. A crash appends a backtrace. |
| `~/.local/state/rostrum/obs-undo.json` | What **Undo OBS Changes** needs to put OBS back. |
| `~/.local/state/rostrum/obs-recording/` | The OBS recording track assignments from before **Apply Recording Changes**, one file per OBS scene collection, for **Undo Recording Changes**. |
| `~/.local/state/rostrum/crashes/` | Crash reports waiting to be sent or discarded (official builds only). At most 10, none older than 30 days. |
| `~/.local/state/rostrum/sentry/` | The crash reporter's own working folder (official builds only). |

See [Privacy and Crash Reports](Privacy-and-Crash-Reports) for what a crash report contains.

## Outside Rostrum's own folders

Rostrum writes only these files elsewhere:

| Path | When |
| --- | --- |
| `~/.config/pipewire/pipewire-pulse.conf.d/50-rostrum.conf` | When your default scene has app rules. Read by PipeWire's PulseAudio service at login. |
| `~/.config/pipewire/client.conf.d/50-rostrum.conf` | When your default scene has app rules. Read by native PipeWire apps when they start. |
| `~/.config/autostart/dev.getrostrum.Rostrum.desktop` | While **Launch at login** is on. When Rostrum runs from an AppImage, the entry starts that AppImage. |
| `~/.local/share/rostrum/dsp/` | A copy of the [Studio Voice](Studio-Voice) plugin, so PipeWire can keep using it after Rostrum quits or the AppImage closes. Each version gets its own folder, and older copies are removed. |
| `.<AppImage file name>.part`, next to the AppImage | While an update downloads. When it is complete and checked, it replaces the AppImage. |
| OpenDeck's plugins folder | When you press **Install** or **Update** under **Settings → Integrations → OpenDeck**: the Rostrum plugin, `dev.getrostrum.Rostrum.sdPlugin`. Usually `~/.config/opendeck/plugins/`, or `~/.var/app/me.amankhanna.opendeck/config/opendeck/plugins/` for the Flatpak. |
| The file you choose | When you use **Back Up Settings…** or scene **Export…**. |
| OBS's scene collection | Only when you press **Set Up OBS…** or **Undo OBS Changes** while OBS is closed. Setup first writes a backup next to it, named `<collection file>.rostrum-<date>-<time>.bak`. **Recording tracks** changes OBS only through obs-websocket, while OBS runs. |

The two rule files set only which bus each app should start on. They are removed when there are no
rules. Rostrum writes nothing to `~/.config/wireplumber/` and does not install WirePlumber scripts.
See [Apps and Routing](Apps-and-Routing#apps-that-start-before-rostrum).

The autostart file is the source of truth for **Launch at login**: removing it in System Settings →
Autostart turns the switch off.

## Virtual devices

Rostrum's buses are devices inside PipeWire, not files. They stay in PipeWire after Rostrum quits,
which is why your audio keeps playing. They are named, for example, **Rostrum Game**,
**Rostrum Stream Mix**, **Rostrum VOD Mix**, **Rostrum Mic** and **Rostrum Filtered Mic**;
**Devices → Advanced nodes** lists them all. The links
between them stay too, so with **Mono headphones** on, your headphones stay mono after Rostrum
quits.

To remove them, quit Rostrum and run:

```sh
systemctl --user restart pipewire pipewire-pulse wireplumber
```

## Removing everything

1. Quit Rostrum.
2. Delete the files and folders on this page. Deleting `~/.config/rostrum/` also removes Recently
   Deleted scenes and restore backups.
3. Run the `systemctl` command above.
4. If you installed Rostrum with `cmake --install`, delete the installed program files too. See
   [Installation](Installation#uninstall).

The full list of files, with technical detail, is in
[docs/audio.md, Files](https://github.com/rostrum-audio/rostrum/blob/main/docs/audio.md#files).
