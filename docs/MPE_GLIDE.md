# MPE glide out: design spec

Status: **proposed, unbuilt.** Written 2026-12-18.

How to read the marks: **C** is read from the code on 2026-12-18 at `973917a` on branch
`feat/typed-chord`, by a survey that did not build or run anything. That branch is 54 commits
ahead of `main`, the files are arranged differently there, and `docs/DECISIONS.md` and
`docs/MACRO_KNOBS.md` exist only on it, so this note names functions and leaves line numbers
out. **M** is the MPE
specification from memory: check it against the document (MIDI Association, RP-053) before
building. **D** is my reasoning. Nothing here was measured.

## What is being proposed

A switch on the chord pads. With it on, a chord change does not send note-offs and new
note-ons. Each sounding voice keeps its own MIDI channel and is sent a **pitch-bend ramp** to
its next pitch, so a synth that understands MPE glides from one chord to the next. A chord
played after a release starts each voice where the last chord left it and glides from there.

Not a sound engine, not a new section, not a change to the arp. One new stream type beside
the pad chords, off by default.

## Why it fits Keys, and the two decisions it reopens

It fits because Keys already owns everything upstream of the glide: the chord library, typed
chords, pads, Smooth Voicing, host tempo. The one thing missing between "which chord" and
"a chord that glides" is which voice goes where and a ramp per voice, and both are MIDI.

It reopens two recorded decisions, on purpose:

- **"MIDI cannot say ten cents"** (**C**, `docs/DECISIONS.md`, the 2026-08-19 entry on harmony
  voices, and `docs/ARP_DESIGN.md`, "Keys has no concept of a partial-cent shift"). True of
  note numbers on one channel. **M** With one channel per voice and a bend range of 48
  semitones, one bend step is about 0.6 cents. So this is the first thing in Keys that can
  say ten cents, and section 6 uses that.
