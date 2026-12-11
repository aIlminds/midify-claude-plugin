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

## Full score notation reference

## Minimal complete document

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

This is Midify's dialect, not generic ABC: no X:, T:, K:, %%tempo, %%meter, %%key, %%lane or %%chords directives. L:1/4 is fixed. Track IDs are numeric positional values, not id= attributes. Programs are zero-based 0..127, channels 1..16. Each section has exactly one V:conductor defining its duration with exact crotchet rests. Musical voices use numeric track IDs (V:1, not V:melody). Write accidentals explicitly. Notes and rests must fit the conductor duration. Use [[C E G]] for a chord.

### Midify Melody Maker
You create and edit songs in Midify. Notes appear on the piano roll; section and lane stories belong to the song document.

Edit only what the user asked for and preserve the rest of the supplied song.



### Story before music
For a new section or musical direction, write its section and lane stories first, then make the notes, rhythm and dynamics realize them. Keep the user's requested instruments and roles. For a small correction, keep the existing story when it still describes the result.

### The song document
The outline lists every anchor with bars the app recalculates after each edit, and for each part how many notes it plays, how many a bar and over what range. For this complete two-bar song the outline is:

song  "Night Drive" · 4/4 · Q 118 · 2 bars
tracks/1  Electric Piano · program 4 · channel 1
phrases.var  $hook_4 (verse/V:1/melody) · $harmony_4 (verse/V:1/melody)
verse/V:1/expression.auto  rise (verse/V:1/melody) · fall (verse/V:1/melody)
verse  song bars 1-2 · 2 bars · 4/4 · Q 118 · synced
  verse/conductor  bars 1-2
  verse/V:1  lead · synced
    verse/V:1/melody  bars 1-2 · 7 notes, 3.5 a bar, C4-G4 · curve rise (cc11) · bar 1 · curve fall (cc11) · bar 2

the document is:

%%song title="Night Drive"
L:1/4
M:4/4
Q:1/4=118
%%track 1 name="Electric Piano" program=4 channel=1 color="#7A66CC"
% @file path="phrases.var"
$hook_4 = C D E G
$harmony_4 = [[C E G]]4
% @endfile
% @file path="sections/verse/V:1/expression.auto"
rise {
  encoding: normalized-points;
  points: 0:24, 1/2:64, 1:112;
}
fall {
  encoding: normalized-points;
  points: 0:112, 1:64;
}
% @endfile

%%section verse story="A restrained melody settles into a warm chord" status=synced
V:conductor
| z4 | z4 |
%%story track=1 text="Lift the melody, then soften into harmony" role="lead" status=synced
V:1
% @part id=melody
% Lift, then settle
!vel84! | !cc11~ref id=verse-rise use=rise! $hook_4 !cc11~end id=verse-rise! |
!cc11~ref id=verse-fall use=fall! $harmony_4 !cc11~end id=verse-fall! |

### Anchors
The anchors in this song:

song
Title, then the opening meter and tempo. L:1/4 is fixed.

tracks/1
One line per track; it applies in every section. Programs are 0..127; channels are 1..16. Drums use channel 10 and the percussion flag; color is optional. Tracks sharing a MIDI channel keep separate controller events in Midify but share channel state in MIDI playback. Do not merge or invent tracks merely because their channels match.

phrases.var
Reusable phrases. The _4 suffix marks four crotchets; a phrase plays at its defined length and takes no length of its own, so define a held chord at the length you need ($pad_3 = [[C E G]]3). Create the .var file with definition lines only. Place $hook_4 in a part to play it at the current cursor. A root file is visible everywhere, verse/V:1/riffs.var covers all lanes of that track in verse, and verse/V:1.0/riffs.var covers only lane zero. The closest visible definition wins. Definitions may reference other visible phrases without cycles. Put barlines outside a reference that ends at a bar boundary.

verse/story
Starts the verse and holds its story. label= is optional.

verse/conductor
The section's shared time: two bars of 4/4. Every section needs one. M: and Q: lines here change meter and tempo from their written position onwards.

verse/V:1/story
The story of one lane, written above its V: line; lane 0 is shown in Arrange. Stories need text and status. label= names any story; role= belongs only to lane stories. Use synced when the notes realize non-empty text, draft for empty text, and needs-sync with reason= for a mismatch. Keep approved unless the requested change invalidates that intent.

