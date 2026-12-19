# Plasma Research Digital Twin (PRDT)

A virtual plasma research laboratory that runs entirely in the browser. It brings together Aerospace Engineering, Physics, Electrical Engineering, ECE and CSE.

## Labs
1. **Plasma generation**: Paschen breakdown (8 gases), glow discharge with ballast-resistor load line, Saha thermal ionisation.
2. **Plasma parameters & EM waves**: Debye length, plasma/cyclotron frequencies, Larmor radii, collision frequency, beta, dispersion relations, radio-band blackout (re-entry, ionosphere).
3. **Charged-particle dynamics**: Boris pusher for gyration, E×B and grad-B drifts, and magnetic-mirror trapping and loss cone.
4. **PIC plasma dynamics**: 1D electrostatic particle-in-cell code (CIC deposition, spectral Poisson, leapfrog) for two-stream, Langmuir and bump-on-tail runs. Growth rate is compared with linear theory.
5. **Electric propulsion**: Hall and gridded-ion thrusters with thrust, Isp, power, efficiency, the Child–Langmuir limit, and mission Δv compared with a chemical stage.
6. **Diagnostics**: Langmuir probe read through a sense resistor, ADC and noise, with T_e/n_e fitting; microwave interferometer with cutoff.
7. **Plasma–material interaction**: sheath, Yamamura-type sputter yield (6 ions × 7 materials), erosion rate, heat flux and wall lifetime.

Lab notebook: record runs from any lab, run parameter sweeps and export to CSV.
The Overview page maps every lab to NBA programme outcomes PO1–PO11 (Tier-I, GAPC v4.0).

## Publish on GitHub Pages
1. Create a new public repository, e.g. `prdt-twin`.
2. Upload `index.html`, `README.md` and `.nojekyll` to the repository root.
3. Open **Settings → Pages**. Under **Build and deployment**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`. Click **Save**.
4. After about a minute the site is live at `https://<your-username>.github.io/prdt-twin/`.

There is no server and no build step. Notebook entries are stored in each user's own browser (localStorage), so ask students to submit their CSV export.

## Model notes
Results are for teaching and are approximate:
- Sputter yields use a Yamamura-type formula without per-material Q factors (accuracy within about a factor of 1.5–2).
- The discharge sustaining voltage is approximated by the Paschen minimum.
- The PIC code is a 1D, normalised, electrostatic model.


## Version 1.1 (fix)
- Fixed canvases that kept growing taller on high-resolution (Retina / 125–200 % scaled) screens. This made the animations freeze or crawl on GitHub Pages.
- Window resizing no longer triggers repeated recomputation.
- Upload the **files** (index.html, README.md, .nojekyll) to the repository root, not the zip and not a folder.
