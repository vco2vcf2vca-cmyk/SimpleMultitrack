# Architecture baseline

Status: owner-approved architectural direction; detailed specifications and GUI remain unapproved. This is not an implementation contract for unresolved details.

## Studio

- An original self-contained music production environment, intended for Free Pascal/Lazarus with Windows and Linux targets.
- 24 tracks, individually assigned as an audio track (including recording), synthesizer instance, or drum sampler.
- Linear recording and sequencing, 96 ticks per quarter note for MIDI, event-list editing. No piano roll, patterns or tracker.
- Audio recording/editing and scheduling should retain sample accuracy. External MIDI clock uses 24 clocks per quarter note; four internal ticks per clock.
- Keyboard-first workflow inspired by older DOS/Amiga sequencers; original visual design.

## Synthesizer

Each instance has at most 16 voices. Each voice contains:
- Four peer hybrid oscillators/operators; built-in single-cycle waveforms, imported waveforms, wavetables and PCM/sample playback. Wavetable position is a first-class modulated parameter; stepped scanning and interpolated morphing.
- Freely routable audio/operator connections, including phase modulation, true frequency modulation as a distinct mode, AM, ring modulation and feedback. Carriers, modulators or both; ratio/fixed tuning and independently controlled amplitudes support FM-style patches. Sample attacks, digital waveform layering and vector-style dynamic mixing are architectural use cases.
- Two independent multimodel filters, each with the full model library: Roland-style OTA, Moog-style transistor ladder, Oberheim-style SEM, Korg MS-style, EDP Wasp-style, ARP-style ladder, Sequential-style, diode ladder, formant, digital state-variable, comb and all-pass. These are circuit-inspired/model families, not promises of exact hardware reproduction. Serial, parallel, split and bypass routing. Exact parameters and topology remain for detailed specification.
- Two independent amplifiers, followed by stereo voice summing.
- Up to eight freely assignable envelopes and eight freely assignable LFOs. No permanently dedicated generator functions. Unused resources should incur negligible overhead.
- A general-purpose 64-slot modulation matrix per patch, with bipolar depth, enable/disable, polarity/response shaping, optional secondary depth source, multiple assignments per source/destination, modulation of generators, and explicitly defined circular-dependency behavior. Stored base parameters are not overwritten by modulation. MIDI performance controllers are modulation sources. Audio-rate oscillator routing and control modulation are distinct processing concerns.

Voice allocation: 1–16 configurable voices, polyphonic, monophonic, legato and unison; low/high/last note priority, portamento, predictable stealing, sustain, detune and stereo spread. Unison consumes the same 16-voice pool, not additional voices.

The synthesizer outputs dry stereo audio. There are no synth-patch effect slots.

## Mixer and effects

24 track channels, four stereo auxiliary return buses, one stereo master bus (29 mixer channels total). Each track channel has four freely selectable insert slots and independent sends to all four auxiliaries (96 sends). Each auxiliary has four freely selectable effect slots, independently adjustable return level/pan, mute/solo and metering; sends selectable pre/post fader.

There are 96 channel inserts and 16 auxiliary inserts, 112 general-purpose slots total. Any compatible effect in any slot; duplicate types, reorderable serial chain, individual bypass and wet/dry, effect parameter modulation/automation as specified, appropriate tempo synchronization, tail preservation and inactive-slot efficiency. Shared effect library: stereo/ping-pong/tape-style delay; hall/room/plate/ambience/gated reverb; chorus/ensemble/flanger/phaser; tremolo/autopan/rotary; overdrive/saturation/waveshaping/bitcrusher; compression/limiting; parametric EQ; pitch shifting/stereo detune. Parallel insert routing is not yet decided.

The master output has a dedicated mastering suite. Processor selection, order and metering details remain open.

## AI and structured commands

Optional provider-independent collaboration with local or remote AI, with no mandatory provider, subscription or network dependency for core functionality. A documented studio command interface supports structured project descriptions, patch/event/arrangement/mixer/automation edits and project analysis. Validate commands, preview and require user approval, support undo, and do not transmit recordings or samples without explicit permission. AI cannot modify application code or GUI during normal musical operation. The same interface can serve scripting, controllers and batch editing. Actual provider connectivity is subject to implementation-time capabilities.

## Design and implementation policy

Public development from inception under GPL, original UI and assets, documented provenance and transparent AI assistance. Specifications and original GUI design must be approved before any implementation. No implementation slice may independently deviate from the approved GUI.
