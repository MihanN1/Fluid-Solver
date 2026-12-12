Формулы переведены в тот же синтаксис, что в эталоне: инлайн—`` $`...`$ ``, выключные — блоки ```math.

---

# Fluid-Solver-3D

A three-dimensional incompressible Navier–Stokes solver for external flows around arbitrary engineering geometries, written from scratch in C++17 with no third-party dependency beyond two vendored header-only geometry readers. Velocity lives on a staggered MAC grid and is advanced by the Chorin projection method; bodies enter as an immersed-boundary mask, so a geometry is never re-meshed. A second, independent solver on the same grid and the same mask adds the compressible Euler equations with HLLC fluxes, shock capturing and two-gas mixing, and an adaptive refinement hierarchy places patches where the flow asks for them.

The architecture rests on one invariant: `nz = 1` reproduces the plane solver every earlier version was, bit for bit. Every z term vanishes identically there, the multigrid returns the two-dimensional field with the same level count and the same cycle count, and the frames compare at exactly zero. The third dimension is therefore an addition rather than a second code path. The same discipline runs through the acceleration layer: AVX2, OpenMP and CUDA change the time a run takes and not the field it produces.

## Contents

- [Capabilities and status](#capabilities-and-status)
- [Repository layout](#repository-layout)
- [Building](#building)
- [Running](#running)
- [Numerical formulation](#numerical-formulation)
  - [Governing equations](#governing-equations)
  - [The projection method](#the-projection-method)
  - [The staggered grid](#the-staggered-grid)
  - [One time step](#one-time-step)
  - [The pressure operator](#the-pressure-operator)
  - [Multigrid](#multigrid)
  - [Immersed boundaries and moving walls](#immersed-boundaries-and-moving-walls)
  - [Acceleration](#acceleration)
- [Physical models](#physical-models)
  - [Boundaries](#boundaries)
  - [Gravity](#gravity)
  - [Two fluids](#two-fluids)
  - [Surface tension](#surface-tension)
  - [Miscible fluids](#miscible-fluids)
  - [Turbulence](#turbulence)
  - [The compressible solver](#the-compressible-solver)
  - [Grid stretching](#grid-stretching)
  - [Adaptive mesh refinement](#adaptive-mesh-refinement)
  - [Moving bodies](#moving-bodies)
  - [Sources and vortices](#sources-and-vortices)
  - [Convection and time integration](#convection-and-time-integration)
  - [Extra fields](#extra-fields)
- [Input and output](#input-and-output)
  - [What a frame is made of](#what-a-frame-is-made-of)
  - [Continuing a run](#continuing-a-run)
  - [Visualisation](#visualisation)
- [Validation summary](#validation-summary)
- [Performance](#performance)
- [Future work](#future-work)
- [References](#references)
- [License](#license)

## Capabilities and status

| Part | State |
|---|---|
| Incompressible Navier–Stokes in three dimensions; `nz = 1` is the plane and is the old answer bit for bit | done |
| Chorin projection; first-order upwind or limited second-order convection; Euler or SSP-RK2/RK3; dynamic CFL step | done |
| Seven-point pressure operator with per-face coefficients; multigrid coarsening each axis independently | done |
| The same hierarchy on CUDA, kernel for kernel, bit-identical to the CPU path | done |
| Immersed boundary: section cut at `nz = 1`, voxelisation at `nz > 1`; 128³ against 50 000 triangles in about 5 ms | done |
| Gravity as a uniform body force, free in direction; reduced or body formulation | done |
| Six named boundaries—inlet, outlet, wall, moving wall, free slip—rectangular inlet windows, three inlet profiles | done |
| Two fluids with an interface: three-dimensional volume fraction, compressive transport, variable density in momentum and in the pressure solve | done |
| Surface tension by height-function curvature, full 3D normal and curvature, contact angle at walls | done |
| Two fluids that mix instead, by Fickian diffusion | done |
| Turbulence on three axes: nine strain components, Smagorinsky with van Driest damping, k-omega SST | done |
| Moving walls: rotation about any axis, sliding along any axis, free slip, per object | done |
| Rigid bodies with quaternion orientation and full inertia tensor: prescribed paths, free motion, three couplings, collisions | done |
| Compressible Euler core: HLLC, MUSCL, SSP-RK3, two gases, acoustics, microphones and `.wav` output | done |
| Grid stretching on the compressible core; adaptive refinement in patches with subcycling | done |
| Restart from any frame: exact in a plane, `5e-4` in a volume | done |
| VTK output at about 19 bytes per cell; a separate 3D viewport application | done |
| Fourteen test suites | done |
| Deformation, thermal, electrodynamic, plasma and fabric solvers | not this solver, see [Future work](#future-work) |

## Repository layout

```
Fluid-Solver/
├── .vscode/
├── out/
│   └── build/
│       └── x64Debug(or Release)/
│           └── bin/
│               └── Debug/
│                   ├── output/          <- VTK frames
│                   └── cfd_app.exe      <- installed as fluid_solver.exe
├── logo/
│   ├── fluid-solver.ico                 <- Windows executable icon
│   ├── fluid-solver-{16..1024}.png      <- Linux hicolor icons
│   ├── wizard-*.bmp                     <- installer wizard images
│   └── toxic-mark-{32..1024}.png        <- the original mark
├── tests/                               <- ctest suite, built with -DBUILD_TESTING=ON
│   ├── TestHarness.hpp
│   ├── PoissonTests.cpp                 <- manufactured solution, order of accuracy
│   ├── ChannelTests.cpp                 <- Poiseuille against the exact parabola
│   ├── CavityTests.cpp                  <- lid-driven cavity against Ghia 1982
│   ├── InletTests.cpp                   <- inlet bands, profiles, mass balance
│   ├── MovingBodyTests.cpp              <- travel, fresh cells, coupling, thrust
│   ├── SurfaceTensionTests.cpp          <- Laplace jump, spurious currents, rounding
│   ├── MultiphaseTests.cpp              <- volume kept, a still layer, a dam break
│   ├── ConservationTests.cpp            <- divergence, mass balance, hydrostatics
│   ├── ConvectionTests.cpp              <- the schemes against each other
│   ├── RestartTests.cpp                 <- a continuation against a straight run
│   ├── TurbulenceTests.cpp              <- both models against what they claim
│   ├── CompressibleTests.cpp            <- Sod, an oblique shock, two gases, the acoustics,
│   │                                       a driven body, a written wav, a stretched grid,
│   │                                       the refinement, an isentropic vortex
│   ├── VolumeTests.cpp                  <- the plane still being the plane, the cube cavity,
│   │                                       gravity down each axis, a closed box's mass,
│   │                                       a volumetric restart, turbulence staying finite,
│   │                                       walls about every axis, a shock tube staying
│   │                                       one-dimensional, refinement in depth
│   └── BackendAgreementTests.cpp        <- AVX2 and OpenMP on against off
├── src/
│   ├── main.cpp
│   ├── AppPaths.cpp                     <- paths resolved against the executable
│   ├── Boundary.cpp                     <- what each side of the domain does
│   ├── Phase.cpp                        <- volume fraction and its transport
│   ├── Config.cpp
│   ├── Mesh.cpp
│   ├── Restart.cpp
│   ├── Solver.cpp
│   ├── SolverCompressible.cpp           <- the compressible solver and its run
│   ├── SolverCompressibleCuda.cu        <- the same kernels on a GPU
│   ├── AmrHierarchy.cpp                 <- patches, tagging, clustering, ghosts
│   ├── AmrDriver.cpp                    <- subcycling down the levels
│   ├── RigidBody.cpp                    <- bodies that travel, and their collisions
│   ├── Turbulence.cpp
│   ├── Multigrid.cpp
│   ├── MultigridCuda.cu
│   ├── app.rc.in                        <- icon and version block, Windows only
│   └── tiny_obj_loader_impl.cpp
├── include/
│   ├── AppPaths.hpp
│   ├── Boundary.hpp
│   ├── Config.hpp
│   ├── Mesh.hpp
│   ├── Restart.hpp
│   ├── Solver.hpp
│   ├── Multigrid.hpp
│   ├── MultigridCuda.cuh
│   └── tiny_obj_loader.h
├── scripts/                             <- build every variant, package a release
├── installer/                           <- Inno Setup, makeself, productbuild
├── models/                              <- test geometry
├── lib/
│   └── stl_reader/
├── CMakeLists.txt
├── LICENSE
└── README.md
```

## Building

### Requirements

- A C++17 compiler: MSVC 2022+, GCC 9+, Clang 10+.
- CMake 3.28+, which is what `cmake_minimum_required` asks for; `scripts/make-release.sh` installs a newer copy into `.toolchain/` when the system one is older.
- CUDA Toolkit, optional, for the GPU pressure solver.
- OpenMP, optional, picked up automatically when present.
- A CPU with AVX2, optional: every vector kernel falls back to the scalar loop it already carries.
- ParaView, optional, for reading the output.

There are no other dependencies. `tiny_obj_loader` and `stl_reader` are header-only and vendored, so a plain configure-and-build works out of the box.

One requirement changed with the three-dimensional port and is worth stating precisely. Every OpenMP directive in the tree used to stay inside OpenMP 2.0, because that is all MSVC's classic `/openmp` implements. That is no longer true: the port put `collapse(2)` on the (k, j) loops, since a plane has exactly one `k` and without the collapse a plane run would hand the whole grid to a single thread. `collapse` is OpenMP 3.0. Classic `/openmp` rejects it outright, so on MSVC `CMakeLists.txt` now asks for `/openmp:llvm`, and the release script packs `libomp140.<arch>.dll` beside the binary where it used to pack `vcomp140.dll`, falling back to `vcomp140.dll` if that is what the toolchain produced. `/openmp:llvm` wants Visual Studio 2019 16.9 or newer; an older one fails the `find_package` check and the build reports that OpenMP was not found rather than failing halfway through a kernel. The rest of the 2.0 discipline still holds and is still worth keeping: signed `int` loop counters everywhere, and reductions limited to `+ * - & ^ | && ||`, because a `max` or `min` reduction is OpenMP 3.1 and MSVC rejects it with C7660. Where one is wanted, the loop keeps a per-thread value and folds it in a `critical` at the end.

### Build options

```powershell
cd "...\Fluid-Solver"

if (Test-Path build) { Remove-Item build -Recurse -Force }
if (Test-Path install) { Remove-Item install -Recurse -Force }

cmake -S . -B build -G "Visual Studio 18 2026" -A x64
cmake --build build --config Release
cmake --install build --config Release --prefix install
```

To uninstall, run the `unins000.exe` uninstaller in the installation directory.

Four switches, all safe to change in any combination:

| Option | Default | Off means |
|---|---|---|
| `CFD_ENABLE_AVX2` | ON | scalar kernels instead of the vector ones |
| `CFD_ENABLE_OPENMP` | ON | single-threaded, bit-identical to the threaded build |
| `CFD_ENABLE_CUDA` | ON | CPU multigrid only, no toolkit needed |
| `CFD_STATIC` | ON | link against the shared runtime instead of embedding it |

CUDA is dropped automatically when no toolkit is found, unless `-DCFD_ENABLE_CUDA_EXPLICIT=ON` says to treat that as an error. A CUDA build started on a machine with no NVIDIA device says so and runs on the CPU.

`scripts/build-windows.ps1` and `scripts/build-linux.sh` build every combination for their platform in one go; `scripts/make-release.ps1` and `scripts/make-release.sh` go further and produce the installers and the release folder as well.

### Tests

Off by default, because the release matrix is 34 rows and none of them needs them built. One switch turns them on:

```bash
cmake -S . -B build -DBUILD_TESTING=ON -DCFD_ENABLE_CUDA=OFF
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

Everything except `main.cpp` lives in a library called `cfd_core`, and both the executable and the tests link the same objects, so what is tested is what runs.

| Test | What it would catch |
|---|---|
| `PoissonTests` | a manufactured solution the pressure operator has to reproduce to second order, per-face weights that scale it, and a closed box whose answer is defined only up to a constant |
| `ChannelTests` | the developed profile between two no-slip walls against the exact parabola, and the same channel with free-slip walls to prove the number came from the wall and not the inlet |
| `CavityTests` | the lid-driven cavity at Re 100 against the Ghia, Ghia and Shin tables—the first numbers in this project not produced by this project |
| `InletTests` | an inlet cut down to a band: where the open faces are, that a parabolic band carries the same flow rate as a flat one, and that what goes in comes back out |
| `MultiphaseTests` | the volume of fluid 1 after three seconds of stirring, a layer under gravity that should be sitting still, a collapsing column against free fall from its own height, and a step in composition spreading at the error-function rate |
| `MovingBodyTests` | a body told where to go arriving exactly there with the divergence at float noise, a ramp integrated exactly, two bodies keeping their numbers while they pass, the three couplings against each other, a neutrally buoyant body staying put, and a jet pushing its own body the other way |
| `SurfaceTensionTests` | the pressure inside a drop against $`\sigma/R`$, the spurious current a drop at rest develops anyway, and a square blob of water refusing to stay square |
| `ConservationTests` | divergence left after the projection, inflow against outflow, and a fluid at rest under real gravity staying at rest |
| `ConvectionTests` | every scheme on one case, and the ordering of how much of the field each one throws away |
| `RestartTests` | a run cut in half and continued reproducing the run that was never cut, and the frame it stopped at still carrying the face velocities that make that exact |
| `CompressibleTests` | Sod against the exact Riemann solution, an oblique shock against theta–beta–M, two gases, both halves of the acoustics, a driven body, a `.wav` that is a `.wav`, a stretched grid, the refinement hierarchy standing still and running, and an isentropic vortex that has to cross the grid the same size it went in |
| `TurbulenceTests` | wall distance and damping against the model's own definition, k and omega staying finite and positive, k surviving a restart, and a backward-facing step where the model has to take most of the laminar backflow out |
| `VolumeTests` | the whole third dimension: a plane is still the plane, the cube cavity against Ghia, a light drop rising the same distance whichever axis gravity is turned to, a closed box keeping its mass, a volumetric restart, turbulence staying finite, walls turning about every axis, a shock tube refusing to notice the two directions it should not, refinement in depth, and a solid body that is a body rather than a stack of discs |
| `BackendAgreementTests` | AVX2 on against off and many threads against one, which is the thing that quietly turns one solver into several that disagree |

`.github/workflows/build-all.yml` runs `ctest` before it builds a single release row, and every platform job waits on it. Before this the matrix only ever checked that the thing linked.

## Running

```powershell
.\install\bin\"Fluid Solver.exe"
```

The CMake target is still `cfd_app`, but the file it produces is named `Fluid Solver`; `CFD_APP_NAME` sets it, because other solvers will sit next to this one.

An interactive run asks for the domain `Lx × Ly × Lz`, the grid `nx × ny × nz` with `nz = 1` the default and the plane, the flow parameters, the Reynolds number through `nu`, gravity, the time parameters, the pressure-solver parameters, the geometry, the slice or model orientation, the wall behaviour and CUDA. After confirmation the simulation starts immediately. Every answer is read as a whole line and checked before it is accepted: a value that does not fit is refused with the reason and the same question asked again, so one bad answer cannot zero out everything after it. Enter keeps the value shown in brackets, and `nx=256` typed straight into the confirmation screen works too.

Two runs that work as written.

A cube cavity—a closed box with the lid sliding, which is the case everybody checks a new solver against:

```powershell
"Fluid Solver.exe" caseType=cavity lidSpeed=1 nu=0.01 ^
                   Lx=1 Ly=1 Lz=1 nx=64 ny=64 nz=64 ^
                   steadyTolerance=1e-5 totalTime=200 ^
                   "extraFields=vorticity,speed"
```

`caseType=cavity` closes all six sides itself and empties the domain. Re is `lidSpeed * Ly / nu`, so that line is Re 100, and the primary vortex lands where Ghia puts it.

Flow past a body in a duct—an inlet at one end, an outlet at the other, four solid sides between:

```powershell
"Fluid Solver.exe" nx=160 ny=64 nz=64 Lx=2.5 Ly=1 Lz=1 ^
                   U0=1 nu=2e-3 ^
                   bcLeft=inlet bcRight=outlet ^
                   bcBottom=wall bcTop=wall bcFront=wall bcBack=wall ^
                   inletProfile=parabolic ^
                   "profiles=ball.obj@x=0.7,y=0.5,z=0.5,size=0.3" ^
                   "extraFields=vorticity,speed,objectId" ^
                   totalTime=8 saveInterval=20
```

`inletProfile=parabolic` bends the inlet along both tangential axes, which is what duct flow is; `parabolicSpan` bends it along one and leaves the other flat, which is a plane channel extruded through z. At `nz = 1` they are the same thing. `z=` in a `profiles` entry is where the model sits in depth; leave it out and it is centred.

