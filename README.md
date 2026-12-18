# Classical 2D Ising Model (Metropolis Monte Carlo)

A simulation of the classical 2D Ising model using the Metropolis Monte Carlo algorithm. It measures how the average magnetisation changes with temperature and compares the result with Onsager's exact critical temperature.

## The model

- An L x L grid of spins, each +1 or -1, with periodic boundary conditions (the edges wrap around).
- Energy: `E = -J * sum(s_i * s_j)` over nearest-neighbour pairs. Each spin has four neighbours.
- Units: `J = k_B = 1`, so temperature T is in units of J / k_B (not kelvin).

Unlike the 1D chain, the 2D model has a phase transition:

- **Below the critical temperature**, spins line up and |magnetisation| per spin is close to 1.
- **Above it**, spins are disordered and |magnetisation| is close to 0.

Onsager's exact solution gives, for an infinite grid:

```
Tc = 2 / ln(1 + sqrt(2)) ≈ 2.269
```

## Method

1. Start with all spins up.
2. Pick a random spin and compute the energy change `dE = 2 * J * s * (sum of 4 neighbours)` if it were flipped.
3. Metropolis rule: always flip if `dE <= 0`, otherwise flip with probability `exp(-dE / T)`.
4. One sweep = L x L flip attempts.
5. Discard the first 500 sweeps as warm-up, then record |magnetisation| per spin once per sweep.
6. Repeat for 11 temperatures between 1.0 and 3.5 and plot the averages.

## Parameters

| Parameter | Value |
|-----------|-------|
| Grid size L | 16 |
| Coupling J | 1.0 |
| Sweeps per temperature | 2000 |
| Warm-up sweeps | 500 |
| Temperatures | 11 points, 1.0 to 3.5 |
| Random seed | 1 (reproducible) |

## Output

The script saves the plot as `ising_2d_magnetisation.png`: average |magnetisation| per spin versus temperature, with Onsager's Tc marked as a dashed line.

Because L = 16 is a small grid, the transition appears rounded rather than sharp, and |m| does not drop exactly to zero above Tc. This is a finite-size effect.

## How to run

```bash
pip install -r requirements.txt
jupyter lab
```

Open `ising_classical-2D.ipynb` and run all cells. The pure-Python loop takes a while (about 5.6 million flip attempts in total), so expect it to run for some time.

## Possible extensions

- Repeat for L = 8, 16, 32 on one plot to see the transition sharpen towards Onsager's Tc (finite-size scaling).
- Measure energy, specific heat and susceptibility, which peak near Tc.
- Vectorise the update (checkerboard scheme) or use Numba for speed.
