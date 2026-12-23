# SimpleMultitrack: binding development rules

## Design-first gate

1. This is an original public GPL project. Work openly and maintain reproducible, reviewable history.
2. Until the maintainer explicitly approves the detailed specifications and GUI design, work is limited to requirements, specifications, design artifacts and review. Do not create implementation code, including placeholder applications or DSP prototypes, as a development slice.
3. The approved specification, parameter registry and GUI design are normative. Proposed changes must be documented and approved by the maintainer before implementation.

## Strict GUI contract

- No implementation slice may introduce a GUI deviation to satisfy implementation convenience, schedule, testing or local slice acceptance.
- Do not independently relocate, resize, rename, remove, restyle or add visible controls, alter interaction behavior, or substitute layouts or placeholder controls.
- If a technical limitation prevents compliance, stop the affected work and report the limitation, affected requirement and candidate solutions. Do not silently introduce an alternative.
- An approved change must first update the canonical specification and reference GUI, with a recorded maintainer decision. Only then may affected code be changed.
- Tests passing does not waive GUI conformity. Acceptance requires both functional and visual/interaction conformity.
- Generic conceptual mockups are not approved GUI designs.

## Public provenance and contribution standards

- Develop an original application and original GUI assets. Functional inspiration from classic instruments is not permission to copy proprietary artwork, interface assets, presets, firmware, sample ROMs or code.
- Use documented principles, independently developed implementations or appropriately licensed dependencies and assets. Record material third-party provenance, notices and license compatibility.
- Do not commit credentials, personal information, private recordings, restricted material or unauthorized assets.
- Disclose material AI assistance in contributions and require human review. Preserve public decision records and reproducible test evidence.
- Contributor suggestions do not supersede maintainer-approved designs.

## Engineering requirements

- Windows, Linux and macOS are first-class targets from the design phase. Keep platform-specific audio/MIDI, CLAP integration and windowing behind appropriate abstractions; qualify supported targets without relaxing the approved GUI contract. Exact OS and CPU support ranges remain to be specified.

- Follow [the manifesto](docs/MANIFESTO.md): treat responsive core workflows and modest-hardware efficiency as design and qualification goals. Measure CPU/memory usage and document representative test machines; do not claim compatibility or performance without evidence.
- Keep real-time DSP, UI and project state appropriately separated. Respect the specified per-channel and per-bus resource limits; project track and mixer-strip counts are expandable.
- Core musical capabilities must operate offline. AI integration is optional and provider-independent.
- AI musical edits must use validated structured commands, support preview/approval and undo, and never silently transmit recordings or samples.
- Automated verification should be device-independent; do not launch audio applications or open physical audio/MIDI devices during automated tests without explicit maintainer authorization.
- Record tests, limitations and deviations openly. Do not claim unverified results.

## Current phase

Design only. See docs/ARCHITECTURE.md and docs/DESIGN_DECISIONS.md. These record architectural decisions, not permission to implement.
