# Laby4 Voicechat on lunar — First Release

Voice chat for **Lunar Client's Forge-enabled Minecraft 1.8.9 profile**, built to
talk with players using LabyMod voice chat. This is an **experimental first
release**: voice connectivity has been tested in Lunar, but different systems may 
encounter unexpected bugs/connectivity issues.

## Install

1. Use Lunar Client's **Minecraft 1.8.9 Forge** profile.
2. Download `Laby4VoiceForge-1.0.0.jar` and add it under **Mods** in
   the profile's settings, or simply drag it into content from your file explorer
3. Join a server and use an authenticated Minecraft account. The top-left
   voice status will show whether voicechat is connected.

## How to use it

| Action | Default |
| --- | --- |
| Settings | V (default) |
| Push to talk | Caps lock (defualt) |
| Connect or disconnect voice | Assign under Minecraft **Controls → Laby4 Voice** (unbound by default) |
| Mute someone's voice | `/mute vc <username>` (player must be in the server's player list) |
| Unmute someone's voice | `/unmute vc <username>` or open **Settings → Muted players** and click **Unmute** |
| Set a player's volume | `/volume set <username> <1-200>` (100 is the default; player must be in the server's player list) |

In the settings screen, adjust your listening **range** (8–128 blocks),
**volume** (0–200%), **spatial stereo or centered mono**, and whether to show
the speaker list and name-tag microphones. You can also rebind push to talk
there or under Minecraft Controls. Preferences are saved in
`config/laby4voice.json`.

Voice mutes are local to your client and saved by player UUID, so they persist
across restarts and username changes. The muted-player list shows names and
heads; players no longer online may show a default head until their skin is
available. Ordinary server `/mute` and `/unmute` commands (without `vc`) are
passed through to the server.

Individual player volume is also saved by UUID and multiplied by your main
volume setting and distance fade. Use `/volume set <username> 100` to restore
the default. Muted players stay silent regardless of their volume setting.

Voices should fade as players move away and reach silence at the selected
range. A **green** microphone means recent audio activity, not a direct reading
of another player's physical push-to-talk key; **gray** means idle.

## First-release notes

This build uses an Opus jitter buffer and packet-loss concealment to reduce
audio dropouts, and accepts speakers sending different Opus packet lengths
(10, 20, 40, or 60 ms). It cannot repair audio that is already distorted by
another player's microphone or connection. It has **not been verified across
every Lunar setup, microphone, or server**. If you hear glitches or see misplaced icons, note the
Minecraft/Lunar version, what happened, and whether it affects speaking,
listening, or both. Microphone device selection and draggable HUD positioning
are not available yet. Channels are not part of this release. Contact @m_dic
on discord or @mylifeisawreck on telegram with bugs.

LabyMod 3 uses an older voice addon and protocol than LabyMod 4. The updated
decoder supports different Opus packet durations, but mixed-version audio
still needs an in-game test; it is not guaranteed to fix every LabyMod 3 mic.
Playback also tolerates non-consecutive packet numbers from older voice
clients instead of interpreting every number skipped as missing speech.

## Source code

The source code will likely never be posted, but if someone wishes to purchase it
and make their own fork contacts are above. As for myself, for every 100$ my BTC wallet
goes up I will add support for another client. (add discord @m_dic with txid and client you want)
adress - bc1qnuluvqy903ul0q2dy7rmddah2lc6ukd20yhxh2

This is an independent Forge project, not an official Lunar Client or LabyMod
release.
