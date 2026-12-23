# Design decisions

Baseline established in the initial design discussion (2026-12-21). A decision marked open cannot be treated as a binding requirement or implementation authorization.

## Established decisions

| ID | Decision |
| --- | --- |
| D-001 | Public, original, GPL-licensed project; documentation and GUI before implementation. |
| D-002 | Strict GUI conformance: no slice-specific deviations; explicit owner approval and updated reference design before changes. |
| D-003 | Original 24-track self-contained studio limit; superseded by D-033. |
| D-004 | Four freely routable hybrid oscillators, single-cycle/wavetable/sample sources and FM/PM/AM/feedback capabilities. PPG-style stepped and interpolated wavetable scanning. |
| D-005 | Two independent selectable multimodel filters, with the twelve approved model families and serial/parallel/split/bypass routing. |
| D-006 | Two independent amplifiers; eight freely assignable envelopes and eight freely assignable LFOs maximum. |
| D-007 | 64 modulation assignments per patch, bipolar depth and proposed general matrix behavior approved. |
| D-008 | Maximum 16 voices per synth instance; approved allocation modes, unison from the pool, portamento, priority and sustain features. |
| D-009 | No internal synth effects. Four freely configurable inserts per studio track channel; approved shared effect library and serial slot behavior. |
| D-010 | Four stereo auxiliary sends/returns; pre/post-fader sends, four effects per auxiliary bus, independent return control and metering. |
| D-011 | Dedicated mastering suite on the output bus. |
| D-012 | MIDI 96 PPQ; linear sequencing and event-list editing, no piano roll, patterns or tracker. |
| D-013 | Optional provider-independent AI integration, local/offline capability, structured validated commands, preview/approval, undo, and explicit permission for transmission of audio/sample data. |

| D-014 | MIDI quantization is required; precise controls and defaults remain open. |
| D-015 | Revised scope: SimpleMultitrack is a simple CLAP DAW first, hosting CLAP instruments and effects. The custom hybrid synthesizer is deferred as a separate CLAP instrument, not built in or required for the DAW. D-004–D-008 describe that future instrument. |

| D-016 | Modern scalable vector graphics where practical, LED-style segmented mixer meters, consistent visual language and high-DPI scaling. Exact layout, palette and meter behavior remain open. |

| D-017 | Each track mixer channel includes pan, mute, solo, record and four-band EQ, in addition to existing fader, meter, insert and send requirements. Exact record behavior, EQ topology and layout remain open. |

| D-018 | Preferred track strip construction, top to bottom: channel ID/name, compact EQ response, four insert slots, four aux sends arranged in a compact group, pan, mute/solo/record, then a left-hand level fader beside a right-hand stereo LED meter and level readout. Maintainer likes the concept; preserve left/right relationship. This is a layout direction, not final dimensioned GUI approval. |

| D-019 | Mixer is the sole permanent studio interface with global transport and channel-centric recording/editing. No separate arrangement/sequencer window or mandatory graphical timeline. Floating event-list, audio, instrument, effect and expanded EQ editors invoked from channel strips. Internal timestamped event storage remains compatible with 96 PPQ; exact editing semantics remain open. Supersedes earlier proposed separate sequencer view. |

| D-020 | Floating resizable transport display switchable between bar/beat/tick and elapsed time; optional always-on-top and persistent placement/mode, direct position navigation. |
| D-021 | Global tempo and time signature maps edited in floating event lists, including immediate/gradual tempo transitions and changing meters. Exact timing/anchoring semantics remain open. |
| D-022 | User-editable named, color-coded song structure map; floating counter reflects the active section with background color and optional name. Sections are navigable/selectable markers, not patterns. |

| D-023 | macOS joins Windows and Linux as a first-class target from inception. Exact OS and CPU architecture support, backend selection and packaging remain open. |

| D-024 | Native Apple Silicon (ARM64) macOS support is required; Intel Mac support is outside the supported target scope (see D-025). |

