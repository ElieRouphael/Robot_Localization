# Robot Localization with a Particle Filter

An interactive demo and mathematical write-up of **Monte Carlo Localization (MCL)**: a
robot figures out where it is on a terrain-elevation map using only noisy motion commands
and a single elevation sensor, by maintaining a cloud of candidate poses ("particles")
that converges onto the true position.

You drive a robot around a grayscale elevation map with the keyboard. The robot does not
know where it is — a particle filter estimates its pose from noisy sensor readings, and
you watch the particle cloud collapse onto the robot as evidence accumulates.

<p align="center">
  <img src="images/coords.png" width="320" alt="Map coordinate system">
</p>

## How it works

The state is the robot pose **s** = (x, y, θ). A recursive Bayes filter tracks the
posterior over the pose, approximated by `N` weighted particles. Each key press runs one
Sampling-Importance-Resampling (SIR) cycle:

1. **Predict** — push every particle through the motion model (kinematics + Gaussian noise).
2. **Weight** — score each particle by how well its map elevation matches the sensor reading.
3. **Resample** — redraw particles in proportion to their weights (good poses survive).
4. **Roughen** — jitter particles to keep the cloud diverse.
5. **Estimate** — the best-guess pose is the mean of the particle cloud.

The full derivation — motion model, measurement likelihood, importance weights,
resampling, and the notation dictionary mapping the code variables to standard scientific
symbols — is in **[`particle_filter_math.ipynb`](particle_filter_math.ipynb)**.

## Repository contents

| File | Description |
|------|-------------|
| `particle_filter_math.ipynb` | **Main notebook** — the math explained in scientific notation, with commented code and the runnable interactive demo. |
| `map.png` | The terrain-elevation map used for localization. |
| `images/` | Figures used in the notebook (coordinate frame, Gaussian, alternate map). |
| `requirements.txt` | Python dependencies. |

## Requirements

- **Python 3.13** (OpenCV does not yet ship a wheel for 3.14).
- A **local** machine with a desktop — the demo opens a native OpenCV window, so it will
  **not** work on Colab / Binder / any remote-hosted Jupyter.

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

## Running the demo

1. Open `particle_filter_math.ipynb` in Jupyter Lab/Notebook or VS Code.
2. Run all cells top to bottom (**Cell → Run All**).
3. The final cell opens a window titled **`map`** (it may appear behind the browser —
   check the taskbar). **Click the window once** so it has keyboard focus, then drive:

| Key | Action |
|-----|--------|
| **W** or **↑** | step forward |
| **A** or **←** | turn left |
| **D** or **→** | turn right |
| **Q** or **Esc** | quit |

Legend: **green** = true robot (with a heading line), **blue** = particles,
**red** = the filter's best guess.

> **Tip:** turning (A/D) rotates the heading *in place* — the green heading line swings
> while the dot stays put. Turn to aim, then press **W** to move. Localization only
> tightens after a *forward* step, so walk the robot around to watch the cloud converge.

## Notes

- The cell "looks stuck" while running — that's expected; it is blocked in its own input
  loop until you press **Q**.
- Before committing, clear notebook output (**Kernel → Restart & Clear Output**) to keep
  diffs clean.

## Credits

Based on the classic *Robot Localization with Python and Particle Filters* exercise,
extended with a scientific-notation mathematical companion and a Windows-compatible,
notebook-runnable interactive demo.
