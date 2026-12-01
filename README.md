## Progress

### Day 1: sequence ([`day1/pulseq/level2_advanced.py`](day1/pulseq/level2_advanced.py))

Diffusion-weighted spin-echo EPI built with pypulseq, milestones 1–4 pass `check_seq.py`:

- **EPI readout:** the ADC is sized over the ADC window (flat top + sampled ramp parts) instead
  of the whole RO trapezoid, so the phase-encoding half blips stay outside the ADC.
  Readout bandwidth 1920 Hz/pixel, ADC window on the 10 µs gradient raster, so each line
  covers the full kx range.
- **TE/TR timing:** the navigator duration (`dNav`) is now included in the TE and TR calculation.
- **Multiple b-values:** `b_values` takes a list; `diffGrads[i]` holds the diffusion gradients
  for the i-th sorted b-value, all with the timing of the largest b (same TE), and b = 0 gets
  a delay of the same length. The sequence loops over the b-values (label `ECO` = b index).
  Milestones 5 and 6 (up to 16 b-values, b ≤ 2000 s/mm², TE 56 ms) build the sequence,
  but `check_seq.py` still assumes a single b-value per run and reports failures there.

**Refocusing pulse:** sinc vs. SLR 180°: pulse shape, Bloch-simulated profiles and the
resulting spin-echo slice profile.

![Refocusing pulses](day1/pulseq/figures/Refocusing_pulses_fig1.png)

**Sequence diagram of one slice:** 90° excitation, navigator echoes, 180° refocusing with
crushers, then the blipped EPI echo train with ramp sampling.

![Spin-echo EPI sequence diagram](day1/pulseq/figures/SE_EPI_fig1.png)

**k-space:** kx and ky at the ADC samples (ky steps only between lines) and the
k-space trajectory with partial Fourier.

![k-space trajectory](day1/pulseq/figures/SE_EPI_fig4.png)

### Day 1: b-value optimisation ([`day1/placenta_b_optimisation.ipynb`](day1/placenta_b_optimisation.ipynb))

- **Signals:** the ADC model and Rician noise simulate 5000 voxels at our 16 b-values.
- **Baseline fit:** `fit_adc` is a vectorised non-linear least-squares fit of
  S = S0·exp(−bD), with the same results as `curve_fit` per voxel but about 80× faster.
  With all b-values at SNR 30: RMSE ≈ 8·10⁻⁵ mm²/s, correlation 0.995.
- **Protocol plot:** `plot_protocols` shows the full protocol against the b-values
  TADRED selects (and random or evenly spaced subsets) on one b-axis.
- **Next:** run TADRED, then compare its subset with random and evenly spaced subsets.
