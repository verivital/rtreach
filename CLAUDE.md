# RTReach - AI Assistant Development Guide

This document provides comprehensive guidance for AI assistants (like Claude) working on the RTReach codebase.

## Project Overview

**RTReach** is a real-time reachability analysis tool for cyber-physical systems, implementing formal verification algorithms to ensure the safety of dynamic control systems.

- **Website**: http://verivital.com/rtreach/
- **License**: http://verivital.uta.edu/rtreach/rtreach_license.pdf
- **Paper**: RTSS 2014 - "Real-time Reachability for Verified Simplex Design"
- **Authors**: Stanley Bak, Taylor Johnson, Marco Caccamo, Lui Sha
- **Version**: 0.11 (July 12, 2015)

### Core Purpose

RTReach verifies whether a controlled system (e.g., inverted pendulum) starting from a given initial state can be proven safe within a specified time budget. It uses:
- **Face lifting algorithm** - Iterative hyperrectangle decomposition and refinement
- **Interval arithmetic** - Conservative bounds on nonlinear dynamics
- **Real-time constraints** - Wall-clock time budgets for verification

## Repository Structure

```
rtreach/
├── .git/                          # Git version control
├── .hgignore                      # Ignore patterns (Mercurial format)
├── CLAUDE.md                      # This file
└── src/                           # All source code and documentation
    ├── Makefile                   # Primary build system
    ├── README.txt                 # Main project documentation
    │
    ├── Core Algorithm (C99)
    ├── face_lift.c/h              # Main face lifting algorithm
    ├── simulate.c/h               # Euler integration simulation
    ├── interval.c/h               # Interval arithmetic (sin, cos, +, -, *, /)
    ├── geometry.c/h               # HyperRectangle and HyperPoint structures
    ├── util.c/h                   # Timing and utility functions
    │
    ├── Dynamics Modules (Pluggable)
    ├── dynamics.h                 # Dynamics interface (get_derivative_bounds)
    ├── dynamics_pendulum.c/h      # Linear inverted pendulum (4-state)
    ├── dynamics_pendulum_nonlinear.c/h  # Nonlinear pendulum
    ├── dynamics_harmonic_oscillator.c/h
    ├── dynamics_vanderpol.c/h
    ├── dynamics_converging_oscillator.c/h
    │
    ├── Application Layer
    ├── pendulum.c/h               # High-level API: isSafe(), runReachability()
    ├── pendulum_control.c         # Linear feedback controller implementation
    ├── pendulum_plots.c           # Plotting variant of pendulum.c
    │
    ├── Entry Points
    ├── main.c                     # CLI and MEX entry point
    ├── main.h                     # Platform detection, REAL typedef, DEBUG macros
    ├── main_plots.c               # Variant that generates gnuplot scripts
    ├── src.ino                    # Arduino/AVR entry point
    │
    ├── MATLAB Research Tools
    ├── make.m                     # MEX compilation script
    ├── pendulum_init.m            # System definition and controller synthesis
    ├── pendulum_init.mat          # Pre-computed matrices (binary)
    ├── pendulum_control_lmi.m     # LMI-based optimal control design
    ├── pendulum_roa.m             # Region of attraction analysis
    ├── pendulum_batch.m           # Batch testing runner
    ├── pendulum.mdl               # Simulink model (linear)
    ├── pendulum_nonlinear.mdl     # Simulink model (nonlinear)
    ├── plot_potential*.m          # Lyapunov function visualizations
    ├── checkSimulation.m          # Simulation verification
    │
    ├── Visualization
    ├── plot_linear_pendulum/      # Linear pendulum plots (small/med/large)
    ├── plot_nonlinear_pendulum/   # Nonlinear pendulum plots
    ├── initial.gnuplot.txt        # Gnuplot template for initial set
    ├── intermediate.gnuplot.txt   # Gnuplot template for intermediate sets
    ├── final.gnuplot.txt          # Gnuplot template for final set
    │
    ├── External Libraries
    └── lib/
        ├── SDPT3-4.0.zip          # Semidefinite programming solver
        ├── YALMIP.zip             # MATLAB optimization framework
        └── README.txt             # Library documentation
```

