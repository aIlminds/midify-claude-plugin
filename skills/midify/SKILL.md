---
name: midify
description: Compose playable MIDI scores, edit a song's arrangement, or reopen a saved song in Midify.
---

# Compose and edit in Midify

For a new song, call **Create song** with the complete score. The result opens the player. For a follow-up, call **Edit song** with the current song ID, revision and the requested changes. Use the section and part names in the returned outline. If the user asks for a longer outro, extend the outro conductor and its parts. Preserve the other sections.

Guests can create songs and make three AI edits per song. Pass the entire guest draft ID as the song ID. When the host asks for sign-in, continue the pending request with the same operation key. For a legacy widget draft, use **Sign in to edit with AI** first. To reopen an account song from a new chat, use **Your songs** to find it, then **Open song** with the saved ID.

## A playable two-bar score

```text
%%song title="First Light"
L:1/4
M:4/4
Q:1/4=112
%%track 1 name="Piano" channel=1 program=0
%%section main story="A short rising piano phrase" status=synced
V:conductor
| z4 | z4 |
%%story track=1 text="Rise then settle" role="lead" status=synced
V:1
% @part id=melody
| C D E F | G A B c |
```

Use a quarter note as the duration unit. Each section has one conductor voice whose rests set its length. In four-four time, each bar needs four quarter notes. A track voice starts at the beginning of its section. For example, `| z2 =F2 |` has two beats of rest followed by two beats of F. A chord such as `[[C E G]]4` holds all three pitches for the whole bar.

Write accidentals explicitly. Uppercase `C` is MIDI 60, lowercase `c` is 72, and `C,` is 48. Programs range from 0 to 127. Channels range from 1 to 16. A percussion track uses channel 10 and `percussion=true`. Kick is `C,,`, snare is `D,,`, and closed hi-hat is `^F,,`.

Give each section and lane a short musical story, then write notes that realize it. For a small edit, keep the parts and stories that still fit. Retain held notes across a barline using ties, and adjust expression to swell a sustained note. The full score notation reference in the bundled README covers reusable phrases, automation curves, numbered lanes, overlapping notes and controller changes.