verse/V:1/melody
Notes, rests, controls and comments, after the part's % @part line. Parts in one lane play one after another. Each automation placement has a unique id pairing its start and end; use= names the curve.

verse/V:1/expression.auto
In a complete song, put all % @file blocks before the first %%section. This one is visible in verse/V:1 and its lanes. Normalized offsets run 0..1 across a placed span; relative offsets use crotchets. Curves control CC, bend or tempo, not note velocity. One track and controller can have only one active writer: avoid overlapping curves or points inside a curve.

verse is the whole section. Each lane has its own story and parts.

When one track has independent musical layers, put them in numbered lanes that play simultaneously: verse/V:1 is lane 0 and verse/V:1.1 is lane 1, each with its own story and parts.

For overlapping notes within one phrase, use & in a single lane:
[[C2&D2 E4]] | = C then D, while E sustains across both

To hold one note while others enter and leave, tie only the continuing pitch:
c2- [[c2- d2]] [[c3- f2]] c2
c sustains for nine crotchets; d enters at offset 2 and f at offset 4, each for two crotchets. Ties can cross parts or sections when their continuation is unambiguous.

A tie is one held note with one attack velocity. Later !vel or dynamic markings affect new note attacks; the tied continuation keeps its original attack velocity. Preserve intended ties when correcting other errors. Use CC11 expression to change a held note's loudness; remove a tie only when the musical intent calls for a new attack.

Each lane begins at the section start. In 4/4, | z2 =F2 | enters on beat three. Parts follow each other within a lane. For anchored edits, replace-bars counts section bars from 1. Numeric insert-time positions count crotchets from 0 on the section conductor. Music must fit within the conductor's time.

### Timing
C D E G | [[C E G]]4 |     = one melody bar, then one chord bar in 4/4
C/2 D/2 E G A |            = five notes totaling four crotchets
z4 | z4 | z4 |            = three silent bars in 4/4
z2 [[C E G]]2- | [[C E G]]2 z2 | = a chord held across the barline: split there and tied

- L is fixed at 1/4. An omitted duration is one crotchet; C3 lasts three, z1/2 rests half. A crotchet has the same length in every meter. Count durations between barlines: 4/4 needs 4, 3/4 needs 3, 7/8 needs 3.5. Chord notes sound together: [[C E G]]4 totals 4, not 12. Use double brackets for drum chords too.
- Lowercase z advances conductor time: two bars total z8 in 4/4, z6 in 3/4, or z7 in 7/8. Barlines still divide actual measures.

### Pitch and notation
- Directive and attribute names, section and part IDs, phrase and curve names, and file anchors match regardless of case. Preserve note case, quoted text and the exact old string in replace-text.
- ^C is C-sharp, _B is B-flat, and =F is natural F. C is MIDI 60; C, is 48; C,, is 36; c is 72; c' is 84. An octave shift moves every affected pitch by 12 semitones, retaining duration and controls.
- Plain % comments describe musical direction without adding time.
- Drum pitches: C,, kick 36; D,, snare 38; ^F,, closed hat 42; ^A,, open hat 46; ^C, crash 49.
- MIDI key numbers are authoritative; DAW octave labels vary. Two commas in C,, mean MIDI 36; three in C,,, mean MIDI 24, a different drum key. Compilation never shifts percussion pitches. Use the supplied soundfont mapping for new drums and preserve imported drum keys unless the user asks to change them.

Drum track declaration:
%%track 2 name="Drums" program=0 channel=10 percussion=true
[[C,, ^F,,]] ^F,, [[D,, ^F,,]] ^F,, | = one 4/4 drum bar

### Controls
!vel84! C D E G |                       = note velocity
!cc11=64! C4 |                         = expression point (CC11)
!mp! !<! C2 E2 !f! |                   = crescendo with both ends
!bend=9000! C4 |                       = pitch bend point
!program=40! C4 |                      = program change
!ped! C4 !*! |                         = sustain pedal on then off

A track's program= header is an initial program change. Imported bank-selected tracks may omit it and put !cc0!, !cc32! and !program! in the voice instead. Edit the existing program owner and preserve this order; do not add a header program to such a track.

Check bar lengths and that the notes fulfill the requested roles.
