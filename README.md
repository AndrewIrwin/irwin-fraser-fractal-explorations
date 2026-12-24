# Fractal explorer

**[Open the app](https://andrewirwin.github.io/irwin-fraser-fractal-explorations/)**

An interactive fractal explorer in one HTML file. It is plain JavaScript with no libraries and no build step. Open `index.html` in a browser. The 3D view needs WebGL 2. The Jost typeface loads from Google Fonts, with a fallback when offline.

## Modes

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

## Controls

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

## References

The Tiles and Cantor λ modes were prompted by these two papers:

- A. J. Irwin and S. J. Fraser, "Cellular automaton model of chemical wave propagation on fractals," *The Journal of Chemical Physics* **93**(5), 3471–3483 (1990). [doi:10.1063/1.458829](https://doi.org/10.1063/1.458829)
- A. J. Irwin, S. J. Fraser and R. Kapral, "Stochastically induced coherence in bistable systems," *Physical Review Letters* **64**(20), 2343–2346 (1990). [doi:10.1103/PhysRevLett.64.2343](https://doi.org/10.1103/PhysRevLett.64.2343)

The app is an independent implementation. It does not reproduce the papers' figures, and it does not simulate chemical waves.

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

## License

[MIT](LICENSE), copyright 2026 Andrew Irwin
