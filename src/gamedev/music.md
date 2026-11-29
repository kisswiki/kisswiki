# Making music for videos and games

Notes from 2026-11-29. Second opinions came from two other models (Gemini 4
Hydrogen and Claude Fable 5.2); what is not marked with a source below is
advice or memory, to be checked before relying on it.

## The "perfect hit" recipe (vocal songs)

A shared note, linked as http://9gag.com/gag/a9zbvx1 (the page served no post
text on 2026-11-29; lyrics credited to Claude Opus 5.5, song made with Suno 6),
describes this:

- AI music tools such as Suno made a large quality jump a few months before the
  note.
- Describe precisely what you want, pick the best versions and polish them.
- Ask another model first to write the instructions: it analysed ten of the
  biggest hits of the last decade, found what they share, then wrote lyrics and
  a music prompt for an "ideal hit".
- The author put that into Suno and got one of the best AI songs they had heard.

This fits vocal pop. It does not fit background music under a video: there the
picture decides the form, and vocals fight the game sound.

## Background music: the workflow

1. List the picture's cue times. Choose tempo and form so the main cue lands on
   a downbeat (at 96 bpm a 4/4 bar is 2.5 s, so 36 bars are 90 s).
2. Write the form as a table: bars, layers, harmony.
3. Use one short motif and develop it. A random walk over a scale sounds like
   nothing.
4. Change something every 4 to 8 bars: add or remove a layer.
5. At the main cue, deliver what was held back. Example in D major: open fifths
   and sus chords before the cue, the major third and a full groove on it.
6. Give three variants that differ in one clear way, muxed with the picture, and
   let a person choose.

## Synthesis in code

Reproducible and free of licence questions. What lifts a flat synth bed:

- 2-operator FM electric piano, Karplus-Strong pluck, a pad with a slow filter
  envelope and chorus;
- a reverb send (convolution with a synthetic decaying-noise impulse response,
  high-passed) and a tempo-synced echo;
- velocity variation and light swing on the percussion;
- a noise riser or reversed cymbal into the main cue;
- seeded randomness only.

## Local models

- **ACE-Step 1.5**: the [project](https://github.com/ACE-Step/ACE-Step-1.5) and
  model cards state MIT, and it lists Apple Silicon among its platforms.
  [A discussion on the weights repository](https://huggingface.co/ACE-Step/Ace-Step1.5/discussions/27)
  reports no LICENSE file there and a bundled component under "project
  license": check every weight file's licence before use. MLX conversions are
  third-party.
- **MusicGen**: code is MIT, weights are CC-BY-NC 4.0
  ([model card](https://huggingface.co/facebook/musicgen-small)): not for
  commercial use.
- **Stable Audio Open**: reported to use the Stability Community License with a
  revenue limit, short clips and a gated download (not checked).

Generation on a GPU may not be bit-reproducible: keep the chosen file together
with its prompt, seed and model revision.

## Suno

Commercial rights only on paid plans, for songs downloaded while subscribed; a
later subscription does not license older free songs. The terms changed in 2026,
so read the current ones:
[terms update](https://suno.com/blog/suno-updates-tos),
[commercial use](https://help.suno.com/en/articles/2425345).

## Writing a prompt

Name genre, tempo, key, instruments, the form with times, the mood and
"instrumental". Describe traits; do not ask for "like <artist or song>".

## Mixing under game sound

- Set loudness targets for both (for example game -16 LUFS, music -21 LUFS) and
  duck one under the other.
- Keep true peak at or below -1 dBTP, the low end mono, and a dip where the
  engine sits (about 200 to 800 Hz).

## Judging without listening

Measure integrated and short-term loudness (the main cue should rise), true
peak, clipping, spectrum, stereo correlation and onset timing against the cues.
These show structure and hygiene, not whether the music is good: a person
listens.
