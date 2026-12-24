# Crucible Anemometer

A self-contained, browser-ready main-menu prototype for the 2D foundry game.

Open `index.html` in a modern browser to view the animated foundry and use the
menu. Start Game opens the guided Level 1 tutorial; Instructions also links to
the tutorial. Level Selection launches either Level 1 or the advanced Level 2.
The molten-slag channel glows, flows, and cycles through cooling surface crusts.
Settings and Exit each have their own menu panel.

The cup anemometer spins with wind-driven inertia. Click either side or drag
the rotor to spin it; focus the rotor and use the arrow keys or W/A/S/D.
Space adds a strong clockwise gust; Shift+Space adds one counterclockwise.
The on-screen Controls guide includes spin buttons and tower-heading shortcuts;
focused tower sliders also accept arrows or WASD to adjust headings in 15° steps.
The foundry backdrop adds glowing embers, furnace sparks, rising chimney smoke,
flickering layered flames, and molten-metal splashes. Particle pools are capped
for compact screens, and smoke uses cached canvas sprites. The Foundry
particles setting toggles airborne embers, sparks, and splashes. Background
ambience and synthesized rotor, control, and heading sounds are available in
Settings; audio starts after the first user interaction.

Each of the three tower gauges reports its own live wind speed. Adjust a
tower's heading with its slider or the keyboard until all three readings are
within 0.4 m/s of the 11.5 m/s target; the gauges turn green when balanced and
red while they differ. The Level 1 tutorial highlights the anemometer and each
tower in sequence, and guides players through the three recommended headings.

Level 2, Ashfall Gallery, introduces five independently adjustable wind nodes.
Gravity cycles through three phases, changing the shared wind-speed target and
local draft headings; cooling slag periodically deflects selected nodes.
Every fifth rotor gust or completed heading change also rotates gravity 90
degrees clockwise. The rotation is animated, and gravity changes the direction
embers drift. Follow the gravity and cooling indicators, then align all five
gauges before the next phase. The shift completes when all readings are within
0.5 m/s of the current target and balanced with one another. Reduced-motion
mode advances gravity changes without animation.
Level 1 has a three-minute countdown (including its guided tutorial); Level 2
has two minutes. The HUD warns at 30 and 10 seconds. When time expires, the
game freezes the attempt and shows its score, aligned objectives, and actions.
Timed-out attempts receive no completion or efficiency bonuses and cannot
replace a saved best. Choose Retry or Return to foundry from the result panel.

Scores award 100 points per node within its target tolerance and up to 100
accuracy points based on average target deviation. Completing a level adds
250 points and an efficiency bonus starting at 500, reduced by 25 per action.
Level 1 counts heading changes; Level 2 also counts rotor gusts. Best scores
and action counts are saved separately for each level in browser storage.

The repository does not yet include a game engine or gameplay code, so the
menu is implemented in plain HTML, CSS, Canvas, and browser-generated audio
without external assets or dependencies.
