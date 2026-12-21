# Design decisions

Baseline established in the initial design discussion (2026-12-21). A decision marked open cannot be treated as a binding requirement or implementation authorization.

## Established decisions

| ID | Decision |
| --- | --- |
| D-001 | Public, original, GPL-licensed project; documentation and GUI before implementation. |
| D-002 | Strict GUI conformance: no slice-specific deviations; explicit owner approval and updated reference design before changes. |
| D-003 | 24-track self-contained studio with interchangeable audio, synth and drum sampler tracks. |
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

## Open questions

- Exact product/visual identity, screen layouts, sizing, control behavior and formal GUI approval.
- Detailed Free Pascal/Lazarus cross-platform architecture, portability, plugin or standalone boundaries, device backends and project/file format.
- GPL version-only versus or-later language; existing LICENSE is GPLv3 and retained unchanged.
- Complete oscillator parameters, waveform set, sample modes and mapping, wavetable format, operator feedback timing and aliasing/quality strategy; detailed filter models, response modes, saturation and routing controls.
- Envelope shape/stages/curves; whether LFOs can be individually per-voice or global; rate, retrigger and modulation semantics; MIDI source list, MPE and parameter registry.
- Drum sampler instrument design, mapping, voice limits and routing.
- Audio recording/editing, arrangement timeline semantics, exact event-list fields and editing operations, recording modes, quantization, swing and groove. All must respect the explicit sequencing exclusions.
- Mixer fader/pan/tap ordering, effect parameter control scope, parallel effects routing, mastering processors and metering.
- AI protocol, command schema, permission granularity, provider adapters, and project interchange.
- Formal test plan, performance budgets, accessibility, GUI artifact format and acceptance procedure.

## Supersession

This baseline supersedes earlier provisional proposals where inconsistent, notably effects residing in synthesizer patches. Earlier conceptual UI examples are not canonical designs. No implementation is authorized by this document.