## Technology Stack

| Component | Technology |
|-----------|------------|
| **Core Language** | C99 (GNU dialect, ~2,467 LOC) |
| **Build System** | GNU Make |
| **Compiler** | GCC (x86-64, ARM, AVR cross-compilation) |
| **Math** | Standard C math library (`-lm`) |
| **Research/Analysis** | MATLAB, Simulink |
| **Control Design** | LMI optimization (SDPT3, YALMIP) |
| **Visualization** | Gnuplot, MATLAB plotting |
| **Platforms** | x86-64 Linux/Windows, ARM Linux, ARM bare-metal, AVR/Arduino |

## Key Programming Conventions

### 1. Data Type Abstraction

```c
// main.h defines platform-specific floating-point type
#if defined(ARDUINO)
    #define REAL double  // Software floats on AVR
#else
    #define REAL double  // Hardware floats on desktop
#endif
```

**Rule**: Always use `REAL` type for numerical computations, never `float` or `double` directly.

### 2. Dynamics Module Interface

All dynamics modules must implement:

```c
// dynamics.h interface
REAL get_derivative_bounds(HyperRectangle* rect, int faceIndex);
```

**Compilation**: Dynamics are selected at compile-time via preprocessor flags:
- `-DLINEAR_PENDULUM` - Linear inverted pendulum
- `-DNONLINEAR_PENDULUM` - Nonlinear pendulum
- Other dynamics (oscillators) can be added similarly

### 3. Debug Output

```c
// Use DEBUG_PRINT macro for conditional debug output
DEBUG_PRINT("Runtime: %d ms\n", runtimeMs);
```

Controlled by `#define DEBUG 1` in main.h:72. Always use `DEBUG_PRINT` instead of raw `fprintf(stderr, ...)`.

### 4. Platform Detection

```c
#ifdef ARDUINO
    // AVR-specific code
#endif

#ifdef MATLAB_MEX_FILE
    #define MATLAB 1
    // MATLAB MEX-specific code
#endif
```

### 5. Code Style

- **Indentation**: Tabs (observed in existing code)
- **Line length**: No strict limit, but keep readable
- **Naming**:
  - Functions: `camelCase` (e.g., `isSafe`, `runReachability`)
  - Structs: `PascalCase` (e.g., `HyperRectangle`, `LiftingSettings`)
  - Constants: `UPPER_CASE` (e.g., `NUM_DIMS`, `DEBUG`)
- **Comments**: C-style `//` for single-line, `/* */` for multi-line
- **Headers**: Author and date at top (e.g., "Stanley Bak, 4-2014")

## Build System

### Makefile Targets

| Target | Platform | Dynamics | Output |
|--------|----------|----------|--------|
| `all` or `x86` | x86-64 desktop | Linear pendulum | `rtreach` |
| `x86_nonlinear` | x86-64 desktop | Nonlinear pendulum | `rtreach` |
| `arm` | ARM Linux | Linear pendulum | `rtreach_arm` |
| `arm_noos` | ARM bare-metal | Linear pendulum | `rtreach_arm_noos` |
| `x86_plot_linear_pendulum` | x86-64 desktop | Linear pendulum | `rtreach_plots.exe` |
| `x86_plot_nonlinear_pendulum` | x86-64 desktop | Nonlinear pendulum | `rtreach_plots.exe` |

### Compilation Variables

```makefile
CC = gcc
CC_arm = arm-linux-gnueabi-gcc
CC_arm_noos = arm-none-eabi-gcc
FLAGS = -std=gnu99 -O3 -Wall
LIBS = -lm
FLAGS_ARM = -static  # Required for ARM to enable proper double comparisons
```

### Core Source Files

