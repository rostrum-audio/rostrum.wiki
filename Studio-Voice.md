Studio Voice cleans up your voice before anyone hears it: it reduces fan, keyboard and room noise,
cuts rumble, tames harsh s sounds, evens out your level and catches peaks. It is off until you turn
it on. When it is on, your stream and the apps you talk in (Discord, browsers) all hear the same
clean voice. Before Rostrum 0.3.0 this was called Mic Filters.

![The Studio Voice page: the on switch, the mic, the sound presets, Check Your Mic and who gets the filtered mic](https://raw.githubusercontent.com/rostrum-audio/rostrum/main/docs/screenshots/micfilters.png)

## Turning it on

Open **Studio Voice** in the sidebar and turn on **Studio Voice**, or press **FX** on the Mic strip
of the Mixer (right-click FX to set it up). The page says "Starting…" for a moment, then "Running
inside PipeWire, so it keeps working while Rostrum is closed. Adds about 20 ms of delay while noise
removal is on."

Your mic itself, and your desktop's default input, are never changed. Apps are moved to a device
called **Rostrum Filtered Mic**. That device stays up while the mix runs: with Studio Voice off, or
if it cannot run, it carries your plain mic, so an app or OBS source set to it never goes silent
when you toggle FX.

You can also switch Studio Voice with a hotkey (**Studio Voice on or off** in Settings → Hotkeys),
with `rostrum --action toggle_mic_filters`, or over D-Bus. See
[Command Line and D-Bus](Command-Line-and-D-Bus).

Studio Voice is a setting, not part of a scene: switching scenes never changes how your voice
sounds.

To hear the result, press **Check Mic** under **Check Your Mic** and talk for 5 seconds: the
recording plays back in your headphones as your stream mic sends it, and Rostrum says whether the
level is right. Change a setting and check again to compare. **Hear yourself live** there lets you
hear the filtered mic as you talk.

## Sounds

Pick a **Sound** to start from:

| Sound | What it does |
| --- | --- |
| **Natural** | Lighter cleanup. Reduces rumble and noise, keeps your voice close to the mic. |
| **Studio** (default) | Clean, clear and even: for most mics and desks. |
| **Noisy desk** | Stronger cleanup for fans, keyboards, AC and busy rooms. |
| **Broadcast** | Close, dense radio sound with heavier compression. It is under **Advanced → Character**. |

Change any setting and the sound reads **Custom**: your own settings, which picking a sound
replaces. Each filter's **More settings** has a **Reset** button that puts that filter back to the
Studio sound's settings.

## The filters

**Advanced** shows every filter. They run in this order:

| Filter | What it does |
| --- | --- |
| **Rumble filter** | Cuts hum, desk thumps and handling noise below your voice (80 Hz by default). **Steeper cut** cuts harder, for strong hum or a boomy room. |
| **Noise removal** | Reduces fans, keyboards, traffic and room noise while you talk, using RNNoise. Adds 20 ms of delay. **Strength** below 100 % lets a little background through, which can sound more natural. **Mute when not talking** (off by default) silences the mic while noise removal is unsure that you are talking. |
| **Noise gate** | Off by default. Turns the mic down between phrases. Noise removal usually does this better; the gate helps with noise it cannot remove. |
| **Tone** | A gentle EQ: less boom and mud, more clarity and air. |
| **De-esser** | Tames harsh s and sh sounds so clarity does not turn sharp. |
| **Compressor** | Evens out loud and quiet speech, so your voice sits at a steady level. **Makeup gain** raises it again. |
| **Limiter** | A safety net: shouts and laughs never go above the ceiling (−1 dB by default), so they do not clip. |

Settings take effect at once, so you can adjust them while you talk. Noise removal works when
PipeWire runs at 48 kHz, which is the usual setting; at other rates it lets audio through
untouched and the other filters still work.

**Mic gain.** The Mic strip's gain is applied after the filters, to your stream mic only. If you
raise it above 100 %, the limiter works harder than it should, and the page warns you. Turn the gain
down on the Mixer and raise the compressor's **Makeup gain** instead.

## Which apps hear Studio Voice

**Filter the mic for** sets the default:

- **The stream and every app** (default). Discord, browsers and other apps that record your mic get
  Studio Voice. Audio tools and recorders (Audacity, DAWs, mixers) keep your plain mic, because
  they usually have their own processing.
- **Only the stream**. Apps record your plain mic.

The **Apps** list below shows every app that is recording your mic right now, and whether it hears
Studio Voice or your plain mic. Flip an app's switch to change it. Rostrum remembers your choice
for that app, and keeps it while the app is closed ("Not running. Your choice is kept for next
time."), so it applies next time too. Changing an app moves it straight away, without leaving a
call.

Some things are never moved:

- **OBS.** OBS records **Rostrum Mic**, which is already filtered. See [OBS](#obs) below.
- An app where you picked a mic yourself. If you choose **Rostrum Filtered Mic**, or any other
  input, in an app's own settings, Rostrum leaves it there. Moving an app by hand in another mixer
  is respected too.

Rostrum's mic mute also silences Rostrum Filtered Mic, so call apps using it follow the mixer's mute.
Apps that record your hardware mic directly keep their own mute controls.

## OBS

You do not need to change anything in OBS. **Rostrum Mic**, the device OBS records, carries the
filtered voice whenever Studio Voice is on, with your mic gain and mute.

Do not add **Rostrum Filtered Mic** to OBS as well: OBS would record your voice twice. The OBS page
flags such a source, and **Set Up OBS** fixes it. The exception is the mic track that
**Recording tracks** on the OBS page sets up, which goes only to its own recording track (see
[OBS Setup](OBS-Setup#recording-tracks)). If you already use OBS filters such as noise
suppression on your mic source, you can keep them, but two noise removers in a row rarely sound
better than one; try turning the OBS one off.

## If Rostrum quits or crashes

Studio Voice runs inside PipeWire, not in Rostrum. If Rostrum quits or crashes, apps keep the
filtered mic with your last settings. When Rostrum starts again it picks them up without moving
any app.

If PipeWire itself stops twice right after Studio Voice starts, Rostrum turns it off to keep your
audio working, and says so in a notification ("Studio Voice turned off"). Your mic keeps working
without filters. Turn Studio Voice back on on its page when you are ready to try again, and please
[report it](https://github.com/rostrum-audio/rostrum/issues/new/choose) with your log file.

## When it is not available

If Studio Voice cannot run, the page says "Studio Voice is not available" and why, and the rest of
Rostrum works as usual. Builds made with `-DROSTRUM_RNNOISE=off` have no noise removal; the page
then leaves that filter out.

Everything runs on your computer. No audio is recorded, stored or sent anywhere.

## More detail

How the filter chain is built, how apps are moved and what is kept when Rostrum quits:
[docs/audio.md, Mic filters (Studio Voice)](https://github.com/rostrum-audio/rostrum/blob/main/docs/audio.md#mic-filters-studio-voice).
