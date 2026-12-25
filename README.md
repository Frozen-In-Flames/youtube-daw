# YOUTUBE-DAW

Hidden audio loop workstation built on the YouTube IFrame Player API. Embeddable YouTube loops are loaded into off-screen players and arranged on four stereo lanes: Drums, 808 / Bass, Chords & Keys, and Melody & FX. Only creator-permitted embeds play; videos with embedding disabled (IFrame API errors 101 and 150) are marked on the clip and skipped by master play.

Live demo: https://frozen-in-flames.github.io/youtube-daw/

## How it works

- Single static file, `index.html`. No build step and no backend.
- The YouTube IFrame API creates one hidden 1x1 player per clip, positioned off-screen, so playback is audio-only in the page.
- A built-in library of 14 loops (5 drums, 5 chords, 4 bass) can be filtered by category tab or by search text, BPM, or channel.
- Each clip carries its own start second, end second, playback speed, loop toggle, and volume. A loop monitor checks player position every 200 ms and seeks back to the start point at the end point when looping is on.
- Effective clip volume is master volume multiplied by lane volume multiplied by clip volume, with lane mute and solo applied.
- The metronome is a Web Audio oscillator click, 60 to 180 BPM, accent on the first beat of four.
- Projects save to and load from browser localStorage under the key `youtube_daw_project_v1`, including BPM, master volume, lane controls, library, and clips.

## Controls

- PLAY ALL starts every clip whose embed is permitted. STOP pauses all clips.
- Click a clip play button to start or pause that loop. Click a library play button to audition a loop before adding it.
- Drag a library loop onto a lane, drag a clip between lanes, or use the + button to add a loop to its category lane.
- Lane M mutes a lane, S solos it, and the lane slider sets lane volume. CLR removes all clips from a lane.
- Add any YouTube loop by pasting a watch URL, short URL, embed URL, Shorts URL, or 11-character video ID, with an optional label and category.
- Save, Load, and Clear manage the local project. The status bar shows engine state and the count of active loops.
- The eye icon on a clip opens the original YouTube source in a new tab.

## Starter state

Three clips are pre-placed so the workstation plays immediately: a 120 BPM trap drum loop on Drums, free 808 bass samples on 808 / Bass, and a lofi groove in D minor on Chords & Keys. The metronome defaults to 120 BPM and master volume to 85 percent.

## Notes

- Playback depends on each video owner permitting embedding. Blocked embeds are reported in the interface, not bypassed.
- Loop timing is bounded by IFrame API seek and position reporting granularity, so loop points are musical approximations rather than sample-accurate edits.
- Saved projects live in the browser that saved them. Clearing site data removes them.

Built by Aries Hilton (Frozen In Flames).
