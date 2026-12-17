<!-- ak-author -->
<p align="center">
  <a href="https://eng-amer-karim.vercel.app"><img src="author.png" width="88" height="88" alt="Eng. Amer Karim"></a><br>
  <a href="https://eng-amer-karim.vercel.app"><b>Eng. Amer Karim</b> — Senior 2027 · One Day or Day One</a>
</p>

---

# Murmuration

A flock of birds in three dimensions, with no animation and no path: every bird steers itself from what its neighbours are doing.

## What it does

- **Three rules** - separation, alignment and cohesion, each with its own slider
- **Spatial hash grid** - neighbours come from the 27 cells around each bird, so the flock stays at sixty frames a second
- **A hawk** - click anywhere in the sky to drop a hawk; the flock scatters around it and closes up again behind it
- **Order readout** - the polarisation of the flock, the length of the average heading, live from 0 to 1
- **Presets** - murmuration, loose swarm, storm, stream
- **Trails** - follow a sample of the flock and watch the paths they carve

## Controls

- Drag to orbit, scroll to zoom
- Click the sky to drop a hawk
- Sliders reshape the flock while it flies

## Built with

JavaScript, Three.js and WebGL. The boids, the neighbour grid and the statistics are all written for this project.

## Author

Amer Karim

## Run it

Open index.html in a browser, or visit the GitHub Pages link.
