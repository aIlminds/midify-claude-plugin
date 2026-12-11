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

Give each section and lane a short musical story, then write notes that realize it. For a small edit, keep the parts and stories that still fit. Retain held notes across a barline using ties, and adjust expression to swell a sustained note.

## Reading a Midify arrangement

In this two-bar verse, the electric piano rises through four quarter notes and lands on a sustained C major chord. The drums play two kick-and-snare pairs per bar. Both instruments follow the same conductor.

```text
%%song title="Night Drive"
L:1/4
M:4/4
Q:1/4=118
%%track 1 name="Electric Piano" program=4 channel=1
%%track 2 name="Drums" program=0 channel=10 percussion=true
%%section verse story="A rising piano line settles over a steady backbeat" status=synced
V:conductor
| z4 | z4 |
%%story track=1 text="Lift the melody and soften the final chord" role="lead" status=synced
V:1
% @part id=melody
| !vel84! C D E G | !cc11=72! [[C E G]]4 |
%%story track=2 text="Alternate kick and snare on each beat" role="drums" status=synced
V:2
% @part id=beat
| C,, D,, C,, D,, | C,, D,, C,, D,, |
```

The conductor sets the length of a section. Each track begins at the section start. Within one lane, parts play in order. Independent lanes of a track play together. A half-beat rest is `z/2`. A bar of seven-eight contains seven eighth notes, or three and a half quarter notes.

Inside double brackets, pitches sound together. A trailing hyphen ties a pitch into its next occurrence. For example, `| z2 [[C E G]]2- | [[C E G]]2 z2 |` plays one sustained chord across the barline. Changing velocity affects new note attacks. Use expression for a swell on notes that are already sounding. Sustain pedal, pitch bend and program changes are also available.

For follow-up edits, read the song outline to identify the section, track and part. Bar numbers in an anchored edit begin at one. A time insertion counts quarter notes from the start of the section, beginning at zero. When extending an outro, give the conductor and instruments the same additional duration. Keep reusable phrases, automation curves, instrument assignments and unaffected sections intact.
