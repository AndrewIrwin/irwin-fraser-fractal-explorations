# Irwin–Fraser fractal explorations

Two interactive apps about fractals and the waves that run on them:

- **[Fractal explorer](https://andrewirwin.github.io/irwin-fraser-fractal-explorations/)** draws Sierpinski gaskets, 2D and 3D tile fractals, and Cantor sets across every dilation ratio. Source: `index.html`.
- **[Fractal waves](https://andrewirwin.github.io/irwin-fraser-fractal-explorations/waves/)** runs a three-state cellular automaton of chemical waves on 2D and 3D tile fractals. Source: `waves/index.html`.

Each app is one HTML file in plain JavaScript, with no libraries and no build step. Open the file in a browser to run it locally. The 3D views need WebGL 2. The Jost typeface loads from Google Fonts, with a fallback when offline.

## Fractal explorer

Link straight to a mode: [Gasket](https://andrewirwin.github.io/irwin-fraser-fractal-explorations/#gasket), [Tiles](https://andrewirwin.github.io/irwin-fraser-fractal-explorations/#tiles), [Cantor λ](https://andrewirwin.github.io/irwin-fraser-fractal-explorations/#cantor).

### Gasket

A Sierpinski gasket, and anything else you can make from points and dilations.

- **Chaos game.** Pick a point P at random and move the current point x to P + r(x − P). Repeat. Drag the points, set a ratio and weight for each, or forbid some picks.
- **Subdivide.** Draw the same fractal exactly, level by level or down to the pixel.
- Zooming does not run out of points. The app finds the small copies of the fractal in view and plays the chaos game through them.

### Tiles

Recursive lattices in 2D and 3D. Each filled cell of a tile is replaced by a smaller copy of the tile. Presets include the Sierpinski carpet, Menger sponge and snowflakes.

- Edit the tile cell by cell, from 2 to 7 cells per side in 2D and 2 to 5 in 3D.
- Give each cell its own colour. The picture can blend the colours of all levels, or take them from the largest or smallest cells only.
- Mix two tiles by giving an order, such as `AB` or `ABB`.
- Or choose the tile at random, independently at every site of every level, with a set chance of tile B. The two tiles can differ in size. The dimension shown is the solution D of (1 − p) N_A b_A^(−D) + p N_B b_B^(−D) = 1, where N is a tile's filled cells and b its cells per side.
- Cut a 3D fractal along a side or corner to corner.
- The app reports the fractal dimension and whether the lattice is tree-like (one piece, no loops), sponge-like (loops) or in separate pieces. It counts loops from the Euler characteristic of a finite level, treating cells that share only a corner as joined.

### Cantor λ

The long-run density of x → λx + (1 − λ)s, with s picked at random from a set of points. Position runs across, the dilation ratio λ runs up, and colour shows density.

- With s = ±1, λ = 1/3 gives the middle-thirds Cantor set and λ = 1/2 a flat density. Above 1/2 the copies overlap and the density forms peaks and troughs.
- These densities are known as Bernoulli convolutions.
- Each row is computed from the fixed-point equation F(x) = Σ wᵢ F((x − (1 − λ)sᵢ)/λ) for the cumulative distribution F, not by random sampling.

### Controls

| Action | Input |
| --- | --- |
| Pan, or turn in 3D | Drag, arrow keys |
| Move in 3D | Shift-drag or right-drag |
| Zoom | Scroll, pinch, `+` and `-` |
| Fit the view | `0` |
| Play or pause the chaos game | Space |
| One chaos-game step | `s` |
| Choose a slice in Cantor λ | Click a row |

Keyboard shortcuts work when the focus is not on a control. Settings are saved in your browser.

## Fractal waves

Black tiles are sites and holes are empty. Tiles are edited, mixed and randomized as in the explorer, but the fractal stops at a **maximum ramification depth** (5 by default). That gives a lattice of fixed resolution: 243 × 243 for the Sierpinski carpet and 243 × 243 × 243 for the Menger sponge. If a tile is too large for the chosen depth, the app uses the deepest level that fits and says so.

### The automaton

Every site is quiescent, active or refractory. At each step, all sites change together:

1. A quiescent site with an active neighbour becomes active.
2. An active site becomes refractory.
3. A refractory site becomes quiescent.

New seeds, if any, then turn quiescent sites active. This order matters. A seed that lands right behind a front can spread only away from it, and such one-way waves are what lets a loop trap a wave. In our tests, seeding during the update instead never produced a self-sustaining wave.

- **Seeds:** click a tile, use one corner or central seed, scatter seeds at random, or keep seeding at every step.
- **Neighbours:** all 8 in 2D or 26 in 3D, corners included, or only the 4 or 6 that share a side or face.
- **Joined sides:** opposite sides are joined by default, so a wave that leaves one side comes back in at the other. This puts the 2D lattice on a torus and the 3D lattice on a 3-torus. Turn it off for closed edges.
- **Readouts:** active sites, share of sites reached, growth exponents from a single seed, the number of independent loops, and the repeat period once seeding stops.

### What to look for

- On lattices with loops, such as the carpet, continuous seeding leads to self-sustaining oscillators that fill the lattice.
- On tree-like lattices with closed edges, such as the snowflake, every wave dies out once seeding stops. Joining the sides gives the snowflake loops that run through its corners and edges, so waves can persist.
- Mixed fractals can repeat with periods longer than the basic 3 steps.

The rule is the one in Irwin and Fraser (1990), Eq. 1.1, with the same neighbourhood in 2D: every site that shares an edge or a corner. As in the paper, seeding is a separate step that acts only on quiescent sites. The rule is also known as the Greenberg–Hastings model of an excitable medium.

### The real thing

The Belousov–Zhabotinsky (BZ) reaction shows waves like these in a dish of chemicals. Compare the app with this time-lapse:

- **Video:** Stephen Morris, [The Belousov Zhabotinsky reaction 8 x normal speed (no music)](https://www.youtube.com/watch?v=jRQAndvF4sM), YouTube.

See [Chemical waves and excitable media](#chemical-waves-and-excitable-media) for background reading.

## References

The first paper prompted the Tiles mode and Fractal waves. The second prompted the Cantor λ mode.

- A. J. Irwin and S. J. Fraser, "Cellular automaton model of chemical wave propagation on fractals," *The Journal of Chemical Physics* **93**(5), 3471–3483 (1990). [doi:10.1063/1.458829](https://doi.org/10.1063/1.458829), [PDF at mmab.ca](https://www.mmab.ca/pubs/fraser-1990-jcp-ca.pdf)
- A. J. Irwin, S. J. Fraser and R. Kapral, "Stochastically induced coherence in bistable systems," *Physical Review Letters* **64**(20), 2343–2346 (1990). [doi:10.1103/PhysRevLett.64.2343](https://doi.org/10.1103/PhysRevLett.64.2343), [PDF at mmab.ca](https://www.mmab.ca/pubs/ifk-prl-64-2343_figure_fixed.pdf)

The apps are independent implementations and do not reproduce the papers' figures.

### Chemical waves and excitable media

- [Belousov–Zhabotinsky reaction](https://en.wikipedia.org/wiki/Belousov%E2%80%93Zhabotinsky_reaction), Wikipedia. An introduction.
- A. N. Zaikin and A. M. Zhabotinsky, "Concentration wave propagation in two-dimensional liquid-phase self-oscillating system," *Nature* **225**, 535–537 (1970). Waves in a thin layer of the BZ solution. [doi:10.1038/225535b0](https://doi.org/10.1038/225535b0)
- A. T. Winfree, "Spiral waves of chemical activity," *Science* **175**, 634–636 (1972). A broken wave curls into spirals that crowd out the ring waves. One-way waves in Fractal waves act in a similar way. [doi:10.1126/science.175.4022.634](https://doi.org/10.1126/science.175.4022.634)
- J. M. Greenberg and S. P. Hastings, "Spatial patterns for discrete models of diffusion in excitable media," *SIAM Journal on Applied Mathematics* **34**(3), 515–523 (1978). The three-state rule used in Fractal waves. [doi:10.1137/0134040](https://doi.org/10.1137/0134040)

### A. K. Dewdney, "Computer Recreations," *Scientific American*

- "A computer microscope zooms in for a look at the most complex object in mathematics," **253**(2), 16 (August 1985). Zooming into the Mandelbrot set.
- "Wallpaper for the mind: computer images that are almost, but not quite, repetitive," **255**(3), 14 (September 1986). [doi:10.1038/scientificamerican0986-14](https://doi.org/10.1038/scientificamerican0986-14)
- "Of fractal mountains, graftal plants and other computer graphics at Pixar," **255**(6) (December 1986). [Column page](https://www.scientificamerican.com/article/computer-recreations-1986-12/)
- "Probing the strange attractions of chaos," **257**(1), 108–111 (July 1987). [Column page](https://www.scientificamerican.com/article/computer-recreations-1987-07/)
- "Beauty and profundity: the Mandelbrot set and a flock of its cousins called Julia," **257**(5), 140 (November 1987). [doi:10.1038/scientificamerican1187-140](https://doi.org/10.1038/scientificamerican1187-140)
- "The hodgepodge machine makes waves," **259**(2), 104–107 (August 1988). A cellular automaton that imitates chemical waves, the subject of Irwin and Fraser's paper. [doi:10.1038/scientificamerican0888-104](https://doi.org/10.1038/scientificamerican0888-104)
- "Random walks that lead to fractal crowds," **259**(6) (December 1988). [Column page](https://www.scientificamerican.com/article/computer-recreations-1988-12/)

### Martin Gardner, "Mathematical Games," *Scientific American*

Gardner's monthly run ended in December 1980. His fractal columns are from the 1970s:

- "In which 'monster' curves force redefinition of the word 'curve'," **235**(6), 124 (December 1976). [doi:10.1038/scientificamerican1276-124](https://doi.org/10.1038/scientificamerican1276-124)
- "White and brown music, fractal curves and one-over-f fluctuations," **238**(4), 16 (April 1978). [doi:10.1038/scientificamerican0478-16](https://doi.org/10.1038/scientificamerican0478-16)

## A comment on Q-A-R and S-I-R

The three states of Fractal waves, quiescent, active and refractory (Q-A-R), line up with the susceptible, infected and recovered (S-I-R) states of epidemic models. A front of activity is an outbreak, a refractory site is immune, and a new seed is a case that arrives from outside.

| | Q-A-R, as in Fractal waves | Classic S-I-R |
| --- | --- | --- |
| Cycle | Q → A → R → Q | S → I → R, and R is final |
| Immunity | Lasts one step | Lasts for ever |
| Catching it | Certain, if a neighbour is active | A matter of rates or chance |
| Space | Sites on a lattice, with fixed neighbours | Usually a well-mixed population |
| Long run | Dies out, or cycles for ever on loops | Always burns out in a closed population |

**Where they agree.** Start with a few seeds in a quiet lattice and add no more. Each connected site is then active exactly once, at the step when the nearest seed's front arrives. Making immunity permanent would change nothing about where or when activity spreads, so the result is an S-I-R epidemic on the lattice in which every contact infects.

**Where they differ.** Because refractory sites become quiescent again, Q-A-R is closer to an S-I-R-S model, in which immunity wears off. A one-way wave on a loop can meet sites that have already recovered, and so go round for ever. That is the counterpart of a disease that becomes endemic. With permanent immunity it would stop after one lap. Tree-like lattices have no loops, so there activity needs a steady supply of new seeds, much as a disease in a small population may need imported cases.

**What Q-A-R leaves out.** Infection here is certain, so there is no epidemic threshold: one seed reaches everything connected to it. When infection on a lattice is a matter of chance, an outbreak stays local below a critical infection rate and can spread without limit above it, and the transition belongs to the theory of percolation (Grassberger 1983).

- W. O. Kermack and A. G. McKendrick, "A contribution to the mathematical theory of epidemics," *Proceedings of the Royal Society A* **115**, 700–721 (1927). [doi:10.1098/rspa.1927.0118](https://doi.org/10.1098/rspa.1927.0118)
- P. Grassberger, "On the critical behavior of the general epidemic process and dynamical percolation," *Mathematical Biosciences* **63**, 157–172 (1983). [doi:10.1016/0025-5564(82)90036-0](https://doi.org/10.1016/0025-5564%2882%2990036-0)

## Acknowledgements

Simon Fraser (Chemistry, University of Toronto, St George & Scarborough) gently led me through all this work over three undergraduate research summers. It was a marvellous introduction to exploring ideas with a mentor and a computer.

Claude Pro wrote all the code and everything but these two sentences with just a few sentences of prompts on the afternoon of December 24, 2026.

## License

[MIT](LICENSE), copyright 2026 Andrew Irwin