```makefile
RTREACH_CORE = face_lift.c geometry.c interval.c simulate.c util.c
RTREACH_EXAMPLES = dynamics_converging_oscillator.c dynamics_harmonic_oscillator.c \
                   dynamics_vanderpol.c dynamics_pendulum.c dynamics_pendulum_nonlinear.c
```

**Important**: All dynamics modules are compiled together; the active one is selected via preprocessor flags.

### Building for Different Platforms

**Desktop (Linux/Windows)**:
```bash
cd src
make                  # Builds rtreach with linear pendulum
make x86_nonlinear    # Builds rtreach with nonlinear pendulum
```

**ARM Linux**:
```bash
cd src
make arm              # Requires arm-linux-gnueabi-gcc
```

**Arduino/AVR**:
Use Arduino IDE with `src/src.ino` as the main file.

**MATLAB MEX**:
```matlab
cd src
make  % Runs make.m to create MEX binary
```

## Development Workflows

### Adding a New Dynamics Module

1. **Create dynamics files**: `dynamics_newsystem.c` and `dynamics_newsystem.h`
2. **Define state space**: Add `#define NUM_DIMS N` in the header
3. **Implement interface**: `REAL get_derivative_bounds(HyperRectangle* rect, int faceIndex)`
4. **Add preprocessor guard**: `#ifdef NEW_SYSTEM` around implementation
5. **Update Makefile**: Add files to `RTREACH_EXAMPLES` and create new target
6. **Test**: Build and run with sample initial conditions

Example structure:
```c
// dynamics_newsystem.h
#ifndef DYNAMICS_NEWSYSTEM_H_
#define DYNAMICS_NEWSYSTEM_H_

#define NUM_DIMS 3  // Number of state variables

#endif

// dynamics_newsystem.c
#include "dynamics.h"
#include "dynamics_newsystem.h"

#ifdef NEW_SYSTEM
REAL get_derivative_bounds(HyperRectangle* rect, int faceIndex) {
    // Compute bounds on derivative for the given face
    // ...
}
#endif
```

### Modifying the Face Lifting Algorithm

**File**: `src/face_lift.c`

**Key function**: `face_lifting_iterative_improvement()`

**Callback structure** (`LiftingSettings` in face_lift.h):
- `reachedAtIntermediateTime(HyperRectangle* r)` - Called during computation
- `reachedAtFinalTime(HyperRectangle* r)` - Called at final time
- `restartedComputation()` - Called when refinement/restart occurs

**When modifying**:
- Maintain real-time constraints (check `maxRuntimeMilliseconds`)
- Preserve iterative refinement logic
- Keep interval arithmetic conservative (always over-approximate)

### Testing Changes

**CLI Testing**:
```bash
cd src
make
./rtreach 100 -0.1 0.0 0.0 1.1  # 100ms runtime, initial state [-0.1, 0.0, 0.0, 1.1]
# Expected output: "safe" or "unsafe"
```

**MATLAB Testing**:
```matlab
cd src
make
rtreach(100.0, -0.1, 0.0, 0.0, 1.1)  % Note: function call, not command
```

**Batch Testing**:
```bash
cd src
python batch_rtreach_runtimes.py  # Runs multiple test cases
```

### Generating Visualizations

**Linear pendulum plots**:
```bash
cd src
make x86_plot_linear_pendulum
./rtreach_plots.exe 100 -0.1 0.0 0.0 1.1
# Generates initial.gnuplot.txt, intermediate.gnuplot.txt, final.gnuplot.txt
gnuplot initial.gnuplot.txt      # Creates PNG files
```

**Paper-quality plots**:
```bash
cd src/plot_linear_pendulum
bash make_paper_plots.sh
# Generates plots in small_files/, med_files/, large_files/
```

## Key Algorithms and Concepts

### 1. Face Lifting Algorithm

**Purpose**: Iteratively compute reachable sets of states over time using hyperrectangle decomposition.

**Core idea**:
1. Start with initial hyperrectangle
2. For each face of the rectangle, compute derivative bounds
3. "Bloat" the rectangle based on derivative bounds and time step
4. Check safety conditions
5. If accuracy insufficient, split rectangles and refine