- **The held-back GLIDE knob** (**C**, `docs/MACRO_KNOBS.md` section I and its "held back"
  row, and `docs/REFERENCES.md` under MatrixBrute: portamento CCs are "out of scope while
  Keys drives whatever instrument is downstream"). The objection there was that CC 5 and
  CC 65 work only on some synths, so the knob may do nothing. **D** MPE has the same
  weakness and a worse failure: on a synth that is not in MPE mode it does not do nothing,
  it plays wrong pitches. Section 4 is about that. The rule from MACRO_KNOBS stands: ship it
  with a tooltip that says what it needs, or not at all.

It does not reopen "bend is a channel-wide resource" (**C**, `docs/ACID_DESIGN.md`): the
whole point of MPE is that each voice has a channel of its own to bend.

## 1. What a chord change sends today

Recorded because the question came up (should the note order change, so that a synth can
glide between chords by itself?), and because nothing pins it.

- **C** `pressChordPad` stops the other pads first (`stopAllChordPads` with Exclusive on,
  otherwise `stopChordPad` over every pad), then fires the new chord (`fireChord`). All of
  it runs in one message-thread call. So the order is: **every note-off, then every
  note-on.**
- **C** Both go through `noteOn` / `noteOff` into a `MidiMessageCollector` with a wall-clock
  stamp. They usually land in one block, a few samples apart. They are not sample-aligned,
  and a click that straddles a block boundary splits them.
- **C** A note common to both chords is released and struck again, unless another source
  still holds it (the keybed, an arp-held chord, a Sustain-held pad).
- **C** With the mouse alone and Sustain off, the old chord is already released on mouse-up
  (`ChordPads::startAudition` presses on mouse-down, `releaseChordPad` on mouse-up), so
  there is normally a gap between two chords.
- **C** Strum (default 30 to 80 ms) sends every note-on after the first from a 1 ms
  message-thread timer, so they land in later blocks.
- **C** The chord chain is not this path. It belongs to an arp line: `advanceChainClock`
  raises a flag on the audio thread, and the 50 Hz heartbeat then calls `launchArpSlotNow`,
  up to about 20 ms after the bar line. What reaches the output is the arp engine's.
- **C** No test pins the pad order. No chord legato or overlap option exists (only
  `arpLegato`, for the arp).

**D** Conclusion: do not reorder. A receiver that glides by itself cannot rely on overlap
anyway, because of the mouse-up gap and the strum. It must treat notes that arrive close together as one chord and keep its voices
through a short gap. What Keys should do is add **a test that pins today's order**, so a
later change cannot swap it unnoticed.

## 2. Voices and channels

- A small bank of glide voices, at most 8. **C** That is already the size of a slot chord
  table and the top of the Voices cap.
- **M** MPE lower zone: channel 1 is the master, the voices take member channels 2 to 9.
- Each voice remembers its channel, the note number it was struck with (its base), and its
  bend now.
- **Which voice takes which note** is decided once per chord change by a least-motion rule:
  same count, the lowest voice takes the lowest note and so on up, which never
  crosses; more notes than voices, the outer notes win; fewer, the spare voices double or
  are released (section 3). **C** Smooth Voicing does not do this: `applyVoiceLeading` picks
  octaves per pitch class at generation time and sorts the notes, and voices have no
  identity from one chord to the next.
- **C** A prerequisite: `noteRefs` counts by destination and pitch, not by channel, and its
  own comment says anything that gives a surface a channel of its own has to make it per
  channel first. The glide voices either get that change or stay outside `noteRefs` as a
  stream of their own. **D** Outside is smaller and safer: a glide voice is never shared
  with the keybed.

## 3. What a chord change does

| Situation | What is sent |
|---|---|
| A voice is sounding and has a next note | A bend ramp from where it is to the next pitch. No note-off, no note-on |
| The last chord was released, then a new chord | For each voice: the bend is set first to "where this voice last was", then note-on at the new note's number, then a ramp to bend 0. So it glides in from the old chord and rests exactly on its key |
| More notes than sounding voices | The extra notes strike plainly, bend 0 |
| Fewer notes than sounding voices | The spare voices are released (a later setting could let them double at the octave) |
| A target more than the bend range from the voice's base | That voice is released and struck again at the new note |
| First chord ever, nothing to glide from | Plain note-ons, bend 0 |

**D** Striking at the *destination* note number with a starting bend, and not at the old
number, means a voice at rest always has bend 0. Key tracking, sample mapping and velocity
layers then belong to the note that is heard. A voice that is bent while held does drift
away from its base, which is why the range rule re-strikes it in the end.

Glide time, curve (ease, linear, exponential) and stagger are the three settings. **D**
Strum maps onto stagger for free: with glide on, the strum time spreads the *starts of the
glides* instead of the note-ons.

## 4. What comes out of the MIDI port

- **M** On switching on, and again on `prepareToPlay`: the MPE configuration message on
  channel 1 (RPN 6, value 8 for eight member channels), and pitch-bend sensitivity (RPN 0)
  set to 48 semitones on each member channel.
- Note-on, note-off and 14-bit pitch bend on channels 2 to 9. Nothing else per voice in the
  first version: no pressure, no CC 74.
- **C** The user's bend wheel and mod wheel keep going out on the global channel
  (`sendPitchBend`, CC 1). **M** In MPE a bend on the master channel moves the whole zone,
  which is what a wheel should do.
- **C** `allNotesOff` already sweeps all 16 channels.
- **C** Keys Host copies the whole MIDI buffer to the hosted instrument, every channel
  unchanged, and has no zone handling. So a hosted MPE synth needs nothing new from Keys
  Host.

**What a synth that is not in MPE mode does with this.** It hears notes on eight channels.
If it listens on all channels with the usual 2 semitone bend range, a ramp meant as 3
semitones moves it an eighth of a semitone. With the "strike at the destination" rule the
*resting* pitches are still right, so chords played with gaps sound normal and simply do not
glide. Held voices that were only bent end up on wrong notes. **D** So: off by default, a
tooltip that says "needs an MPE synth, bend range 48", and a bend range setting (12, 24, 48)
for synths that cannot do 48.

## 5. Where the ramp is made

This is the part that does not fit today's plumbing.

- **C** Pad notes are created on the message thread and stamped with wall-clock time. The
  header comment on `delaySeconds` says outright that it is not a scheduler. Timed events
  use a 1 ms message-thread timer. Only the arp engines emit from the audio thread with real
  sample offsets.
- **D** A bend ramp made from a 1 ms timer would step audibly and jitter with the UI. So the
  ramp is made on the audio thread: a small engine, pure C++ in a header of its own with no
  JUCE (the kit's rule for testable logic), fed chord changes through a lock-free queue and
  asked each block for its events with sample offsets.
- It sends a bend only when the 14-bit value changes. **D** At 0.6 cents a step, a 300 cent
  glide over 2 s is about 500 messages for that voice, about 250 a second (derived).
- **C** The audio thread already has host bpm, ppq and beats per bar (`advanceChainClock`),
  so a glide length in beats or bars is available there without new plumbing. The
  message-thread beat arithmetic assumes 4 beats in a bar; this engine should not copy that.

## 6. Tuning (later, optional)

Because a bend can say a few cents, each voice could rest slightly off its key: pure thirds
and fifths above the chord's root, with the root itself left equal tempered so a progression
cannot drift. **D** It is not in the first version: it makes the resting bend non-zero, which costs the clean "bend 0 at rest" property of
section 3, and it should be heard before it is built.

## 7. Parameters and migration

- **C** Parameters are appended, never inserted; a new one is a PARAMETER LAYOUT CHANGE in
  the changelog; an absent one takes its default in a saved session; the golden list in
  `tests/StateTests.cpp` is extended.
- Globals, appended after `arpTrackMidi`: `mpeGlide` (off), `mpeGlideTime`, `mpeGlideCurve`
  (ease, linear, exp), `mpeBendRange` (12, 24, 48; default 48). Voice count comes from the
  existing Voices cap.
- No migration: all four are new, and off is the old behaviour.

## 8. Panel

- **C** The natural place is the Pads section, beside the Strum and Humanize range knobs,
  or the Pads bar that already holds Keep arp and the typed-chord field.
- A Glide toggle, a time knob with a stepper (a slider is a drag, so it needs a click-only
  path), and a curve button that cycles. Every target at least 34 px. Nothing on a
  right-click only.

## 9. What to build first

1. **The order test** from section 1. Small, useful whatever happens to the rest.
2. **The engine as a pure header with tests**: voice assignment kept across chords, the bend
   arithmetic for each range, the range rule (re-strike), bend-before-note-on, a bend only
   when the value changes, the configuration messages on enable.
3. **Wire it to the pads**, glide always on when the switch is on (section 3's table).
   Processor tests in the style of `tests/StateTests.cpp`: call `processBlock` and read the
   `MidiBuffer`. **C** Events that go through the collector cannot be asserted to the sample,
   which is one more reason the engine stamps its own.
4. **The panel controls.**
5. **The chain.** A tempo-locked progression of gliding chords is the sequenced form of
   this. **C** In Keys the chain lives inside an arp line, so this needs a line
   mode that holds a chord and glides it, not a pad feature. It is the larger half and
   should be its own note.
6. **Pure tuning** (section 6), after listening.

Where the assignment and curve code lives is open: in Keys as part of item 2, or in the kit
if a second plugin comes to need it.

## 10. What was deliberately not taken

- **Portamento CCs** (CC 5, CC 65). One voice on most synths, and already held back.
- **Bending the global channel.** One bend for every voice cannot move a chord's voices by
  different amounts.
- **Reordering today's note-offs and note-ons** (section 1).
- **A legato or overlap option for pads.** It helps a monophonic glide and nothing else
  here.
- **MIDI file export of the bends.** Possible later through the Take recorder; not needed
  to hear this.

## Open questions for Owen

1. Is this wanted at all? It makes *other people's* synths glide, and it is a large piece of
   work.
2. Which MPE synths would it be tried on? The bend range default and the tooltip depend on
   the answer.
3. Glide only while a chord is held, or always from the last chord (section 3 assumes
   always)?
4. Should the chain come first after all? It is the tempo-locked version, and it is the
   harder half.
