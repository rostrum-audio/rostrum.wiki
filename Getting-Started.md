This page walks through first-time setup and explains the ideas the rest of Rostrum is built on:
buses, the two mixes, and destinations. It takes about five minutes.

If you have not installed Rostrum yet, start with [Installation](Installation).

## First-time setup

The first time Rostrum starts, it opens **Setup** with seven steps listed on the left. Every
choice applies as soon as you make it, and everything can be changed later in Settings.

![First-time setup, step 1 of 7: a step list on the left, and how apps go to buses and buses go to your headphones and to OBS](https://raw.githubusercontent.com/rostrum-audio/rostrum/main/docs/screenshots/wizard.png)

| Step | What you do |
| --- | --- |
| 1. Welcome | A short overview. Press **Get Started**. |
| 2. Headphones | Pick your headphones. Press **Test** to play a short chime only on that device: the first note on the left, the second on the right, so you can check both ear cups. |
| 3. Mic | Speak and watch the meter under each mic, then pick yours. **Mute Mic** here does the same as the mic button in the header (and Ctrl+M). |
| 4. Apps and Buses | Choose whether to **Put apps on buses automatically**, and see which kind of app each bus receives and where it goes. |
| 5. Startup | **Launch Rostrum at login** (recommended) and **Start hidden in the tray**. This step also shows the first three hotkeys. |
| 6. Privacy and Updates | Crash reports and update checks. In builds without crash reporting (including copies you build yourself) this step is called **Updates** and only has the update switches. See [Privacy and Crash Reports](Privacy-and-Crash-Reports). |
| 7. Ready | Each choice in one list. Click one to go back and change it, then press **Create Mix**. |

**Create Mix** adds Rostrum's buses to PipeWire and opens the Mixer. If PipeWire cannot create
them, the Ready step says why; check that PipeWire and WirePlumber are running and try again.

**Skip Setup** keeps the choices you have made so far, uses the defaults for the rest, and goes
straight to the Mixer.

### Why launch at login?

Your mix keeps playing while Rostrum is closed, but apps find their bus and hotkeys work only while
Rostrum runs. Launching at login means the mix is ready before Discord or OBS start. With
**Start hidden in the tray** on, Rostrum waits in the tray instead of opening its window. That
option needs a system tray, and is unavailable if your desktop does not show one.

## The main window

- The **header** has the scene switcher on the left, and on the right the mic button (it reads
  **Mic live** or **Mic muted**) and the menu.
- The **sidebar** opens the pages: Mixer, Apps, Scenes, Devices, OBS and Settings.
- The **status bar** shows your headphones, your mic, and the PipeWire connection
  (**PipeWire OK** when all is well).

Closing the window keeps Rostrum running in the tray, if your desktop has one. Quit from the tray
menu, from the header menu, with Ctrl+Q, or with **Settings → Quit Rostrum**.

## Buses

A bus is a fader that a group of apps plays into. Rostrum starts with six:

| Bus | Receives automatically | Default destination |
| --- | --- | --- |
| Mic | Your mic (no apps) | Stream |
| Game | Games | Both |
| Voice | Voice chat | Both |
| Music | Music players | Stream |
| Alerts | Stream alerts | Both |
| Desktop | Everything else that Rostrum recognises | Both |

Each bus has a fader, **M** (mute) and **S** (solo), and a destination. You can rename buses, change
their colors, choose what kind of app each receives, and add more, up to 12 in total. See
[Mixer and Buses](Mixer-and-Buses).

## Two mixes: Headphones and Stream

Rostrum builds two mixes from the same buses:

- **Headphones**, "What you hear": the mix that plays in your headphones.
- **Stream**, "What your audience hears": the mix OBS records, as a device called
  **Rostrum Stream Mix**.

Each has a master fader at the top of the Mixer. Your mic does not go through the Stream mix. It
reaches OBS separately, as a device called **Rostrum Mic**, after Rostrum's gain and mute.

## Destinations

Each bus has three destination buttons:

| Destination | Caption under the strip | Result |
| --- | --- | --- |
| Headphones | Headphones only | You hear it; your audience does not. |
| Stream | Stream only | Your audience hears it; you do not. |
| Both | Headphones + Stream | Everyone hears it. |

The defaults mean that music plays for your viewers without playing in your ears, and everything
else goes to both. For the Mic bus, sending it to Headphones means hearing yourself (sidetone),
which is off by default.

## Put your first apps on buses

Start Discord, a game and Spotify. Rostrum recognises most apps and puts them on the matching bus
by itself. Each one appears as a chip on its bus strip. To move an app, drag its chip onto another
bus. For everything else about routing, see [Apps and Routing](Apps-and-Routing).

## Add Rostrum to OBS

Open the **OBS** page and press **Set Up OBS…**. Rostrum shows a preview of every change before it
makes it, and **Undo OBS Changes** puts OBS back as it was. See [OBS Setup](OBS-Setup).

## Next steps

- Learn the strip controls: [Mixer and Buses](Mixer-and-Buses).
- Make scenes for different parts of your stream: [Scenes and Presets](Scenes-and-Presets).
- Learn the hotkeys: [Keyboard Shortcuts](Keyboard-Shortcuts).