**Implementation**: `src/face_lift.c`

**Tuning parameters**:
- `initialStepSize` - Starting time step size
- `maxRectWidthBeforeError` - Maximum rectangle width before splitting
- `maxRuntimeMilliseconds` - Wall-clock time budget

### 2. Interval Arithmetic

**Purpose**: Compute conservative bounds on nonlinear functions over hyperrectangles.

**Implementation**: `src/interval.c`

**Supported operations**:
- Arithmetic: `add_interval()`, `sub_interval()`, `mul_interval()`, `div_interval()`
- Transcendental: `sin_interval()`, `cos_interval()`, `pow_interval()`
- Constants: `interval_from_scalar()`

**Key principle**: Always over-approximate (widen intervals) to maintain soundness.

### 3. Hyperrectangle Representation

**Structure** (`geometry.h`):
```c
typedef struct HyperRectangle {
    Interval dims[NUM_DIMS];  // One interval per dimension
} HyperRectangle;

typedef struct Interval {
    REAL min;
    REAL max;
} Interval;
```

**Operations** (`geometry.c`):
- `contains_point()` - Point-in-rectangle test
- `interval_width()` - Width of interval
- `convex_hull()` - Union of rectangles

### 4. Euler Integration Simulation

**Purpose**: Simulate a single trajectory from an initial point.

**Implementation**: `src/simulate.c`

**Function**: `simulate()`

**Features**:
- Fixed time step Euler integration
- Callback-based early termination
- Returns trajectory data

## MATLAB Research Workflow

### Controller Design

**File**: `src/pendulum_control_lmi.m`

**Process**:
1. Define system matrices (A, B)
2. Set up LMI optimization problem using YALMIP
3. Solve with SDPT3 solver
4. Extract controller gain matrix K
5. Export to C code in `pendulum_control.c`

**Dependencies**: Requires SDPT3 and YALMIP (in `src/lib/`)

### Lyapunov Function Analysis

**Files**: `src/pendulum_roa.m`, `src/plot_potential*.m`

**Purpose**: Visualize Lyapunov potential function to verify stability and estimate region of attraction.

**Workflow**:
```matlab
pendulum_init        % Initialize system
pendulum_roa         % Compute ROA
plot_potential_and_simulation  % Visualize
```

### Simulink Modeling

**Files**: `src/pendulum.mdl`, `src/pendulum_nonlinear.mdl`

**Purpose**: Simulate closed-loop system behavior with controller.

**Workflow**:
```matlab
pendulum_init        % Load parameters
sim('pendulum')      % Run Simulink simulation
```

## Common Development Tasks

### Task 1: Fix Compilation Errors

**Symptom**: `make` fails with errors

**Debug process**:
1. Check compiler flags: `-std=gnu99 -O3 -Wall`
2. Verify all source files are listed in `RTREACH_CORE` or `RTREACH_EXAMPLES`
3. Check for missing headers
4. Verify preprocessor flags match dynamics module (e.g., `-DLINEAR_PENDULUM`)
5. Check math library is linked: `-lm`

### Task 2: Adjust Real-Time Performance

**Files**: `src/face_lift.c`, `src/pendulum.c`

**Tuning parameters** (in `LiftingSettings`):
- **Increase speed, decrease accuracy**: Larger `initialStepSize`, larger `maxRectWidthBeforeError`
- **Increase accuracy, decrease speed**: Smaller `initialStepSize`, smaller `maxRectWidthBeforeError`
- **Adjust time budget**: Change `maxRuntimeMilliseconds`

### Task 3: Add New Safety Property

**File**: `src/pendulum.c`

**Modify callbacks**:
```c
// Called during computation for intermediate sets
bool reachedAtIntermediateTime(HyperRectangle* r) {
    // Add custom safety check here
    // Return true if safe, false if unsafe
}

// Called at final time
bool reachedAtFinalTime(HyperRectangle* r) {
    // Add liveness property check here
    // Return true if property satisfied
}
```

