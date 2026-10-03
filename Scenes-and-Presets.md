A scene is a saved state of the whole mix. Switching scenes changes every level, mute and
destination at once, so you can go from gameplay to a break to a chat segment with one key press.

## What a scene holds

| Saved in a scene | Not saved in a scene |
| --- | --- |
| Bus faders, mutes and destinations | Solo (it is a live monitoring aid only) |
| Headphones and Stream master levels and mutes | Your headphones and mic choice (those are in Settings) |
| Mic gain, mute and sidetone level | Global settings and shortcuts |
| The bus list: names, colors, what each bus receives | |
| App rules and per-app volumes | |

Rostrum starts with one scene, **Live**.

## Saving: automatic or manual

**Settings → General → Save scene changes automatically** is on by default.

- **On:** fader, mute and destination changes save to the live scene about a second after you
  make them, and also before a scene switch and when Rostrum quits. You never need to press Save.
- **Off:** level changes stay unsaved until you press Save. The scene switcher in the header shows
  that faders have moved since the last save, and switching to another scene throws those moves
  away. Turn on **Confirm before switching scenes** to be asked first; the dialog offers
  **Save and Switch**, **Switch** and **Cancel**.

Either way, bus names, colors, added or removed buses, and app rules are saved to the current scene
straight away.

To save by hand: Ctrl+S, **Save Scene** in the header menu or the scene switcher, or
**Save Scene As…** in the scene switcher to keep the current mix under a new name.

## Switching scenes

- **Header:** click the scene switcher and pick a scene.
- **Scenes page:** select a scene and press **Load**, double-click it, or press Enter.
- **Tray:** the **Scenes** submenu, or **Next Scene**.
- **Global shortcuts:** Meta+Alt+PgUp and Meta+Alt+PgDown for the previous and next scene, and
  Meta+Alt+1 to Meta+Alt+4 for the first four scenes in the list. See
  [Keyboard Shortcuts](Keyboard-Shortcuts).

Selecting a scene on the Scenes page does not change your mix. Only Load (or the header, tray and
shortcuts) does, so browsing scenes during a stream is safe.

## The Scenes page

The list shows each scene with a short summary, for example "6 buses, Music → Stream, mic muted,
2 app rules". The live scene is marked **Live**, and the default scene is marked **Default** with a
star.

| Button | What it does |
| --- | --- |
| **Load** | Switch to the selected scene. |
| **New** | **Empty Scene…** or a scene **From a Preset** (see below). |
| **Duplicate** | Copy the selected scene, named "… copy". |
| **Rename** | Rename the selected scene. Names must be unique, ignoring case, and at most 64 characters. |
| **Set as Default** | The default scene loads when Rostrum starts, and its app rules are the ones written for apps that start before Rostrum. |
| **Delete** | Remove the scene file. Deleting the live scene switches to the default scene. You cannot delete the last scene. |
| **Export…** / **Import…** | In the toolbar's overflow menu. See [below](#import-and-export). |

An **Empty Scene** has the six default buses at their default levels and **no app rules**, so apps
fall back to automatic placement while it is live. To keep your buses and rules in a new scene, use
**Duplicate** or a preset instead.

## Presets

**New → From a Preset** creates a scene from the live one. It keeps your buses, their names and
colors, and your app rules. Only levels, mutes and destinations come from the preset.

| Preset | Description in the app |
| --- | --- |
| **Gaming** | Game and voice chat on stream, music low under your voice. |
| **Just Chatting** | Your voice up front with music as a bed. Game muted. |
| **Music Stream** | Music at full level on stream. Voice chat only in your headphones. |
| **Podcast** | Guests on Voice at full level. Game, music and alerts muted. |
| **Be Right Back** | Mic muted and music on stream. Voice chat stays in your headphones. |

### What each preset sets

Presets apply to buses by **what they receive automatically**, not by name. A bus that receives
games gets the Game column even if you renamed it. Buses set to receive Nothing keep their levels.
Levels are approximate dB.

| Preset | Game | Voice | Music | Alerts | Desktop | Mic |
| --- | --- | --- | --- | --- | --- | --- |
| Gaming | Both, 0 dB | Both, −4 dB | Stream, −18 dB | Both, −6 dB | Both, −6 dB | Live |
| Just Chatting | Both, muted | Both, −4 dB | Both, −16 dB | Both, −6 dB | Both, −3 dB | Live |
| Music Stream | Both, muted | Headphones, −6 dB | Both, 0 dB | Both, −13 dB | Headphones, −6 dB | Live |
| Podcast | Both, muted | Both, 0 dB | Stream, −18 dB, muted | Both, −6 dB, muted | Headphones, −6 dB | Live |
| Be Right Back | Both, muted | Headphones, −4 dB | Both, −6 dB | Both, −6 dB | Headphones, −6 dB | Muted |

In every preset, both masters go to 0 dB and are unmuted, and the mic keeps its gain. Creating a
scene from a preset does not change the live mix; load the new scene when you want it.

## Import and export

- **Export…** writes every scene into one `.toml` file. It is a good backup before you delete or
  experiment.
- **Import…** reads such a file and adds its scenes. It never overwrites: if a name is taken, the
  imported scene gets a number added, for example "Live 2".

Scenes are stored one per file in `~/.config/rostrum/scenes/`. See
[Files and Folders](Files-and-Folders).

## More detail

The scene file format and the save rules are in
[docs/audio.md, Files](https://github.com/rostrum-audio/rostrum/blob/main/docs/audio.md#files). The
preset values are defined in
[src/core/ScenePresets.cpp](https://github.com/rostrum-audio/rostrum/blob/main/src/core/ScenePresets.cpp).
