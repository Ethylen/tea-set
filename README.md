# tea-set

A realistic 3D tea set for the browser, made with [three.js](https://threejs.org): a glass teapot, four cups with their teaspoons, a copper kettle, a tea bag with its leaves and a bowl of sugar.

**Open it: https://ethylen.github.io/tea-set/**

- Hold “Add water” or “Pour a cup” to pour and let go to stop. A short press gives a splash. Keep holding past full and the cup or teapot overflows.
- Steep the tea bag, add sugar, or start over (which also wipes the table) with the buttons.
- Drag the tea bag, a cup, a spoon, the kettle or the teapot to move it, with a mouse or a finger.
- Dip the bag in the pot or in a cup. Hold the teapot over a cup, or the kettle over the pot or a cup, and it pours until you let go. Pause longer over bare wood to pour on the table.
- A wet tea bag drips on whatever is under it and leaves a pool in its dish. Tap the sugar bowl, or drag a cube off the top of it into a cup: it sinks and melts in the tea, or in a puddle. The bowl holds 12 cubes; “Start over” refills it.
- Drag a spoon into a cup and move it round to stir, or hold “Stir”. The tea climbs the wall of the cup, and if you stir too fast it goes over the rim; a fuller cup spills sooner. Stirring melts the sugar faster. Let go to leave the spoon in the cup, on a saucer or on the table. Tap a spoon for a few gentle turns.
- Drag anywhere else to look around. Scroll or pinch to zoom.

There is also something hidden, and it makes noise. Try knocking on the bare table, five times, quickly. (Or type “smash”.) Everything but the kettle gives way after a few blows, the tea runs out over the table, and the pieces can be broken again, down to crumbs. So can the sugar. “Start over” mends it all.

Everything is in `index.html`. There is nothing to build. It loads three.js, a room light picture from [@pmndrs/assets](https://github.com/pmndrs/assets) and two fonts from the web, so it needs an internet connection.
