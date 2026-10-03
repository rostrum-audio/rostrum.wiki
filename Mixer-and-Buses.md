The Mixer is Rostrum's main page. This page explains every control on it.

![The Mixer: Headphones and Stream masters, then six buses with faders, mute, solo, destinations and the apps on each bus](https://raw.githubusercontent.com/rostrum-audio/rostrum/main/docs/screenshots/mixer.png)

## Masters

The two faders across the top set the overall level of each mix:

- **Headphones**, "What you hear".
- **Stream**, "What your audience hears". This is the level of **Rostrum Stream Mix**, the device
  OBS records.

Each master has its own mute button. A master multiplies every bus sent to it, so lowering
**Stream** lowers everything on stream without touching what you hear. The global shortcut
**Mute all playback to stream** (Meta+Alt+S) mutes the Stream master. Your mic reaches OBS as a
separate device, so that shortcut does not mute your voice.

## Bus strips

Each playback bus has a strip with:

| Control | What it does |
| --- | --- |
| Name | Click it to rename the bus. |
| Fader and meter | The bus level. Double-click the fader to reset it to 0 dB. The meter turns amber from −12 dB and red from −6 dB. |
| **M** | Mute. A muted strip says "Muted". |
| **S** | Solo. Every other playback strip is silenced and says "Dimmed by solo". |
| Destination | Three buttons: Headphones, Stream, Both. The caption below reads "Headphones only", "Stream only" or "Headphones + Stream". |
| App chips | The apps currently on the bus. See [below](#app-chips). |

Solo is a live monitoring aid. It is never saved in a scene, and nothing is soloed after a restart.

### Fader levels

Fader positions follow a perceptual curve, like pavucontrol: the top of the fader is 0 dB (unity),
and the middle of the fader is about −18 dB. Turn on **Settings → Mixer → Show dB readouts** to
print the level under every fader; with it off, the level shows on hover or focus.

If scrolling the window moves faders by accident, turn off **Settings → General → Scroll to adjust
faders**.

## The Mic strip

The Mic strip is always first, and it works a little differently:

- Its fader is **Gain**, from 0 to 150 %. 100 % (0 dB) leaves your mic as it is.
- It has **M** but no solo, and apps cannot be dropped on it.
- Its destination decides where your voice goes. **Stream** (the default) sends it to OBS through
  **Rostrum Mic**. **Headphones** alone takes your voice off stream and only lets you hear yourself.
  **Both** does both.
- **Sidetone** (hearing yourself) is behind the expander at the bottom of the strip. Turn it **On**
  and raise its volume, which starts at zero. Turning sidetone on adds Headphones to the mic's
  destination; turning it off sets the destination back to Stream.

The mic button in the header does the same things from any page. Click it to mute or unmute.
Right-click it (or press the Menu key) for **Gain**, **Sidetone (hear yourself)**, its volume, and
**Choose Mic…**.

The header button reads **Mic live**, **Mic muted**, **No mic** (no microphone found) or
**Mic offline** (PipeWire is not reachable). The tray icon shows a slashed-mic badge while the mic
is muted.

## App chips

Each app playing into a bus shows as a chip on the strip:

- **Drag** a chip onto another strip to move the app. Drag it onto the empty space between strips
  to take it off its bus; it then plays on your default output, as it would without Rostrum.
- The chip's **options** button offers **Move to** and **Unassign**, so you can do the same from
  the keyboard.
- The **✕** button unassigns the app.
- A chip for an app Rostrum placed by itself explains why in its tooltip.
- When a strip has more apps than fit, **+N more** opens the Apps page showing only that bus.
- An empty strip says **Drop an app here**.

Moving or unassigning apps also changes how Rostrum treats that app later. See
[Apps and Routing](Apps-and-Routing).

## Adding and editing buses

- **Add a bus** with the **+** button (Add Bus) after the last strip. A scene can have at most 12
  buses, including Mic.
- **Right-click a strip** (or focus its fader and press the Menu key) for the items below. On the
  Mic strip only Rename and Color are available.
  - **Rename** (F2 on a focused fader does the same).
  - **Color…**
  - **Receives Automatically**: Games, Voice Chat, Music Players, Stream Alerts, Everything Else,
    or Nothing. Each kind of app goes to at most one bus. The strip shows what it receives, for
    example "Auto: music".
  - **Duplicate**
  - **Remove…**: asks first. Apps on the removed bus go back to your default output.

Bus names, colors, added and removed buses are saved to the current scene right away.

> **Renamed a bus but other apps still show the old name?** The name other programs see is fixed
> when the device is created. **Settings → Advanced → Rebuild virtual devices** recreates the
> devices with the new names. Audio through Rostrum stops for a moment, and OBS reconnects on its
> own.

## The Devices page

The **Devices** page is where you pick your headphones and mic after setup.

- **Headphones**: where you hear the mix. Press **Test** next to a device to play a short chime on
  it. **System default** follows the default device in your desktop's sound settings.
- **Mic**: speak and watch the meters to find the right one.
- **Advanced nodes** lists the virtual devices Rostrum created, with a **Copy name** button for
  each, for use in other apps.

If a Bluetooth headset is in headset mode (HSP/HFP), the page warns that it sounds muffled and
offers **Open Sound Settings**, so you can switch it to A2DP when you do not need its mic.

## Meters and performance

Meters run only while the page that shows them is visible and the window is open. **Settings →
Mixer → Meter speed → Low (uses less power)** halves the update rate. While a mic meter is on
screen, Plasma's microphone indicator shows that Rostrum is listening.

For how the buses are built in PipeWire, see
[docs/audio.md](https://github.com/rostrum-audio/rostrum/blob/main/docs/audio.md).
