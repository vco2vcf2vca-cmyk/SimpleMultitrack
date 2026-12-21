# Deferred hybrid CLAP synthesizer concept

Status: previously approved architectural concept, now deferred as a separate CLAP instrument. Not part of the initial DAW implementation. The design-first gate still applies; its detailed specification and original GUI must be approved before coding. The resource limits below apply to this future instrument only, not the DAW or hosted third-party instruments.

Each instance has at most 16 voices. Each voice contains:
- Four peer hybrid oscillators/operators; built-in single-cycle waveforms, imported waveforms, wavetables and PCM/sample playback. Wavetable position is a first-class modulated parameter; stepped scanning and interpolated morphing.
- Freely routable audio/operator connections, including phase modulation, true frequency modulation as a distinct mode, AM, ring modulation and feedback. Carriers, modulators or both; ratio/fixed tuning and independently controlled amplitudes support FM-style patches. Sample attacks, digital waveform layering and vector-style dynamic mixing are architectural use cases.
- Two independent multimodel filters, each with the full model library: Roland-style OTA, Moog-style transistor ladder, Oberheim-style SEM, Korg MS-style, EDP Wasp-style, ARP-style ladder, Sequential-style, diode ladder, formant, digital state-variable, comb and all-pass. These are circuit-inspired/model families, not promises of exact hardware reproduction. Serial, parallel, split and bypass routing. Exact parameters and topology remain for detailed specification.
- Two independent amplifiers, followed by stereo voice summing.
- Up to eight freely assignable envelopes and eight freely assignable LFOs. No permanently dedicated generator functions. Unused resources should incur negligible overhead.
- A general-purpose 64-slot modulation matrix per patch, with bipolar depth, enable/disable, polarity/response shaping, optional secondary depth source, multiple assignments per source/destination, modulation of generators, and explicitly defined circular-dependency behavior. Stored base parameters are not overwritten by modulation. MIDI performance controllers are modulation sources. Audio-rate oscillator routing and control modulation are distinct processing concerns.

Voice allocation: 1–16 configurable voices, polyphonic, monophonic, legato and unison; low/high/last note priority, portamento, predictable stealing, sustain, detune and stereo spread. Unison consumes the same 16-voice pool, not additional voices.

The synthesizer outputs dry stereo audio. There are no synth-patch effect slots.

