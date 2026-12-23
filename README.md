# Crucible Anemometer

A self-contained, browser-ready main-menu prototype for the 2D foundry game.

Open `index.html` in a modern browser to view the animated foundry and use the
menu. Start Game opens the selected expedition briefing and guided Level 1
tutorial; Instructions also links to the tutorial. Level Selection, Settings,
and Exit each have their own menu panel. The first expedition is available,
while the later sectors are marked as coming soon.

The cup anemometer spins with wind-driven inertia. Click the rotor, or focus it
and use Left/Right or A/D to change direction; Space adds a stronger gust.

Each of the three tower gauges reports its own live wind speed. Adjust a
tower's heading with its slider or the keyboard until all three readings are
within 0.4 m/s of the 11.5 m/s target; the gauges turn green when balanced and
red while they differ. The Level 1 tutorial highlights the anemometer and each
tower in sequence, and guides players through the three recommended headings.

The repository does not yet include a game engine or gameplay code, so the
menu is implemented in plain HTML, CSS, and Canvas without external assets or
dependencies.
