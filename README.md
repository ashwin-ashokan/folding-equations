# Folding equations

Animated art from recursive equations. One HTML file, no dependencies, works offline.

Open `index.html` in any modern browser.

## Pieces

| Piece | Equation |
| --- | --- |
| Clifford attractor | `x → sin(a·y) + c·cos(a·x)`, `y → sin(b·x) + d·cos(b·y)` |
| De Jong attractor | `x → sin(a·y) − cos(b·x)`, `y → sin(c·x) − cos(d·y)` |
| Julia set | `z → z² + c`, with `c = re + im·i` |

For the attractors, each point is fed back into the equation over and over, and the
brightness of a pixel shows how often points land there. For the Julia set, color shows
how quickly each starting point escapes.

## Controls

- **Pause / Play**: stop or resume the drift through parameter space.
- **Parameter sliders**: set a value by hand. Moving one pauses the animation.
- **New path**: pick a new random route for the parameters.
- **Colors**: cycle through four palettes.
- **Speed**: how fast the parameters drift.
- **Save image**: download the current frame as a PNG, with the parameters in its file name.

If your system is set to reduce motion, the page starts paused.
