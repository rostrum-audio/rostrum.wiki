Rostrum has two kinds of shortcuts: **global shortcuts**, which work from any app while Rostrum
runs, and **in-app keys** for driving the window from the keyboard.

## Global shortcuts

| Action | Default |
| --- | --- |
| Mute mic | Meta+Alt+M |
| Mute all playback to stream | Meta+Alt+S |
| Previous scene | Meta+Alt+PgUp |
| Next scene | Meta+Alt+PgDown |
| Load scene 1 | Meta+Alt+1 |
| Load scene 2 | Meta+Alt+2 |
| Load scene 3 | Meta+Alt+3 |
| Load scene 4 | Meta+Alt+4 |

Meta is the Super or Windows key.

- **Mute mic** toggles your mic, the same as the header button and the tray menu.
- **Mute all playback to stream** toggles the Stream master. Your mic is a separate device, so your
  voice stays on stream.
- **Previous scene** and **Next scene** wrap around the scene list.
- **Load scene 1–4** loads the scene at that position in the Scenes page list. If there is no such
  scene, Rostrum says so.

Global shortcuts only work while Rostrum is running (it can run hidden in the tray).

### Changing them

Open **Settings → Hotkeys**. Click a shortcut, then press the new keys. A shortcut needs at least one
modifier key, such as Ctrl, Alt or Meta. Backspace or the clear button removes a shortcut, and the
reset button next to it restores the default.

On KDE Plasma, Rostrum's shortcuts also appear in **System Settings → Keyboard → Shortcuts**, and you can rebind
them there too.

On other desktops, Rostrum registers them through the desktop's global shortcuts portal. The desktop
may ask you to confirm them. This path has not been tested yet; reports are welcome.

### When a shortcut does not work globally

If another app or the desktop already uses a key combination, the Hotkeys row says so, for example
"Also used by “…”", or explains why the desktop refused it. That shortcut still works while
Rostrum's window is focused. Pick a different combination to make it global again.

## In-app keys

| Where | Key | Action |
| --- | --- | --- |
| Any page | F6 / Shift+F6 | Move focus between the header, the sidebar and the page |
| Any page | Ctrl+S | Save the scene |
| Any page | Ctrl+M | Mute or unmute the mic |
| Any page | Ctrl+Q | Quit |
| Bus fader | Up / Down (or Right / Left) | Level up or down 1 % |
| Bus fader | Page Up / Page Down | Level up or down 10 % |
| Bus fader | M / S | Mute / solo |
| Bus fader | 1 / 2 / 3 | Send to Headphones / Stream / Both |
| Bus fader | F2 | Rename the bus |
| Bus fader | Menu key | Open the bus's menu |
| Master fader | Right / Left | Level up or down 1 % |
| Master fader | Page Up / Page Down, M | Level up or down 10 %, mute |
| Sidebar | Arrow keys, then Enter or Space | Choose and open a page |
| Scene switcher, header menu | Enter or Space | Open the menu |
| Scenes page | Enter | Load the selected scene |
| Renaming | Escape | Cancel |
| Settings → Hotkeys | Backspace | Clear the focused shortcut |

A focused fader shows its keys in a tooltip. With the mouse, double-clicking a fader resets it to
0 dB.

### Keyboard-only workflow

Every Mixer task can be done without a mouse. For example, to set Game to −6 dB, mute it and send it
to the stream only: press F6 until focus reaches the page, Tab to the Game fader, press Page Down
twice, then M, then 2, then Ctrl+S to save.

Dragging app chips is mouse-only, but each chip has an options button with **Move to** and
**Unassign**, and every app on the Apps page has an **Assign** or **Move** button.

## Accessibility

Rostrum aims to be fully usable with a keyboard and a screen reader (Orca). What works today and the
known limitations are in
[ACCESSIBILITY.md](https://github.com/rostrum-audio/rostrum/blob/main/ACCESSIBILITY.md). To report
a barrier, use the
[accessibility issue form](https://github.com/rostrum-audio/rostrum/issues/new?template=accessibility.yml).
