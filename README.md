# Self-Tracking Optical Sorting: A Push That Moves with the Bead

[中文说明](README_zh.md)

A simulation study that follows up on [Scattering-Feedback Optical Sorting](https://github.com/711711-za/scattering-feedback-sorting). It replaces three masks with one, makes the push follow the bead, and compares the result with an optimized fixed light pattern.

## 1. Question

In the earlier study, light scattered by a microbead passed through three fixed phase masks and came back to push the same bead. Two things were left open:

- The push faded once the bead had moved about 1.3 µm, so the bead stopped there.
- An optimized *static* light pattern reached comparable accuracy. One candidate for a real difference was **sorting that must tolerate a large spread in particle position**.

This study tests that candidate:

> **Can the returned light follow the bead, so that the push is the same wherever the bead happens to be?**

## 2. Idea

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/dark/concept.png">
  <img src="figures/light/concept.png" alt="Concept">
</picture>

*(a) Layout. (b) In a fixed pattern the push depends on where the bead is. (c) Here the returned spot is made of the bead's own light, so it travels with the bead.*

Two changes make the push follow the bead:

1. **Put the only mask in the pupil (Fourier) plane.** When the bead moves sideways, its scattered light only gains a phase tilt there. The mask does not change that tilt, so the returned spot shifts by the same amount as the bead.
2. **Block the unscattered light.** The illumination does not move with the bead. A small stop at the centre of the pupil removes it, leaving only light that the bead itself scattered.

The bead then sits on the slope of a spot that it carries along. The mask sets which way the slope pushes, and for which material.

## 3. How it was tested

- **Particles.** 3 µm polystyrene (PS, n = 1.575) and silica (SiO₂, n = 1.45) beads in water, 808 nm light.
- **Light.** A 70 mW sheet from below, 20 µm × 5 µm (beam radii across and along the flow). Collection and refocusing at NA 1.0, 26 % round-trip efficiency.
- **Mask.** One phase mask, 40 pixels across the pupil, with a 0.10 × 0.20 NA stop at its centre.
- **Return path.** Forward-scattered light is collected above the channel, passes the mask once, and comes back from above through a loop. The loop is assumed to form an upright image of the bead at its original size. A single mirror behind the mask would invert the image, and the spot would then move the opposite way, so a real setup needs an extra imaging stage.
- **Physics.** Vector Mie scattering, with forces from momentum flux.
- **Coherence.** The loop is assumed to be longer than the coherence length of the laser, so the returned light does not interfere with the illumination and their forces simply add.
- **Motion.** 3D motion with flow and Brownian motion, from inlet to outlet. A stiff spring (20 pN/µm) holds the beads near the focal plane.
- **Baseline.** A static light pattern with the same objective, the same number of mask pixels and up to 70 mW. Its pattern *and* its power were optimized separately for each task and inlet width, starting from 800 random tilted lattices per search. It was given 100 % transmission, which favours the baseline.

**Mask A** is trained to push PS and leave SiO₂. **Mask B** is trained for the reverse.

## 4. Results

### The push follows the bead

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/dark/force_vs_position.png">
  <img src="figures/light/force_vs_position.png" alt="Sideways force against bead position">
</picture>

*Sideways force on a bead at different positions across the channel. The band marks ±20 % of the force at the centre.*

Over an 8 µm range (±4 µm) the push on the target material keeps its direction and most of its strength: −18 % to +4 % for mask A, −21 % to +6 % for mask B. The target set beforehand was ±20 %, so mask A meets it across the channel and mask B just misses it. *Along* the flow the push fades with the light sheet, as intended.

### A wide mixed stream splits in two

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/dark/stream_split.png">
  <img src="figures/light/stream_split.png" alt="Trajectories and outlet positions">
</picture>

*(a, b) Trajectories of 35 beads per material at 70 mW and 50 µm/s. (c, d) Outlet positions. The dotted line is the dividing position, chosen on separate runs.*

| Mask | Mixed stream at the inlet | Beads on the correct side at the outlet |
|---|---|---|
| A, push PS | 4 µm wide | 99.9 % |
| B, push SiO₂ | 2 µm wide | 99.9 % |

Mask B does what ordinary optical forces do not favour: it moves the *weaker* scatterer (median 3.7 µm) much further than the stronger one (0.6 µm).

### The displacement no longer saturates

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/dark/limits.png">
  <img src="figures/light/limits.png" alt="Displacement against dwell time, and force against bead size and height">
</picture>

*(a) Median displacement, with bars from the 5th to the 95th percentile. (b, c) Force against bead diameter and height, computed on a coarser grid that reads up to 6 % high.*

Because the spot travels along, a slower flow simply gives a longer push. With mask A the median displacement grows from 0.9 µm at 400 µm/s to 8.0 µm at 50 µm/s, where the three-mask version stopped at about 1.3 µm. The rule also holds for diameters from 2.85 to 3.15 µm.

### Against the best static pattern

For sorting alone, static light is just as good. Optimized for the two streams above, it sorted them at least as well, using less power:

| Task at 50 µm/s | Own light, 70 mW | Static light |
|---|---|---|
| Push PS, 4 µm stream | 99.9 % | 99.95 % (17 mW) |
| Push SiO₂, 2 µm stream | 99.9 % | 100 % (48 mW) |

The difference is in *how* the beads move. The figure judges every bead by its own displacement, in two ways. The **strict rule**, fixed before the runs, asks the target to move at least 1 µm and the other material at most 0.3 µm. **One threshold** only asks the target to move further than some distance and the other material less. It was added later, because the strict rule turned out to be hard on static light.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="figures/dark/against_static.png">
  <img src="figures/light/against_static.png" alt="Own light against optimized static light">
</picture>

*2000 beads per material and point. The static pattern was optimized separately for every point; the same two masks were used throughout.*

- **Pushing PS: a tie.** This is the direction that ordinary optical forces favour.
- **Pushing SiO₂: static light moves both materials.** Averaged over position, any static pattern pushes PS 4.4 times harder than SiO₂. It can still send SiO₂ further by catching PS on its fringes, but PS moves too, so it fails the strict rule (62 % against 91 % for a 4 µm stream, averaged over the two materials). The bead's own light leaves PS almost where it was.
- **Widest stream, 8 µm: own light is ahead in displacement only** (99.9 % against 89.8 % with one threshold). The beads move less than the width of the stream, so neither method would separate them at the outlet.

So the benefit of the bead's own light is not higher sorting accuracy. It is a push that does not depend on where the bead is across the channel, and that can move the weaker scatterer while leaving the other one almost in place.

### Checks on the numbers

- **Grid.** Refining the angular grid from 80 to 120 points changes the working force by less than 1 %.
- **Trajectories.** Runs with a halved time step and new random seeds agree with the originals within their scatter: under 1 point for mask A and up to about 4 points for mask B, at 400 beads per run.
- **Leakage.** If 0.1 % of the unscattered light gets past the stop, the push on the target changes by at most 6 %, and the unwanted push on the other material grows by up to 40 %. At 1 % leakage the unwanted push doubles.
- **Height without the spring.** The light also pushes beads upward, by up to 2.7 pN. With the spring removed and the height limited only by a shallow channel (±0.4 µm of free play), both streams in the table above still split correctly for at least 99.8 % of beads. Extra drag from the walls was not included.
- **Image size.** A 2 % magnification error in the return path changes the push on the target by at most 5 % over ±4 µm; a 5 % error changes it by up to 27 %. With an inverted image the push is lost, or even reversed, within 1 µm of the centre.
- **Baseline.** The fast force map used to optimize the static pattern agrees with direct Mie sums to 10⁻⁶.

## 5. Limits and next questions

- **Neighbouring beads interfere.** A second bead a few µm to the side can cut the push by more than half. The method needs a dilute stream.
- **Height matters.** At 1 µm off focus, mask A loses more than half its push. Because the light pushes upward, sheath flow alone would not hold the beads; a shallow channel is the more realistic choice.
- **Flow is slow.** The displacements above need 50–200 µm/s at 70 mW. This is a mechanism study, not a fast sorter.
- **Idealized optics.** Wall reflections, heating and multiple round trips are ignored, and the loop that returns an upright image has not been designed in detail.

The next step is an experiment with one bead: hold the mask fixed, move the bead, and check that the returned spot moves with it.

## Related work

- M. P. MacDonald, G. C. Spalding and K. Dholakia, [Microfluidic sorting in an optical lattice](https://doi.org/10.1038/nature02144), *Nature* **426**, 421 (2003). Static tilted lattices, the family from which the baseline here starts.
- K. Ladavac, K. Kasza and D. G. Grier, [Sorting mesoscopic objects with periodic potential landscapes: Optical fractionation](https://doi.org/10.1103/PhysRevE.70.010901), *Phys. Rev. E* **70**, 010901 (2004). How locking to a static pattern separates particles.
- M. Horodynski et al., [Optimal wave fields for micromanipulation in complex scattering environments](https://doi.org/10.1038/s41566-019-0550-z), *Nat. Photonics* **14**, 149 (2020). Shaping light for the largest force on a chosen particle.
- Self-aligned trapping with a particle's own light has been studied with [intracavity feedback](https://arxiv.org/abs/1808.07831) and with phase-conjugating mirrors. The difference here is a trained mask that makes the returned light push one material and not the other.

## Code and data

The simulation code and data are available on request.

## Acknowledgements

The simulations, figures and text were produced with substantial help from AI coding assistants. The checks listed above were run by those tools; they have not been independently reproduced.