Both lines run on a plane by deleting `nz=`, `Lz=` and the two z-side boundaries. That is the whole difference in typing, and it is not the whole difference in cost: see [Performance](#performance) before setting `nz=64` on a grid that was already slow.

### Interactive and non-interactive mode

Pass at least one argument and the program stops asking questions: it takes the whole configuration from the command line, prints it once and starts. That is the only switch there is—there is no `--batch` flag, `argc > 1` is the flag.

```powershell
.\install\bin\cfd_app.exe                        # interactive
.\install\bin\cfd_app.exe --help                 # the keys and the rules
.\install\bin\cfd_app.exe nx=256 ny=128 nu=2e-3  # non-interactive
```

In this mode there are no questions and no confirmation screen, the run starts immediately, nothing is waited for at the end, and anything not given on the line keeps its default from `Config.hpp`. On a continuation a rejected value is fatal instead of being asked again.

| Rule | Right | Wrong |
|---|---|---|
| no spaces around `=` | `nx=256` | `nx = 256`, `nx 256` |
| keys case insensitive, leading dashes allowed | `nx=256`, `NX=256`, `--nx=256` | — |
| decimal separator is a dot | `nu=0.002`, `nu=2e-3` | `nu=0,002` |
| switches take 1 or 0, with `true/false`, `yes/no`, `on/off` accepted | `useCuda=1` | `useCuda=yeah` |
| no units inside the value | `totalTime=2` | `totalTime=2s` |
| counts are whole numbers | `saveInterval=25` | `saveInterval=25.5` |
| quote the whole token when the path has spaces | `"geometryFile=C:\my models\wing.stl"` | `geometryFile=C:\my models\wing.stl` |

Nothing is parsed leniently. A value that does not fit is refused by name, every bad argument on the line is reported in one go, and the run does not start:

```text
2 arguments are wrong:
  not a right way to write nu=0,002: the decimal separator is a dot, write nu=0.002
  not a right way to write useCuda=yeah: useCuda is a switch, write useCuda=1 or useCuda=0 (true/false, yes/no and on/off work too)

Nothing has been started. Fix the line and run it again.
```

A misspelled key gets the nearest real one: `saveinterwal=5` answers *did you mean saveInterval?*. Values that are legal but suspicious are kept and warned about: `CFL` above 1, `dtSafety` above 1, `omega` within 0.05 of 2, `mgTolerance` above 0.1, `nu=0`.

### Keys and defaults

| Key | Type | Default | Accepted |
|---|---|---|---|
| `Lx` `Ly` | float, m | 1.0 | > 0 |
| `Lz` | float, m | 1.0 | > 0, depth of the volume |
| `nx` `ny` | int | 50 | >= 8 |
| `nz` | int | 1 | >= 1; 1 is the plane every earlier version solved |
| `U0` | float, m/s | 1.0 | any finite |
| `nu` | float, m²/s | 0.01 | >= 0 |
| `ro` | float, kg/m³ | 1.225 | > 0 |
| `gravityEnabled` | switch | 0 | 1 / 0 |
| `gravityAccel` | float, m/s² | 9.81 | >= 0 |
| `gravityAngle` | float, deg clockwise from down | 0 | any finite |
| `gravityTilt` | float, deg | 0 | tilt out of the xy plane towards +z |
| `gravityMode` | name | `reduced` | `reduced` / `body` |
| `convection` | name | `upwind` | `upwind` / `muscl` / `central` |
| `limiter` | name | `vanLeer` | `minmod` / `vanLeer` / `superbee`, read only by `muscl` |
| `timeScheme` | name | `euler` | `euler` / `rk2` / `rk3` |
| `bcLeft` `bcRight` `bcBottom` `bcTop` | name | `inlet` `outlet` `slip` `slip` | `inlet` / `outlet` / `wall` / `movingWall` / `slip` |
| `bcFront` `bcBack` | name | `slip` `slip` | the same five, at `z = 0` and `z = Lz` |
| `bcLeftSpeed` … `bcTopSpeed` | float, m/s | unset | surface speed of a `movingWall`, or an inlet speed other than `U0` |
| `bcFrontSpeed` `bcBackSpeed` | float, m/s | unset | the same, for the two z sides |
| `inletFrom` `inletTo` | float | 0 / 1 | fraction of the face's first axis the inlet occupies |
| `inletFrom2` `inletTo2` | float | 0 / 1 | the same along the face's second axis; the window is a rectangle |
| `inletProfile` | name | `uniform` | `uniform` / `parabolic` / `parabolicSpan` |
| `phases` | int | 1 | 1 or 2; at 2, `ro` and `nu` are ignored |
| `rho1` `rho2` | float, kg/m³ | 1000 / 1.225 | fluid 1 is what the start shape is made of |
| `nu1` `nu2` | float, m²/s | 1e-6 / 1.5e-5 | their kinematic viscosities |
| `phaseInit` | name | `layer` | `layer` / `drop` / `column` / `file`; `drop` is a sphere at `nz > 1` |
| `phaseLevel` `phaseX` `phaseY` | float | 0.5 | fractions of the domain: height, width or centre |
| `phaseZ` | float | 0.5 | fraction of `Lz`, read only at `nz > 1` |
| `initialPhaseFile` | path | empty | one fraction per cell, `(k*ny + j)*nx + i` order; a single plane is extruded through z |
| `vofScheme` | name | `hric` | `upwind` / `hric` / `cicsam`, read only when the fluids do not mix |
| `mixing` | name | `immiscible` | `immiscible` / `miscible` |
| `diffusivity` | float, m²/s | 1e-6 | read only when the fluids mix |
| `surfaceTension` | float, N/m | 0 | 0 is off and the whole curvature pass is skipped |
| `contactAngle` | float, deg | 90 | measured inside fluid 1 at a wall; below 90 fluid 1 wets it |
| `sources` | list | empty | `x=0.5,y=0.2,z=0.5,r=0.05,rate=2,angle=90,elev=0,phase=1;...` |
| `caseType` | name | `channel` | `channel` / `cavity` / `shockTube`, presets that write all six sides at once |
| `lidSpeed` | float, m/s | 1.0 | cavity lid speed |
| `steadyTolerance` | float | 0 | stop once the field stops changing; 0 runs the whole of `totalTime` |
| `CFL` | float | 0.5 | > 0, warns above 1 |
| `totalTime` | double, s | 10.0 | > 0 |
| `dtUpdateInterval` | int, steps | 5 | >= 1 |
| `dtSafety` | float | 0.9 | > 0, warns above 1 |
| `omega` | float | 1.85 | 0 < omega < 2 |
| `smootherOmega` | float | 1.15 | 0 < omega < 2 |
| `mgIterations` | int, V-cycles per step | 2 | >= 1 |
| `mgTolerance` | float, relative | 1e-4 | 0 < tol <= 1 |
| `mgMinCoarseSize` | int, cells per axis | 8 | >= 2 |
| `useCuda` | switch | 1 | 1 / 0, ignored on a CPU-only build |
| `saveInterval` | int, steps | 20 | >= 1 |
| `extraFields` | list | empty | `vorticity`, `divergence`, `speed`, `objectId`, `density`, `source`, `curvature`, `nuT`, `wallDistance`, `strain` |
| `frameState` | name | `slim` | `slim` / `minimal` / `full` |
| `runName` | text | empty | frames go into `output/<runName>`; used only while `outputDir` is the default |
| `vortices` | list | empty | `x=0.5,y=0.5,z=0.5,radius=0.05,strength=60,axis=z`, semicolon separated |
| `outputDir` | path | `output` | created on the first frame; empty means the current directory |
| `geometryFile` | path, `none` or `empty` | `none` | `none` is the verification circle or sphere; `empty` is nothing at all |
| `sliceAngleX` `sliceAngleY` `sliceAngleZ` `sliceRotation` | float, deg | 0 | applied as Rz·Ry·Rx |
| `invertSection` | switch | 0 | 1 / 0 |
| `wallMotion` | list | empty | `<object>:rotZ=90,slideX=0.5,slideZ=0.2;<object>:slip=1` |
| `amrLevels` | int | 0 | refinement levels over the base grid, compressible only |
| `amrCriterion` | name | `everything` | `density` / `vorticity` / `species` / `body` / `everything` |
| `amrThreshold` | float | 0.2 | how steep a feature has to be, as a fraction of the steepest |
| `amrEvery` | int, steps | 8 | base steps between regrids |
| `amrBuffer` | int, cells | 2 | padding around the tagged region |
| `amrMinPatch` `amrMaxPatch` | int, cells | 8 / 64 | bounds on a patch side |
| `gridStretch` | name | `off` | `off` / `body` / `wake` / `edges`, compressible only |
| `stretchRatio` | float | 1.05 | largest ratio between one cell and the next |
| `refineNear` | float | 0.25 | width of the fine band, as a fraction of the domain |
| `bodyMotion` | list | empty | `<object>:vx=0.2,vz=0.1,omegaY=45;<object>:free=1,mass=2` |
| `bodyCoupling` | name | `added` | `weak` / `added` / `strong`, read only by a free body |
| `bodyIterations` | int | 4 | force and motion passes inside one step, read only by `strong` |
| `bodyCollisions` | switch | 0 | off, bodies pass through each other and through the walls |
| `bodyRestitution` | float | 0.2 | fraction of the closing speed that survives a bounce, 0 to 1 |
| `bodyForceReport` | switch | 0 | report the fluid force on bodies whose path is prescribed |
| `regime` | name | `incompressible` | `incompressible` / `compressible` |
| `gamma` | float | 1.4 | 1.4 air, 1.667 helium, 1.3 steam |
| `R` | float, J/(kg·K) | 287.05 | 287 air, 2077 helium |
| `gamma2` `R2` | float | 1.667 / 2077 | the second gas, read only at `phases=2` |
| `T0` | float, K | 288.15 | reference temperature for the inlet and the initial field |
| `pInf` | float, Pa | 101325 | ambient pressure a subsonic outlet holds |
| `machInlet` | float | 0.5 | inlet speed as a multiple of the local speed of sound |
| `speciesMode` | name | `active` | `active` lets composition set gamma and R; `passive` freezes them |
| `acousticFields` | switch | 0 | write pressure fluctuation, SPL and pitch per cell |
| `acousticWindow` | float, s | 0.02 | how far back the running mean looks |
| `acousticRef` | float, Pa | 2e-5 | the pressure that counts as 0 dB |
| `microphones` | list | empty | `x=0.5,y=0.2,z=0.5;x=1,y=0.5`; `z=` is optional |
| `micInterval` | int, steps | 1 | steps between microphone samples |
| `micAudio` | 0/1 | 0 | write each microphone as a `.wav` |
| `micAudioRate` | int, Hz | 44100 | sample rate of those files |
| `micAudioSpeed` | float | 1 | timebase; 1 is real time, 0.05 is twenty times slower |
| `turbulence` | name | `none` | `none` / `smagorinsky` / `kOmegaSST` |
| `Cs` | float | 0.17 | Smagorinsky constant, 0 to 1; about 0.1 for a wall-bounded flow |
| `turbIntensity` | float | 0.05 | inlet turbulence as a fraction of its speed; `kOmegaSST` only |
| `turbLengthScale` | float, m | 0 | largest incoming eddy; 0 takes a tenth of `Ly`; `kOmegaSST` only |
| `profiles` | list | empty | `<file>@x=1,y=0.5,z=0.5,size=0.3,ay=30;<file>@x=3,y=0.5` |
| `restart` | switch | 0 | 1 / 0 |
| `restartFile` | path | empty | a `.vtk` frame or the folder holding them |
| `addTime` | double, s | 0.0 | counts forward from the frame |

Duplicated keys are applied in order, so the last one on the line wins. On a continuation every key given on the line is applied on top of the frame, whatever its position.

Everything the third dimension added, in one list, so it can be diffed against an older command line:

```
nz Lz bcFront bcBack bcFrontSpeed bcBackSpeed inletFrom2 inletTo2
gravityTilt phaseZ sliceAngleY
```

plus `z=` and `elev=` inside `sources`, `z=` and `ay=` inside `profiles`, `rotX= rotY= slideZ=` inside `wallMotion`, `vz= omegaX= omegaY= pinZ= pinRotX= pinRotY= inertiaX= inertiaY=` inside `bodyMotion`, and a third coordinate in `microphones`. Every one of them is optional and every default reproduces what the plane did.

### Parameter sweeps

The point of the non-interactive mode is that no keypress is needed anywhere:

```powershell
foreach ($n in 0.01, 0.005, 0.002, 0.001) {
    .\install\bin\cfd_app.exe nx=256 ny=128 nu=$n totalTime=5 outputDir="out_nu_$n"
}
```

The exit code is 0 on a finished run and 1 on anything refused, so a sweep can be stopped on the first bad line.

### While a run is in progress

On Windows the solver puts an icon in the tray for the length of a run. Its tooltip is the progress in simulated seconds—`Fluid Solver - 12.5 / 30 s (41%)`—the same number fills the taskbar button, and the tray menu can hide and restore the console window, open the output folder, or ask the run to stop.

Stop there, and a first Ctrl+C anywhere, mean the same thing: finish the step that is running, write the frame, and return. The run can then be continued from that frame exactly. A second Ctrl+C is left to the default handler and kills the process.

A run with no console of its own can be asked the same way. A file called `stop` in the output folder means "finish this step, write the frame, come back", and the run looks for one twice a second:

```powershell
New-Item "output\<run>\stop"
```

That is the only way to reach a run started by something else; the UI's Stop button writes exactly this file. A stop file left behind by a previous run is removed when the next one starts, so it cannot stop a run before it has begun, and it is removed again when the run ends.

Every step line says how far along the run is. `t = 0.0003221 s` alone does not say whether the run finishes in a minute or an hour, so the line ends with `0.0003221 / 0.0006 s (53%)`, the same number the tray tooltip carries.

`runName` keeps runs apart: frames go into `output/<runName>` rather than straight into `output`, and anything a folder name cannot hold is replaced. It only does this while `outputDir` is still the default—a folder named explicitly is a folder meant, and having the run put its frames somewhere underneath it would be the wrong kind of helpfulness. Left empty, everything goes where it always did.

The console window is titled **Fluid Solver** rather than the full path of the executable, which is what Windows puts there for a double-clicked console program and what the taskbar button and Task Manager then show. Elsewhere there is no tray a static console binary can reach without dragging in a desktop toolkit, so the same progress goes into the terminal title. `tray=0`, or `tray` in `--settings`, turns all of it off; Ctrl+C keeps working either way.

### New releases

At startup the solver asks GitHub once whether anything newer than this build has been published, and offers to open the release page if so. Any greater version counts, whether it moved the major or only the minor, and the comparison is numeric: 0.10 is newer than 0.9, not older.

The request has a short timeout, and no network at all is the normal case rather than an error: nothing is printed unless there is something newer. On Windows it goes through WinHTTP; elsewhere through whichever of `curl` and `wget` the machine has.

```powershell
"Fluid Solver.exe" --check-updates
```

`checkForUpdates=0` in `settings.ini`, or `FLUID_SOLVER_NO_UPDATE_CHECK=1`, stops it asking.

## Numerical formulation

### Governing equations

The incompressible Navier–Stokes equations are solved in three dimensions. With $`\mathbf{u} = (u, v, w)`$, kinematic pressure $`p`$ and kinematic viscosity $`\nu`$:

```math
\frac{\partial \mathbf{u}}{\partial t} + (\mathbf{u}\cdot\nabla)\mathbf{u} = -\nabla p + \nu\nabla^2\mathbf{u} + \mathbf{g},
\qquad \nabla\cdot\mathbf{u} = 0
```

Per component, since the discretisation is per component:

```math
\frac{\partial u}{\partial t} + u\frac{\partial u}{\partial x} + v\frac{\partial u}{\partial y} + w\frac{\partial u}{\partial z}
= -\frac{\partial p}{\partial x} + \nu\nabla^2 u + g_x
```

```math
\frac{\partial v}{\partial t} + u\frac{\partial v}{\partial x} + v\frac{\partial v}{\partial y} + w\frac{\partial v}{\partial z}
= -\frac{\partial p}{\partial y} + \nu\nabla^2 v + g_y
```

```math
\frac{\partial w}{\partial t} + u\frac{\partial w}{\partial x} + v\frac{\partial w}{\partial y} + w\frac{\partial w}{\partial z}
= -\frac{\partial p}{\partial z} + \nu\nabla^2 w + g_z
```

The momentum equation reads as Newton's second law for a parcel of fluid: it accelerates because neighbours push it (pressure), because friction drags it (viscosity), and because it carries itself along (convection). The continuity equation is not an evolution equation; there is no $`\partial/\partial t`$ in it. It is a constraint that must hold everywhere at every instant.

There is no equation for pressure. No $`\partial p/\partial t`$. Pressure is not a quantity that evolves; it is whatever value it must take, instantaneously, to make the constraint hold, and it is a Lagrange multiplier attached to incompressibility. That single fact determines the architecture.

Internally the solver stores kinematic pressure, $`p/\rho`$ in m²/s², which decouples the Poisson operator from uniform fluid density; values are scaled by $`\rho`$ to pascals on export.

### The projection method

If pressure cannot be marched forward in time, it is computed. The Chorin fractional-step method splits each step into four stages, which are the four calls in `Solver::run`.

1. **Predict.** Advance momentum ignoring pressure:
   ```math
   \mathbf{u}^{*} = \mathbf{u}^{n} + \Delta t\left(-(\mathbf{u}\cdot\nabla)\mathbf{u} + \nu\nabla^2\mathbf{u}\right)
   ```
   The result is a good velocity field except that it is not divergence free: mass appears and vanishes across the domain.

2. **Measure.** Compute $`\nabla\cdot\mathbf{u}^{*}`$ in every cell. Positive means mass is being created there, negative that it is being destroyed.

3. **Solve.** The correction is written as the gradient of a scalar, $`\mathbf{u}^{n+1} = \mathbf{u}^{*} - \Delta t\,\nabla p`$. Taking the divergence of both sides and demanding $`\nabla\cdot\mathbf{u}^{n+1} = 0`$ gives
   ```math
   \nabla^2 p = \frac{\nabla\cdot\mathbf{u}^{*}}{\Delta t}
   ```
   That is a Poisson equation. Its solution is the pressure whose gradient exactly cancels the divergence just created. The Helmholtz decomposition guarantees the split is unique, which is why writing the correction as a gradient is not arbitrary.

4. **Correct.** Apply it: $`\mathbf{u}^{n+1} = \mathbf{u}^{*} - \Delta t\,\nabla p`$. The field is divergence free and one step has been advanced.

The Poisson solve is about 90 % of the runtime of a step. Everything else in the codebase is either feeding it or making it fast.

### The staggered grid

Putting $`u`$, $`v`$, $`w`$ and $`p`$ at cell centres is broken, and the failure is specific. A centred difference $`(p_{i+1} - p_{i-1})/2\Delta x`$ annihilates a pressure field alternating $`+1, -1, +1, -1`$: the chessboard mode produces no force at all, nothing damps it, and it grows from round-off until the pressure field is visibly a chessboard.

The fix is to stagger. Pressure at cell centres, velocities on cell faces:

```
              v(i,j+1)
                 ↑
        ┌────────┴────────┐
        │                 │
 u(i,j) →     p(i,j)      → u(i+1,j)
        │                 │
        └────────┬────────┘
                 ↑
              v(i,j)
```

A pressure gradient at a $`u`$ face now differences adjacent cells with no gap, so the chessboard mode produces an enormous gradient and is crushed immediately. The divergence of a cell is the net flux through its four faces in a plane, its six in a volume, which is exactly where the velocities live. Nothing is interpolated except the cross-components of the convective term.

The price is that the fields have different shapes:

```
p   nx     × ny     × nz       idxP(i,j,k) = (k*ny     + j)*nx     + i
u   (nx+1) × ny     × nz       idxU(i,j,k) = (k*ny     + j)*(nx+1) + i
v   nx     × (ny+1) × nz       idxV(i,j,k) = (k*(ny+1) + j)*nx     + i
w   nx     × ny     × (nz+1)   idxW(i,j,k) = (k*ny     + j)*nx     + i
```

A row of $`n_x`$ cells has $`n_x+1`$ vertical faces, a column of $`n_y`$ cells has $`n_y+1`$ horizontal ones, a stack of $`n_z`$ cells has $`n_z+1`$ planes. Mixing `j*nx` with `j*(nx+1)` is the easiest way to destroy this solver, and the third index offers a second way to do it, with `k*ny` against `k*(ny+1)`.

Two properties of that layout were chosen rather than fallen into. At $`k = 0`$ every formula above is byte for byte the two-dimensional one: $`(0\cdot n_y + j)n_x + i`$ *is* $`jn_x + i`$. There is no separate 2D path to keep in step with the 3D one; there is one path, and a plane is the case where the outer loop runs once. And the loop order is always $`k`$ outermost, then $`j`$, then $`i`$, with $`i`$ contiguous. Every AVX2 kernel vectorises runs of cells along $`i`$, and a volume is a stack of the planes those kernels already walked, so not one of them changed shape for the port. Neighbours are reached by a stride rather than by recomputing an index:

```
p: +1   +nx        +nx*ny
u: +1   +(nx+1)    +(nx+1)*ny
v: +1   +nx        +nx*(ny+1)
w: +1   +nx        +nx*ny
```

### One time step

#### Step size

The scheme is explicit, so there is a speed limit, and there are two of them.

**Advective.** In one step the fluid must not cross more than a fraction of a cell; if it jumped two cells, the stencil never saw the cell it passed through. The condition is

```math
|u|\frac{\Delta t}{\Delta x} + |v|\frac{\Delta t}{\Delta y} + |w|\frac{\Delta t}{\Delta z} \le 1
```

**Diffusive.** The explicit viscous term goes unstable above

```math
\Delta t \le \frac{1}{2\nu\left(\dfrac{1}{\Delta x^2} + \dfrac{1}{\Delta y^2} + \dfrac{1}{\Delta z^2}\right)}
```

Physically, momentum must not diffuse more than about a cell per step. The smaller of the two is taken and multiplied by `CFL` (0.4) and `dtSafety` (0.9) for margin.

At `nz = 1` the front and back faces are shut, $`w`$ is zero there and the $`1/\Delta z^2`$ term is not summed, so both limits are the two-term expressions they always were and a plane takes exactly the steps it used to. In a volume the third term can only make the limit tighter, which is the honest direction for a stability bound to move.

The Courant number is computed per cell from that cell's own faces and then maximised. Using a global $`\max|u|`$, $`\max|v|`$ and $`\max|w|`$ assumes the worst flow in all three directions occurs in the same place, which it usually does not, so the step would be shortened for a cell that does not exist. The estimate is recomputed every `dtUpdateInterval` steps, since it is a full sweep and velocities do not change much in five steps.

A stability bound is not advice. `U0 = 0.001 m/s` with `nu = 1e-6 m²/s` puts the CFL limit at 15 s and the viscous limit at 97 s, so a one-second run is a single step; at a Courant number of 0.03 that step is perfectly accurate and is not a film. The startup line prints both limits and the step count they imply, and says so when the run fits in a couple of steps.

Two cases are not estimates at all and stop the run rather than substituting a number nobody chose. A field that is no longer finite: `maxps` returns its second operand when either input is a NaN and `std::max` drops it the same way, so a NaN would sail through a maximum; the Courant reduction carries an unordered-compare accumulator beside the max to catch it. And a step that comes out zero or infinite, which means the grid spacing or the viscosity are outside what a float can express—`Lx = 1e-20` overflows $`1/\Delta x^2`$ and sends the viscous limit to zero. The run stops and prints $`\Delta x`$, $`\Delta y`$ and $`\nu`$, which are the actual problem.

One rule at the other end of the run: no step is ever shorter than half of $`\Delta t`$. The last stretch up to `totalTime` rarely divides evenly, and taking full steps and then whatever is left can leave a final step of nanoseconds. That step is not wrong, but the Poisson right-hand side is $`\nabla\cdot\mathbf{u}^{*}/\Delta t`$, so the frame it writes carries a pressure map scaled by a factor of millions, and the last frame is one people open. When the remainder falls between one and two $`\Delta t`$ it is split in half instead. The leftover after the final step is then set to zero outright rather than accumulated, because `currentTime` sums single-precision steps and lands a few ulps short of `totalTime`, which used to be enough on its own to trigger one more absurd step on roughly half of all runs.

#### Predictor

For each $`u`$ face the right-hand side is evaluated and stepped forward:

```cpp
dudx = (uij > 0) ? (uij - uleft)*invDx : (uright - uij)*invDx;   // upwind
dudy = (vn  > 0) ? (uij - ubot )*invDy : (utop   - uij)*invDy;
d2x  = (uright - 2*uij + uleft)*invDx2;                          // central
d2y  = (utop   - 2*uij + ubot )*invDy2;

uStar = uij - dt*(uij*dudx + vn*dudy) + dt*nu*(d2x + d2y);
```

Convection uses upwind differences: the derivative is taken on the side the flow comes from. A centred difference here is unstable, because it lets information propagate against the flow, which is physically wrong and numerically explosive. Upwind is only first-order accurate and adds numerical viscosity of roughly $`u\,\Delta x/2`$, which on a coarse grid can exceed the physical $`\nu`$; the solver prints how much on every start:

```text
note: upwind adds 3.125x more viscosity than the fluid has.
      The run behaves like Re 9.7, not 40.
```

Diffusion uses centred differences, because friction genuinely acts equally in both directions. `vn` is the vertical velocity at the $`u`$ face, which does not exist there and is the average of the four surrounding $`v`$ faces; in a volume the $`u`$ face also needs a $`w`$, averaged from the four $`w`$ faces around it the same way. The $`w`$ equation is the same expression again with the indices rotated—there is no third case, only a third axis.

There is no gravity term in the predictor and that is deliberate; see [Gravity](#gravity). What the line does carry is the mask multiply and the wall value that rides with it, so a closed face leaves the predictor holding exactly its boundary velocity.

#### Right-hand side

```cpp
div = (uStar[i+1,j,k] - uStar[i,j,k])*invDx
    + (vStar[i,j+1,k] - vStar[i,j,k])*invDy
    + (wStar[i,j,k+1] - wStar[i,j,k])*invDz;
rhs = div / dt;
```

Flux out of the right face minus flux in the left, plus top minus bottom, plus back minus front: net mass creation per unit volume per unit time. At `nz = 1` both $`w`$ faces are shut at zero, the third line is $`0 - 0`$, and what is summed is the two terms it always was.

#### Corrector

Three lines, and the third is the first with a different stride—which is the whole reason the third dimension was cheap to write:

```cpp
u[i,j,k] = uStar[i,j,k] - dt*(p[i,j,k] - p[i-1,j,k])*invDx;
v[i,j,k] = vStar[i,j,k] - dt*(p[i,j,k] - p[i,j-1,k])*invDy;
w[i,j,k] = wStar[i,j,k] - dt*(p[i,j,k] - p[i,j,k-1])*invDz;
```

The outlet face is the exception, since it is the one place with a prescribed pressure rather than a prescribed velocity.

### The pressure operator

This is where correctness lives.

The three operators—the divergence that builds the right-hand side, the Laplacian that is solved, and the gradient the corrector applies—must satisfy $`\nabla^2 = \nabla\cdot\nabla`$ **exactly, face by face**. Not approximately, and not except at boundaries. If they disagree at one face, then at that cell $`\nabla\cdot\mathbf{u}^{n+1} \ne 0`$ however perfectly the linear system is solved, and the error persists into the next step and accumulates.

The mechanism is that boundary conditions live in the coefficients rather than in a separate fix-up pass:

```math
(Lp)_{ijk} = c_W p_{i-1,j,k} + c_E p_{i+1,j,k} + c_S p_{i,j-1,k} + c_N p_{i,j+1,k}
+ c_F p_{i,j,k-1} + c_B p_{i,j,k+1} - \mathrm{diag}\cdot p_{ijk}
```

Seven points in a volume and the same five in a plane: at `nz = 1` the front and back faces are shut, $`c_F`$ and $`c_B`$ are exactly zero everywhere, and the two extra terms contribute nothing to the sum or to the diagonal. That is the level at which bit-for-bit agreement is decided—an exactly zero coefficient costs the answer nothing, whereas a merely small one does not.

Each coefficient answers one question: is this face something the corrector will update?

| Face | Is velocity there prescribed? | Coefficient |
|---|---|---|
| between two fluid cells | no, the corrector owns it | $`1/\Delta x^2`$, $`1/\Delta y^2`$ or $`1/\Delta z^2`$ |
| touching a solid cell | yes, it is zero | **0** |
| inlet, $`i = 0`$ | yes, it is $`U_0`$ | **0** |
| walls, $`j = 0`$ and $`j = n_y`$ | yes, it is zero | **0** |
| front and back, $`k = 0`$ and $`k = n_z`$ | yes, closed or as `bcFront`/`bcBack` prescribes | **0** |
| outlet, $`i = n_x`$ | no, free to adjust | Dirichlet, below |

A closed coefficient and a prescribed velocity are the same statement.

The outlet is the one case with content. Pressure lives at cell centres half a cell from the face, and the face value is wanted at zero. A ghost value $`p_\text{ghost} = -p_{n_x-1,j}`$ makes the average of the two exactly zero, and its contribution to the Laplacian is $`(p_\text{ghost} - p)/\Delta x^2 = -2p/\Delta x^2`$: nothing in the numerator, $`2/\Delta x^2`$ added to the diagonal. The corrector applies the matching gradient,

```cpp
u[nx,j] = uStar[nx,j] + 2*dt*p[nx-1,j]*invDx;
```

with two consequences: one genuine Dirichlet condition makes the matrix non-singular, so there is no pinning and no drift, and the outlet velocity is corrected by the pressure, so the solver balances outflow against inflow by itself. The measured mass error is zero to five decimal places.

Substituting the corrector into the divergence telescopes everything: $`\nabla\cdot\mathbf{u}^{n+1} = \nabla\cdot\mathbf{u}^{*} - \Delta t\,(Lp)`$ with exactly that $`L`$. Set the right-hand side to $`\nabla\cdot\mathbf{u}^{*}/\Delta t`$, solve, and the result is zero by construction.

Eight float arrays per grid are stored—`cW, cE, cS, cN, cF, cB, diag, invDiag`—built once in `buildCoefficients()`, because the geometry does not change during a run. The smoother becomes:

```cpp
num  = cW[id]*p[id-1]     + cE[id]*p[id+1]
     + cS[id]*p[id-nx]    + cN[id]*p[id+nx]
     + cF[id]*p[id-nx*ny] + cB[id]*p[id+nx*ny];
pNew = (num - rhs[id]) * invDiag[id];
p[id] += omega * (pNew - p[id]);
```

`cF` and `cB` are read unconditionally; in a plane they are all zero, so the two extra multiply-adds happen and contribute exactly nothing. That is the same trade the wall arrays make and it is made for the same reason: two more loads and two more `_mm256_fmadd_ps` per cell beat a branch, and multiplying by a hard zero is exact. No branches, no "is this solid" tests, no division—`invDiag` is precomputed, and division costs about twenty cycles in the innermost loop of the program. Cells that are not solved, solid or completely walled in, get `invDiag = 0`, so `pNew = 0` and the update does nothing.

When two densities share the domain the operator stops being constant-coefficient:

```math
\nabla\cdot\left(\frac{1}{\rho}\nabla p\right) = \frac{\nabla\cdot\mathbf{u}^{*}}{\Delta t}
```

with $`1/\rho`$ rebuilt on every face every step. The density on a face is the harmonic mean of the two cells rather than the arithmetic one, because at a thousand to one the arithmetic mean of water and air is half of water, and a face with air on one side would carry the pressure gradient of something five hundred times denser than the air actually there. With $`1/\rho`$ inside the operator what comes out is pascals rather than kinematic pressure.

### Multigrid

Plain iteration is hopeless here. Gauss–Seidel and SOR move information one cell per sweep, so on a 256-wide grid a pressure change at the inlet needs 256 sweeps just to reach the outlet and thousands to converge: $`O(N^2)`$ work per step.

The observation that fixes it is about the error rather than the solution. After two or three sweeps the error is smooth: the cell-to-cell wiggle is gone and what remains is a broad shape spanning the domain that SOR barely touches, because a smooth error looks locally like a constant and a constant is already solved for a Laplacian. SOR is excellent at high-frequency error and useless at low-frequency error. But smooth error is smooth relative to the grid spacing, so on a grid twice as coarse it is high-frequency again and SOR eats it. Recurse:

```
at level L:
  smooth 2x                    damp the high frequencies here
  r = rhs - L*p                what is left over
  restrict r to level L+1      it is smooth; a coarser grid can hold it
  recurse                      solve L*e = r there
  p += prolongate(e)           bring the correction back up
  smooth 2x                    clean up interpolation artefacts
```

At the coarsest level the grid is tiny and fifty-odd sweeps finish it. A V-cycle over a plane costs $`1 + \tfrac14 + \tfrac1{16} + \cdots = \tfrac43`$ of a fine-grid sweep. Over a volume, where every axis coarsens, each level is eight times smaller and the series is $`1 + \tfrac18 + \tfrac1{64} + \cdots = \tfrac87`$—the cycle gets relatively cheaper as the dimension rises, which does not make a volume cheap but does mean the hierarchy is not where a volume's cost goes. Each cycle cuts the error by about ten, independent of grid size, so the iteration count stops caring how large the grid is. Two V-cycles per step are usually enough, in a plane and in a volume alike.

Restriction and prolongation cannot be designed independently. The requirement is

```math
R = \frac{P^{\mathsf T}}{N_c}
```

with $`N_c`$ the number of fine cells per coarse cell. When that holds, the coarse-grid correction is an orthogonal projection in the energy norm and provably cannot make the error worse. When it does not, the two-grid operator can have spectral radius above one and each V-cycle amplifies error—which is exactly the failure that made a 100×100 grid explode while 128×128 ran fine. Prolongation is cell-centred multilinear: a fine cell sits a quarter of a coarse cell off-centre, giving weights $`\tfrac34`$ and $`\tfrac14`$ per axis. Restriction is its literal transpose, implemented as a gather so OpenMP needs no atomics.

In a volume the transfers are the tensor product of the one-dimensional transfers the solver already had, applied once per axis. There is no new stencil to get wrong and nothing to keep in step with the 2D version: the 2D one *is* the 3D one with the third factor omitted, which is what happens when an axis does not coarsen, and the adjoint requirement survives the product because it holds factor by factor.

Three further rules. Only even cell counts are coarsened: an odd count leaves the last coarse cell covering one fine cell instead of two, its column of $`P`$ carries half the weight of the others, the coarse grid receives a residual half as large as it should be, and the cycle diverges. Semi-coarsening handles anisotropy: a point smoother only damps error in the direction it is strongly coupled to, so on a grid with $`\Delta x \ll \Delta y`$ the $`y`$ error survives and the cycle stalls; when the aspect ratio is worse than 2:1 only the over-resolved axis is coarsened, driving the coarse grids towards isotropy. And each axis coarsens independently, which is what makes a plane fall out for free: `nz = 1` is odd and is as anisotropic as a grid gets, so $`z`$ never coarsens, the hierarchy is the 2D hierarchy and the level count is the level count it always was. A 256×256×16 volume does the same for the same reason, coarsening $`x`$ and $`y`$ for a while before $`z`$ joins in.

### Immersed boundaries and moving walls

The obstacle is not a mesh, it is a mask. `Mesh` rasterises the geometry into a per-cell `solid` array: a slice through an STL or OBJ at `nz = 1`, the voxelised model at `nz > 1`, or the verification circle or sphere when no file is given. Everything below is independent of which of those filled the array.

`buildFaceMasks()` derives which faces are open:

```cpp
uOpen[idxU(i,j,k)] = !solid[idxP(i,j,k)] && !solid[idxP(i-1,j,k)];
wOpen[idxW(i,j,k)] = !solid[idxP(i,j,k)] && !solid[idxP(i,j,k-1)];
```

A face is open only if fluid sits on both sides, and a $`w`$ face is the same statement one stride further out. The corrector zeroes velocity on every closed face, which enforces no slip, and the same mask closes the corresponding pressure coefficient, so the operator and the boundary condition cannot drift apart. On coarse multigrid levels a cell is solid only if all the fine cells it covers are solid, so a partially blocked coarse cell still carries fluid and the body stays visible at every level.

Nothing above cares how many obstacles there are; wall motion does, because two bodies can spin differently. The mask is flood-filled once into numbered components before the run starts: 8-connected in a plane, 26-connected in a volume. Diagonal connectivity is right for the same reason the mask works at all—two cells meeting at a corner leave no face for the flow to pass through, so calling them two obstacles would be a lie about the geometry as well as a nuisance to configure; 26 is that argument counted over the neighbours a cell in a volume actually has. Each component keeps its cell count, its centroid, the distance to its farthest cell (the radius at which `rot` becomes a rim speed), its volume and its full inertia tensor about that centroid. The last two come from the same pass, so they are always the inertia of the shape that is in the grid rather than of the shape somebody meant to put there.

Closed faces come in two kinds, and this distinction is the whole trick:

| Closed $`u`$ face | Solid on | Is | Holds |
|---|---|---|---|
| `i` | one side | a vertical wall, and this face is normal to it | **0** |
| `i` | both sides | a face buried in the body | $`2u_\text{wall} - u_\text{fluid}`$ |

A face normal to a wall stays shut, because the body is not going anywhere. A face buried inside the body looks useless, since no fluid cell owns it, but the fluid $`u`$ face one row above reads it as `u_bot` in $`\partial^2 u/\partial y^2`$ and in the upwind term, and that read *is* the no-slip condition along that stretch of horizontal wall. $`v`$ faces mirror it: those inside the body are what the fluid left and right of a vertical wall shears against.

The value the buried face holds is not the wall velocity, and the obvious choice is wrong by exactly a factor of two. The wall is a cell edge; the buried face sits half a cell inside it and the fluid face half a cell outside, so the wall is the midpoint of the pair and whatever a stencil reading across them sees at the wall is their average. Putting $`u_\text{wall}`$ on the buried face makes the wall hold $`(u_\text{fluid} + u_\text{wall})/2`$: for a stationary wall the fluid slides along it at half its own near-wall speed, the shear comes out as $`(u_\text{fluid} - u_\text{wall})/\Delta y`$ instead of $`(u_\text{fluid} - u_\text{wall})/(\Delta y/2)`$, and **every body in the domain has half the drag it should**. A moving wall has the same problem from the other end and drags the fluid at half strength. The value that puts $`u_\text{wall}`$ on the wall is the mirrored one, $`2u_\text{wall} - u_\text{fluid}`$, the standard ghost-cell reflection. It costs nothing extra: the pairing machinery already exists for free slip, the no-slip version is the same list with a different expression, and the wall velocity is evaluated at the cell edge the wall actually is. On a body thin enough to have fluid on both sides, one buried face serves two walls and takes the average of the two, which is the same code path with the same index twice.

It costs no stability. The mirror raises the diagonal of the viscous operator at a near-wall face from $`2/\Delta y^2`$ to $`3/\Delta y^2`$ and drops the corresponding off-diagonal by the same amount, so the Gershgorin bound and the diffusive step limit do not move. The convective term picks up the same half-cell distance, which is the distance it should be differencing over.

The predictor and corrector write `uMask*(...) + uWall`, which resets the buried faces to the plain wall value every step, and the mirror is re-applied at the top of the next one from the field as it then stands, the same lifecycle as free slip and in the same place in the loop. A horizontal stretch of wall is driven through the $`u`$ faces inside the body, a vertical stretch through the $`v`$ faces, a stretch across the depth through the $`w`$ faces, and every staircase between gets whichever of the three it presents.

The pressure operator does not change. A coefficient is zero when the corrector does not own the face, and it still does not own it whatever value the face holds, so $`L`$ is the same matrix, the identity is untouched, the projection still projects, and the CUDA path needed no changes. The right-hand side in fluid cells does not move either: every face a fluid cell owns that touches solid is a face normal to a wall, and those are still zero.

Nothing leaks, structurally. A rigid-body velocity is discretely divergence-free exactly, with no truncation error. In a plane, $`u = \text{slide}_x - \omega(y - c_y)`$ depends only on $`y`$ and both vertical faces of a cell sit at the same $`y`$, so $`\partial u/\partial x`$ differences to a hard zero; $`v`$ depends only on $`x`$ and the same happens vertically. In a volume the argument is the same with one more term: $`\mathbf{v} = \mathbf{v}_\text{slide} + \boldsymbol{\omega}\times(\mathbf{x} - \mathbf{c})`$ has no component that depends on its own coordinate—$`u`$ is built from $`y`$ and $`z`$, $`v`$ from $`z`$ and $`x`$, $`w`$ from $`x`$ and $`y`$—so each difference vanishes across the faces it is measured between. That is a property of a cross product, not of the discretisation. Filling a body with its own motion therefore creates no mass anywhere inside it, and by the discrete divergence theorem none crosses its boundary. This is also the discrete reason the normal component is dropped: keeping it would be the statement that the mask moves, and the mask does not.

Free slip is the same table with one entry changed. No slip mirrors the buried face about the wall velocity; free slip wants $`\partial u_t/\partial n = 0`$, which discretely means the buried face holds whatever the fluid face across the wall holds, so the viscous stencil's difference across the wall is zero and the upwind term through it is zero too. That is exactly the treatment the domain's own top and bottom walls have always had, applied to a body. The value is not a constant and cannot live in `uWall`, so what is precomputed is *which* face mirrors *which*: one list of (buried face, the open faces beside it) per axis, built once after the masks and refreshed at the top of every step. The mirrored values never reach the pressure solve, because on a buried face the mask is zero and `u*` holds the wall value rather than the mirrored one. Free slip is purely a change to what the viscous and convective stencils read across a wall, which is what it means physically, and no-penetration is untouched because free slip removes friction, not the wall.

One cleanup is needed. Solid cells have a zero diagonal and are never solved, so their residual is just their right-hand side, and the grid-wide relative tolerance is measured against the norm of that right-hand side summed over every cell. A boundary solid cell has one face at zero and another at the wall velocity, so its divergence is not zero, and left alone a spinning body would inflate the norm and quietly loosen the tolerance everywhere—the same trap gravity fell into. The right-hand side is therefore multiplied by a fluid-cell mask on the way out. Without moving walls that multiply changes nothing, since the divergence in a solid cell is already exactly zero, which is why it can be there unconditionally.

### Acceleration

Everything above is the algorithm. This part is about making it run fast without changing a single number.

**Branch-free hot loops.** Every velocity on a closed face is held at a value that does not change during the run—zero, or the wall velocity if that wall moves—so the stencil can be evaluated unconditionally, the worst it ever reads being a legitimate boundary value, and the result multiplied by a float mask and offset by a float wall array. No branch, no scalar fallback near the body, no $`\boldsymbol{\omega}\times\mathbf{r}`$ evaluated per face per step: both arrays are built once, next to the masks. The add is unconditional on purpose, and with nothing moving the array is all zeros and the arithmetic is exact. On 256×128 the cost does not come out of the run-to-run noise, 0.561–0.564 s before and 0.560–0.565 s after, and the fields are identical, except that a closed face now holds `+0` where it held `-0`, which nothing in the solver can distinguish.

**Halo padding.** Each pressure array is allocated with `max(nx,8)` extra floats at both ends, with the logical pointer offset into the middle, so `p[id-1]` and `p[id+nx]` are always valid memory even for the first and last cell. An eight-wide AVX load at the edge reads into the halo, which is zero and whose coefficients are zero anyway, instead of faulting. This is what makes the branch-free vector code safe rather than merely fast.

**Red–black SOR with masked stores.** Every neighbour of a red cell is black, so all red cells update simultaneously. The naive version strides by two and destroys SIMD. Instead the update is computed for all eight lanes and only the current colour is stored with `_mm256_maskstore_ps`: half the arithmetic is discarded, but every load and store stays contiguous, which is a large net win on a memory-bound kernel. Vectors always start at even $`i`$, so the lane mask is one of exactly two constants.

**OpenMP.** Rows go to different threads, and in a volume it is $`(k, j)`$ pairs that do, via `collapse(2)`. That directive is the one thing in the port that costs something outside the solver, because `collapse` is OpenMP 3.0; the reason it is there is that a plane has exactly one $`k`$, and parallelising the outermost loop alone would hand the whole grid to one thread and quietly make every 2D run single-threaded. Red–black ordering makes this race-free without locks. One fork/join per `smooth()` call, and levels under 32 rows run serially, since they are a few hundred cells visited by every cycle and barrier traffic there costs more than the arithmetic.

**Every kernel has a scalar twin.** Each vector kernel already carried a scalar loop after it for the last `nx % 8` cells of a row, so the fallback for a CPU without AVX2 is not a second implementation: it is the same loop starting at `i = 0` instead of where the vector one stopped. The red–black smoother is the neat case, because its remainder loop already strides by two from the right parity, so skipping the vector part turns it into a plain red–black sweep with nothing else changed. Guarded on `__AVX2__`, so `-march=native` picks the fast path up by itself. Measured against the vector build on a moving-wall run, the two agree to $`2\times10^{-7}`$ relative on velocity and $`6\times10^{-6}`$ on pressure—float rounding from a different summation order, not a different algorithm.

**CUDA.** The same algorithm, one thread per cell. The whole hierarchy is allocated once, the stencil is uploaded once because it is a function of geometry and geometry is static, and the pressure field stays resident on the device between time steps, so last step's solution is a free warm start and only the right-hand side crosses the bus. Kernels run on the default stream, which serialises them, so the chain smooth → residual → restrict → recurse → prolongate → smooth needs no explicit synchronisation.

The volume version mirrors the CPU one kernel for kernel: a 2D block over $`(i,j)`$ and one grid layer per $`k`$, which keeps the coalesced reads along $`i`$ that the 2D launch already had and adds depth in the one place that costs nothing. Every kernel was checked against the CPU path with the device out of the picture and is bit-identical to it. That is the standard this codebase holds its backends to, and the reason `BackendAgreementTests` exists: two implementations of the same solver that agree to five digits are two solvers.

**The banner says which build is running:**

```
=== Fluid Solver 1.0 (avx2-omp-cuda) ===
```

AVX2, OpenMP and CUDA can each be turned off without changing which download is being run. What changes is speed, not what is being solved: the velocity field comes out the same to the last digit a float holds, and the pressure lands on a slightly different multigrid iterate—about a thousandth of its peak—the same way the separate AVX2 and non-AVX2 downloads always have between them.

An interactive run offers the switches before it asks anything else, and `--settings` opens the same menu on its own. The answers go into `settings.ini`, beside the executable when that folder can be written to and in the per-user data directory when it cannot, and are used by every later run. For one run only:

```powershell
"Fluid Solver.exe" avx2=0 openmp=1 threads=4 useCuda=0 tray=0 nx=256 ny=128 ...
```

and the environment overrides everything: `FLUID_SOLVER_NO_AVX2`, `FLUID_SOLVER_NO_OPENMP`, `FLUID_SOLVER_NO_CUDA`, `FLUID_SOLVER_NO_TRAY`, `FLUID_SOLVER_NO_UPDATE_CHECK`. A switch for something the build was not compiled with is shown as "not in this build" rather than hidden, so one machine being slower than the one next to it is explained instead of mysterious.

A compressible run says in one line what it is actually running on:

```text
Compressible core: GPU (CUDA).
Compressible core: CPU, 8 threads - no NVIDIA driver on this machine.
```

When it is not the GPU the line names the reason: the build has no CUDA, there is no driver, `useCuda=0`, `amrLevels` keeps the run on the host, `gridStretch` keeps the run on the host, or no device answered. The banner says what the build can do; this line says what the run does.

## Physical models

### Boundaries

Every side of the domain has a name, and there are six: `bcFront` at $`z = 0`$ and `bcBack` at $`z = L_z`$ join the four that were always there and take the same five kinds and the same `bc<Side>Speed`. The defaults are the channel every earlier version solved—`inlet` on the left, `outlet` on the right, `slip` above, below, in front and behind—and at `nz = 1` the two new ones close a volume one cell deep, which is the plane.

| Kind | What it does |
|---|---|
| `inlet` | fluid enters at `bc<Side>Speed`, or at `U0` when that was never given |
| `outlet` | fluid leaves; this is also where the pressure level is fixed |
| `wall` | no slip: the fluid sticks to it and is dragged to a stop |
| `movingWall` | no slip, but the wall itself slides at `bc<Side>Speed` |
| `slip` | free slip: nothing crosses it, nothing rubs against it |

```powershell
"Fluid Solver.exe" bcBottom=wall bcTop=wall                  # a real channel
"Fluid Solver.exe" bcLeft=wall bcRight=wall bcBottom=wall bcTop=movingWall bcTopSpeed=1
"Fluid Solver.exe" nz=64 Lz=1 bcBottom=wall bcTop=wall bcFront=wall bcBack=wall
```

The third line is a duct: a square pipe with an inlet at one end and an outlet at the other. It is the same channel as the first line with two more walls, which is the point—nothing about writing a case changed, there are just two more sides to write. The second line is a closed box, and a closed box has no side that fixes the pressure. The operator then has the constants in its null space, so the answer is defined only up to one, and the solve says so and takes the mean off every cycle rather than letting the level drift. Without that it does not converge at all, which is why it had to exist before a cavity could run.

An inlet need not occupy the whole side. `inletFrom` and `inletTo` cut it down to a band measured from the low end of that side, and the rest of the side behaves as a wall; `inletProfile=parabolic` bends the band into a parabola carrying the same flow rate as the flat one.

A face of a volume has two tangential axes, so a band is not enough. `inletFrom`/`inletTo` cut the window along the face's first axis and `inletFrom2`/`inletTo2` along its second:

| Face | first axis (`inletFrom`/`inletTo`) | second axis (`inletFrom2`/`inletTo2`) |
|---|---|---|
| `bcLeft`, `bcRight` | y | z |
| `bcBottom`, `bcTop` | x | z |
| `bcFront`, `bcBack` | x | y |

Both pairs default to 0 and 1, so an inlet that was a full side is still a full side and an inlet that was a band across the plane is now that same band running the whole depth. `inletProfile` has three values:

| Value | What it bends |
|---|---|
| `uniform` | nothing; flat across the window |
| `parabolicSpan` | a parabola along the first axis, flat along the second—a plane channel extruded through z |
| `parabolic` | both axes—duct flow |

At `nz = 1` the second axis has one cell and the two are the same thing, which is why every old command line means exactly what it always meant.

The outlet is never told about any of this. It has no speed of its own; the pressure solve works out what has to leave, so a band a fifth of the height wide arrives at the far end spread over the whole of it, and what went in comes back out to one part in a hundred million. What cannot work is fluid pushed into a domain with nothing open, and that is refused before the run starts rather than reported as a divergence on every step to the end:

```
The inlets push 1.000000 m^2/s of fluid in and no side lets any of it out.
An incompressible fluid does not compress: no pressure field can take it,
the projection cannot remove the divergence it makes, and the run would
report the same leftover on every single step to the end.
Open a side with bcRight=outlet (or whichever one the flow should leave by),
or make the inlet a wall.
```

A band narrower than one cell gets the same treatment, because an inlet that lets nothing in is a run that does nothing for however long it was asked to.

#### Presets

Writing five keys to get four walls and a moving lid is the kind of thing that gets typed wrong once and debugged for an hour, so there is a name for it. `caseType=cavity` writes all six sides itself—wall everywhere and `movingWall` on top at `lidSpeed`—and empties the domain, because a cavity with the verification circle floating in the middle of it is not a cavity. Anything said after it still wins, so `caseType=cavity bcBottom=movingWall` is a two-sided cavity and `caseType=cavity profiles=wing.obj@x=0.5,y=0.5` is a cavity with something in it. `geometryFile=empty` is what does the emptying and can be asked for on its own; `none` still means the verification circle, which is a body like any other and was never a way of saying "nothing".

Adding `nz` and `Lz` gives the cube cavity, all six sides walls, and the benchmark everybody checks a new build against. A closed box has no open side to hide a mistake behind—nothing comes in, nothing goes out, and every wrong sign shows up as motion that should not be there.

`steadyTolerance` stops a run once the field stops changing. Every ten steps the field is compared against the last snapshot, and the largest velocity change per second divided by whatever drives the case—the lid, or `U0` on a channel—is compared against the tolerance:

```
Step 3250, t = 17.8528 s: the field is changing at 9.49436e-06 per second
against the driving speed, under the steadyTolerance of 1e-05.
  Steady state, stopping here.
```

The last frame is written either way, so a run that stops early is continued exactly like one that ran out of time. Zero, the default, turns it off.

### Gravity

Off by default. Turning it on asks for the acceleration and a direction given as an angle rather than a vector, for one reason: the flow direction is the one thing in the domain that cannot be turned, since the inlet is always the left edge and the outlet the right one, so everything else turns around it. `0` is straight down, `90` points into the inlet, `180` is up, `270` runs along the flow. `gravityTilt` then tips the whole vector out of the plane towards $`+z`$:

```math
\text{planar} = g\cos(\text{tilt}),\quad g_x = -\text{planar}\sin(\text{angle}),\quad g_y = -\text{planar}\cos(\text{angle}),\quad g_z = g\sin(\text{tilt})
```

At `gravityTilt = 0`, the default, $`g_z`$ is exactly zero and $`g_x`$, $`g_y`$ are exactly what they were. At 90° gravity pulls along $`+z`$ and `gravityAngle` means nothing, because there is nothing left in the plane for it to point at.

A light drop released in a heavy fluid rises the same distance whichever of the three axes gravity is turned to, to 0.0001 %. That is the check that matters: there is nothing special about $`y`$, and if there were, this is where it would show.

**At constant density, gravity cannot change the velocity field.** Not approximately—exactly. Gravity is uniform, so it is the gradient of a potential,

```math
\mathbf{g} = \nabla\Phi,\qquad \Phi = g_x x + g_y y + g_z z
```

which means $`-\nabla p + \mathbf{g} = -\nabla(p - \Phi)`$. Substituting $`P = p - \Phi`$ leaves the gravity-free momentum equation: the flow is whatever it was and the pressure gains a hydrostatic term. This is why a swimming pool does not develop currents.

So the solver solves for $`P`$ and never touches $`\mathbf{g}`$. The predictor has no body-force term, the Poisson operator has no gravity in it, the outlet keeps its plain $`p = 0`$, the multigrid never learns gravity exists. `phiCell()` adds $`\Phi`$ back in the one place pressure is written out, and `setInitialState()` takes it off again when a frame is read. The potential is measured from $`(L_x, L_y/2, L_z/2)`$—the outlet plane, middle of the height, middle of the depth—so

```math
\Phi(x,y,z) = g_x(x - L_x) + g_y\left(y - \frac{L_y}{2}\right) + g_z\left(z - \frac{L_z}{2}\right)
```

and the $`g_z`$ term is identically zero at `gravityTilt = 0`, which is what makes a plane run's pressure field the pressure field it always was.

Measured, 128×64, `nu=0.005`, $`g = 9.81`$ straight down, 98 steps:

```text
uFace and vFace, gravity on vs off     bit-identical
p(on) - p(off) against rho*Phi         max error 1.05e-6 Pa
```

Not small—identical, the same bytes, because gravity enters no arithmetic operation of the solve; and the pressure differs by exactly the hydrostatic head, to the last digit a float of order 6 Pa has.

The obvious implementation was tried first: a $`\Delta t\,g_x`$ term in the predictor for the projection to cancel. It works and drags two problems in behind it. The outlet holds $`p = 0`$ on its face while the hydrostatic field wants $`\Phi`$ there, and the mismatch drives a jet of order $`\sqrt{gL_y}`$—with $`g = 9.81`$ and $`L_y = 1`$, several times the inlet velocity. It does not look like a bug, it looks like gravity working, which is the worst way for a bug to look:

```text
|u|max, gravity off                    1.386   (steady)
|u|max, gravity on, outlet left alone  3.671   (still climbing at t = 0.38)
|u|max, gravity on, outlet corrected   1.386   (identical to gravity off)
```

Correcting it took a $`2\Phi/\Delta x^2`$ term on the right-hand side and a matching correction in the corrector, and even then $`\Phi`$ sat inside the norm the multigrid measures its relative residual against, so the same `mgTolerance` bought a looser solve with gravity on than without: divergence went from $`8\times10^{-5}`$ to $`6\times10^{-4}`$ purely from stopping a cycle early. Working in $`P`$ from the start deletes all of it—no predictor term, no outlet special case, no inflated norm, and no large number added at one end of a step and subtracted at the other in single precision.

Gravity is implemented anyway because what survives is the part that will be needed when the cancellation stops working. Gravity begins to drive flow as soon as density stops being constant—a second phase, or a Boussinesq buoyancy term—and then the force is $`\mathbf{g}(\rho(\mathbf{x}) - \rho_0)/\rho_0`$, $`\Phi`$ is no longer a potential for it, and it has to return to the predictor as a real body force, this time earning its place. The direction convention, the configuration plumbing, the restart handling and the output path are already right and stay put. In the meantime the pressure field in ParaView is a real pressure field, hydrostatic head included.

`gravityMode` selects between the two formulations. `reduced`, the default, is the shortcut above: the force never enters the solve, $`p`$ carries only the dynamic part, and the head is added back on output—exact at one density and free. `body` puts the force in the predictor where it physically belongs and solves for the total pressure; on a single-density run it produces the same answer for a little more work, and a fluid at rest stays at rest to one part in a hundred thousand of the head, which `ConservationTests` checks. It exists because the shortcut stops being exact the moment two densities share a domain, and it also means an open side is held at the head rather than at zero, so the outflow is not driven by a pressure step that is not physically there. `phases=2` moves the mode to `body` on its own and refuses to be moved back.

### Two fluids

```powershell
"Fluid Solver.exe" phases=2 rho1=1000 nu1=1e-6 rho2=1.225 nu2=1.5e-5 `
                   gravityEnabled=1 phaseInit=column phaseX=0.25 phaseLevel=0.75 `
                   bcLeft=wall bcRight=wall bcBottom=wall bcTop=outlet `
                   geometryFile=empty Lx=0.6 Ly=0.4 nx=96 ny=64
```

That is a dam break: a column of water three quarters of the way up a quarter of the domain, air above it, one wall taken away at $`t = 0`$. `phases=1` is every run written before this and none of the code below executes at all.

The domain carries a volume fraction per cell: 1 is fluid 1, 0 is fluid 2, and in between is a cell the interface passes through. Density and viscosity come from that fraction per cell, so `ro` and `nu` stop being read the moment there are two of everything.

In a volume the fraction is advected on all three axes, by the same scheme and the same limiter, and the interface normal and curvature are the full three-dimensional ones rather than the in-plane pair extended by zero. What that buys is checked against shapes that have an answer: a sphere of radius $`R`$ comes back with curvature $`2/R`$ to within 1 %, a plane comes back with zero, and rotating the same interface about $`x`$, $`y`$ or $`z`$ gives identical numbers. The last is the check with teeth, because an axis treated differently from the other two shows up there and nowhere else.

Three smaller consequences. `phaseZ` places the start shape in depth as a fraction of $`L_z`$, read only at `nz > 1`. `phaseInit=drop` is a sphere at `nz > 1` and the disc it always was at `nz = 1`. `initialPhaseFile` takes a whole volume, $`n_x n_y n_z`$ fractions in $`(k n_y + j)n_x + i`$ order; handed a single plane's worth it extrudes that plane through $`z`$ rather than refusing, so a field painted for a 2D run is still a legal starting condition. And the phase volume in a closed box drifts by nothing over the run—not "a little": the number comes back the number it started at.

#### What carries the interface

```
vofScheme=upwind|hric|cicsam
```

All three are algebraic: they choose a value for the fraction at each face and carry it with the flow the projection just produced. None reconstructs the interface as a line the way PLIC does, which is a large fraction of the cost and most of the complexity. `upwind` is what a plain convection scheme does to it, which is smear it over ten cells inside a second, and it is here to be compared against. `hric` and `cicsam` both steer the face value downwind where the donor cell is half full, which pushes the interface back together as fast as diffusion pulls it apart; both fade that back out where the interface lies along the flow rather than across it, since compressing it there tears a smooth surface into flotsam, and again as the Courant number climbs, because neither is stable once the interface crosses a whole cell in a step. The step is limited for that on its own, separately from the CFL number: half a cell per step for the interface, whatever the momentum equation would have allowed.

#### What had to change underneath

Three things, and all three are why this branch sits where it does in the order.

**The projection stops being constant-coefficient.** It was $`\nabla^2 p = \nabla\cdot\mathbf{u}^{*}/\Delta t`$ and it is now $`\nabla\cdot(\rho^{-1}\nabla p) = \nabla\cdot\mathbf{u}^{*}/\Delta t`$, with $`1/\rho`$ on every face, rebuilt every step. The multigrid has carried per-face coefficients since the fundamentals branch for exactly this.

**$`p`$ stops being kinematic pressure.** With $`1/\rho`$ inside the operator, what comes out is pascals, and the frame writes it as it is rather than multiplying by `ro`. A continuation reads it back the same way, which is why the frame carries `phases` in its header.

**Gravity has to be in the solve.** `gravityMode=reduced` adds the hydrostatic head on output and never touches the velocity field, which is exact at one density. At two densities it is not an approximation, it is the wrong answer: the difference in weight between the two fluids is the only thing that moves either of them, and in reduced mode it never enters.

A run reports all of this about itself:

```
Two fluids: 1 is rho 1000 kg/m^3, nu 1e-06 m^2/s; 2 is rho 1.225 kg/m^3, nu 1.5e-05 m^2/s.
  Density ratio 816.327:1, interface carried by hric, pressure solved with 1/rho on every face.
  note: past a hundred to one the pressure solve needs more V-cycles than a single fluid does.
```

and, if gravity was left off, that two fluids with nothing pulling on them are two dyes rather than two phases.

#### The pressure solve across a density jump

A plain V-cycle hierarchy is a fine solver for a constant-coefficient Laplacian and a poor one across a jump of eight hundred to one. The coarse grids stop representing the fine problem, the correction that comes back up is longer than the error it was asked to remove, and the residual grows by a factor of four every cycle until the field is NaN. That is not a tuning problem; it is what bilinear interpolation across a discontinuity does.

Two things went in, both only when the face weights are not all one, so every single-phase run takes the path it always took and produces the same bits. The coarse-grid correction is scaled by however much of it actually reduces the residual, which costs one extra operator application per level and turns divergence into convergence; and the whole V-cycle became the preconditioner of a conjugate-gradient iteration, which does not need the coarse grids to be right, only to point roughly the right way, and gets the length right by construction. `PoissonTests` solves an 816:1 jump to $`10^{-6}`$ residual in 27 iterations and fails if it does not; before this it did not converge at all. The CUDA backend has both, so a two-fluid pressure solve stays on the card instead of coming back to the host. Uniform coefficients still take the plain V-cycle path.

#### Sources

```
sources="x=0.5,y=0.2,r=0.05,rate=2,angle=90,phase=1"
```

A disc inside the domain that pushes fluid out of itself, for cases where the flow does not come in through a side. `rate` is the speed it leaves at, `angle` is where it is aimed, `phase` is which fluid comes out. The divergence the projection has to produce in those cells is the rate itself, so the pressure carries the flow away in every direction and the momentum aims it. What a source adds has to leave somewhere, exactly as an inlet's does, so a case with one and no outlet is refused before the run starts. The `div` column in the step lines takes the intended part out, so what it reports is still the part the projection failed to produce.

#### What it is checked against

`MultiphaseTests` runs three cases:

```
stirred drop   started 0.125664 m^2, ended 0.125796, drift 0.105%
still layer    spurious 2.7810e-02 m/s against 2.215 m/s if it fell (1.26%)
dam break      |u|max 2.403 m/s against sqrt(2gh) = 2.426, front at 0.84 of the floor
               volume 0.044898 m^2 from 0.045000, drift 0.226%
```

The first is the thing an algebraic VOF scheme actually loses, and it loses it quietly: the interface thins every step until it is gone. The second is the spurious current every two-phase solver has, measured against the speed the fluid would reach if it did fall. The third is the one number in a dam break that needs no table—nothing in a collapsing column can move faster than something dropped from the top of it, and the run reaches 99 % of that.

### Surface tension

```powershell
"Fluid Solver.exe" phases=2 surfaceTension=0.072 contactAngle=60 `
                   rho1=1000 nu1=1e-6 rho2=100 nu2=1e-5 `
                   gravityEnabled=1 phaseInit=drop phaseLevel=0.3 `
                   geometryFile=empty Lx=0.02 Ly=0.02 nx=64 ny=64
```

`surfaceTension=0` is every run before this one and the whole path is skipped: no curvature pass, no extra force, no extra limit on the step.

The force is the continuum-surface-force form, $`\mathbf{f} = \sigma\kappa\nabla c`$, added to the predictor where gravity's body force would be and on the faces, so it is differenced by exactly the discretisation the pressure gradient is. That is what stops a drop sitting still from developing a circulation out of nothing.

#### The curvature is a height function

The amount of fluid in a column of cells is a height, and the second derivative of that height along the interface is the curvature. The column starts at seven cells and grows until it brackets the surface at both ends, because a fixed stack does not bracket an interface lying at 45° and gives a curvature somewhere between wrong and enormous. In a volume the height is differenced along both directions across the column, so what comes back is the sum of the two principal curvatures—which is what $`\kappa`$ means and what the force wants. That is not a detail: a sphere of radius $`R`$ has curvature $`2/R`$, not $`1/R`$, so the jump $`\sigma\kappa`$ across it is twice what a circle of the same radius gives. At `nz = 1` the second direction has one cell, contributes nothing, and the curvature is the $`1/R`$ of a circle exactly as before.

Taking the curvature from a smoothed gradient instead is half the code and ten times worse: a drop that should sit still boils on the spot. There is no simple version of this worth writing first, which is why there is only one here.

Two supporting changes were needed. The initial drop is supersampled—the perimeter ring is filled at 64×64 samples per cell, the interior and exterior by inspection—because a one-cell linear ramp is fine for advection and far too crude for a second difference. And the gate is the gradient rather than the fraction: cells strictly between 0 and 1 are what an interface passes through, unless it was painted or started as a block, where it never is and the whole force was silently zero. Gating on $`|\nabla c|`$ instead found the block, took the Laplace error from 2.5 % to 0.18 %, and cut the spurious current by about 350× on the 1000:1 case.

#### The contact angle

`contactAngle` is measured inside fluid 1 at a solid wall. 90° is a wall neither fluid prefers; below 90 fluid 1 wets it and climbs, above 90 it beads off. It is applied by rotating the interface normal in the cells against the wall before the curvature is taken, which is the cheapest treatment that is still the right boundary condition.

#### The step size

Surface tension puts a wave on the interface, and the shortest wave the grid can hold has to be resolved in time or it grows:

```math
\Delta t < \sqrt{\frac{(\rho_1 + \rho_2)\,d^3}{4\pi\sigma}}
```

with $`d`$ the smallest of $`\Delta x`$, $`\Delta y`$ and $`\Delta z`$ in a volume, and the smaller of $`\Delta x`$ and $`\Delta y`$ in a plane—a third axis cannot loosen the limit, only tighten it, and a cell thin in $`z`$ holds a shorter wave than the other two ever see. It is a separate limit from the CFL number and from the interface Courant number, and it is usually the one that binds: on a millimetre of water against air it is microseconds. The solver says so at the start rather than leaving the user to wonder why it is slow:

```
  Surface tension 0.072 N/m, contact angle 60 deg. A drop a tenth of the domain
  across holds 36 Pa more inside than out.
  Shortest capillary wave the grid holds: 0.000192619 s per step.
  ...
  note: surface tension sets the step size here, not the flow and not the viscosity.
  The shortest capillary wave this grid can hold crosses a cell in 0.000192619 s,
  and that limit falls as dx^1.5: halving the cell size costs about three times
  the steps. It is not the solver hanging.
```

#### What it is checked against

`SurfaceTensionTests` runs three cases:

```
laplace     jump 14.4262 Pa against sigma/R = 14.4000 (0.18% off)
spurious    1.314e-05 m/s against 0.1200 m/s of capillary wave (0.0001 of it)
rounding    interface 0.01741 m -> 0.01610 m (7.5% less)
```

The first is the only closed-form answer two dimensions give: the pressure inside a circle is $`\sigma/R`$ above the outside, and nothing else. Three dimensions give the matching one, $`2\sigma/R`$ inside a sphere, and it is the same arithmetic on the curvature checked above. The second is the failure mode of every continuum-surface-force implementation—a drop that should be at rest, circulating because the force and the pressure gradient are differenced differently—measured against the capillary wave speed rather than against zero, because zero is not achievable and a ratio says how badly. The third is physics rather than arithmetic: a square blob of water has no business staying square.

### Miscible fluids

```powershell
"Fluid Solver.exe" phases=2 mixing=miscible diffusivity=1e-4 ...
```

Oil and water have a surface. Ink and water do not: there is nothing to compress, nothing for tension to pull on, and the composition spreads instead of staying sharp. `mixing=miscible` says so, and then the compressive VOF scheme is not read at all, because the composition is carried by the same limited MUSCL convection the momentum is, which is second order where it is smooth and does not invent a front; a Fickian term $`D\nabla^2 c`$ is added explicitly from the field as it stood at the start of the step; `surfaceTension` is refused rather than ignored, because a surface tension on fluids that have no surface is a number that would quietly do nothing; and the step picks up the diffusive limit $`d^2/(4D)`$ alongside the others.

The check is the one closed-form answer diffusion gives: a step in composition left alone spreads as an error function, and the slope at its middle is $`1/\sqrt{4\pi D t}`$ whatever else is going on.

```
mixing      steepest 28.015 /m against 1/sqrt(4 pi D t) = 28.209 (0.7% off)
            composition 0.020000 m^2 from 0.020000
```

### Turbulence

```powershell
"Fluid Solver.exe" turbulence=kOmegaSST turbIntensity=0.05 turbLengthScale=0.02 `
                   nu=1.5e-5 U0=10 Lx=2 Ly=0.2 nx=400 ny=64 `
                   bcBottom=wall bcTop=wall
```

Off by default, and off means the solver does exactly what it did before this existed. That is right until the grid stops being able to hold the smallest eddy that matters, which on any affordable grid happens somewhere around a Reynolds number of a few thousand. Past that the run does not blow up, it quietly lies: the wake is too long, the recirculation too strong, the drag too low.

#### The viscous term had to change first

Every version before this wrote the viscous term as $`\nu\nabla^2\mathbf{u}`$. That is not the viscous term; it is what the viscous term collapses to when $`\nu`$ is one number everywhere. The real one is

```math
\nabla\cdot(2\nu S),\qquad S = \tfrac12\left(\nabla\mathbf{u} + (\nabla\mathbf{u})^{\mathsf T}\right)
```

and expanding the divergence gives $`\nu\nabla^2\mathbf{u}`$ **plus** $`\nabla\nu`$ contracted with the strain. The second half is exactly what a turbulence model puts there, and dropping it is not an approximation, it is deleting the only term by which the model reaches the flow. So $`\nabla\cdot(2\nu S)`$ went in first, and the golden master came out bit for bit identical because at constant $`\nu`$ the two really are the same expression.

On the MAC grid the diagonal part of $`S`$ lands at cell centres and the off-diagonal part at the corners, which is why the code carries two viscosity arrays rather than one and why the corner one is the average of the four cells around it. A two-fluid run gets the same term for free: a density jump makes $`\nu`$ vary as much as a model does. In a volume $`S`$ has nine components rather than four and $`|S|`$ is summed over all of them; the check is that it cannot prefer an axis—the same shear laid on the $`xy`$, $`xz`$ and $`yz`$ planes gives the same $`|S|`$ bit for bit on cubic cells, because the same expression is being evaluated with the indices permuted and nothing else.

#### Smagorinsky

```math
\nu_t = (C_s\,\delta\,D)^2\,|S|
```

with $`\delta`$ the filter width, `cbrt(dx*dy*dz)` in a volume and `sqrt(dx*dy)` in a plane, which is not tidying up: a plane has no third direction for an eddy to be a third of, and a cube root of a depth that is not a depth would shrink the model's reach for no physical reason. $`D`$ is the damping that stops the model putting a full eddy viscosity where there is no room for an eddy.

The obvious damping—capping the mixing length at $`\kappa y`$—does not work, because it compares a length against a length, and on any grid this kind of run can afford the first cell centre is already further from the wall than the filter width, so the cap never binds and the model runs at full strength in the first row. What works is van Driest, because it is keyed on a Reynolds number:

```math
y^+ = y\sqrt{\frac{|S|}{\nu}},\qquad D = 1 - e^{-y^+/26}
```

with the friction velocity taken from the local strain, $`\tau_w = \mu|S|`$, so nothing extra has to be carried. The $`\kappa y`$ cap is kept underneath for the case where the grid is fine enough for it to bite. On the test channel that brings the mixing length in the first row off the wall to 32 % of $`C_s\delta`$, and it keeps falling as the grid is refined, which is the signature of the thing.

$`C_s = 0.17`$ is the value it was derived at for isotropic turbulence; anything with a wall in it wants about 0.1.

#### k-omega SST

Menter's 2003 shear-stress-transport model, with two more transported fields, on three axes in a volume with the same scheme on each:

```math
\frac{Dk}{Dt} = P - \beta^{*}k\omega + \nabla\cdot\left((\nu + \sigma_k\nu_t)\nabla k\right)
```

```math
\frac{D\omega}{Dt} = \alpha S^2 - \beta\omega^2 + \nabla\cdot\left((\nu + \sigma_\omega\nu_t)\nabla\omega\right)
+ 2(1 - F_1)\frac{\sigma_{\omega 2}}{\omega}\,\nabla k\cdot\nabla\omega
```

```math
\nu_t = \frac{a_1 k}{\max(a_1\omega,\ |S|F_2)}
```

$`F_1`$ blends the constants between $`k`$-$`\omega`$ near the wall and $`k`$-$`\varepsilon`$ in the free stream, so the model behaves like whichever is right where it is. $`F_2`$ goes into the eddy viscosity itself, which is the SST part and the reason the model exists: plain $`k`$-$`\omega`$ overpredicts shear stress in an adverse pressure gradient and separates too late, and that maximum is what limits it.

Three things are imposed rather than solved. $`\omega`$ at a wall is the analytic near-wall value $`60\nu/(\beta_1 d^2)`$ with $`d`$ the distance to the wall, and any cell with a solid neighbour takes it; on the test channel that is 1228.8 and the field peaks at 1228.8. $`k`$ goes to zero at a wall, for the same reason. And both are clamped positive, because an explicit step can take either below zero on a coarse grid, which makes $`\sqrt{k}`$ a NaN and stops the run being a run; that is not cosmetic, it is what makes an explicit two-equation model usable at all.

A fourth step limit joins advection, diffusion and capillary waves: $`1/(\beta\omega)`$, the source term's own time scale. Near a wall $`\omega`$ is large and that limit binds, so a turbulent run takes smaller steps than a laminar one on the same grid. That is the model's cost, and it is visible in the step line rather than hidden.

The inlet needs two numbers nobody measures directly, so they are given the way everybody gives them:

```math
k = \tfrac32\left(I\,U_0\right)^2,\qquad \omega = \frac{\sqrt{k}}{C_\mu^{1/4}\,\ell}
```

with $`I`$ = `turbIntensity`, 0.01 for a wind tunnel, 0.05 for a pipe, 0.1 behind something, and $`\ell`$ = `turbLengthScale`, the size of the biggest incoming eddy, a tenth of the duct being the usual guess; 0 lets the solver take a tenth of $`L_y`$. Smagorinsky reads neither.

`nuT`, `wallDistance` and `strain` are `extraFields`. `k` and `omega` are not optional and go into every frame of a `kOmegaSST` run, because the frame is the restart file and a continuation that started them back at the inlet values would be a different run. Continuing a $`k`$-$`\omega`$ run reproduces the straight-through one to $`2.8\times10^{-4}`$ relative.

The wall distance is a breadth-first sweep out of the solid cells and the domain edges, with the diagonal step counted at its own length so a corner does not come out further away than it is. In a volume the sweep visits all 26 neighbours rather than 8, for the same reason: a cell diagonally across a corner in three directions at once is $`\sqrt3`$ cells away, and a sweep that cannot step there has to go round and reports it as further off than it is—which lands straight in $`\omega`$'s wall value, where an error in $`d`$ is squared. It is geometry, not flow, so it is built once, and rebuilt when the geometry moves.

#### What it is checked against

`TurbulenceTests` runs four cases.

Wall distance and damping: the first row off a wall is half a cell away and the middle of a clear channel is half its height, to the cell. Then $`\nu_t = \ell^2|S|`$ is inverted cell by cell, $`\ell = \sqrt{\nu_t/|S|}`$, and every value is checked against $`\min(C_s\delta, \kappa y)`$—the model's own definition rather than a ratio between two cells, so it holds on any grid. Nothing exceeds it, and in the first row off the wall the length is 32 % of the filter width.

$`k`$ and $`\omega`$ stay numbers: $`k`$ never negative, $`\omega`$ never zero, both finite everywhere after the run; $`k`$ peaks within a factor of the closed-form inlet value; $`\omega`$ at the wall matches $`60\nu/(\beta_1 d^2)`$ to a fifth of a percent; $`\nu_t/\nu`$ reaches 43, so the model is doing something.

A continuation is the same run: straight through against split in two, $`k`$ differing by $`2.8\times10^{-4}`$ relative.

A backward-facing step, which is what a turbulence model is for. Laminar and $`k`$-$`\omega`$ on the same grid, same everything: the laminar run has a recirculation with $`-0.77`$ m/s of backflow, $`k`$-$`\omega`$ has $`-0.28`$, so the model took 64 % of it out by mixing momentum into the shear layer. On a finer grid at Re about 6900 the reattachment lands at 8.6 step heights, against Armaly's 6–7 for a fully turbulent step and up to about 8 through the transitional range—the right answer for the wrong end of the range, which is what a two-equation model on a coarse 2D grid is honestly worth.

Smagorinsky is deliberately not in that comparison. It is an LES model asked to run on a RANS-affordable grid, where it barely changes the answer, $`-0.85`$ against the laminar $`-0.83`$. That is not a bug, it is the model used outside what it is for, and a test asserting otherwise would be asserting a lie.

### The compressible solver

```powershell
"Fluid Solver.exe" regime=compressible machInlet=2.5 `
                   "profiles=wedge.obj@x=0.75,y=0.07,size=1,attach=1" `
                   nx=240 ny=120 Lx=1.2 Ly=0.6 `
                   bcLeft=inlet bcRight=outlet bcBottom=slip bcTop=outlet
```

`regime=incompressible` is the default and is every run written before this one, down to the last bit. `regime=compressible` is not an extension of it: it is a second solver sharing the geometry, the boundaries, the frame format and the UI, and sharing none of the numerics.

#### Why it had to be a second solver

The projection method is built on $`\nabla\cdot\mathbf{u} = 0`$. That is not a simplification on top of it, it is the assumption the method is derived from: the pressure exists to enforce it, the Poisson solve computes it, the multigrid exists to make that solve fast. Take the constraint away and nothing is left of the method to keep.

So there is no pressure solve here at all. `Multigrid.cpp` and `MultigridCuda.cu`—1450 lines, half of them CUDA—are not called once in a compressible run, and not one line of either changed. The riskiest code in the project sat this branch out entirely.

What runs instead: the conservative variables $`\rho`$, $`\rho u`$, $`\rho v`$, $`\rho w`$, $`\rho E`$ at cell centres, MUSCL reconstruction of the primitives with the same limiters `convection=muscl` uses, an HLLC flux at every face, and SSP-RK3 in time. The step comes from $`|\mathbf{u}| + c`$ rather than $`|\mathbf{u}|`$ alone, which is the whole difference: a sound wave now takes a finite time to cross a cell, and the step has to see it. $`\rho w`$ is what the third dimension added to the state; the $`x`$ and $`y`$ fluxes gained their $`w`$ row and a whole $`z`$ flux appeared beside them, using the same reconstruction, the same limiter and the same Riemann solver—there is one HLLC in this codebase and all three axes call it. Microphones take a third coordinate, the stretched grid grew its $`z`$ axis, and `gridFaceZ` goes into the frame next to `gridFaceX` and `gridFaceY` so a continued run lands on the grid it left.

Measured: a shock tube run in a volume stays one-dimensional to $`7\times10^{-7}`$ of the density, produces $`1.8\times10^{-5}`$ of transverse momentum, and reproduces the plane run's profile to $`3.9\times10^{-5}`$. A shock tube is the right test precisely because it has no business knowing about $`y`$ or $`z`$: any number the transverse directions produce is a number the code invented.

#### It is written on a block, and that was deliberate

`SolverCompressible` never reads `cfg.nx`, `cfg.ny` or a global array. Every kernel takes a `Block`—sizes, spacings, origin, field pointers, ghost width—and reads everything from it. That costs about five percent more effort to write and it is the reason the refinement branch did not begin by rewriting the solver: a refined patch is another `Block`, and the same kernels run on it unchanged.

The physics lives in `CompressibleKernels.hpp`, marked so it compiles for both host and device, and the CPU sweep and the CUDA one call the same functions. Two hand-kept copies of a Riemann solver drift apart; there is only one here. The marking is a single macro, `CFD_HD`, which expands to `__host__ __device__` under nvcc and to nothing elsewhere. It has to be carried all the way down: a `CFD_HD` function that calls an unmarked one compiles on the host and silently loses the device path, and nvcc says so with `#20011-D` and `#20014-D`. Those diagnostics are warnings, not errors, so a CUDA build that looks green can still be wrong—`GasModel::gammaOf` and `GasModel::gasConstantOf` are marked for exactly this reason, and the ghost kernels reach them through the free `cfd::gammaOf(gas, y)` and `cfd::gasConstantOf(gas, y)` wrappers. A CUDA row that prints a `#20011-D` is calling host code from a kernel, and is worth stopping for.

#### Boundaries are characteristic

A wall is a mirrored ghost state, slip or no slip. An inlet imposes density and velocity from `machInlet` and `T0` while the flow is subsonic and holds the pressure too once it is not, because above Mach 1 nothing travels back out of the domain to tell the boundary what the interior wants. An outlet is the mirror image: it holds `pInf` while subsonic and says nothing at all once the flow leaves faster than sound.

Inside the domain, a face between a solid cell and a fluid one gets the wall flux written down rather than solved for: zero mass, zero energy, pressure in the normal momentum and nothing else. A mirrored state does give HLLC exactly zero mass flux, but only before the reconstruction, which uses each cell's own neighbours and breaks the symmetry the cancellation depended on. What leaks through is small, and it is mass through a wall, which is the one error that has nowhere to go but up.

#### Two gases

`phases=2` in this regime means two gases rather than two liquids, and they always mix: there is no interface to carry. `gamma2` and `R2` are the second gas, and the transported mass fraction sets the mixture's own $`\gamma`$ and $`R`$ through its heat capacities. That is not bookkeeping; it is the answer to the question everybody asks first. Helium at the same pressure and temperature carries sound 2.9 times faster than air, and it comes out of the run at 2.935 against the 2.935 the gas constants give, with nothing in the code that knows about helium. `speciesMode=passive` turns that off—the fraction still rides along but $`\gamma`$ and $`R`$ stay frozen at the first gas—and because it is easy to leave on by accident, the solver prints a four-line warning about it in the configuration it echoes before the run starts.

#### The sound it makes

Two independent halves, each switched on by itself.

`acousticFields=1` writes the sound onto the grid. Every cell keeps a slow running mean of its pressure, `acousticWindow` sets how slow, and the fluctuation about it becomes `pFluct`; its RMS becomes `SPL` in decibels against `acousticRef`; and the rate at which the fluctuation changes sign becomes `pitch`, in hertz. The mean for the level and the mean for the pitch are deliberately different speeds: the level wants a slow one so that everything the flow is doing counts as sound, and the pitch wants a fast one or the sign of the fluctuation is decided by whatever the slow mean has not caught up with yet and the crossings are counted at the rate the mean drifts. Zero-crossing is a crude pitch estimator and this document will not pretend otherwise: it reports the rate of the largest thing happening and is fooled by broadband noise. It is also free, it works per cell, and it can be looked at.

`microphones=x=0.5,y=0.2,z=0.5;...` is the accurate half. Each point records the pressure every `micInterval` steps and the run writes `microphones.txt` beside the frames: the whole trace, then a level and a peak frequency for each point found by scanning 512 bins with Goertzel. Not an FFT, because the sample count is whatever the time step happened to give and is never a power of two, and scanning fixed bins costs bins × samples with no padding, no window artefacts and no library. A microphone takes a third coordinate, optional, defaulting to the middle of the depth, so a line written for a plane run still lands where it always did.

On a closed 0.34 m tube rung by a pressure step the field reports 179 dB and 749 Hz, the microphone 177 dB and 1398 Hz, against a 500 Hz fundamental. Two different estimators of a signal made of bouncing shocks, and neither is lying.

`micAudio=1` writes `microphone1.wav`, `microphone2.wav` and so on next to the frames: one mono 16-bit file per microphone, the same trace, in a format anything will play. Three things happen to the trace on the way in and each matters. The mean comes off, because a 101 325 Pa DC offset in a signed 16-bit sample is silence with a clipped rail on it. It is box-filtered down rather than decimated: the run samples at somewhere between 100 kHz and 10 MHz at a compressible step, and throwing away every sample but the 44 100th folds everything above 22 kHz back down into the audible band as a screech that was never in the flow; each output sample is the average of every input sample in its own window, which is a box low-pass and an anti-aliasing filter at once and costs one pass, and where a window holds no input sample it interpolates between the two nearest. And it is peak-normalised to 0.9 of full scale across the whole set rather than one file at a time, because normalising each microphone to its own peak makes the quiet one as loud as the loud one and throws away the only thing several microphones were put out there to measure:

```
  mic 1 -> microphone1.wav, peak 412.6 Pa (146.3 dB)  <- sets the scale for all of them
  mic 2 -> microphone2.wav, peak 88.4 Pa (132.9 dB)
All files share one gain, so they can be compared by ear.
```

A `.wav` has no absolute level of its own, the speakers decide that, so that line is the only place the real loudness lives. `micAudioSpeed` stretches the timebase without touching the simulation: 1 is real time, 0.05 plays it twenty times slower and divides every frequency by twenty, which is how two milliseconds of shock tube acquires a pitch and how a 40 kHz whistle is brought down to where ears are.

```powershell
"Fluid Solver.exe" regime=compressible caseType=shockTube ^
                   nx=340 ny=8 Lx=0.34 Ly=0.04 geometryFile=empty ^
                   "microphones=x=0.05,y=0.02" micInterval=1 ^
                   micAudio=1 micAudioSpeed=0.05 totalTime=0.02
```

#### What it costs

On 256×128, an empty domain at Mach 0.6, two cores of a 2.1 GHz Xeon:

| | per step | steps for 4 ms of flow | total |
|---|---|---|---|
| incompressible, muscl + rk2 | 4.6 ms | 171 (for 600 ms) | — |
| compressible, one gas | 5.8 ms | 1007 | 5.8 s |
| compressible, two gases, same properties | 7.6 ms | 1007 | 7.6 s |
| compressible, air and helium | 16 ms | 3722 | 59 s |

A step costs about a quarter more than an incompressible one, and the step itself is six times smaller, because $`|\mathbf{u}| + c`$ is six times $`|\mathbf{u}|`$ at Mach 0.6. That is not an implementation cost, it is what solving for sound means: the scheme has to see a wave cross a cell.

The three two-gas rows are worth separating, because the obvious reading of the last one is wrong. Carrying a fifth variable costs 31 %—that is the second row against the first, two gases with identical properties. Everything past that is the flow, not the code: helium carries sound 2.9 times faster, so the step shrinks with it, and a real contact discontinuity makes the limiter's extremum test unpredictable across most of the domain, which is a branch misprediction per face and not something an implementation can decline to pay.

At scale the sweep settles at about 150 ns per cell-step: 512×256 gives 149.7 ns, 256×128 gives 165 ns, and the gap is startup rather than cache. On two 2.1 GHz cores that is roughly 105 cycles per Riemann problem, which is what seven divisions and two square roots cost when they are latency bound. OpenMP gives 1.80× on two cores. AVX2 measures no difference at all, and this document would rather say why than pretend. GCC does vectorise—it reports 31 vectorised loops and a great deal of SLP inside the kernels, all of it the five flux components being done together—but what costs is the part it cannot vectorise: the divisions and square roots are per face, one at a time, and there is no way for the compiler to find eight faces to do at once through a function call. That would need the face loop written with intrinsics so that eight Riemann problems are solved side by side and the divisions become one `vdivps`, which is where the remaining factor lives and is a job to do with a profiler open rather than on the way past.

Two things were worth doing on the way past, and were done. The primitives are computed once per cell into six arrays rather than at every face, because each cell is read sixteen times by the reconstruction stencils and deriving $`\rho`$, $`u`$, $`v`$, $`p`$, $`Y`$ and $`\gamma`$ each time cost a division and a gamma per read. And HLLC took eleven divisions in its obvious writing, four of which were the same two reciprocals used twice each. Together: 15 % off one gas, 25 % off two.

The multigrid is not called, so `omega`, `smootherOmega`, `mgIterations`, `mgTolerance` and `mgMinCoarseSize` do nothing here. They are still accepted: they are part of the argument contract the UI has always sent, and refusing them would break every launcher for no gain.

#### Bodies travel here too

`bodyMotion` is not incompressible-only, and it did not need a different grammar: the same `<object>:vx=0.2,omega=45`, the same keyframes, the same interpolations, the same `free=1` with a mass. What changes is what a moving wall means when the fluid has a finite speed of sound.

The mask is re-cut from the model every step, as the projection solver does it, and then two things happen that only matter here. The solid ghosts mirror about the body's velocity rather than about zero: a static wall reflects the fluid velocity, a moving one reflects the velocity relative to itself and adds its own back. That single change is the whole of the physics—the reconstruction on the fluid side sees a ghost that is moving, the pressure at the wall face rises ahead of it and falls behind, and a body that moves fast enough makes a wave in front of it that leaves and keeps going. Put a microphone downstream of an accelerating body and it will hear it. And a cell the body has just left is reseeded from its fluid neighbours—density, pressure and composition averaged, velocity set to the body's own—because that is what the gas there was doing a moment ago; without it a newly uncovered cell holds whatever the solid fill last wrote, and a state that was never a state is the kind of hole this solver falls into.

The force on a free body is the pressure integral over its own faces, one term per fluid–solid face, with the arm taken from the body's centre for the torque. There is no viscous part because there is no viscous term; at these speeds pressure is the force. The pressure at a wall face is not just the pressure of the neighbouring cell: it is that pressure plus $`\rho c`$ times the closing speed, counting the fluid moving towards the wall and the wall moving towards the fluid together—the acoustic piston relation, and the first-order Riemann solution at a moving wall. For a wall that does not move and a flow that is not running into it the term is zero and this is exactly what the incompressible solver did. For a body driven at Mach 0.25 through still air it is the whole point: the test measures 101 479 Pa in front of the disc against 99 477 Pa behind it, compression ahead and rarefaction in the wake.

Two things are worth knowing before trusting a number out of this. Mass is not conserved to the last bit near a moving body: the wall flux carries no mass in the grid frame, and the volume the body sweeps is handled by re-cutting the mask and reseeding. That is the standard cheap moving-immersed-boundary arrangement, and the piston term is a linearisation, so both are right to first order in the wall Mach number; a body at a hundredth of the speed of sound will not show it, a piston at Mach 0.5 will. And on a GPU it costs a round trip per step, because the mask, the body velocities and the reseeded cells live on the host, so a compressible run with moving bodies synchronises the fields down and back every step. The run says nothing about it and it is not wrong, only slower, and only when bodies actually move.

### Grid stretching

```powershell
"Fluid Solver.exe" regime=compressible geometryFile=wing.obj ^
                   nx=400 ny=200 gridStretch=body stretchRatio=1.05 ^
                   refineNear=0.3 machInlet=0.8
```

Every run before this one had one $`\Delta x`$ and one $`\Delta y`$ for the whole grid. The compressible solver does not: `Block` carries a width per column and a height per row, and the far field costs what it is worth instead of what the body needs.

`gridStretch=body` finds what the mask holds, keeps a band `refineNear` wide around it at full resolution, and grows the cells outside it by `stretchRatio` each step. `wake` does the same but lets the fine band run to the downstream edge. `edges` puts the fine cells against the walls, which is what a duct wants. `off` is the even grid and remains the default; nothing about a run that does not ask for stretching changed, down to the bit.

The part that is easy to get wrong is the reconstruction. A MUSCL reconstruction takes a slope and extrapolates it half a cell to the face. Written the obvious way that is

```math
\phi_{i+1/2} = \phi_i + \tfrac12\,\mathrm{lim}\left(\phi_i - \phi_{i-1},\ \phi_{i+1} - \phi_i\right)
```

and the $`\tfrac12`$ is doing two jobs at once: it is half of *this* cell, and the differences it limits are implicitly *per cell*. On an even grid those are the same number. On a stretched one they are three different numbers and the scheme quietly stops being second order. What is written instead is

```math
\phi_{i+1/2} = \phi_i + \frac{h_i}{2}\,\mathrm{lim}\left(\frac{\phi_i - \phi_{i-1}}{h_{i-1/2}},\ \frac{\phi_{i+1} - \phi_i}{h_{i+1/2}}\right)
```

with the real distances between cell centres. All the limiters are homogeneous of degree one, so on an even grid this collapses to exactly the old expression—the same floats in the same order, which is why turning stretching off is not merely close to the previous version but identical to it.

CUDA and `gridStretch` do not go together, and the run says so rather than pretending: the device kernels carry one cell size per axis and the stretched metrics live on the host, so a GPU run would quietly solve an even grid instead of the one that was asked for. Asking for both prints four lines and stays on the CPU.

The divergence is finite volume and needs nothing else: $`(F_R - F_L)/h`$ is conservative on any grid. The step takes the local cell, so the smallest cell sets it, which is the price of stretching and the reason `stretchRatio` has a ceiling.

Frames come out as `RECTILINEAR_GRID` with the face coordinates written out, which ParaView opens natively, and the frame carries `gridFaceX`, `gridFaceY` and `gridFaceZ` in its restart block so a continued run lands on the same grid rather than a regenerated one—which matters with moving bodies, because the mask the grid was built from is not the mask at the end. An unstretched run still writes `STRUCTURED_POINTS` exactly as before.

What it is checked against, two things, and the first has teeth. A second-order scheme reproduces a linear profile exactly on any grid: the slope is exact and so is the extrapolation. The test lays a linear density down on a 4:1 geometric grid, takes one stage, and reads the flux divergence back out; it should be $`u\,\mathrm{d}\rho/\mathrm{d}x`$ and nothing else. It comes out $`8.4\times10^{-4}`$ off in the worst cell, which is the float32 noise floor for a difference of two fluxes of that size. The obvious $`\tfrac12\cdot\mathrm{limiter(differences)}`$ form gives $`3.0\times10^{-3}`$ on the same grid, and the threshold sits between them. Second, a smooth bump on the same grid at 200 and 400 cells converges at order 1.5—a limiter clips at a smooth peak and a 4:1 stretch costs more, so that is what working looks like, and anything near 1 means it really has collapsed.

Worth stating plainly, because it would be easy to claim more: for a smoothly stretched grid the two forms differ only at higher order and both converge at second order. The naive one bites where the cell ratio changes abruptly, at the edge of the fine band, which is exactly where this solver puts one.

### Adaptive mesh refinement

```powershell
"Fluid Solver.exe" regime=compressible caseType=shockTube ^
                   nx=128 ny=64 Lx=1 Ly=0.5 geometryFile=empty ^
                   amrLevels=1 amrEvery=2 amrThreshold=0.02
```

`gridStretch` puts the small cells where they are asked for. This puts them where the flow asks for them, and moves them as it moves.

Levels of rectangular patches sit over the base grid, each halving the cell size of the level above. Cells are tagged by `amrCriterion`—a density jump for shocks and contacts, vorticity for wakes and shear, a composition gradient where two gases meet, the cells against a solid, or all four—padded by `amrBuffer` and clustered into boxes by a signature-and-split pass that cuts a region at the widest gap in its tag histogram, or at the sharpest bend when there is no gap. That is Berger–Rigoutsos, and the point of it is that one long thin feature becomes one long thin patch instead of a square box round everything.

A patch is a box, not a rectangle: `AmrBox` carries `k0` and `nz`, clustering splits along the longest of the three axes rather than the longer of two, tagging looks at the $`z`$ gradient and at the full three-dimensional curl rather than the single vorticity component a plane has, ghost cells interpolate with a $`z`$ slope as well, and averaging down is the mean of eight fine cells rather than four. Patch frames go out as three-dimensional `RectilinearGrid` pieces. The refusal that once said AMR and `nz > 1` could not both be on is gone: a patch had no third index to give, and now it has.

A patch is a `Block`, and that is why the compressible solver was written the way it was: not one kernel needed touching. `advanceStage`, `blockTimeStep`, `hllc`, the reconstruction, the solid fill—a patch runs the same code as the base grid, on its own arrays, with its own spacing.

Time subcycles. A level takes two steps for every one the level above takes, which keeps every level at the same CFL rather than dragging the whole run down to the finest cell. Between them, patches refill their ghost cells from the level above by limited linear interpolation—which reproduces a constant exactly and averages back to the coarse value it came from—and from their siblings where they overlap. Afterwards the fine cells under each coarse cell are averaged back down into it, eight of them in a volume, so the base grid always carries the best answer the hierarchy has.

The bug this shape of code invites, written down because it cost an afternoon: `advanceStage` fills ghost cells from `BlockBoundaries` before it does anything else. Run it on a patch and the patch gets the *domain's* walls and inlets imposed on its own edges—all six of them in a volume—on top of the ghosts just interpolated for it, and every patch becomes a little closed box that rings. The shock tube blew up to the pressure floor in twenty-five steps. `SideState` now carries an `interior` flag, a patch marks the sides that do not reach the edge of the domain, and `mirrorSide` returns immediately for those. A patch that does touch the domain edge still gets the real boundary, at the right place, because `BlockBoundaries` also carries where the block sits in the domain—a banded inlet is a fraction of the domain, not of the patch.

And a real bug it uncovered in the base solver. Chasing conservation showed mass being created at the domain walls of every compressible run ever made with this code. The earlier branch had replaced the wall flux with an explicit one for *solid* faces, because a mirrored state only cancels to zero mass flux before the reconstruction breaks the symmetry, and then left the domain walls solving the same broken Riemann problem. They are explicit now too. A closed shock tube bouncing off all six walls for two milliseconds conserves mass to $`7\times10^{-6}`$, where it used not to.

What it is worth: a 128×64 tube with one level uses 9728 cells against the 32 768 a uniform fine grid would need, 30 % of them, and the answer on the base grid comes out 21 % closer to a 256×128 reference than the plain coarse run.

What is not in it, and this matters: there is no flux correction at coarse–fine boundaries. The textbook Berger–Colella scheme keeps a register of the fine fluxes along each patch edge and replaces the coarse flux with their average, so the composite is conservative to the last bit. One was written. It is not here, because it did not work: with the register on, the mass drift of a frozen grid went from $`1.35\times10^{-3}`$ to $`1.56\times10^{-3}`$, and a gain sweep—full, half, quarter, reversed—moved the number around inside the noise without ever improving it. A correction derived twice and not shown to help is not a correction, it is a second bug hiding behind the first, so it came out.

What is left is worth knowing exactly. With the patches following the flow, which is how it is meant to be run, a closed box conserves mass to about $`10^{-5}`$ to $`10^{-6}`$. Freeze the grid—`amrEvery` larger than the run—and let a wave sit on a patch edge for hundreds of steps, and it drifts to about $`10^{-3}`$. `amrEvery=2` costs a regrid every other step and is cheap; the regrid carries the old fine data into the new patches wherever they overlap and only interpolates from the coarse where there was none, so following the flow closely costs accuracy nothing. Regridding *without* that carry-over is worse than no refinement at all: the first version came out 22 % worse than the plain coarse run, because every regrid threw the fine solution away and re-interpolated it from the coarse one.

Output. The ordinary `.vtk` frame is still written on the base grid with the fine levels averaged into it, so everything that could read a frame before still can and the UI needs to know nothing. Beside it goes a `.vtm` with one `.vtr` per patch carrying density, pressure, velocity, the mask and the level number, which ParaView opens as a hierarchy and draws at full resolution.

`amrLevels` and `gridStretch` refuse each other, because refinement halves a cell to make a patch and has nothing to halve when every cell is already a different size. `amrLevels` and `useCuda` refuse each other too, out loud rather than by quietly solving the base grid, since the hierarchy lives on the host and the device kernels know about one grid. `amrLevels` is refused for `regime=incompressible`, and not out of tidiness: the pressure solve is global, and a multigrid hierarchy over a patch hierarchy is a different solver rather than a setting.

Checked against. A perfectly uniform field must tag nothing; if it tags anything the criterion is measuring round-off. A clear density block must produce patches. A uniform state interpolated onto two levels of patches, ghost cells included, must come back exactly uniform and average back down without moving the coarse state: the test measures `0.0e+00` for both, because a constant is the one thing every interpolation has to reproduce and the one thing that catches an index slip. Three shock tubes in a closed box—64 cells, 64 cells with one level over them, 128 cells—and the refined run lands $`7.4\times10^{-5}`$ from the 128-cell answer where the plain 64-cell run is $`4.5\times10^{-3}`$ away; the test also refuses a refined run identical to the fine reference, because that means the patches covered the whole domain and no coarse–fine boundary was exercised, and it checks the closed box holds its mass to $`8.6\times10^{-5}`$.

### Moving bodies

```powershell
"Fluid Solver.exe" "profiles=disc.obj@x=0.5,y=0.5,size=0.2" `
                   "bodyMotion=1:vx=0.4,omega=60" `
                   Lx=2 Ly=1 nx=96 ny=48 U0=0 `
                   bcLeft=wall bcRight=wall bcBottom=wall bcTop=wall
```

`wallMotion` and `bodyMotion` look almost the same and do opposite things. `wallMotion` moves the *surface*: the wall drags the fluid past it like a conveyor belt and the body itself never goes anywhere. `bodyMotion` moves the *body*, and then the mask is a different mask every step. Empty is every run written before this and not one line of the code below executes.

#### A body in a volume is a rigid body

In a plane a rigid body has three degrees of freedom and its orientation is one number. In a volume it has six, and its orientation is not a number at all. Orientation is therefore a unit quaternion and inertia is a $`3\times3`$ tensor, taken about the body's own centroid and computed from the voxels it is actually made of, alongside its volume. `integrate` carries angular momentum rather than angular velocity—$`\mathbf{L} \mathrel{+}= \boldsymbol{\tau}\Delta t`$, then $`\boldsymbol{\omega} = I_\text{world}^{-1}\mathbf{L}`$—including the gyroscopic term, which is the one everybody drops and the one that makes the motion right. A free body tumbling in a volume therefore does what a free body does: spin it about its intermediate axis and the tennis-racket flip appears, unasked for, out of the integrator.

At `nz = 1` the gyroscopic term is identically zero, the tensor has one finite in-plane entry, the quaternion is a rotation about $`z`$ and nothing else, and the update reduces to exactly the scalar $`\theta`$/$`\omega`$ update that was there before. Not approximately—the terms are not there to round.

Measured: torque-free tumbling conserves $`|\mathbf{L}|`$ to $`3.6\times10^{-5}`$ and kinetic energy to $`8.2\times10^{-5}`$ over 20 000 steps, and a dropped body falls at 9.80 m/s² with no spurious drift. The first pair catches a wrong $`I_\text{world}`$, because a wrong inertia tensor conserves neither; the second catches a sign or a factor in the force, which the first would sail past.

#### What `bodyMotion` accepts

```
"bodyMotion=1:vx=0.2,vz=0.1,omegaX=30,omegaY=45"
"bodyMotion=1:free=1,density=2700,pinZ=1,pinRotX=1,pinRotY=1"
```

| Setting | Means |
|---|---|
| `vz` | velocity along $`z`$, next to `vx` and `vy` |
| `omegaX` `omegaY` | spin about $`x`$ and $`y`$, deg/s; `omega=` is still `omegaZ=` |
| `pinZ` | hold it still in $`z`$ |
| `pinRotX` `pinRotY` | hold that rotation; `pinRot=` is still `pinRotZ=` |
| `inertiaX` `inertiaY` | the two moments the plane never needed; `inertia=` is the $`z`$ one |

Everything else about the grammar is unchanged, keyframes included: `@<t>` opens a keyframe, and a keyframe carries the new components the same way it carried the old ones. A body given `pinZ=1,pinRotX=1,pinRotY=1` is confined to the plane it started in, which is a useful thing to ask for in a volume and is what a plane run does anyway. Collisions gained the $`z`$ walls and the $`z`$ component of the contact impulse, so a body can bounce off the front and the back of the domain and off another body at any angle.

#### The mesh stops being a constant

The mask used to be cut once in the `Mesh` constructor and never touched again, and `Solver` held a `const Mesh&` to say so. It does not any more. Every step the outline is transformed by the body's pose, rasterised again, flood-filled again, and handed to the multigrid.

The numbering had to be made to survive that. Bodies are numbered by the scan order of the flood fill, so as soon as one moves past another the numbers can swap, and `wallMotion=2:rot=90` would quietly start spinning a different object halfway through a run. Now each body remembers where it started, and after every relabel the blob nearest to where a body was told to be keeps that body's number. Every pair is scored by distance and claimed in order of distance rather than in object order, so the first body cannot take a blob that plainly belongs to the second. If two bodies touch and become one, the run says so once and names the numbers that changed hands.

#### Freshly uncovered cells

A cell the body has just left held the inside of a solid one step ago. There is no velocity in it to carry forward, and whatever is there is not a velocity—it is the mirrored value the no-slip stencil left behind. Left alone, the divergence of that one cell is enormous, the projection spreads it over the whole field in a single step, and the run looks like it exploded for no reason. What belongs there is the velocity of the surface that just swept past, because that is what the fluid touching it was moving at. Faces the body did not vacate itself fall back to the mean of their open neighbours, and the pressure and phase fraction of a freshly opened cell are filled the same way—the pressure because the multigrid reads it as its starting guess, the fraction because a volume would otherwise appear out of nowhere. The check is that it works: a disc driven across a closed box at 0.4 m/s holds a divergence of $`1.9\times10^{-6}`$, which is float noise.

#### The flux through a moving surface

A face with solid on one side is shut, and a shut face carries the wall's velocity in `uWall`. The predictor and corrector have always written `mask * value + uWall` on every face, so putting the body's own velocity there is at once the no-slip condition on a moving surface and the flux through it that the projection has to account for. There is no separate source term: the divergence of the cell next door picks it up because it is already in $`\mathbf{u}^{*}`$. `wallMotion` deliberately does not take that path, because there the surface slides and the body stays put, the face is shut at zero, and every run written before this produces the same bits.

#### Numbering follows the mask, not the command line

Bodies are numbered by the flood fill, which walks the grid in scan order—$`i`$ inside $`j`$ inside $`k`$. That is not the order `profiles=` lists them in, and it is not left to right either: the body whose first cell the scan reaches is found first, so two shapes side by side can come out either way round depending on which rasterised a cell lower, and in a volume depending on which rasterised a cell nearer the front, since $`k`$ is the outermost loop. The mesh prints the mapping before the run starts, and reading it is the whole job:

```
  Number of objects = 2 (these numbers are what wallMotion takes)
    object 1: 98 cells, centre (1.29996, 0.5) m, rim 0.114603 m
    object 2: 88 cells, centre (0.5, 0.5) m, rim 0.107246 m
```

Here object 1 is the one on the right, even though it is the second entry in `profiles=`. Write the line against those centres, not against the order typed. `MovingBodyTests` checks that the mask agrees with what each body says about itself, because a pose that has drifted away from the cells it is made of is the one failure a pose alone can never show.

#### Letting go of it

```
"bodyMotion=1:free=1,density=2700,pinX=1,pinY=1"
```

Give it a `mass`, or a `density` and let its own size do the arithmetic—the area it covers in a plane, where a mass is per metre of depth, and the volume it fills in a volume, where a mass is a mass. `inertia` left out is taken as $`m r^2/2`$, which is what a disc of that rim has; in a volume the labelling pass has already worked out the body's real inertia tensor about its own centroid from the cells it is made of, and `inertiaX` and `inertiaY` override the other two diagonal entries the way `inertia` overrides the $`z`$ one.

`pinX`, `pinY`, `pinZ`, `pinRot` and its `pinRotX`/`pinRotY` siblings each hold one degree of freedom still, so a cylinder free to spin but not to drift is `free=1,pinX=1,pinY=1,pinZ=1`, and a body confined to the plane it started in is `free=1,pinZ=1,pinRotX=1,pinRotY=1`.

The force is the pressure and the shear integrated over the surface, and the surface of a staircase body is exactly the set of faces the mirror pass already walks, so it is a sum over faces rather than a contour that has to be reconstructed. With gravity in the solve the pressure integral already carries the buoyancy and only the weight is left to add; under the reduced formulation $`p`$ holds no head at all and the whole submerged weight goes in by hand.

#### Why there are three couplings, and why the default is not the obvious one

Compute the force, move the body, recompute the flow, repeat. That is the obvious scheme and it is unstable, and not in a way a smaller step fixes.

A body accelerating through a fluid has to accelerate some of the fluid with it. That entrained fluid pushes back in proportion to the body's own acceleration—an added mass, comparable to the mass of fluid the body displaces. Evaluate that force one step late and there is a feedback loop whose gain is the ratio of added mass to body mass. Above about one it diverges, and halving $`\Delta t`$ does not reduce the gain at all: it is a property of the splitting, not of the discretisation.

```
bodyCoupling=weak      the obvious scheme, here to be compared against
bodyCoupling=added     the added mass on the left hand side (default)
bodyCoupling=strong    force and motion iterated until they agree
```

`added` is one line: divide by $`m + m_\text{added}`$ instead of by $`m`$. That is where the gain came from, so that is where it is removed, and it costs nothing. `strong` rewinds the flow and the bodies to the start of the step and redoes it with the velocity the last pass predicted, until the two agree—a fixed point of the whole step rather than of a linearisation of it. It costs `bodyIterations` pressure solves and is what a body lighter than the fluid actually needs.

The three are measured against each other on a disc twice as dense as the fluid, where the added mass is half the body mass:

```
weak -0.6536, added -0.5552, strong -0.5331 m/s
```

`strong` is the reference. `added` sits 4.1 % from it for the price of a division; `weak` is 22.6 % out, and that is at a density ratio of two. The test fails if `added` drifts past 5 % of `strong`, and it also fails if `weak` gets as close as `added` does, since a case where the cheap scheme happens to be right is a case that is not testing anything.

#### Letting go part way through, and taking it back

```
"bodyMotion=1:@0,vx=0.6,@0.15,free=1,density=1200"
"bodyMotion=1:@0,vx=0.6,@0.15,free=1,@0.9,free=0,vx=0,density=1200"
```

`free` is a keyframe setting like any other, so a body can be driven along a path and then released, and released and then taken back under control. The velocity carries across the switch either way, so nothing jumps: a body driven at 0.6 m/s and let go at 0.15 s starts its free flight at 0.6 m/s and then slows down, because from that moment nothing is pushing it.

```
released      driven at 0.600, let go at 0.15 s, down to 0.4887 m/s by 0.4 s
```

Coming back the other way is a step change in the boundary condition rather than a discontinuity in the state, the same as turning `wallMotion` on mid-run.

#### A body whose path you set never deviates from it

That is the whole meaning of the word, and it holds whatever the fluid does. `bodyForceReport=1` works the force out anyway and puts it in the step line:

```
    body 1 at (0.419, 0.5) m, v = (0.3, 0) m/s, fluid pushes (0.2347, 0) N/m, ignored
```

The velocity stays exactly what the timetable says. The force is there to be read, to be integrated into a drag coefficient, or to be looked at just before the body is released and the same force starts to matter. It is off by default because a body on rails does not need it and it costs a pass over the surface every step.

#### Bodies that bounce

```
bodyCollisions=1 bodyRestitution=0.6
```

Off, the default and what every run before this did, bodies pass straight through each other and through the domain walls. That is fine while nothing can meet anything, and it is the honest default because turning it on changes the answer.

On, contact is read straight off the mask. Each body is rasterised on its own before they are put together, which is the only moment the grid knows who claimed what: the flood fill that comes next merges anything touching into one blob, and that merge is exactly where the information a contact is made of gets lost. So contact is exact for any shape rather than a circle drawn round it. `bodyRestitution` is how much of the closing speed survives: 0 stops dead, 1 comes back at the speed it arrived. A body whose path is set is unmovable by construction, so a free body hitting one takes the whole impulse, which is what prescribed has meant all along.

```
collisions    off 0.3976 m/s, on -0.8686 m/s - the second one met something
```

#### Keyframes

```
"bodyMotion=1:@0,vx=0,@1,vx=0.5,@2,vx=0"
```

`@<t>` opens a keyframe at $`t`$ seconds and everything after it belongs to that keyframe. Times go forwards; between two of them the velocity is interpolated, before the first and after the last it is held.

Sampled at the start of each step this is a left Riemann sum and loses half a step off every ramp. It is sampled at the middle of the step instead, which integrates a straight line exactly, and a pair of keyframes is a straight line. A body ramped from 0 to 0.5 m/s over 0.2 s and then held moves 0.15001 m in 0.4 s, against 0.15 exactly.

A keyframe carries the new components too. `vz`, `omegaX` and `omegaY` are settings like any other, so they belong to the key they are written on and are interpolated between keys the same way `vx` always was:

```
"bodyMotion=1:@0,vx=0,vz=0,@1,vx=0.5,vz=0.2,omegaY=90,@2,vx=0,vz=0,omegaY=0"
```

A component left out of a key is not zero there—it is whatever the interpolation between the keys that do mention it says, which is the rule the plane keys already followed and the reason a 2D timetable means what it always meant when run in a volume.

#### How a segment is shaped

```
"bodyMotion=1:@0,vx=0,interp=bezier,@1,vx=0.5,@2,vx=0"
"bodyMotion=1:@0,vx=0,interp=elastic,ease=out,@1,vx=0.5"
```

`interp` belongs to the key it is written on and governs the segment that starts there, which is how a 3D package reads it too. The set is the same one:

```
constant     hold this value until the next key
linear       a straight line, and the default
bezier       a cubic with auto-clamped handles
sine quad cubic quart quint expo circ back bounce elastic
```

`ease=in|out|inout|auto` says which end of the segment the easing happens at. `auto` is `out` for the ordinary easings and `in` for `back`, `bounce` and `elastic`, the three that overshoot read better starting from the key.

Auto-clamped is the part worth spelling out. The tangent at a key is the slope through its two neighbours, except at a turning point, where it is zero. Without that clamp a curve that goes up and then flattens bulges past the value it was told to reach, and a body would travel faster than any number written:

```
interpolation constant 0.1979, linear 0.3000, bezier 0.3167, quad 0.3334,
              bounce 0.2622 m
```

all against a ramp whose peak, held for the whole run, would give 0.4. The test fails if any of them passes that.

#### Sources that ride

```
"sources=x=-0.14,y=0,r=0.06,rate=3,angle=180,body=1"
```

`body=<n>` puts the source in that body's own frame with the origin at its centre, so a thruster stays on its nozzle however far the body has travelled or turned. The jet is turned into the domain frame every step, and the reaction—$`\rho Q \mathbf{v}`$, the momentum leaving per second—goes onto the body.

In a volume that turn is the body's orientation matrix rather than one angle, so a thruster on a tumbling body stays bolted to the same patch of hull through the tumble. The source itself gained the two settings it needed to be placed and aimed in three dimensions: `z=` is where it sits in depth, and `elev=` is how far its jet is tilted out of the xy plane, in degrees, next to the `angle=` that aims it inside the plane.

```
"sources=x=-0.14,y=0,z=0,r=0.06,rate=3,angle=180,elev=20,body=1"
```

Both default to what a plane run means—`z=` to the middle of the domain, `elev=0` to a jet that stays in the plane—so every source line written before this does the same thing it did.

A prescribed body feels that force too. It is computed and reported and its trajectory ignores it, which is what prescribed means: the path was given, so that is where it goes, and the arithmetic is there for whatever reads it. Under `free=1` the same force is what drives it.

A source that lands entirely inside its own body covers no fluid cell and emits nothing, so it pushes nothing either. That is one line and it is the difference between a rocket and a reactionless drive.

#### Continuing one

A continuation normally takes the mask straight out of the frame, which is exact and needs no model at all. A run whose bodies travel cannot: that mask is a rasterised copy of wherever they had got to, and moving them on from it means cutting the outline again. So that one case rebuilds the geometry from the model and puts the bodies back at the pose the frame carries. Split a run in half and the halves end at the same pose and the same mask, to the bit. That pose used to be a fixed run of seven numbers per body. It is a key/value record now, because a quaternion, a third position and three more velocity components do not fit in seven numbers and because the next thing a body grows will not fit in whatever number replaces it. `bodyState` carries `z`, the quaternion and the extra velocity components alongside everything it carried before, and the reader still accepts the old seven-number form.

#### What it is checked against

`MovingBodyTests` runs six cases:

```
prescribed    moved 0.200000 m against 0.200000 exact, div 1.907e-06
keyframes     moved 0.15001 m against 0.15000 from the ramp it was given
numbering     closing at 0.12 and -0.12 m, and the mask agrees
coupling      weak -0.6539, added -0.5551, strong -0.5328 m/s
neutral       0.0017 m/s after 0.3 s against 2.943 falling free (0.06%)
thrust        jet on the body 0.5148 m/s, the same jet bolted down 0.0539
carried       let go in a 1 m/s flow, reached 0.6637 m/s downstream
released      driven at 0.600, let go at 0.15 s, down to 0.4887 by 0.4 s
collisions    off 0.3976 m/s, on -0.8686 m/s
```

`carried` earns its place least obviously and caught the most. Every other force case here is vertical, and the vertical faces and the horizontal ones take the outward normal from opposite sides, so a sign error in the horizontal force survives a falling test, a buoyancy test and a spurious-current test untouched. It showed up as a body let go in a flow accelerating away from the flow instead of being carried by it, and as a body released mid-run speeding up with nothing pushing it. `thrust` is measured against the same jet bolted to the domain rather than against an estimate, because the difference between the two runs is exactly the term the feature adds and nothing else.

`neutral` looks like nothing and is not. A body weighing exactly what it displaces, under gravity in the solve, has to have the pressure integral over its surface cancel its own weight to five significant figures, and it does, to 0.06 % of what free fall would have given it. A sign error anywhere in the surface integral or the buoyancy shows up there as a body that takes off.

### Sources and vortices

```
sources="x=0.5,y=0.2,r=0.05,rate=2,angle=90,phase=1"
```

A disc that pushes fluid out of itself, for the cases where the flow does not come in through a side. `rate` is the speed it leaves at, `angle` is where it is aimed, `phase` which fluid comes out, `z=` places it in depth and `elev=` tilts the jet out of the plane. What a source adds has to leave somewhere, so a case with one and no outlet is refused before the run starts.

```
"vortices=x=0.35,y=0.5,z=0,radius=0.0625,strength=40,axis=z"
```

A vortex written into the initial field instead of waited for, several separated by semicolons.

| | |
|---|---|
| `x` `y` `z` | where the axis of the tube passes through, in metres |
| `radius` | the distance from that axis at which the swirl is fastest, in metres |
| `strength` | that fastest swirl speed, in m/s; positive turns anticlockwise looking down the axis |
| `axis` | `x`, `y` or `z`—which way the tube runs, default `z` |

`radius` and `strength` mean what they say: the swirl peaks at exactly `radius` from the axis, at exactly `strength`. Keep `radius` to at least eight cells or the scheme smears the vortex away before it has gone anywhere.

A compressible run gets the isentropic vortex, which is an exact steady solution of the Euler equations: left alone in a uniform stream it is carried along without changing shape. That is the point of it—how much survives crossing the box is a direct measurement of the scheme's own dissipation, against an answer that is known rather than guessed at. `CompressibleTests` refuses a vortex that has lost half its swirl or that has somehow gained any, and one that has drifted off where the stream should have carried it. The line it prints is 40.3 m/s of the 40 it started with after thirty-nine cells of travel, centre within 0.3 cells.

An incompressible run gets the same velocity profile, which is divergence free as it stands and so needs no projection to start from. The core of a compressible vortex is colder and thinner than the air around it, and there is a limit to how fast it can swirl before the middle would have to have no temperature left at all; past that the strength is reduced to the ceiling and the run says so.

### Convection and time integration

`convection=upwind` with `timeScheme=euler` is what this solver has always done and stays the default, so nothing about an existing run changes. `muscl` reads one cell further in each direction and blends the upwind difference towards the central one by however much the limiter allows: second order where the field is smooth, pulled back to upwind where it is not rather than allowed to overshoot. `central` does no limiting at all and is the least dissipative and the least forgiving.

Second order in space with one stage in time is only conditionally stable, and not by the CFL number anybody has in mind when setting it, so anything other than `upwind` wants `timeScheme=rk2` or `rk3` under it; the solver says so rather than letting it blow up on step one. Each Runge–Kutta stage is a whole projection, so `rk2` costs twice a step and `rk3` three times; in exchange the result is a convex combination of divergence-free fields, which is what keeps it divergence free.

Measured on the same case by how much vorticity is still there at the end, which is what `ConvectionTests` asserts:

| Scheme | Peak vorticity |
|---|---|
| `upwind` + `euler` | 1.20 |
| `muscl` `minmod` + `rk2` | 1.45 |
| `muscl` `vanLeer` + `rk2` | 1.75 |
| `central` + `rk3` | 2.01 |

### Extra fields

A frame carries pressure, the solid mask and velocity, and nothing else unless asked. `extraFields` adds any of `vorticity`, `divergence`, `speed`, `objectId`, `density`, `source`, `curvature`, `nuT`, `wallDistance` and `strain`, and in the compressible regime `temperature`, `mach`, `speedOfSound`, `entropy`, `pFluct`, `SPL` and `pitch` as well.

They cost four bytes a cell each and are written for ParaView and the UI to read; nothing in the solver reads them back, and a frame carrying them still continues exactly like one that does not.

One of them changes shape with `nz`. `vorticity` is a scalar in a plane—there is only one component a plane can hold—and a vector in a volume, written as three floats and glyphed by ParaView like any other vector, which is one reason the frame carries a format version. `divergence` and `speed` gained their $`z`$ term and stay one float.

Two fields are not on that list because they are not optional. The phase fraction goes into every frame of a two-fluid run, and `k` and `omega` go into every frame of a `kOmegaSST` run, whether or not anybody asked: the frame is also the restart file, and a two-equation model that comes back with the inlet values in it has thrown away everything the run spent its time building.

## Input and output

### What a frame is made of

About 19 bytes a cell, and nothing in it is stored twice.

| Array | Bytes per cell | |
|---|---|---|
| `pressure`, float, Pa | 4 | what ParaView colours |
| `velocity`, 3×float | 12 | what ParaView glyphs; the third component is real |
| `solid`, `unsigned_char` | 1 | the mask holds 0 or 1, and `bit` is not a type ParaView reads reliably |
| `facePack` | ~2.2 | the staggered face velocities: `u`, `v` and, in a volume, `w` |
| `configText` | ~0.1 | the run's own settings |

The `facePack` figure is measured on a plane. A volume carries a third face array through the same predictor and the same varint, and the block stays lossless to the bit either way; what it comes to per cell for a given volume is a property of that flow, and there is no measured number here to quote.

A compressible frame carries density, velocity and pressure as well, and it used to carry the five conserved variables on top of them, which are those same three rearranged. Twenty of the forty-one bytes a cell were the second copy of the first twenty-one. They are not written any more: the restart rebuilds them from what is there, exactly, and `RestartTests` checks that a run cut in half and continued still reproduces the run that was never cut. That is where `frameState` comes in. `slim`, the default, drops only what can be put back exactly—half a compressible frame, nothing of an incompressible one—so the guarantee is unchanged and the file is smaller. `minimal` also drops the packed face velocities, which is a sixth off an incompressible frame and makes a continuation close rather than exact, because the faces then have to be rebuilt from the cell averages and projected. `full` writes everything down, for when the frame should be the whole truth on disk rather than a recipe for it.

There is no pressure array for the restart to read: `SCALARS pressure` is the same field multiplied by `ro`, bit for bit, so the reader divides `ro` back out, taking the density from the frame's own configuration text rather than from the run being started, in case that changed.

The face velocities cannot be dropped the same way. The cell velocity is an average and averages do not invert. But they are nearly determined by it: along a row, $`u_\text{cell}[i] = (u[i] + u[i+1])/2`$ gives $`u[i+1] = 2u_\text{cell}[i] - u[i]`$, and marching that from the inlet face reproduces the whole row to about $`3\times10^{-6}`$ m/s on a grid 256 wide. Close, and not close enough—the error accumulates along the march and lands as a divergence blip of the same order as the solver's own convergence.

So the frame stores the march's mistake rather than the answer. For each face: predict it, subtract the prediction's bit pattern from the true one, write the difference as a zigzag varint. An exact prediction costs one zero byte, one ulp out either way costs one byte, a real miss costs five. About one face in eight is predicted exactly, the block comes out at 2.2 bytes a cell against the 8.1 the raw arrays need, and it is lossless—the reader adds each delta back before predicting the next face from the corrected value, so nothing accumulates and there is no drift to bound.

Three things make it safe to rely on. The prediction is `2.0*cell - previous` in double and nothing else: in float it would overflow above 1.7e38 unless the compiler contracted it into an FMA, and whether it does depends on `-mfma`; doubling a float is exact in double whatever the compiler does, and the single conversion back rounds once. Writer and reader call the same inline function. The two lines the march starts from, `u` at $`i = 0`$ and `v` at $`j = 0`$, are written out in full rather than derived, one column and one row, a fraction of a percent, so the reader never has to reproduce how the inlet or the bottom wall were set on the run that wrote the frame. And a 32-bit FNV-1a over the faces goes in the block header: on a mismatch, a truncated file or a bad byte, the reader says so and falls back to rebuilding the faces from the cell averages with one projection. It cannot silently restart from something subtly wrong.

Frames carry a `formatVersion`, currently 3. A build reads every frame at or below its own version: version 1 spelled `uFace`, `vFace` and `pRaw` out as plain float arrays and had `solid` as `int32`; version 2 introduced the packed face block; version 3 is the volume—three `DIMENSIONS` tokens that can each exceed 1, a real `dz`, `w` faces inside the packed block, and `bodyState` as a key/value record rather than a fixed run of seven numbers.

Every one of them still loads. A version 1 or 2 frame comes back as a volume one cell deep with $`w`$ zero, which is what those frames always were; a version-2 packed block still unpacks; the old seven-number `bodyState` is still read. That is the whole point of having spent a version number on this. The reverse does not hold, and did not before: a version 1 reader takes four bytes a cell for `solid`, desynchronises inside the file, and cannot be rescued after the fact, because the configuration text carrying the version sits at the end of the frame. The version is there so a reader can name the problem instead of reporting whatever binary garbage it lands on.

A frame is written as `DIMENSIONS nx+1 ny+1 nz+1` with a real `SPACING dz` and `CELL_DATA nx*ny*nz`, and `VECTORS velocity` whose third component is an actual $`w`$ rather than a column of zeroes kept for ParaView's benefit. A plane writes `nz+1 == 2`, the same file it always wrote: one cell deep, third component zero.

`saveVTK` byte-swaps values into a 16 KB stack buffer and writes binary legacy VTK straight out: no temporary arrays, no per-cell copies. Pressure is stored internally as kinematic pressure and multiplied by `ro` on the way out to give pascals.

One cell class gets special treatment on the way out. Solid cells have a zero diagonal and never take part in the solve, so their pressure sits at a permanent zero. Without gravity that zero is somewhere in the middle of the fluid range and nobody notices; with it the fluid is offset by the hydrostatic head and the body would punch a visible hole straight through the pressure map, so solid cells are written with the hydrostatic value they would have had. Nothing reads them back; this is what ParaView sees.

The velocity of those cells gets the same treatment for the same reason. A cell-centre value is the average of its two faces, and inside a body those faces hold the mirrored value the no-slip condition needs—an artefact of the stencil, not a speed anything moves at—while on the rim one of them is normal to the wall and held shut. Either way the average is not a velocity. Solid cells are written with the surface velocity they actually impose: zero for a body that does not move, and for one that does, the thing that makes a spinning body look like a spinning body and a sliding one like a belt. Output only, never read back.

### Continuing a run

Every frame is also a checkpoint. That is less obvious than it sounds, because what a frame shows and what the solver needs are not the same thing.

**Why the visible arrays are not enough.** The solver lives on a staggered grid: $`u`$ on $`(n_x+1)n_y n_z`$ faces, $`v`$ on $`n_x(n_y+1)n_z`$, $`w`$ on $`n_x n_y(n_z+1)`$. A VTK frame is cell centred, so what gets written is the average of the two faces around each cell. Averaging throws away exactly one degree of freedom per row, per column and per column of depth, and no amount of cleverness gets it back. Reading a frame and interpolating back onto the faces gives a field that looks right and is not divergence free, which the projection then has to repair with a visible kick.

So every frame carries a `FIELD RestartData` block at the very end, after the arrays ParaView cares about:

```text
FIELD RestartData 2
configText 1 <n> char           the whole configuration as key=value lines,
                                plus restartTime, restartStep and restartDt
facePack   1 <n> unsigned_char  the raw face velocities, stored as the
                                difference from what the cell averages
                                predict
```

A frame without face velocities, one written before the `RestartData` block existed or whose packed block fails its checksum, has them rebuilt from the cell averages and the state projected once. The reconstruction is masked before that projection: interpolation fills *every* face, the ones held shut against a wall included, and a projection of a field that flows through walls is not a projection of anything. Masking first is what the predictor does on every ordinary step.

Pointing `restartFile` at a folder takes the newest frame in it, by file timestamp, with the step in the file name breaking ties—a run short enough to write its whole output inside one second gives every frame the same timestamp.

`FIELD` is the only legacy VTK block that lets each array declare its own tuple count, which is the whole reason it is used: $`(n_x+1)n_y n_z`$ does not fit in a `CELL_DATA` section of $`n_x n_y n_z`$. The pressure the restart needs is not in here at all: the `SCALARS pressure` array ParaView reads is the same field times `ro`, so the reader divides it back out rather than the frame carrying it twice. What is left costs about 12 % more file size, and it is the difference between a frame to look at and a frame to resume.

The configuration is serialised in the same `key=value` form the command line already speaks, so reading it back is `setParam()` on each line, and unknown keys are skipped instead of rejected: old frames stay loadable and new frames do not break old builds.

**The two things that make it exact.** Restoring $`u`$, $`v`$, $`p`$ and the clock is not quite enough, and both leftovers are easy to miss.

The time step in flight. $`\Delta t`$ is only recomputed every `dtUpdateInterval` steps. A continuation that recomputed it immediately would shift that cadence by a fraction of a step and drift away from the original trajectory, so the frame stores the $`\Delta t`$ that was live when it was written and the solver takes it back.

The nested iteration. The first pressure solve of a run does one full multigrid pass to build a field out of nothing. A continuation is not starting from nothing; it has the converged pressure of the step it stopped at, which is a better guess than that pass produces, so the pass is skipped. Leave it in and the field gets nudged, and the two trajectories separate within a few steps.

With both pinned, continuing from frame $`k`$ and running on gives byte-for-byte the same frames as the uninterrupted run would have.

**Frames written before all this existed** still load. The face velocities get rebuilt from the cell averages, the state is projected once before the first step, and it says so loudly. It is a restart, not *the* restart: use it to rescue an old run, not to claim continuity.

**The mask comes from the frame**, not from the model. `Mesh` takes an optional preset mask and skips loading, slicing and rasterising entirely when it gets one. The STL does not have to still exist, and no rasteriser change can move a boundary in the middle of a run.

A run is continued with `restart=1 restartFile=...`, and anything after `restartFile` overrides what the frame remembers:

```powershell
.\install\bin\cfd_app.exe restart=1 restartFile=output totalTime=30 saveInterval=5
```

Frames are named after the file they were started from and carry their own step number, so the name says both where the run came from and how far it got. Continuing from step 200 with `saveInterval = 100`:

```text
output/solution_200.vtk          <- what you continued from
output/solution_200_300.vtk      <- step 300
output/solution_200_400.vtk
output/solution_200_522.vtk      <- final step
```

Nothing is ever overwritten and it stays obvious which run produced what. Continue from `solution_200_400.vtk` and the next series is `solution_200_400_450.vtk` and so on. A fresh run is unchanged: `solution_<step>.vtk`.

What can and cannot change:

| Parameter | On a continuation |
|---|---|
| `nx`, `ny`, `nz`, `Lx`, `Ly`, `Lz` | fixed by the frame, changing them is refused |
| geometry (`geometryFile`, slice angles, `invertSection`) | ignored—the mask comes out of the frame, the model file is not needed |
| `totalTime` | must be larger than the time already reached |
| `saveInterval`, `outputDir`, `CFL`, `dtSafety`, `dtUpdateInterval`, `omega`, `smootherOmega`, `mgIterations`, `mgTolerance`, `mgMinCoarseSize`, `useCuda` | free |
| `U0`, `nu` | allowed, but it is a discontinuity in the physics, not a continuation of the same problem |
| `ro` | free—it only scales the pressure on the way out to Pa |
| `gravityEnabled`, `gravityAccel`, `gravityAngle`, `gravityTilt` | free—changing them shifts the hydrostatic part and leaves the velocity where it was |
| `bodyMotion` | free, and the one key that changes how the frame is read: a run whose bodies travel rebuilds the geometry from the model at the pose the frame carries |
| `wallMotion` | free—the mask comes out of the frame, so the object numbers still mean the same bodies |

Continuing from the last frame of a run and letting it go further produces bit-identical results to never having stopped at all.

Frames written before gravity existed simply do not carry its three keys, and the reader skips keys it does not know, so they load with gravity off. Frames written now stay readable by builds that predate it, for the same reason.

A volume continues like a plane does, to a looser number. A volume stopped halfway and continued lands within `5e-4` of one that never stopped. That is the honest figure for a volume: the plane number is measured on a single-phase run where nothing but the clock and the in-flight $`\Delta t`$ have to be restored, and `5e-4` is what the whole machinery—$`w`$ faces, the body records, the phase volume—comes to when it is all put back at once. Frames written before the third dimension existed do not carry `nz` or `Lz`, so they load as a volume one cell deep with $`w`$ zero, which is precisely what they always were.

### Visualisation

A separate desktop application, built from its own branch. It configures a run, launches the solver as a child process and renders the frames the solver writes. `cfd_app` writes VTK frames and nothing else; SFML is not linked into it.

Display modes:

- pressure
- velocity magnitude
- velocity vectors
- solid mask
- slice planes on any axis, a translucent cloud of the whole volume, isosurfaces, Q-criterion vortices with their core lines, and three-dimensional streamlines with animated tracers. The cloud, the isosurface and the vortices can be on together, and everything on screen takes the same colour field.

Interactive controls: pause, resume, simulation speed, camera orbit/pan/zoom laid out the way Blender lays them out, zoom, time navigation, rendering-mode switching, and `V` to swap between the 3D viewport and the 2D view, which is a slice through the volume rather than a different picture.

The viewport also draws the domain box and the cell grid, the body's surface solid or in wireframe, and responds to a click: a body picks it in the BODIES group, a domain face focuses that face's boundary row. A configuration can be saved and loaded from the UI in the form the solver's command line accepts verbatim, including one recovered straight out of a `.vtk` frame.

## Validation summary

| Suite | What it checks | Result |
|---|---|---|
| `PoissonTests` | a manufactured solution to second order, face weights that scale the operator, a closed box up to a constant, an 816:1 density jump | converges to $`10^{-6}`$ residual in 27 CG preconditioned V-cycles |
| `ChannelTests` | the developed profile against the exact parabola, and again with free-slip walls | pass |
| `CavityTests` | the lid-driven cavity at Re 100 against Ghia, 17 points down the vertical centreline and 17 across the horizontal | worst interior miss $`u`$ 0.0065, $`v`$ 0.0153; steady at $`t = 17.85`$ s in 3250 steps |
| `InletTests` | band position, equal flow rate for parabolic and flat, inflow against outflow | pass, mass error zero to five decimals |
| `MultiphaseTests` | stirred drop, still layer, dam break | volume drift 0.105 % and 0.226 %; spurious current 1.26 % of free fall; front speed 99 % of $`\sqrt{2gh}`$ |
| `SurfaceTensionTests` | Laplace jump, spurious current, rounding of a square | 0.18 % off $`\sigma/R`$; spurious $`10^{-4}`$ of the capillary speed; 7.5 % rounding |
| `MovingBodyTests` | travel, keyframes, numbering, coupling, neutral buoyancy, thrust, carried, released, collisions | divergence $`1.9\times10^{-6}`$; coupling `added` 4.1 % from `strong`; neutral 0.06 % of free fall |
| `ConservationTests` | divergence after projection, inflow against outflow, hydrostatics | pass |
| `ConvectionTests` | peak vorticity retained by each scheme | 1.20 / 1.45 / 1.75 / 2.01 in the order of the table above |
| `RestartTests` | a run cut in half and continued | bit-identical in a plane, $`5\times10^{-4}`$ in a volume |
| `TurbulenceTests` | wall distance, damping, positivity, restart, backward-facing step | $`\omega`$ wall value to 0.2 %; $`\nu_t/\nu`$ reaches 43; reattachment 8.6 step heights at Re 6900 |
| `CompressibleTests` | Sod, oblique shock, two gases, acoustics, a driven body, a `.wav`, a stretched grid, refinement, an isentropic vortex | Sod worst 7.5 % in density at the contact; shock 2.648 against 2.468; helium 2.935 against 2.935; vortex 40.3 of 40 m/s after 39 cells |
| `VolumeTests` | the plane still being the plane, the cube cavity, gravity down each axis, a closed box's mass, a volumetric restart, turbulence in a volume, walls about every axis, a 1D shock tube in a volume, refinement in depth | $`7\times10^{-7}`$ one-dimensionality, $`1.8\times10^{-5}`$ transverse momentum, $`3.9\times10^{-5}`$ against the plane profile, $`5\times10^{-4}`$ volumetric restart, 0.0001 % axis-independence of the drop |
| `BackendAgreementTests` | AVX2 on against off, many threads against one | velocity identical, pressure to $`6\times10^{-6}`$ |

The golden master is 88 frames across ten configurations, single-phase, compared against the frames version 0.2 wrote: relative difference exactly `0.000e+00`.

## Performance

The solver is built to remain numerically faithful while reducing computational overhead through algorithmic and implementation-level work: reduced arithmetic cost, improved cache locality, reduced indexing overhead, optimised memory access patterns, an accelerated pressure solver, optimised boundary-condition processing.

| Benchmark case | Grid or geometry | Architecture | Metric |
|---|---|---|---|
| Voxelisation | 128³ against 50 000 triangles | CPU, OpenMP | about 5 ms per step, on-the-fly mask regeneration |
| HPC throughput | 512 × 256 cells | 2 × 2.1 GHz Xeon cores | about 150 ns per cell-step, roughly 105 cycles per Riemann problem |
| Bit-identical continuity | $`n_z = 1`$ plane verification | AVX2 against scalar | `0.000e+00` relative error against the baseline |
| Conservation rigour | rigid-body free tumbling | 6-DoF quaternion integrator | torque-free $`\lvert \mathbf{L} \rvert`$ conserved to $`3.6\times10^{-5}`$ over 20 000 steps, kinetic energy to $`8.2\times10^{-5}`$ |
| Poisson convergence | 816:1 density jump matrix | Krylov CG around a V-cycle | $`10^{-6}`$ residual in 27 iterations |

The multigrid is where the algorithm pays. A V-cycle over a volume costs $`8/7`$ of a fine-grid sweep against the $`4/3`$ a plane pays, and at `nz = 1` the solve is the old solve: the same level count, the same cycle count, the 2D field back bit for bit. A plane pays nothing for the volume code being there. What a volume costs is `nz` times the cells of the plane it is made of, and the pressure solve is about 90 % of an incompressible step, so `nz=64` is not a setting, it is a decision to do sixty-four times as much work per step. Nothing in the port changed that and nothing could.

0.7 added a cost that had never existed: the mask is cut again every step instead of once. Best of five interleaved runs, same case, AVX2 and OpenMP on:

| | 192×96, disc, 0.4 s |
|---|---|
| geometry cut once | 0.869 s |
| geometry cut every step | 1.037 s |
| what moving it costs | 19.3 % |

That is after the rasteriser was rewritten for it, and the rewrite is most of the difference. Under callgrind the same case went from 150.6 M executed instructions to 126.2 M, a sixth of the whole run. `std::hypot` was a fifth of the moving path: `distanceToSegment` called it once per cell per segment and it is a libm call that goes to real trouble not to overflow, while the comparison it feeds only wants to know which side of the radius the point is on, and squares answer that; cells within a part in $`10^{12}`$ of the radius still go through it, so the mask cannot move, and hypot went from 9.4 % of the run to not appearing. A segment is only tested against the rows it reaches—each contour is clipped to its own bounding box and each row first collects the segments whose $`y`$-range covers it. The transfer tables stopped being rebuilt, because which two coarse cells a fine cell interpolates from is a function of the level's shape and only the weights read the mask. And the CUDA backend stopped reallocating: `setGeometry` on the device freed and re-malloc'd the whole hierarchy and wiped the pressure field, which is fine once at setup and is tens of `cudaMalloc` pairs per step for a body that moves; it now has a keep-the-solution path.

0.6 went back over everything the previous three branches added. Best of three runs, same machine, AVX2 and OpenMP on:

| case | 0.5 | 0.6 | |
|---|---|---|---|
| single phase, 256×128, muscl + rk2 | 1.832 s | 1.614 s | 12 % |
| dam break, two fluids, 128×96 | 1.673 s | 1.474 s | 12 % |
| lid-driven cavity, 128×128 | 4.113 s | 3.443 s | 16 % |
| the same single-phase run writing 3 extra fields every 2 steps | 1.339 s | 1.178 s | 12 % |

Where it came from: the transfer operators stopped recomputing their own stencils per cell per level per cycle, which alone is most of the 43 % of executed instructions the multigrid lost; the reciprocal is taken once per cell instead of four times per face; `maxDivergence` and the null-space removal are vectorised, with the divergence sum kept scalar and in order so the answer does not move; `saveVTK` byte-swaps a whole field at a time with a shuffle rather than a word at a time through a branch; OpenMP reaches the coefficient rebuild and the face coarsening, which moved from setup to the inner loop the moment density stopped being one number.

Twice during that pass the golden master moved, and both times the change was reverted rather than the master updated: `* invNorm` for `/ norm` is not the same float, and a fast path that skips a loop when nothing in it is solid does not sum in the same order.

For the compressible core the numbers are in [What it costs](#what-it-costs) above: 5.8 ms per step at 256×128 on two cores, 150 ns per cell-step at scale, 105 cycles per Riemann problem, OpenMP at 1.80× on two cores, and AVX2 measuring nothing because the divisions and square roots are per face and one at a time.

What this document does not have is a wall-clock number for a volume pressure solve, and it will not invent one. The measurements that exist for the three-dimensional port are correctness measurements—bit-for-bit agreement at `nz = 1`, second order on a manufactured 3D solution, the conservation and isotropy figures quoted throughout—plus the 5 ms voxelisation. The timing tables here are plane runs on a named machine, and quoting them as if they said something about a volume would be worse than having nothing. Run a case at `nz=8` before running it at `nz=128`; the step count and the seconds per step the solver prints are the only honest estimate there is.

## Future work

Four groups, and three of them are a different solver rather than another feature of this one. That is the honest shape of it: a fluid on a fixed grid is one problem, and the things below are not that problem.

**Deformation and heat, on finite elements.** A second solver, because a body that deforms is not a fixed grid, and finite differences are the wrong tool for something whose shape is one of the unknowns. Two scales.

*Micro*, on a composite's own structure—the fibres and the matrix as they actually sit: thermophysical properties, electromagnetic properties, elastic, elastic-plastic, strength and viscoelastic properties of the material itself, worked out from what it is made of rather than measured and typed in.

*Macro*, on the part: quasi-static elasticity, thermoelasticity at high temperature, modal analysis, dynamic elasticity, dynamic viscoelasticity, stability, quasi-static plasticity, quasi-static creep, shells quasi-static and dynamic and their modal analysis, heat conduction, internal heat and mass transfer, and heat conduction in shells.

Plus corrosion and cracking—where the material goes and where it opens. Plus a region of pressure travelling across a body: animated, and then the same travel modelled rather than drawn, so the load moves and the body answers.

**Electrodynamics, on finite differences.** The time-domain solve, and with it static charge and triboelectricity.

**Plasma, by finite volumes.** The finite-volume method, or the three solvers above joined together, which is what plasma mechanics actually is.

**Fabrics.** The fabric itself, reconstructed from a photograph of it. Impregnation of the fabric with a binder, which is how a composite is really made. Soaking up and wringing out: how much it holds, how fast, and what comes back out. Then forming the preform, curing it, and the technological stresses and the distortion the cure leaves behind.

And two lines that were already on the list and have not changed their minds: integrate the solvers above into a single multiphysics package rather than a set of separate programs, and, once that package exists, a distribution point where all of it can be obtained together.

## References

1. E. F. Toro, *Riemann Solvers and Numerical Methods for Fluid Dynamics*, 3rd ed., Springer, 2009; E. F. Toro, M. Spruce, W. Speares, *Restoration of the contact surface in the HLL-Riemann solver*, Shock Waves 4 (1994)—the HLLC flux, the wall reflection and the shock tube.
2. J. Blazek, *Computational Fluid Dynamics: Principles and Applications*, 3rd ed., Butterworth-Heinemann, 2015—finite volumes, least squares, far field; S. Yoon, A. Jameson, AIAA J. 26 (1988)—LU-SGS; V. Venkatakrishnan, J. Comput. Phys. 118 (1995)—the limiter.
3. A. J. Chorin, *Numerical solution of the Navier–Stokes equations*, Math. Comp. 22 (1968)—the projection method.
4. U. Ghia, K. N. Ghia, C. T. Shin, *High-Re solutions for incompressible flow using the Navier–Stokes equations and a multigrid method*, J. Comput. Phys. 48 (1982)—the lid-driven cavity tables.
5. F. R. Menter, *Ten years of industrial experience with the SST turbulence model*, Turbulence, Heat and Mass Transfer 4 (2003)—the $`k`$-$`\omega`$ SST closure.
6. J. Smagorinsky, *General circulation experiments with the primitive equations*, Mon. Weather Rev. 91 (1963); E. R. van Driest, J. Aeronaut. Sci. 23 (1956)—the subgrid model and its wall damping.
7. M. Sussman, P. Smereka, S. Osher, *A level set approach for computing solutions to incompressible two-phase flow*, J. Comput. Phys. 114 (1994); O. Ubbink, R. I. Issa, *A method for capturing sharp fluid interfaces on arbitrary meshes*, J. Comput. Phys. 153 (1999)—the compressive schemes behind `hric` and `cicsam`.
8. J. U. Brackbill, D. B. Kothe, C. Zemach, *A continuum method for modeling surface tension*, J. Comput. Phys. 100 (1992)—the continuum-surface-force formulation; M. M. Francois et al., J. Comput. Phys. 213 (2006)—the height-function curvature.
9. M. J. Berger, J. Oliger, *Adaptive mesh refinement for hyperbolic partial differential equations*, J. Comput. Phys. 53 (1984); M. J. Berger, I. Rigoutsos, *An algorithm for point clustering and grid generation*, IEEE Trans. Syst. Man Cybern. 21 (1991)—the refinement hierarchy and its clustering.
10. M. J. Berger, P. Colella, *Local adaptive mesh refinement for shock hydrodynamics*, J. Comput. Phys. 82 (1989)—the flux-correction scheme that was tried and is not here.
11. M. J. Aftosmis, M. J. Berger, J. E. Melton, *Robust and efficient Cartesian mesh generation for component-based geometry*, AIAA J. 36 (1998)—Cartesian cut-cell grids and their immersed boundaries.
12. C. W. Hirt, B. D. Nichols, *Volume of fluid (VOF) method for the dynamics of free boundaries*, J. Comput. Phys. 39 (1981)—the volume-fraction formulation.
13. Y. Saad, *Iterative Methods for Sparse Linear Systems*, 2nd ed., SIAM, 2003—the Krylov acceleration around the V-cycle.
14. E. Hairer, S. P. Nørsett, G. Wanner, *Solving Ordinary Differential Equations I*, 2nd ed., Springer, 1993—the SSP Runge–Kutta stages.
15. B. van Leer, *Towards the ultimate conservative difference scheme V*, J. Comput. Phys. 32 (1979)—the MUSCL reconstruction and the limiters.
16. J. D. Anderson, *Fundamentals of Aerodynamics*, 6th ed., McGraw-Hill, 2017—the moving-wall and piston relations used in the compressible immersed boundary.
17. R. Armaly, F. Durst, J. C. F. Pereira, B. Schönung, *Experimental and theoretical investigation of backward-facing step flow*, J. Fluid Mech. 127 (1983)—the reattachment lengths the turbulence model is compared against.
18. G. Goertzel, *An algorithm for the evaluation of finite trigonometric series*, Amer. Math. Monthly 65 (1958)—the microphone spectral estimate.

## License

See [LICENSE](LICENSE).
