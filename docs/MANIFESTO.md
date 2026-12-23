# SimpleMultitrack manifesto

SimpleMultitrack is being designed on a humble HP 8460p. That matters. A computer does not need to be from the last 18 months to be a worthwhile place to make music.

Our goal is a capable, pleasant, self-contained DAW that works across a wide variety of systems. The mixer, recording, MIDI sequencing, editing and project management should remain responsive on modest hardware. The interface should look modern and scale cleanly without requiring expensive graphics hardware.

We will pursue that goal through deliberate engineering: avoid work when tracks and effects are idle, keep the audio engine separate from GUI drawing, measure CPU and memory use, and test ordinary recording and mixing workflows on modest machines alongside current ones. Performance regressions deserve attention, not dismissal because a faster computer exists.

CLAP plugins and large projects can demand more resources than the DAW itself. We cannot guarantee every plugin or project will run on every older machine. We can keep the core efficient, make resource use understandable, and publish honest test results and supported configurations.

The project is public from the start. Its design and implementation should remain original, reviewable and respectful of users' existing equipment. A comfortable studio should be accessible to people making music with the computers they already have.
