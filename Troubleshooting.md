Start with the section that matches what you see. If nothing here helps, open an issue with the
[log file](#the-log-file) attached; see [Reporting a problem](#reporting-a-problem).

**First, a reassurance:** quitting or crashing Rostrum never silences your apps. Its virtual devices
live in PipeWire, not in the Rostrum process, so audio keeps flowing. If a bus is missing, apps fall
back to your default output.

## Rostrum can't reach PipeWire

Rostrum shows a full-page message instead of the Mixer, and the header mic button reads
**Mic offline**. The page explains the cause, for example "PipeWire is not running in your session,
so there is no audio server to connect to."

**Start PipeWire.** It is usually installed already and only needs starting for your session. The
page shows this command with a Copy button:

```sh
systemctl --user enable --now pipewire pipewire-pulse wireplumber
```

**Not installed?** Install PipeWire with WirePlumber, then log out and back in:

| Distro | Command |
| --- | --- |
| Kubuntu, Ubuntu, Debian | `sudo apt install pipewire pipewire-pulse wireplumber` |
| Fedora | `sudo dnf install pipewire pipewire-pulseaudio wireplumber` |
| Arch | `sudo pacman -S pipewire pipewire-pulse wireplumber` |

Rostrum checks again every few seconds, or press **Retry Now**.

Other messages on this page:

- **PipeWire is too old.** Rostrum needs PipeWire 1.0 or newer with WirePlumber 0.5 or newer.
  Install the latest packages for your distribution, then log out and back in.
- **"Rostrum is not allowed to connect to PipeWire."** Run Rostrum as your own user, not with
  `sudo`.
- **"PipeWire is not answering."** The service may have stopped or crashed. Run the start command
  above.

## The mix could not be created

If PipeWire refuses to create Rostrum's devices, setup shows "PipeWire did not create the mix: …",
or a red banner appears with **Try Again**. Check that PipeWire and WirePlumber are running, then try
again. If the Mixer says **No mix yet**, press **Create Mix**.

## Headphones disconnected

When your saved headphones disappear (unplugged, switched off, Bluetooth dropped), Rostrum shows:

> Headphones disconnected, scene held. Playing through … until they come back.

Rostrum plays your headphone mix on the system default output in the meantime and sends one desktop
notification. Your scene is not changed. When the headphones come back, Rostrum switches back to them
by itself. To pick other headphones, press **Choose Headphones**.

## No mic, or mic disconnected

- **"Mic disconnected. Using … until it comes back."** Rostrum fell back to another mic. It
  switches back when yours returns.
- **"Mic disconnected. Plug it back in or choose another one."** No mic is available.
- The header button reads **No mic** when no microphone is found.

Press **Choose Mic** in the banner, or open the **Devices** page, speak, and pick the mic whose meter
moves.

**Bluetooth headset sounds muffled?** The Devices page warns when a headset is in headset mode
(HSP/HFP). Switch it to A2DP in your desktop's sound settings (**Open Sound Settings**) when you do
not need its mic.

## An app is not on the right bus

Open the **Apps** page. Each app row says where the app is and why. Find the line under the app's
name:

| What the row says | What to do |
| --- | --- |
| "… Automatic assignment is off." | Turn on **Assign automatically**, or assign the app yourself. |
| "… You took it off its bus." | Assign it again, or use **Settings → Apps → Forget skipped apps**. |
| "… No bus receives … yet." | Right-click a bus strip → **Receives Automatically** and choose that kind. |
| "Chose its own output in its settings, so Rostrum leaves it there" | Set the app's output back to its default in the app's own audio settings, or assign it yourself. |
| "Audio tools, OBS and screen readers are never assigned automatically" | This is intended. Assign it yourself if you really want it on a bus. |
| **Unassigned**, with no reason | Rostrum did not recognise the app. Assign it and leave **Always** on. |

**An app is missing from the list.** Apps only appear while they are making audio. Play something in
the app.

**An app with no name.** A banner says "An app is playing audio without a name". Press
**Name It…** to give it a name and a bus.

**An app went to the default output after login.** If the app started before Rostrum, check these:

- Is the app's rule in your **default** scene? Only the default scene's rules are written for apps
  that start before Rostrum.
- Did you just add the rule? PulseAudio apps pick up new rules after your next login. Until then,
  Rostrum moves them once it starts.
- Is Rostrum set to **Launch at login**?

Within a second of Rostrum starting, it should move the app to its bus without the app restarting.
If the app stays on the default output until you restart it, that is a bug; please
[report it](https://github.com/rostrum-audio/rostrum/issues/new/choose) with the Audio routing form.

**"The session manager is not WirePlumber."** Rostrum still routes apps while it is open, but it
does not write rule files, so routes may not survive a reboot.

**A link I made by hand disappeared.** Rostrum manages the links from its own devices to your
hardware outputs. A link you patch by hand from a Rostrum device to a hardware output (in qpwgraph
or Helvum, for example) is removed. Use destinations and the Devices page instead.

## OBS does not record Rostrum, or audio is doubled

Open the **OBS** page and look at **What OBS records right now**. Anything with a warning icon is a
source that skips Rostrum. Press **Set Up OBS…** or **Fix OBS…** to fix it, or follow
**Set it up by hand**. The [OBS Setup](OBS-Setup) page explains each warning.

Common causes:

- **Voice doubled:** OBS records both your hardware mic and Rostrum Mic. Mute the hardware mic
  source.
- **Viewers hear things you kept off stream:** OBS records your headphones or "Default" instead of
  Rostrum Stream Mix.
- **OBS's mic source keeps moving away from Rostrum Mic:** usually Easy Effects. Add OBS to its
  excluded apps.
- **"OBS is running, but its WebSocket server is off."** In OBS, open
  **Tools ▸ WebSocket Server Settings** and tick **Enable WebSocket server**, or close OBS and let
  Rostrum edit its settings directly.

The list only shows sources that are currently playing. Press **Check Again** after changing things
in OBS.

## Global shortcuts do not work

- Rostrum must be running. It can run hidden in the tray.
- Open **Settings → Hotkeys**. A row that says "Also used by “…”" or another warning conflicts with
  something else. That shortcut still works inside Rostrum's window. Pick another combination.
- On desktops other than Plasma, the desktop may need to confirm the shortcuts first.

See [Keyboard Shortcuts](Keyboard-Shortcuts).

## Closing the window quits Rostrum

Rostrum hides to the tray only when your desktop has a system tray. Without one, closing the window
quits. Your mix keeps playing, but apps are no longer moved and hotkeys stop.

## Other apps show an old bus name

The name other programs see is fixed when the device is created. Use **Settings → Advanced →
Rebuild virtual devices**. Audio through Rostrum stops for a moment, and OBS reconnects on its own.

## The log file

Rostrum writes a log to:

```
~/.local/state/rostrum/rostrum.log
```

(If you set `XDG_STATE_HOME`, it is under that folder instead.) **Settings → About → Log file**
shows the exact path. If Rostrum crashes, a backtrace is added to the end of the log. Each automatic
placement is logged too, which helps when an app lands on the wrong bus.

## Resetting Rostrum

To start over with first-time setup:

1. Quit Rostrum (tray → **Quit**, or **Settings → Quit Rostrum**).
2. If you want to keep your scenes, export them first, or keep a copy of the folder in the next step.
3. Move the settings folder aside instead of deleting it:

   ```sh
   mv ~/.config/rostrum ~/.config/rostrum.bak
   ```

4. Start Rostrum. Setup opens again.

This resets settings, scenes and shortcuts. Your audio keeps playing throughout. Two things live
outside that folder and are not reset:

- The rules for apps that start before Rostrum. To clear them, delete the two `50-rostrum.conf`
  files listed in [Files and Folders](Files-and-Folders); the change takes effect at your next
  login.
- The autostart entry, if **Launch at login** was on. Rostrum treats that file as the setting, so
  launch at login stays on until you turn it off in Settings or remove the file.

To recreate only the virtual devices, without touching settings, use **Settings → Advanced →
Rebuild virtual devices**. To remove Rostrum's devices from PipeWire entirely, quit Rostrum and run:

```sh
systemctl --user restart pipewire pipewire-pulse wireplumber
```

## Reporting a problem

Use the [issue forms](https://github.com/rostrum-audio/rostrum/issues/new/choose): **Bug report**,
**Audio routing** (a bus, app rule, headset or OBS capture did the wrong thing), **Accessibility
barrier** or **Feature request**. Include your distribution, desktop, the Rostrum version
(**Settings → About**), and the relevant part of the log. Security problems go to
security@getrostrum.dev, not a public issue.
