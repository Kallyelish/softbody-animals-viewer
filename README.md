# Soft-body animals: real-time viewer

**Live:** https://kallyelish.github.io/softbody-animals-viewer/

This page runs muscle-driven voxel soft bodies (horse, cow, zebra) live in the browser. The controllers were trained by back-propagating through a differentiable mass-spring simulator so that each animal walks like an artist's keyframed walk cycle.

- The page is self-contained: a JavaScript port of the simulator (1 ms steps), the trained neural controllers and WebGL2 rendering, all in `index.html`.
- **Rendering:** the solid animal is the physics simulation. The translucent blue animal is the artist's walk cycle, carried forward at its implied speed.
- **Controls:**
  - sliders for gravity, friction, damping and muscle strength;
  - a push button: the horse and zebra were fine-tuned with random pushes;
  - views: mesh, spring lattice (coloured by strain), or both.
- **Models:** Quaternius "Farm Animals" (CC0).

VIZA 659 final project.
