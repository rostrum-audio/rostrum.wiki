OBS should record these from Rostrum:

- **Rostrum Stream Mix**, on track 1: every bus you send to Stream or Both, at the level of the
  Stream master.
- **Rostrum Mic**, on tracks 1 and 2: your mic after Rostrum's gain and mute.
- **Rostrum VOD Mix**, on track 2: the saved Twitch VOD, without the buses you leave out of it
  (Music, by default). See [Include in Twitch VOD](#include-in-twitch-vod).

Everything else that records audio in OBS (desktop audio, your headphones, your hardware mic, a
single app) skips Rostrum and doubles your audio. The **OBS** page sets this up for you, checks
that your stream is ready, and shows what OBS actually records.

![The OBS page: stream readiness results, with OBS capture not verified yet](https://raw.githubusercontent.com/rostrum-audio/rostrum/main/docs/screenshots/obs.png)

## One-click setup

First-time setup offers the same one-click setup in its OBS step. You can also do it any time from
the OBS page:

1. Open the **OBS** page.
2. Press **Set Up OBS…** (it reads **Fix OBS…** when the only problem is doubled audio).
3. Read the preview. It lists every change, for example:
   - Switch your mic source to Rostrum Mic. The source keeps its filters, tracks and scenes.
   - Add a Rostrum Stream Mix source to all your scenes, or switch your Desktop Audio device to it.
   - Add a **Rostrum VOD Mix** source on track 2, and turn on **Output → Streaming → Twitch VOD
     Track** using track 2.
   - Mute sources that would double your audio. Each mute has a checkbox, so you can leave one
     alone.
4. Press **Apply**.

Nothing is ever deleted. Muted sources stay in OBS, and **Undo OBS Changes** puts everything back.
When OBS is set up, the page says "OBS is set up: it records Rostrum Mic, Rostrum Stream Mix and
Rostrum VOD Mix." If Rostrum cannot read every OBS audio setting, it says so and changes nothing.

### With OBS running

Rostrum makes the changes live through **obs-websocket**, which is built into OBS 28 and newer.
Rostrum reads the WebSocket port and password from OBS's own settings, so you do not need to enter
them, and it only connects to your own computer (`127.0.0.1`).

### With OBS closed

Rostrum edits OBS's active scene collection directly. It first writes a backup copy next to the
file, named `<collection file>.rostrum-<date>-<time>.bak`, and the changes show up the next time OBS
starts. OBS must have been started at least once; if it has not, the page says "Start OBS once,
then come back here."

## Undo

**Undo OBS Changes** restores each source's previous device and mute state and removes what Rostrum
added. It works whether OBS is running or closed. If OBS is running with its WebSocket server off,
Rostrum asks you to turn the server on or close OBS first.

Undo only puts back what was changed in the scene collection and profile OBS is on now. Changes
made in another one stay recorded and can be undone once OBS is back on it. The Twitch VOD track
setting belongs to the profile and is put back only while OBS is running. If OBS disconnects part
way through, what was not undone yet stays available to undo.

## Stream readiness

**Check Again** on the OBS page runs the stream readiness check. It looks at your controls
(mute, gain and solo), your devices, how channels are linked, and what OBS is capturing, without
changing any setting or playing or recording sound. Each result is **Verified**, **Needs
attention**, **Intentionally excluded/idle** or **Not verified**. The card shows what needs
attention, with a button to fix it (Open mixer, Open devices, Review OBS setup and so on); expand a
result to see the evidence.

Incomplete or old evidence stays **Not verified**, and a bus you excluded on purpose or an idle app
is normal. The check cannot guarantee what a recording or your audience finally hears: make a short
test recording too. The check's scope is described in
[docs/stream-readiness.md](https://github.com/rostrum-audio/rostrum/blob/main/docs/stream-readiness.md).

## What OBS records right now

While OBS is running, the page lists every audio source OBS is recording, read from PipeWire rather
than from OBS's settings, with a check mark for the right ones and a warning for the rest. This
works even without obs-websocket. Typical warnings:

| Warning | Problem |
| --- | --- |
| "…directly: your voice skips Rostrum" | A source records your hardware mic, so your voice would be doubled and Rostrum's mute would not work. |
| "…: everything you hear, off-stream buses included" | A source records your headphones or "Default", so viewers hear buses you keep off stream. |
| "…directly, skipping its bus" | A source records one app, which would be doubled and its bus ignored. |
| A single Rostrum bus | A source records one Rostrum bus, which Rostrum Stream Mix already includes, so viewers would hear it twice. |
| "It's set to Rostrum Mic, but something moved it" | Another tool, often Easy Effects, moved OBS's mic source. Add OBS to Easy Effects' excluded apps. |

Only sources that are currently playing appear in the list. Press **Check Again** to refresh.

## Include in Twitch VOD

Twitch can save your stream as a VOD with different audio from the live stream: OBS sends track 1
live and track 2 to the VOD. Rostrum fills track 2 with **Rostrum VOD Mix**, so music you play
live can stay out of the saved VOD.

Each playback bus has an **Include in Twitch VOD** checkbox. Music is off the VOD by default; Game,
Voice, Alerts and Desktop are on. The mic has no checkbox: Rostrum Mic is on tracks 1 and 2.

| Bus destination | Include in Twitch VOD | Heard on |
| --- | --- | --- |
| Stream or Both | On | Live stream and saved VOD |
| Stream or Both | Off | Live stream only |
| Headphones | Either | Neither |

Switching a Headphones-only bus back to Stream or Both keeps its checkbox as it was. A bus cannot
be named VOD.

**Set Up OBS** adds a named Audio Output Capture, "Rostrum VOD Mix", on track 2; it does not use
Desktop Audio 2. Check these settings in OBS:

- **Settings → Stream:** Service is Twitch.
- **Settings → Output → Streaming:** Twitch VOD Track is on and uses track 2. In Advanced output
  mode, the stream's own Audio Track must be another track, normally 1. In Simple output mode the
  setting appears only with Enable Custom Encoder Settings on. It shows only when the service is
  Twitch, and Enhanced Broadcasting ignores it. With OBS running, Set Up OBS turns it on for you,
  except where that needs the stream's track or custom encoder settings changed.
- **Advanced Audio Properties:** Rostrum Mic has tracks 1 and 2 checked, Rostrum Stream Mix
  track 1, Rostrum VOD Mix track 2. Desktop Audio is off both tracks.

Stream readiness stays **Needs attention** until track 2 is selected and Rostrum VOD Mix is
captured.

Watch out for leaks: Desktop Audio on track 2 puts Music back into the VOD, so leave Desktop Audio
disabled or muted. A local OBS recording uses its own track boxes; track 2 in a recording is the
VOD mix only if the recording is set to track 2.

To check the VOD mix, run a short Twitch stream with music playing. The live replay has the music;
the saved VOD does not.

## Recording tracks

**Recording tracks** on the OBS page records buses on separate tracks of a local OBS recording, so
you can mix them later. It has its own preview and undo, separate from **Set Up OBS**, and works
while OBS is connected and its outputs are stopped. OBS must use Advanced output mode and Standard
recording.

- Track 1 is the Stream Mix and track 2 the VOD Mix. Tracks 3 to 6 capture the buses you choose.
- Empty tracks suggest track 3 Mic, track 4 Game, track 5 Voice and track 6 Music. Tracks that
  already have sources default to **Keep OBS assignments**. Choosing a Rostrum bus replaces that
  track's sources; **Unused** clears the track and turns it off in the recording output.
- **Review Recording Changes…** lists kept tracks, replacements and sources to remove, then
  **Apply Recording Changes**. Rostrum backs up the assignments first, and **Undo Recording
  Changes** puts them back. OBS track names are kept: they are labels, and the sources decide what
  each track records.

What each bus track records:

- The bus itself, before its Headphones and Stream faders, so those levels do not change it; mute,
  balance and ducking do. Headphones-only buses can be recorded too, and recording does not change
  a bus's destination or its Twitch VOD checkbox.
- The mic track records Rostrum Mic, or with Studio Voice on, the filtered mic. After you turn
  Studio Voice on or off, review and apply the recording changes again. Mic mute silences both.
- Panic mute and the Stream master's mute silence the stream and VOD mixes; the separate bus tracks
  keep recording.

Assignments are saved by bus for the OBS scene collection. Reconnecting checks them without
overwriting your own edits in OBS. A matching setup does not prove a recording sounds right: make a
short test recording.

## Set it up by hand

If you prefer, or use another recording app, open **Set it up by hand** on the OBS page. It has a
**Copy** button for each device name. The steps are:

1. In OBS, add an **Audio Output Capture** source (or **Audio Capture (PipeWire)**) to every
   scene, and pick **Rostrum Stream Mix**.
2. In **Settings ▸ Audio**, set **Mic/Aux** to **Rostrum Mic**, or add an **Audio Input Capture**
   with it.
3. Mute every other audio source that records your mic, your headphones (often called "Default")
   or a single app. In **Settings ▸ Audio**, leave Desktop Audio disabled or on Rostrum Stream Mix.
   Never pick a single bus such as Rostrum Desktop or Rostrum Game: the Stream Mix already has it.
4. For separate Twitch VOD audio, add an **Audio Output Capture** source named **Rostrum VOD Mix**
   to every scene, pick Rostrum VOD Mix, and in **Advanced Audio Properties** send Rostrum Mic to
   tracks 1 and 2, Rostrum Stream Mix to track 1 only and Rostrum VOD Mix to track 2 only.

Any recorder that can capture an audio device can record Rostrum Mic and Rostrum Stream Mix. OBS
is not required.

### Check your mic is not doubled

Speak with nothing else playing and watch the OBS Audio Mixer. Exactly one mic meter should move,
and it should belong to a source on Rostrum Mic. If two move, your voice will be doubled on stream;
mute or remove the extra source.

## OBS page messages

| Message | What to do |
| --- | --- |
| OBS isn't installed. | Nothing, if you use another recorder. Follow the manual steps above with it. |
| Start OBS once, then come back here. | Start OBS so it creates its settings, then return. |
| OBS is running, but its WebSocket server is off. | In OBS, open **Tools ▸ WebSocket Server Settings** and tick **Enable WebSocket server**. Or close OBS, and Rostrum will set it up directly. |
| OBS refused the WebSocket password saved in its settings. | If you just changed the password in OBS, press Apply there. Or close OBS, and Rostrum will set it up directly. |
| Rostrum can't reach OBS. | The page shows the error. Check that OBS is still running, then press **Check Again**. |
| Rostrum couldn't read all of OBS's audio settings. | Rostrum changes nothing until it can. Press **Check Again** to retry. |
| The Rostrum nodes are not there yet. Create the mix first. | Press **Create Mix** on the page. |

## While you stream

With **Follow OBS while it runs** on (the default; **Settings → Integrations → OBS**), Rostrum
stays connected to OBS's WebSocket server whenever OBS is open, even with the OBS page closed. It
only reads from OBS, and only on your own computer (`127.0.0.1`). It connects only while an OBS
process is running with its WebSocket server turned on, and it changes nothing in OBS: only the
setup and undo buttons on the OBS page do that.

Turn the switch off and Rostrum talks to OBS only while the OBS page is open.

### LIVE and REC badges

While OBS streams, the header shows a red **LIVE** badge with the time since the stream started.
While OBS records, a **REC** badge shows the recording time (**REC paused** while paused). The times
come from OBS, so they carry on correctly if you restart Rostrum mid-stream. Click a badge to open
the OBS page. The tray tooltip says the same, with the start time, for example "LIVE since 20:04".

### Go-live warnings

With **Warn me when a stream starts with a problem** on (the default, in **Settings →
Integrations → OBS**; it needs **Follow OBS while it runs**), Rostrum checks your mix when a stream
starts, or when it connects to a stream that is already running. It warns you if:

- Your mic is muted, at zero, or its destination leaves out Stream.
- Nothing reaches the stream: the Stream master is muted or at zero, or every bus sent to Stream is
  muted, at zero or silenced by solo.
- OBS is not recording **Rostrum Stream Mix** or **Rostrum Mic**.

You get one red banner, for example "You're live, but: Your mic is muted or kept off the stream.",
and one desktop notification, "Check your stream audio". The banner offers **Unmute Mic**,
**Open Mixer** or **Open OBS Page**, depending on the problem, and **Dismiss**. Each problem drops
off the banner once you fix it, and the banner goes away when the stream stops. A problem that
starts later in the stream (for example muting your mic on purpose) does not raise a new warning.

### After a PipeWire restart

If PipeWire restarts (after an update, or with `systemctl --user restart pipewire`), Rostrum
rebuilds the mix, but OBS's audio sources do not reconnect by themselves. With the same switch on,
Rostrum shows a banner and a notification: "PipeWire restarted, and OBS did not pick Rostrum back
up. Restart OBS to restore …". Restart OBS; sources set up by **Set Up OBS** then find Rostrum's
devices by name again.

## When OBS switches scenes

After setup, OBS gets one stream mix that is the same in every OBS scene. If you used to mute a
source in some OBS scenes and not others, do that with Rostrum scenes instead, and let OBS switch
them for you.

Under **When OBS switches scenes** on the OBS page, Rostrum lists your OBS scenes. The one viewers
see now is marked **On program**. For each OBS scene, pick a Rostrum scene, or **No change**. When
OBS puts a mapped scene on program, Rostrum loads the Rostrum scene at once, and a message names
both, for example "OBS switched to “BRB”, so Rostrum loaded “Be Right Back”."

- The switch never asks first, even with **Confirm before switching scenes** on, because a dialog
  during a live scene change would be worse. With **Save scene changes automatically** on, the
  current scene is saved first. With it off, fader moves you have not saved are discarded, and the
  page says so.
- Nothing happens when Rostrum first connects, only when OBS changes scene.
- An OBS scene you renamed or deleted shows as "(not in OBS)" with a **Forget** button.
- OBS has to be running for its scenes to show ("Start OBS to see its scenes."). Mapping works while
  Rostrum follows OBS; with **Follow OBS while it runs** off, the page says "Rostrum only follows
  OBS while this page is open." and offers **Follow OBS While It Runs**.

Your OBS audio filters are not affected by any of this: when Rostrum switches your existing mic
source to Rostrum Mic, the source keeps its filters. With [Studio Voice](Studio-Voice) on, Rostrum
Mic is already filtered, so you may want to turn OBS's noise suppression off. Do not add **Rostrum
Filtered Mic** to OBS as well: it is the same voice again, and Set Up OBS treats it like a second mic
source.

## More detail

How the plan is built, what is recorded for undo, and how Rostrum follows OBS while it runs:
[docs/audio.md, OBS](https://github.com/rostrum-audio/rostrum/blob/main/docs/audio.md#obs).
