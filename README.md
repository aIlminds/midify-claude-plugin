# Midify

Compose and edit playable MIDI scores in Claude. Claude writes notes, instruments, tempo and sections as text. Midify compiles the score into MIDI events and displays them in a piano roll. Press Play to hear the notes through a SoundFont synthesizer. WAV export renders those instruments. The plugin does not call an audio-generation or vocal model.

## Try it in Claude

1. Ask “Create an EDM groove with pulsing synths.” Open the player and press Play.
2. In the same chat, ask “Give the outro another eight bars.” Review the changed notes in the player.
3. After saving a song to your Midify account, start a new chat and ask “Open the last song I saved in Midify.” The song opens from your library.

## Accounts and troubleshooting

Guests can create drafts and make up to three AI edits per song. Guest drafts expire three days after the last save. Sign in when prompted to continue editing and save the song to your library. Use **Open in Midify** for MIDI and WAV export.

If Claude cannot find the player or your saved songs, enable the Midify connector for the chat. For library access, connect the account you used to save the song. The connector sends the score and requested changes to Midify’s hosted service.

[Privacy](https://ailmind.com/midify-privacy/) · [Terms of service](https://ailmind.com/midify-terms/) · [Support and security reports](https://ailmind.com/contact/)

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
