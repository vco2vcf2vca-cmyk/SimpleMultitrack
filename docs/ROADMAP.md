# Roadmap

This is planned work, not implementation authorization. AGENTS.md requires approved detailed specifications and original GUI designs before any coding. The ordering below reflects the revised DAW-first direction, not a committed release schedule.

## Design phase
- Specify the expandable audio, CLAP instrument and external MIDI workflow, linear MIDI event list with 96 PPQ and quantization, mixer, project format, and CLAP host.
- Specify original GUI designs and acceptance criteria; obtain explicit maintainer approval.

## Initial DAW focus (after design approval)
- Audio/MIDI engine, external MIDI track routing, transport, recording and linear sequencing. Windows ASIO support is an initial backend requirement, including input/output routing and device qualification.
- CLAP instrument and effect hosting: discovery, many-MIDI-tracks-to-one-instance routing, multi-output audio routing, event/audio routing, editor integration, parameter automation, state persistence, latency handling, real-time safety, failure recovery and cross-platform qualification on Windows, Linux and macOS.
- Mixer with four inserts per channel and auxiliary, four sends/returns, master output, project storage and automation.

## Subsequent studio enhancements
- Dedicated mastering suite, built-in effects and drum sampler: delivery phase and packaging to be specified; these are retained goals, not prerequisites for basic CLAP hosting.
- Optional provider-independent AI integration and structured project editing.
- External tape synchronization: LTC/MTC input and output, long-take lock, offsets/frame rates, sync status and compatible machine control. Automated tests precede real-hardware qualification by volunteer tape/synchronizer owners.
- Further studio qualification and workflow improvements.

## Deferred instrument project
- Develop the original hybrid synthesizer as a separate CLAP instrument after the basic DAW is established. Preserve its design in [SYNTH_PLUGIN_CONCEPT.md](SYNTH_PLUGIN_CONCEPT.md). It is not a dependency of SimpleMultitrack. Repository/packaging details and implementation authorization remain open.
