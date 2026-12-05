The `rostrum` command can drive the copy of Rostrum that is already running. Use it for Stream
Deck buttons, KDE Connect commands, or your own scripts. The same controls are on the session
D-Bus for programs that prefer it.

With the AppImage there is no `rostrum` command: run the AppImage file with the same options, for
example `~/Applications/Rostrum-0.5.0-x86_64.AppImage --no-start --toggle-mic`.

Nothing listens on the network. D-Bus is local to your desktop session, so only programs running
as you, on this computer, can use these controls.

## Buttons and phone commands

Any tool that can run a command can use these options. Add `--no-start`, so a button does nothing
when Rostrum is not running instead of starting it.

- **KDE Connect:** add a command in the KDE Connect settings for your computer, such as
  `rostrum --no-start --toggle-mic` or `rostrum --no-start --scene "Be Right Back"`, and run it
  from your phone.
- **Stream Deck** (with a Linux Stream Deck app that can run commands): give each button one
  command, such as `rostrum --no-start --action panic_mute` or
  `rostrum --no-start --set-volume music=40%`.
- **OpenDeck:** use Rostrum's own plugin instead (**Settings → Integrations → OpenDeck →
  Install**). With Rostrum 0.5.0 it has eight actions, Toggle mic, Panic mute, Switch scene, Toggle bus
  mute, Volume down, Volume up, Studio Voice and Push to talk, and the mic and bus keys show whether they are muted. See the
  [README](https://github.com/rostrum-audio/rostrum#opendeck).

## Everything else

Every option, exit status, action id, and D-Bus method, property and error is in
[docs/api.md](https://github.com/rostrum-audio/rostrum/blob/main/docs/api.md), with examples. That
page describes the latest code and says which version added each part.
