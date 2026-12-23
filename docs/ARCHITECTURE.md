# Architecture baseline

Status: owner-approved architectural direction; detailed specifications and GUI remain unapproved. This is not an implementation contract for unresolved details.

## Studio

- An original self-contained music production environment, intended for Free Pascal/Lazarus with Windows, Linux and macOS as first-class targets. macOS must support native Apple Silicon (ARM64), without requiring Rosetta. Intel (x86-64) macOS is outside the supported target scope; no Intel Mac build or qualification is required. The shared Pascal core and scalable GUI must be designed for all three; platform-specific audio/MIDI backends, CLAP loading/editor integration, distribution and architecture support require detailed specification.
- Expandable project track count, with no fixed 24-track ceiling. Audio tracks, MIDI tracks, CLAP instrument instances and mixer strips are distinct resources. MIDI tracks can target an external MIDI port/channel or a hosted CLAP instrument; synthesizers and drum samplers can be hosted CLAP instruments. A dedicated drum sampler remains planned, with its implementation and delivery phase open.
- Multiple MIDI tracks may route to the same CLAP instance, selecting its note port and MIDI channel as supported. A MIDI track may also preserve multiple incoming channels (for example, from a zoned keyboard) rather than forcing all events to one channel. Save the shared plugin instance once. Its audio outputs are routed independently to mixer strips. Track and port routing, filtering and UI require detailed specification.
- Linear recording and sequencing, 96 ticks per quarter note for MIDI, event-list editing and MIDI quantization. External MIDI tracks record and play MIDI notes and performance/controller events to selectable MIDI output ports and channels; input source assignment and MIDI echo/monitoring require detailed specification. No piano roll, patterns or tracker.
- Audio recording/editing and scheduling should retain sample accuracy. Regular MIDI synchronization supports sending and receiving MIDI Timing Clock at 24 clocks per quarter note (four 96-PPQ internal ticks per clock), Start, Stop, Continue and Song Position Pointer as appropriate. The DAW can be clock master or follow an external MIDI clock; specify clock loss, transport, tempo-map and positioning behavior in detail. MIDI clock carries musical tempo/transport and is distinct from MTC/LTC timecode.
- Keyboard-first workflow inspired by older DOS/Amiga sequencers; original visual design.

## Audio backends

Windows requires native ASIO driver support as a first-class audio backend, covering device selection, sample rate and buffer size negotiation, input/output channel assignment, recording, playback and clear recovery from driver errors. ASIO must be included in the initial Windows design and qualification. Other Windows backends may be considered separately. Exact driver integration and distribution terms require specification before implementation.

## CLAP host and instruments

CLAP instrument and effect hosting is central to the DAW, not a late optional extension. The host must support third-party CLAP instruments on instrument tracks and CLAP effects in the mixer. Plugin discovery, audio/note event routing, parameter automation, state persistence, latency handling, editor integration, compatibility and failure handling require detailed specifications. No additional plugin standard is committed.

The originally proposed hybrid synthesizer is a deferred, separately specified CLAP instrument, not a built-in DAW dependency. Its design is retained in [SYNTH_PLUGIN_CONCEPT.md](SYNTH_PLUGIN_CONCEPT.md). Its 16-voice limit applies only to that instrument, not to third-party CLAP instruments or the host.

## Mixer and effects

Expandable audio mixer strips, four stereo auxiliary return buses and one stereo master bus. Each audio strip has four freely selectable insert slots and independent sends to all four auxiliaries. CLAP main and additional mono/stereo audio outputs may each be assigned to mixer strips; extra outputs are not silently collapsed. The number of MIDI tracks, plugin instances and audio strips need not match. Multi-channel output formats beyond stereo need separate routing specification. Each auxiliary has four freely selectable effect slots, independently adjustable return level/pan, mute/solo and metering; sends selectable pre/post fader.

Each audio mixer strip includes a level fader, pan control, mute, solo, record button (proposed interpretation: record arm), and a dedicated four-band equalizer in addition to its four insert slots. EQ band types, controls, display, placement in the signal chain and applicability to auxiliary/master channels require detailed specification.

There are four inserts per audio strip and 16 auxiliary inserts; project-wide insert and send totals depend on the number of strips. Any compatible effect in any slot; duplicate types, reorderable serial chain, individual bypass and wet/dry, effect parameter modulation/automation as specified, appropriate tempo synchronization, tail preservation and inactive-slot efficiency. CLAP effects are the initial hosting priority. The previously proposed native effect library remains a later development candidate, not a prerequisite for the initial DAW: stereo/ping-pong/tape-style delay; hall/room/plate/ambience/gated reverb; chorus/ensemble/flanger/phaser; tremolo/autopan/rotary; overdrive/saturation/waveshaping/bitcrusher; compression/limiting; parametric EQ; pitch shifting/stereo detune. Parallel insert routing is not yet decided.

The master output retains the dedicated mastering suite goal. Its processor selection, order, metering, use of CLAP effects and delivery phase remain open.

## Mixer-centric studio interface

