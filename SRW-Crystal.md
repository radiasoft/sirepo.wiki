See https://en.wikipedia.org/wiki/Monochromator.

Accessing crystal polarizabilities / susceptibilities X0, Xh (chi-zero, chi-h) for x-ray scattering and Bragg diffraction data from http://x-server.gmca.aps.anl.gov/x0h.html:
- At https://beta.sirepo.com/srw#/simulations create a new simulation.
- Go to the `Beamline` page and place a crystal to it.
- In the drop-down menu select the `Material of the crystal`, e.g. `Silicon (X0h server)` – the following parameters will be changed automatically:
 - `Diffraction plane angle [rad]` – is a calculated Bragg angle from the provided energy and d-spacing for the first diffraction peak.
 - `Crystal reflecting planes d-spacing [A]` – data is taken directly from the server.
 - `0-th`, `H-th` and `-H-th` Fourier components of the real and imaginary parts of crystal polarizability are taken from the server as well.
