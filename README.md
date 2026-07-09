# Cube Solver — Solve Viewer

Interactive 3D viewer of a neural-network Rubik's cube solver that bootstraps
from the deliberately-terrible "% of stickers correct" reward. Orbit the cube,
scrub through 24 real solves of **uniformly-random** cubes, and watch the net's
predicted value / P(solve) / moves-to-go at every state.

Single self-contained `index.html` (no build, no dependencies). Served via GitHub Pages.