The mixer is the sole permanent studio interface. Twenty-four visible strips may be used as a convenient bank/view size, but not as a project limit; exact bank sizing and navigation await GUI approval. External MIDI tracks retain mixer-based control and access to MIDI event editing. Their segmented LED-style meter indicates MIDI activity, with note-on velocity (0–127) driving its level rather than measured audio amplitude. A clear, persistent MIDI/AUDIO type label on the channel strip provides the primary distinction; meter placement and visual style stay consistent with other strips. Optional separate metering of associated external audio returns, and EQ, insert and fader behavior for an external MIDI track, require explicit GUI and routing design. There is no separate sequencer/arrangement window or mandatory graphical timeline. Musical data may be stored internally as timestamped events at 96 PPQ for MIDI; the UI does not require an arrangement grid. Global transport and channel record-arm controls handle recording; channel controls open instrument and effect editors, recorded MIDI event lists, audio editing and expanded EQ editing in floating windows. Closing editors returns to the mixer. Quantization and related edits are accessible through channel-specific commands. The floating editor policy applies to the studio's own editors; CLAP editor integration details must be specified. Exact layouts, audio editing semantics, recording modes and shortcuts remain open. This supersedes earlier proposed permanent sequencer/arrangement views.

## Recording options

The recording workflow provides user-selectable choices for each of these operations:
- Track arming: one track at a time or multiple tracks together.
- Count-in: off or a selectable number of bars.
- Metronome: off, during playback and recording, or during recording only.
- MIDI recording: replace existing events or overdub them.
- Punch-in/out: manually controlled or using preset start and end positions.
- Loop recording: off, or repeated passes with either overwrite or overdub. In audio overdub mode, material recorded on a pass plays back in sync when the loop starts again while new audio is recorded; new audio is mixed into one growing recording rather than retained as independent passes. The combined recording is heard on each subsequent pass. Separate take retention and take-selection UI are not required.

These options must be accessible through the mixer-centric transport and channel workflow without requiring an arrangement window. Defaults, how one-track arming is selected, audio recording buffer/disk behavior, monitoring and undo semantics, plus the meaning of manual punch and loop boundaries require a detailed recording specification and GUI approval.

## Transport display and project maps

A floating, resizable transport-position window shows either bar/beat/tick (96 PPQ) or elapsed hours/minutes/seconds/milliseconds, user-selectable. It follows global transport, supports optional always-on-top and remembers placement, size and mode. Users may enter a position directly for navigation; exact interaction and dimensions remain for GUI approval.

Project-level maps are edited using floating event lists, accessible through the transport or a common Project Maps window: tempo (initial tempo and positioned changes, including immediate and optional gradual transitions), time signature (initial and changing meters, including compound/irregular meters), and song structure (user-defined named section start positions and colors). Tempo/meter maps determine musical-to-elapsed-time conversion, metronome, quantization grid and CLAP transport synchronization. Audio retains original sample rate/duration unless explicit stretching is requested; absolute versus musical anchoring remains open.

Song structure is annotation, not reusable patterns: sections do not contain or trigger musical data. The large counter optionally displays the current section name and changes its background to the user-defined section color. Support next/previous section navigation, direct named-section location, and selecting sections as time ranges for looping, recording or editing. Project maps and section definitions persist with the project. Exact end-of-song, transition, and selection semantics remain for detailed specification.

## External tape synchronization

Plan bidirectional synchronization with compatible reel-to-reel setups:
- Chase external LTC or MTC with configurable frame rate and timecode offset.
- Maintain alignment over long recordings despite clock drift and tape speed variation; initial positioning alone does not meet this requirement.
- Generate outgoing LTC/MTC where appropriate and provide compatible machine transport control (play, stop, locate, recording/punch where supported) through suitable hardware or a synchronizer.
- Specify sync status, dropout and loss-of-lock handling; consider an hours:minutes:seconds:frames mode in the floating counter during GUI design.

This is a roadmap requirement, not validated hardware compatibility. Automated tests cover timecode processing, but supported hardware configurations require real tape and synchronizer testing by volunteers. Exact interfaces, hardware matrix and release phase remain open.

## GUI visual direction

Use modern, scalable, resolution-independent vector graphics where practical, not a photorealistic vintage bitmap skin. Each mixer channel has an LED-style segmented meter: audio channels show signal level (paired meters for stereo), while external MIDI tracks show note activity/velocity. Clearly mark each strip MIDI or AUDIO by track type near its name; do not rely on meter color or motion alone to identify it. Apply consistent metering graphics to track channels, auxiliary returns and master. Favor clean typography, restrained color, legible controls and high-DPI scaling. Proposed meter details include green/amber/red bands, dB scale, peak hold and clip reset; measurement modes, ballistics, exact palette, geometry and final artwork remain subject to formal GUI approval. Conceptual mockups are not frozen designs.

## AI and structured commands

Optional provider-independent collaboration with local or remote AI, with no mandatory provider, subscription or network dependency for core functionality. A documented studio command interface supports structured project descriptions, patch/event/arrangement/mixer/automation edits and project analysis. Validate commands, preview and require user approval, support undo, and do not transmit recordings or samples without explicit permission. AI cannot modify application code or GUI during normal musical operation. The same interface can serve scripting, controllers and batch editing. Actual provider connectivity is subject to implementation-time capabilities.

## Design and implementation policy

Public development from inception under GPL, original UI and assets, documented provenance and transparent AI assistance. Specifications and original GUI design must be approved before any implementation. No implementation slice may independently deviate from the approved GUI.