| D-025 | macOS support targets Apple Silicon only; Intel Mac support is not planned. This does not change CPU architecture support decisions for Windows or Linux. |

| D-026 | Windows requires ASIO as a first-class audio backend for recording and playback. Additional Windows backends and implementation details remain open. |

| D-027 | Provide every recording option listed in the approved recording decision table: single or multiple armed tracks; count-in off or selectable bars; metronome off, playback plus recording, or recording only; MIDI replace or overdub; manual or preset-position punch; loop off or repeated passes in overwrite or overdub mode; no separate-takes requirement. Details and defaults remain open. |

| D-028 | In audio loop overdub, each completed pass becomes audible on the next loop while recording continues, accumulating the audible result. The passes are mixed into one growing recording rather than kept as independent audio layers. Buffer/disk behavior, monitoring and undo remain open. |

| D-029 | Plan external reel-to-reel synchronization: LTC/MTC chase, long-take lock, outgoing timecode and compatible deck transport control. Real hardware qualification depends on volunteer testers; no unverified compatibility claims. Exact interfaces and release phase remain open. |

| D-030 | Regular MIDI sync includes bidirectional MIDI Timing Clock, Start/Stop/Continue and Song Position Pointer where appropriate. Host may lead or follow external musical clock; detailed clock loss and tempo-map semantics remain open. |

| D-031 | The studio includes external MIDI tracks with selectable MIDI output ports and channels, MIDI recording/playback and event-list editing. The strip has a segmented MIDI activity/velocity meter; audio-return routing and EQ/insert/fader behavior remain open. |

| D-032 | Make MIDI versus AUDIO track type unmistakable with a persistent, explicit label on each mixer strip near its name. Preserve the common channel-strip visual construction; meter placement remains consistent. |

| D-033 | Remove the 24-track ceiling. Project MIDI tracks, CLAP instances and audio mixer strips are separate expandable resources. Multiple MIDI tracks can feed one CLAP instance on selected MIDI channels, and one track may preserve several incoming channels. Plugin audio outputs route independently to mixer strips. Twenty-four visible strips may form a convenient mixer bank, pending GUI approval. |

## Open questions

- Exact product/visual identity, screen layouts, sizing, control behavior and formal GUI approval.
- Detailed Free Pascal/Lazarus cross-platform architecture, portability, plugin or standalone boundaries, remaining device backend choices, ASIO driver integration and project/file format.
- GPL version-only versus or-later language; existing LICENSE is GPLv3 and retained unchanged.
- Complete oscillator parameters, waveform set, sample modes and mapping, wavetable format, operator feedback timing and aliasing/quality strategy; detailed filter models, response modes, saturation and routing controls.
- Envelope shape/stages/curves; whether LFOs can be individually per-voice or global; rate, retrigger and modulation semantics; MIDI source list, MPE and parameter registry.
- Drum sampler instrument design, mapping, voice limits, routing and whether delivered as its own CLAP plugin; delivery phase.
- Audio recording/editing, timestamped recording and time-range editing semantics, exact event-list fields and editing operations, recording modes, quantization, swing and groove. All must respect the explicit sequencing exclusions.
- CLAP hosting: discovery, plugin compatibility, editor policy, state and event routing, latency, failure recovery and qualification. Mixer fader/pan/tap ordering, effect parameter control scope, parallel effects routing, native effect and mastering delivery phases, mastering processors and metering.
- AI protocol, command schema, permission granularity, provider adapters, and project interchange.
- Formal test plan, performance budgets, accessibility, GUI artifact format and acceptance procedure.

## Supersession

This baseline supersedes earlier provisional proposals where inconsistent, notably effects residing in synthesizer patches and the original built-in synthesizer requirement. The detailed hybrid synth concept is preserved separately for future CLAP development. Earlier conceptual UI examples are not canonical designs. No implementation is authorized by this document.