### Task 4: Port to New Platform

**Steps**:
1. Define cross-compiler in Makefile (e.g., `CC_newplatform = ...`)
2. Add target with appropriate flags
3. Test `REAL` type precision (float vs double)
4. Verify math library availability
5. Test timing functions in `util.c` work correctly
6. Build and test on target hardware

### Task 5: Debug Incorrect Results

**Debug tools**:
1. Enable debug output: Ensure `#define DEBUG 1` in `main.h`
2. Add `DEBUG_PRINT` statements in suspected code
3. Use MATLAB to compare: Run same initial condition through `rtreach()` MEX and Simulink
4. Visualize reachable sets: Use plotting variants (`main_plots.c`)
5. Check interval arithmetic: Verify bounds are conservative (not tight)

## File Modification Guidelines

### Files Safe to Modify

**Core algorithm modifications**:
- `src/face_lift.c` - Reachability algorithm
- `src/interval.c` - Interval arithmetic operations
- `src/geometry.c` - Geometric operations

**Application-specific**:
- `src/pendulum.c` - Safety properties and callbacks
- `src/main.c` - CLI argument parsing
- `src/pendulum_control.c` - Controller implementation

**Dynamics**:
- `src/dynamics_*.c` - System dynamics (or add new files)

**Build system**:
- `src/Makefile` - Build targets and flags

### Files to Modify with Caution

**Platform abstraction**:
- `src/main.h` - Platform detection affects all builds
- `src/util.c` - Timing functions are platform-critical

**Core data structures**:
- `src/geometry.h` - Changing `HyperRectangle` or `Interval` affects everything
- `src/dynamics.h` - Interface used by all dynamics modules

### Files Generally Not to Modify

**Pre-computed data**:
- `src/pendulum_init.mat` - Binary MATLAB data from LMI solver

**Generated outputs**:
- `src/plot_*/` - Generated visualization files
- `src/*.gnuplot.txt` - Generated by plotting variants

**External libraries**:
- `src/lib/` - Third-party MATLAB libraries

## Common Pitfalls and Solutions

### Pitfall 1: Interval Arithmetic Not Conservative

**Symptom**: Verification says "safe" but simulations show violations.

**Cause**: Interval bounds are too tight or incorrectly computed.

**Solution**:
- Review interval operations in `interval.c`
- Ensure all operations round outward (widen intervals)
- Use `nextafter()` or similar for conservative floating-point arithmetic
- Test with known nonlinear functions (sin, cos) to verify bounds

### Pitfall 2: Real-Time Constraint Violations

**Symptom**: Computation exceeds `maxRuntimeMilliseconds` but doesn't stop gracefully.

**Cause**: Timing checks not frequent enough in main loop.

**Solution**:
- Add timing checks in `face_lift.c` main loop
- Use `util.c` timing functions consistently
- Consider preemptive refinement before time runs out

### Pitfall 3: Dynamics Module Not Linked

**Symptom**: Undefined reference to `get_derivative_bounds` or `NUM_DIMS`.

**Cause**: Preprocessor flag not set or wrong dynamics file compiled.

**Solution**:
- Verify Makefile target has correct `-D` flag (e.g., `-DLINEAR_PENDULUM`)
- Check dynamics file has matching `#ifdef` guard
- Rebuild clean: `make clean && make`

### Pitfall 4: MEX Compilation Fails

**Symptom**: `make.m` fails in MATLAB.

**Cause**: Compiler not found or wrong flags for MEX.

**Solution**:
- Check `mex -setup` shows valid compiler
- Verify `make.m` uses compatible flags (remove platform-specific ones)
- Use `mex -v` for verbose output to debug
- On Windows, ensure Visual Studio or MinGW is properly configured

### Pitfall 5: Cross-Compilation for ARM Fails

**Symptom**: `arm-linux-gnueabi-gcc` not found or runtime errors on ARM.

**Cause**: Cross-compiler not installed or wrong ABI.

