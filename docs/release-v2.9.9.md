## What's new in 2.9.9: whole rooms in widescreen

Fixed, all in widescreen:

- **Streets of Rage 3 and Bare Knuckle III: the top corners of a room were black or cut off beside the health bar (#19).** This happened wherever the wide view stops at the end of a room: round 2's club, round 5's halls, round 6's roof, round 7's scenes and more. The room's top now goes on to the screen's edges.
- **Streets of Rage 3 and Bare Knuckle III: a strip of another floor could stay on screen when the map changes (#20).** The wide sides kept what was drawn there before the change. They're now drawn again. This fits round 6's half-drawn room from the report, but it was tested by changing the map directly, not by playing through that spot.
- **Streets of Rage 2: a letter of the stage title flashed at the right for one frame as play began (#17).**

Checked, not changed:

- 56 scenes of Streets of Rage 3 and Bare Knuckle III play exactly as in 2.9.8 in widescreen. With widescreen off, all three games and Bare Knuckle III still match the interpreter frame for frame.

Not fixed yet:

- **The background jitter at the start of a level (#17):** measured frame by frame at the first round of each game, and the background held still every time. If you still see it, the game, the round and your frame rate would help.
- **Sprites flickering in 7A's robot factory when it's crowded (#21):** not reproduced.
- **A light black flicker with high frame rate (Streets of Rage 2).**

Everything from 2.9.8 is in this release. If you have 2.9 or later, the collection offers this update when it opens. On Linux with the native build, run the new source's `tools/install.sh` again to update.
