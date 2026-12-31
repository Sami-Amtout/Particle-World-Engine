# Particle World Engine

A Java grid-based particle simulation built with object-oriented design and discrete movement rules. The project models gravity-like falling, fluid flow, density-based particle displacement, and acid dissolution within a bounded 2D world.

## Project highlights

- Implemented discrete-time falling with velocity and acceleration, checking every intermediate grid cell and resetting velocity when movement ends at the floor or an obstruction.
- Built density-based displacement and local-neighbor flow rules, including horizontal movement for fluids.
- Used an inheritance hierarchy to share behavior while modeling distinct material properties.
- Wrote **56 unit test methods across 6 test classes**, using the course testing framework and AssertJ.

## Architecture

```text
ParticleBase (course framework)
└── Particle                     shared state, gravity, swaps, flow
    ├── Sand                     granular material
    ├── Steel                    stationary material
    └── Fluid                    adds horizontal movement
        ├── Water                fluid
        └── Acid                 fluid + dissolution
```

`ParticleWorld` extends the course-provided world framework; `Application` is the Greenfoot application launcher.

| Material | Model density | Dissolvable | Movement |
| --- | ---: | --- | --- |
| Sand | 2.5 | Yes | Downward / diagonal |
| Steel | 7.87 | Yes | Stationary under its own updates |
| Water | 1.0 | No | Downward / diagonal / horizontal |
| Acid | 1.0 | No | Fluid movement and dissolution |

## Simulation rules

1. **Falling:** When the cell below is free, velocity increases by the acceleration (1.0). The integer part of velocity determines the attempted number of cells moved, one cell at a time. Velocity resets to zero if the particle encounters a barrier or lands.
2. **Displacement:** A particle may move to an empty in-bounds target cell. If occupied by a lower-density particle, the two exchange positions. Out-of-bounds and equal- or higher-density targets are rejected.
3. **Flow:** Particles try down, down-left, and down-right in that order. Fluids additionally try left and right if all downward moves fail.
4. **Dissolution:** Acid checks its four orthogonal neighbors. On contact with a dissolvable particle, both lose one unit of strength. Particles start with strength 100 and are removed at zero. Acid stops its update if it is removed.

## Validation

The test suite uses small worlds so movement, collisions, boundaries, and state transitions can be checked directly.

| Test class | Test methods | Main focus |
| --- | ---: | --- |
| [ParticleTest](ParticleTest.java) | 30 | Falling, velocity resets, grid bounds, swaps, flow |
| [FluidTest](FluidTest.java) | 5 | Downward and horizontal flow; blocked movement |
| [AcidTest](AcidTest.java) | 13 | Dissolution, out-of-bounds checks, removal, acid updates |
| [SandTest](SandTest.java) | 3 | Material initialization, falling, obstruction |
| [SteelTest](SteelTest.java) | 3 | Material initialization and stationary behavior |
| [WaterTest](WaterTest.java) | 2 | Material initialization and flow |
| **Total** | **56** | **6 test classes** |

### Examples of expected behavior

These scenarios are taken from the committed test assertions, rather than performance measurements:

- A particle at coordinate (1, 1) falls to y = 2 when the next cell is empty.
- A particle above an obstacle remains in place and has velocity 0.0.
- A density-2.0 particle can enter a cell occupied by a density-1.0 particle via displacement.
- Acid contact with a dissolvable particle reduces both strengths from 100 to 99.

Counts are based on the test methods present in the repository. A test pass rate or code coverage percentage is not reported because a fresh run in the original course environment has not been verified.

## Repository navigation

| Component | Files |
| --- | --- |
| Core particle rules | [Particle.java](Particle.java), [Fluid.java](Fluid.java) |
| Materials | [Sand.java](Sand.java), [Steel.java](Steel.java), [Water.java](Water.java), [Acid.java](Acid.java) |
| World and application | [ParticleWorld.java](ParticleWorld.java), [Application.java](Application.java) |
| Unit tests | Six `*Test.java` files listed above |
| Project configuration | [package.bluej](package.bluej) |

The original flat layout is preserved so the BlueJ project file continues to resolve classes and test associations correctly.

## Running the project

This project was developed in a Virginia Tech course environment using Java, BlueJ, Greenfoot, the `student.micro` framework, and AssertJ. It relies on course-provided classes such as `ParticleBase` and `ParticleWorldBase` that are not included in this repository.

With the original course-compatible environment and dependencies available:

1. Clone this repository:
   ```bash
   git clone https://github.com/Sami-Amtout/Particle-World-Engine.git
   ```
2. Open the project folder in BlueJ using `package.bluej`.
3. Compile the project. Instantiate `Application` to launch the simulation via the course framework.
4. Run the six test classes using the BlueJ/course test runner.

A standalone Maven or Gradle build is not provided. Standard BlueJ alone may not contain the required course framework.

## Scope and limitations

This is a rule-based educational simulation, not a continuous physics solver. It uses model density values, discrete positions, and fixed neighbor-priority rules. Neighbor occupancy is found by scanning particles provided by the world framework; no large-scale throughput benchmark has been performed.

**Author:** Sami Amtout · Java · Object-oriented programming · Grid-based simulation · Unit testing (AssertJ)