**Solution**:
- Install cross-compiler: `sudo apt-get install gcc-arm-linux-gnueabi`
- For ARM bare-metal, use `gcc-arm-none-eabi`
- Use `-static` flag to avoid runtime library issues (already in Makefile)
- Test on QEMU before real hardware: See README.txt line 58-60

## Git Workflow

### Branch Strategy

- **Main branch**: Stable releases
- **Feature branches**: Use descriptive names (e.g., `feature/new-dynamics`, `fix/interval-arithmetic`)
- **Current development branch**: `claude/claude-md-mi44h03sw4ax7795-01ByJTm2HFy78Y52METymBXE`

### Commit Messages

Follow the existing style (observed in git log):
- Concise, lowercase, no period
- Describe what changed, not why (unless non-obvious)
- Examples:
  - `fixed matlab makefile and matlab error; cleaned up c makefile`
  - `added files for nonlinear pendulum plot`
  - `integrated linear plot in paper_plots folder`

### Before Committing

1. **Build test**: Ensure `make` succeeds for all relevant targets
2. **Functional test**: Run at least one example case successfully
3. **Code style**: Follow existing conventions (tabs, camelCase, etc.)
4. **No generated files**: Don't commit `*.o`, executables, or plot output (see `.hgignore`)

## Testing Strategy

### Unit Testing

**File**: `src/test.c`

**Coverage**: Limited; mostly integration-level testing.

**Improvement opportunity**: Add unit tests for:
- Interval arithmetic operations
- Geometric functions
- Individual dynamics modules

### Integration Testing

**MATLAB batch testing**:
```matlab
pendulum_batch  % Runs multiple test cases
```

**Python batch testing**:
```bash
python batch_rtreach_runtimes.py
```

### Regression Testing

**Manual approach** (no automated CI):
1. Run known-good test cases before changes
2. Record outputs
3. After changes, re-run and compare
4. Check both safety results and performance (runtime)

**Recommended test cases**:
```bash
# Known safe cases
./rtreach 100 -0.1 0.0 0.0 1.1
./rtreach 50 0.0 0.0 0.0 1.0

# Boundary cases
./rtreach 100 -0.2 0.0 0.0 1.2  # Near safety boundary

# Performance tests
./rtreach 200 -0.1 0.0 0.0 1.1  # Longer time horizon
```

## Performance Optimization

### Profiling

**Linux**:
```bash
gcc -pg -std=gnu99 -O3 main.c $(RTREACH_CORE) $(RTREACH_EXAMPLES) pendulum.c -lm -o rtreach_profile -DLINEAR_PENDULUM
./rtreach_profile 100 -0.1 0.0 0.0 1.1
gprof rtreach_profile gmon.out > analysis.txt
```

**Hotspots to examine**:
- `get_derivative_bounds()` - Called very frequently
- Interval arithmetic operations
- Rectangle splitting logic
- Geometric containment checks

### Optimization Opportunities

1. **Compiler flags**: Already using `-O3`
2. **Algorithmic**: Adjust refinement strategy in face lifting
3. **Data structures**: Consider cache-friendly layout for `HyperRectangle`
4. **Parallelization**: Face lifting can be parallelized (not currently implemented)

## Documentation

### In-Code Documentation

**Current state**: Minimal inline comments; rely on function names and structure.

**When adding comments**:
- Document non-obvious algorithmic choices
- Explain complex interval arithmetic bounds
- Note platform-specific workarounds
- Reference paper sections for theoretical background

### External Documentation

**README.txt**: User-facing documentation for building and running.

**MATLAB files**: Often have detailed comments explaining LMI formulations.

**Research paper**: For algorithmic details, refer to RTSS 2014 paper (see README.txt line 21).

## Integration with External Tools

### MATLAB

**Interface**: MEX (MATLAB Executable)

**Build**: `make.m` compiles C code into callable MATLAB function

**Usage**: `rtreach(runtime_ms, x0, x1, x2, x3)`

