In order to compare the physics and object behaviours of vanilla Keen to those of Omnispeak, it is useful to compare the state of the game object list in Omnispeak after running a demo that has been recorded in vanilla Keen.  Using CKPATCH, a custom interrupt can be called after the demo playback has completed so that DOSBOX breaks, allowing the user to dump the game object list memory.  Omnispeak can be compiled with a function that produces similar output.  Taking the diff of the two files should allow us to more easily test new object behaviours.

To do this:
- Record a demo with ``F10+D`` in the original Keen game you're using.
- Play it back using the ``kdumper`` patches in ``tools/kdumper/``. You'll also need to use modkeen or modId to insert the recorded demo for playback.
- When using ``kdumper``, you'll want to redirect the output to a file, e.g. ``CK4PATCH k4e14dmp.pat > DEMOKEEN.DMP``
- Build omnispeak with the playloop dumper enabled (``make DEBUG=1``). You can optionally build a version with no graphical output if you want to automate this: ``make DEBUG=1 RENDERER=null``.
- Play back the demo, and dump the game state with ``./omnispeak /DEMOFILE DEMO.CK4 /DUMPFILE DEMOOMNI.DMP``.
- If the two dump files (``DEMOKEEN.DMP`` and ``DEMOOMNI.DMP``) are identical, then there's no difference in physics between the two games.
- If not, you can inspect the differences more easily using the dump printer. Build it with ``make dumpprinter``, then run ``./dumpprinter DEMOKEEN.DMP [episode number] > DEMOKEEN.TXT`` (and the same for the DEMOOMNI file). These will give plain-text versions of the dumps, one line per object, per frame. These differences should help you track down any physics bugs.

This is all done automatically for the Keen 4 built-in demos on every commit, using the pre-recorded dumps in the ``test/`` directory. See the ``test.yml`` file for details:
https://github.com/sulix/omnispeak/blob/master/.github/workflows/tests.yml

The dumps for Keen 5 and 6 are included as well, but these do required the official data files to run.