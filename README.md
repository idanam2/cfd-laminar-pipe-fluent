# CFD: Laminar Flow and Heating of Water in a Circular Pipe (ANSYS Fluent)

Course project from *Energy Systems Design – CFD*. Water flows through a 2.5 m long, 50 mm diameter pipe at Reynolds number 498.
The simulation is built in **SolidWorks → ANSYS Meshing → ANSYS Fluent** and checked against analytical solutions and
literature correlations. The full report (in Hebrew) is in [`docs/`](docs/CFD-laminar-pipe-report-he.pdf).

![Axial velocity near the inlet: the boundary layer grows from the wall](images/vel_inlet.png)

## The problem

| Quantity | Value |
|---|---|
| Pipe length L / diameter D | 2.5 m / 0.05 m |
| Inlet velocity V | 0.01 m/s (uniform) |
| Fluid | water, constant properties (ρ = 998.2 kg/m³, μ = 1.003·10⁻³ Pa·s) |
| Reynolds number | 497.6, so the flow is laminar |
| Heating (Part 2) | constant wall heat flux 500 W/m², inlet temperature 20 °C |

Because the flow is symmetric around the pipe axis, only half of the cross-section is modelled as a 2D axisymmetric surface
(2.5 m × 25 mm). The solver is steady, incompressible, double precision, with coupled pressure-velocity coupling and second-order discretisation.

![Geometry and boundary conditions](images/he_schematic.png)

## Results

**Velocity.** The centre-line velocity rises from 0.01 m/s at the inlet to 0.02 m/s (twice the mean velocity, as the theory predicts)
and reaches 99 % of its final value at x ≈ 1.37 m, matching the Durst entrance-length correlation (1.41 m).

![Centre-line velocity along the pipe](images/he_centerline_velocity.png)

**Comparison with the analytical solution.** At the outlet the simulated profile matches the parabolic profile
u(r) = 2V(1 − r²/R²) with a maximum deviation of 0.12 % of 2V. The pressure gradient in the developed region is
0.1286 Pa/m (analytical: 0.1284 Pa/m) and the wall shear stress is 1.609 mPa (analytical: 1.605 mPa).

![Outlet velocity profile, simulation versus analytical](images/he_profile_outlet.png)

**Heat transfer.** The energy balance closes: bulk temperature rises by 2.395 K against 2.396 K from a hand calculation (0.03 % apart).
The local Nusselt number falls from 12.1 at x = 0.25 m to 5.64 at x = 2.45 m and follows the Shah & London correlation
(under 2 % apart for x ≥ 1 m). It stays well above the fully developed value of 4.36 because the thermal entrance length
(about 8.7 m for water, Pr ≈ 7) is longer than the pipe.

![Local Nusselt number versus the Shah & London correlation](images/he_nusselt.png)

**Mesh independence.** Three meshes (20,000, 80,000 and 156,800 quadrilateral cells) give nearly identical results: the pressure drop changes by
0.45 % and then 0.18 %, and the outlet centre velocity by 0.02 % and 0.03 %. The 80,000-cell mesh (1000 × 80, graded towards the wall and the inlet) is used throughout.

![Mesh independence](images/he_mesh_convergence.png)

## What's in this repository

| Path | Content |
|---|---|
| `docs/CFD-laminar-pipe-report-he.pdf` | The full report (Hebrew), with all figures and derivations |
| `docs/CFD-laminar-pipe-report-he.docx` | The same report as a Word file |
| `geometry/pipe2d.step` | The 2D pipe surface exported from SolidWorks, ready to import into ANSYS Workbench |
| `data/` | Outlet axial-velocity profiles (CSV) for the coarse and fine meshes |
| `images/` | Figures and Fluent contour plots (labels are in Hebrew) |

## Reproduce it

1. In ANSYS Workbench create a *Fluid Flow (Fluent)* system and set the geometry analysis type to **2D** before importing.
2. Import `geometry/pipe2d.step` (units: mm) and name the edges `inlet`, `outlet`, `wall` and `axis`.
3. Mesh with a mapped face mesh: 1000 divisions along the pipe (bias factor 8 towards the inlet) and 80 divisions across the radius (bias factor 5 towards the wall).
4. In Fluent: *Axisymmetric*, steady, laminar, `water-liquid`. Inlet: velocity inlet 0.01 m/s. Outlet: pressure outlet 0. Axis: axis.
   Use the coupled solver with second-order discretisation and residuals of 10⁻⁶.
5. For the heating part, switch the energy equation on, set the inlet temperature to 293.15 K and the wall heat flux to 500 W/m².

## Tools

SolidWorks 2026, ANSYS Workbench / Meshing / Fluent 2026 R1 (Student), Python with matplotlib for the plots.
The plotting scripts and the layout of the report were prepared with the help of an AI coding assistant.

## License

MIT, see [LICENSE](LICENSE).