**Data exchange**: Pass numerical arrays; returns scalar (safe/unsafe)

### Gnuplot

**Interface**: Text files with plot commands

**Generation**: `main_plots.c` creates `*.gnuplot.txt` during execution

**Usage**:
```bash
gnuplot initial.gnuplot.txt  # Generates PNG
```

**Customization**: Edit template files or modify `pendulum_plots.c`

### Arduino IDE

**Interface**: Arduino sketch (`.ino` file)

**Entry point**: `src/src.ino`

**Deployment**: Use Arduino IDE to compile and upload to AVR board

**Limitations**: Fixed-point arithmetic may be needed for performance (commented in main.h)

## FAQ for AI Assistants

### Q1: How do I add support for a new dynamical system?

**A**: Create `dynamics_newsystem.c/h` implementing `get_derivative_bounds()`, add preprocessor guard, update Makefile with new target including `-DNEW_SYSTEM` flag.

### Q2: What's the difference between `main.c` and `main_plots.c`?

**A**: `main.c` is standard entry point for CLI/MEX. `main_plots.c` generates gnuplot scripts during execution for visualization.

### Q3: Why use `REAL` instead of `double`?

**A**: Portability. On Arduino/AVR, you might use fixed-point or float for performance. `REAL` abstracts this.

### Q4: Can I modify the face lifting algorithm?

**A**: Yes, but carefully. It's the core verification engine. Changes must maintain soundness (over-approximation) and real-time constraints.

### Q5: How do I test changes without hardware?

**A**: Build x86 target with `make`, test CLI. For ARM, use QEMU emulation (see README.txt). For Arduino, use Arduino simulator or Proteus.

### Q6: What if `make` fails with "undefined reference"?

**A**: Check preprocessor flags match dynamics module, verify all source files in Makefile, ensure `-lm` is present.

### Q7: How do I visualize what's happening during verification?

**A**: Build plotting variant (`make x86_plot_linear_pendulum`), run it, then use gnuplot on generated `.txt` files.

### Q8: Can I change `NUM_DIMS`?

**A**: Yes, but it's defined per dynamics module. Changing it requires updating all related code in that module (matrices, bounds computation, etc.).

### Q9: What's the relationship between C code and MATLAB code?

**A**: MATLAB is for research/design (controller synthesis, ROA analysis). C code is for real-time execution. Controller gains from MATLAB are manually copied to `pendulum_control.c`.

### Q10: How do I know if my interval arithmetic is correct?

**A**: Test with known functions. E.g., `sin([0, π/2])` should return `[0, 1]`. Bounds should always contain all possible values, possibly with some conservatism.

## Quick Reference: Common Commands

```bash
# Build for desktop Linux
cd src && make

# Build for desktop with nonlinear dynamics
cd src && make x86_nonlinear

# Build for ARM
cd src && make arm

# Run safety check
./rtreach 100 -0.1 0.0 0.0 1.1

# Generate plots
cd src && make x86_plot_linear_pendulum
./rtreach_plots.exe 100 -0.1 0.0 0.0 1.1
gnuplot initial.gnuplot.txt

# Paper plots
cd src/plot_linear_pendulum && bash make_paper_plots.sh

# Clean build
cd src && make clean && make
```

## Useful Resources

- **Project website**: http://verivital.com/rtreach/
- **RTSS 2014 paper**: http://www.taylortjohnson.com/research/bak2014rtss.pdf
- **License**: http://verivital.uta.edu/rtreach/rtreach_license.pdf
- **Stanley Bak**: http://stanleybak.com/
- **QEMU ARM guide**: http://fedoraproject.org/wiki/Architectures/ARM/HowToQemu

## Version History

- **0.11** (July 12, 2015): Refactored dynamics to be selected by makefile parameter
- **0.1** (June 22, 2015): Initial release

---

**Last Updated**: November 18, 2025
**Maintained by**: AI Assistants (Claude)
**Original Authors**: Stanley Bak, Taylor Johnson, Marco Caccamo, Lui Sha
