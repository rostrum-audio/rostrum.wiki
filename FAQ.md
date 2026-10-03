Short answers. Each links to the page with more detail.

### Does Rostrum work on GNOME, or on X11?

It is meant to. Rostrum targets any current Linux desktop running PipeWire and WirePlumber. It is
developed and tested on KDE Plasma 6 on Wayland; GNOME and other desktops are in scope but get less
testing, and X11 is a fallback. Two things differ outside Plasma:

- **Global shortcuts** go through the desktop's global shortcuts portal instead of KDE's shortcut
  service. That path is untested so far. Rostrum does not grab keys directly on X11.
- **The tray** needs a desktop that shows a system tray. Without one, closing the window quits
  Rostrum instead of hiding it, and "Start in tray" is unavailable.

Reports from other desktops are welcome.

### Do I need PulseAudio?

No. Rostrum needs PipeWire 1.0 or newer with WirePlumber 0.5 or newer. Apps that use PulseAudio
still work through PipeWire's PulseAudio service (`pipewire-pulse`). See
[Installation](Installation#requirements).

### Is there a package, Flatpak or AppImage?

Not yet. Rostrum is built from source for now. The current version is 0.1.0. See
[Installation](Installation).

### Does Rostrum replace OBS's audio filters?

No. Rostrum mixes and routes: faders, mute, solo, destinations, mic gain and sidetone. It has no
noise suppression, compressor or other effects. Keep your filters in OBS on the source that records
**Rostrum Mic**. When **Set Up OBS** switches your existing mic source to Rostrum Mic, the source
keeps its filters, tracks and scenes. See [OBS Setup](OBS-Setup).

### Do I need OBS?

No. Any app that can record an audio device can record **Rostrum Mic** and
**Rostrum Stream Mix**. The OBS page just makes OBS setup one click.

### Does Rostrum change my WirePlumber configuration?

No. Rostrum writes nothing to `~/.config/wireplumber/` and ships no WirePlumber scripts. Outside its
own folders it writes only two PipeWire rule files, so apps that start before Rostrum land on their
bus:

- `~/.config/pipewire/pipewire-pulse.conf.d/50-rostrum.conf`
- `~/.config/pipewire/client.conf.d/50-rostrum.conf`

Plus the autostart entry while Launch at login is on, and OBS's scene collection if you run
**Set Up OBS** while OBS is closed. See [Files and Folders](Files-and-Folders).

### Will Rostrum change my default output or mic?

No. Rostrum reads your desktop's default devices but does not change them, and its own devices are
set up so that WirePlumber should not pick one as the system default. Rostrum only sends its
headphone mix to the headphones you chose, and takes your voice from the mic you chose.

### What happens if Rostrum quits or crashes?

Your audio keeps playing. The buses live in PipeWire, not in the Rostrum process. Apps stay on their
buses at the levels they had. What stops is the live part: new apps are not moved, and hotkeys and
the tray stop. If Rostrum's buses are removed (for example after restarting PipeWire), apps fall back
to your default output. Rostrum never leaves an app silent.

### Does Rostrum work with Discord, Steam games and Wine games?

Yes. Discord (and clients like Vesktop) is recognised as voice chat, Steam games are recognised by
their Steam app ID, and Wine and Proton games by their program. Games that report no name get a banner
so you can name them once. See [Apps and Routing](Apps-and-Routing).

### Can I set a volume for one app?

Yes. Each app on the Apps page has its own **Volume** slider, on top of its bus fader. It is saved
with the app's rule.

### How many buses can I have?

Up to 12 per scene, including Mic. See [Mixer and Buses](Mixer-and-Buses).

### Why isn't solo saved?

Solo is a live monitoring aid for checking one bus, not part of the mix you want to recall. Rostrum
never writes it to a scene, so nothing is soloed when you load a scene or restart.

### Does Rostrum need root?

No. It runs as your user and writes only to your home folder.

### Does Rostrum send any data?

Only an optional daily update check and, in official builds, crash reports if you allow them. Copies
built from source have no crash reporting. See [Privacy and Crash Reports](Privacy-and-Crash-Reports).

### Is Rostrum translated?

Not yet. The interface is prepared for translation, but no translations ship.

### Where do I report a bug or ask for a feature?

Use the [issue forms](https://github.com/rostrum-audio/rostrum/issues/new/choose), or email
hello@getrostrum.dev. See [Contributing](Contributing).
