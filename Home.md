<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rostrum-audio/rostrum/main/docs/brand/lockup-on-dark.svg">
    <img alt="Rostrum" src="https://raw.githubusercontent.com/rostrum-audio/rostrum/main/docs/brand/lockup.svg" height="72">
  </picture>
</p>

<p align="center"><em>A stream mix console for Linux, not a patchbay.</em></p>

Welcome to the Rostrum wiki. These pages are user guides: how to install Rostrum, set it up, and
get a clean split of your audio onto your stream. For design notes and exact technical detail,
each page links to the documents in the
[repository](https://github.com/rostrum-audio/rostrum).

![The Mixer: Headphones and Stream masters, then the Mic strip and five buses, each with a Headphones and a Stream fader, mute, solo, destinations, Include in Twitch VOD and the apps on it](https://raw.githubusercontent.com/rostrum-audio/rostrum/main/docs/screenshots/mixer.png)

## What Rostrum is

Rostrum splits your game, voice chat, mic, music, alerts and desktop audio into named **buses**.
Each bus has its own levels and mute, and goes to your headphones, to your stream, or to both. OBS
records one clean stream mix and your mic.

Tools like qpwgraph and Helvum show every PipeWire port and link. Rostrum hides that graph and gives
you a mixing desk instead: faders, meters, mute and solo, and scenes you can switch live.

## Who it is for

- People who stream or record on Linux with OBS and want game, voice chat and music on separate
  faders.
- Anyone who wants music or alerts on stream without hearing them, or voice chat in their ears
  without sending it to viewers.
- People who find patchbays too low-level and just want each app to land on the right fader.

Rostrum targets current Linux desktops running PipeWire and WirePlumber. It is developed and tested
on Kubuntu with KDE Plasma 6 on Wayland. GNOME and other desktops are in scope but get less
testing, and X11 is a fallback. See the [FAQ](FAQ).

## Features at a glance

| Feature | What it does |
| --- | --- |
| Buses, not wires | Game, Voice, Music, Alerts and Desktop each get a fader, mute and solo; Mic gets gain and mute. Up to 12 buses in total. |
| Two mixes | Each bus goes to Headphones, Stream or Both. By default Music goes only to the stream. |
| Two levels per bus | Each bus has a Headphones fader and a Stream fader. They move together until you unlink them, so a bus can be quiet in your ears and full on stream. |
| Twitch VOD | A separate VOD mix on OBS track 2: untick **Include in Twitch VOD** to keep a bus, such as Music, out of the saved VOD. |
| Apps find their bus | Discord goes to Voice, Spotify to Music, Steam and Proton games to Game, Streamer.bot to Alerts. Every automatic placement says why. |
| Apps remember their bus | Put an app on a bus once with **Always** on, and it lands there every time, even before Rostrum starts at your next login. |
| One app at a time | Each app has its own volume and mute on the Apps page, without touching the rest of its bus. |
| Scenes | Recall every level, mute and destination at once from the header, the tray or a global shortcut. Start new scenes from presets, and let levels fade between scenes if you like. |
| OBS in one click | **Set Up OBS** points OBS at `Rostrum Stream Mix`, `Rostrum Mic` and `Rostrum VOD Mix`, mutes sources that would double your audio, and can undo every change. Recording tracks put chosen buses on separate tracks of a local recording. |
| Stream readiness | The OBS page checks your controls, devices, links and what OBS captures, and points at anything that needs attention. |
| Follows OBS live | LIVE and REC badges in the header, a warning if a stream starts with your mic muted, and Rostrum scenes that follow OBS scenes. |
| Hotkeys and remote control | Push to talk, push to mute, panic mute and scene hotkeys; the tray; the `rostrum` command or D-Bus for Stream Deck buttons and scripts; and an OpenDeck plugin you install from Settings. |
| Studio Voice | Optional noise removal, rumble filter, gate, tone, de-esser, compressor and limiter, with Natural, Studio, Noisy desk and Broadcast sounds, for your stream and the apps you talk in. Audio tools keep your plain mic, and any app can be switched. |
| Check Mic | Records 5 seconds of your stream mic, gain and filters included, plays it back in your headphones only, and says whether the level is good, too quiet or too loud. |
| Auto-ducking | Optional: your mic turns Music down by 12 dB while you speak. |
| Safe by design | The virtual devices live in PipeWire, so audio keeps flowing if Rostrum quits or crashes. If your mic is unplugged, no other mic goes live on stream by surprise. |

## Status

The current version is **[0.5.0](https://github.com/rostrum-audio/rostrum/releases/tag/v0.5.0)**,
available as an x86_64 AppImage that updates itself, or built from source. It needs PipeWire 1.4 or
newer. There is no distribution package or Flatpak yet. The
[changelog](https://github.com/rostrum-audio/rostrum/blob/main/CHANGELOG.md) lists what changed in
each release. Some checks in the
[manual test plan](https://github.com/rostrum-audio/rostrum/blob/main/docs/manual-tests.md) still
need testing on real hardware.

## Guides

**Start here**

- [Installation](Installation): requirements, the AppImage, building from source, updating and
  uninstalling.
- [Getting Started](Getting-Started): first-time setup, headphones and mic, the default buses, the
  two mixes, and the tray.

**Using Rostrum**

- [Mixer and Buses](Mixer-and-Buses): Headphones and Stream faders, mute and solo, balance,
  destinations, the mic strip and sidetone, auto-ducking, undo, Compact View, and the Devices page.
- [Apps and Routing](Apps-and-Routing): how apps get onto buses, automatic placement, rules,
  per-app volume and mute, and apps that start before Rostrum.
- [Studio Voice](Studio-Voice): noise removal and the other mic filters, the sounds, which apps
  hear the filtered mic, and Check Mic.
- [Scenes and Presets](Scenes-and-Presets): saving, switching, scene order, fades, presets,
  Recently Deleted, import and export.
- [OBS Setup](OBS-Setup): one-click setup, undo, stream readiness, the Twitch VOD track,
  recording tracks, the manual steps, LIVE and REC badges, go-live warnings, and following OBS
  scenes.
- [Keyboard Shortcuts](Keyboard-Shortcuts): global hotkeys (push to talk, panic mute, scenes and
  more), on-screen messages and keyboard navigation.
- [Command Line and D-Bus](Command-Line-and-D-Bus): control Rostrum from a Stream Deck, OpenDeck,
  KDE Connect or a script.

**Help and reference**

- [Troubleshooting](Troubleshooting): PipeWire problems, missing devices, a silent mic, apps not
  routed, OBS issues, the log file, and resetting Rostrum.
- [Files and Folders](Files-and-Folders): everything Rostrum writes, backups, and how to remove it.
- [Privacy and Crash Reports](Privacy-and-Crash-Reports): what leaves your computer, and when.
- [FAQ](FAQ): short answers to common questions.
- [Contributing](Contributing): reporting bugs, suggesting features and sending changes.

## More screenshots

![First-time setup, step 1 of 8: a step list on the left, and how apps go to buses and buses go to your headphones and to OBS](https://raw.githubusercontent.com/rostrum-audio/rostrum/main/docs/screenshots/wizard.png)

![The Apps page: what is playing now, and the saved rules](https://raw.githubusercontent.com/rostrum-audio/rostrum/main/docs/screenshots/apps.png)

![The OBS page: stream readiness results, with OBS capture not verified yet](https://raw.githubusercontent.com/rostrum-audio/rostrum/main/docs/screenshots/obs.png)

## Getting help

- Bugs and feature ideas: [open an issue](https://github.com/rostrum-audio/rostrum/issues/new/choose).
- Questions and feedback: hello@getrostrum.dev.
- Security problems: security@getrostrum.dev, or see the
  [security policy](https://github.com/rostrum-audio/rostrum/blob/main/SECURITY.md).
