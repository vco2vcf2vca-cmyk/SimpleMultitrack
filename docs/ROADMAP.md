# Roadmap

This roadmap records planned work, not implementation authorization. The design-first gate in AGENTS.md applies throughout. No schedule or implementation order is implied beyond completing and approving the specifications and GUI before coding.

## Design phase

- Complete subsystem specifications, parameter registries and original GUI designs.
- Obtain explicit maintainer approval and define acceptance tests.

## Implementation topics (after design approval)

- Studio engine, audio/MIDI recording and sequencing, synthesizer and drum sampler.
- Mixer, built-in effects, auxiliary buses and mastering suite.
- Project storage, automation, optional AI integration and cross-platform qualification.
- **CLAP effect-plugin hosting:** plan support for third-party CLAP audio effects in the studio mixer, alongside built-in effects. Detailed design must address plugin discovery, compatible channel/auxiliary slot integration, parameter automation, state persistence, latency handling, real-time safety, failure recovery, and cross-platform availability. Exact hosting scope, plugin GUI policy and implementation sequencing are open. CLAP instrument hosting is not committed by this item.

No plugin hosting code is authorized yet.
