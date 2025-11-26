# CLAUDE.md - AI Assistant Guide for RTreach

## Project Overview

**RTreach** (Real-Time Reachability) is a real-time safety verification tool for cyber-physical systems. It implements face-lifting algorithms to compute reachable sets of states for dynamical systems to determine if they satisfy safety properties.

- **Project Website:** http://verivital.com/rtreach/
- **Theory Paper:** RTSS 2014 - "Real-Time Reachability for Verified Simplex Design" by Stanley Bak, Taylor Johnson, Marco Caccamo, and Lui Sha
- **License:** http://verivital.uta.edu/rtreach/rtreach_license.pdf

## Directory Structure

```
rtreach/
├── CLAUDE.md           # This file
└── src/                # Main source directory
    ├── Makefile        # Build system
    ├── README.txt      # Original documentation
    │
    ├── # Core Algorithm Files
    ├── main.c/h        # Entry point, CLI args, MATLAB/Arduino support
    ├── face_lift.c/h   # Core face-lifting reachability algorithm
    ├── geometry.c/h    # HyperRectangle, Interval, HyperPoint structures
    ├── interval.c/h    # Interval arithmetic operations
    ├── simulate.c/h    # Euler simulation with callbacks
    ├── util.c/h        # Utilities (error handling, timing)
    │
    ├── # Application Files
    ├── pendulum.c/h        # Inverted pendulum safety verification
    ├── pendulum_control.c  # Control law implementation
    ├── pendulum_plots.c    # Plotting version
    ├── main_plots.c        # Entry point for plotting executable
    │
    ├── # Dynamics Implementations (pluggable)
    ├── dynamics.h                      # Common interface
    ├── dynamics_pendulum.c/h           # Linear pendulum (NUM_DIMS=4)
    ├── dynamics_pendulum_nonlinear.c/h # Nonlinear pendulum (NUM_DIMS=4)
    ├── dynamics_harmonic_oscillator.c/h # Harmonic oscillator (NUM_DIMS=2)
    ├── dynamics_vanderpol.c/h          # Van der Pol oscillator (NUM_DIMS=2)
    ├── dynamics_converging_oscillator.c/h # Converging oscillator (NUM_DIMS=2)
    │
    ├── # MATLAB/Simulink Files
    ├── pendulum.mdl            # Linear pendulum Simulink model
    ├── pendulum_nonlinear.mdl  # Nonlinear pendulum model
    ├── pendulum_init.m         # System initialization
    ├── pendulum_control_lmi.m  # LMI controller synthesis
    ├── *.m                     # Various MATLAB scripts
    │
    ├── # Arduino Support
    ├── src.ino         # Arduino sketch
    ├── platform.txt    # Arduino AVR configuration
    │
    ├── # Testing & Analysis
    ├── test.c                     # MEX test file
    ├── batch_rtreach_runtimes.py  # Runtime performance analysis
    │
    ├── # Plot Generation
    ├── plot_linear_pendulum/      # Linear pendulum plots
    │   ├── make_paper_plots.sh
    │   └── {small,med,large}_files/
    └── plot_nonlinear_pendulum/   # Nonlinear pendulum plots
        ├── make_paper_plots.sh
        └── {small,med,large}_files/
```

## Build System

### Compiler Configuration
- **Primary compiler:** `gcc` with flags `-std=gnu99 -O3 -Wall`
- **Math library:** `-lm`
- **Cross-compilers:** `arm-linux-gnueabi-gcc` and `arm-none-eabi-gcc`

### Build Targets

```bash
# Build from src/ directory
cd src/

# x86/x86-64 Linux - Linear Pendulum (default)
make                    # or: make x86

# x86/x86-64 Linux - Nonlinear Pendulum
make x86_nonlinear

# ARM Linux (static linking for BeagleBoard)
make arm

# ARM bare-metal (no OS)
make arm_noos

# Plotting executables
make x86_plot_linear_pendulum
make x86_plot_nonlinear_pendulum
```

### Dynamics Selection
Dynamics are selected via compile-time flags:
- `-DLINEAR_PENDULUM` - Linear inverted pendulum
- `-DNONLINEAR_PENDULUM` - Nonlinear inverted pendulum

The selected dynamics header defines `NUM_DIMS` which determines state space dimensionality.

## Key Data Structures

### Core Types (geometry.h)
```c
typedef REAL double;  // defined in main.h

typedef struct Interval {
    REAL min;
    REAL max;
} Interval;

typedef struct HyperPoint {
    REAL dims[NUM_DIMS];
} HyperPoint;

typedef struct HyperRectangle {
    Interval dims[NUM_DIMS];
} HyperRectangle;
```

### Face Indexing Convention
- `NUM_FACES = 2 * NUM_DIMS`
- Face index `f`: dimension `d = f / 2`, is_min_face = `(f % 2) == 0`
- Example for 4D: faces 0,1 are min/max of dim 0; faces 2,3 are min/max of dim 1, etc.

## Algorithm Overview

### Face-Lifting Reachability
1. Start with initial HyperRectangle
2. Compute derivative bounds for each face
3. "Lift" faces by derivative × stepSize
4. Iteratively refine step size to maintain accuracy
5. Check safety predicate at intermediate times

### Key Functions
- `face_lifting_iterative_improvement()` - Main reachability loop
- `lift_single_rect()` - Single face-lifting operation
- `get_derivative_bounds()` - Compute min/max derivatives (dynamics-specific)
- `isSafe()` - Top-level safety check (in pendulum.c)

### Return Values
```c
RV_UNSAFE = 0        // Unsafe by all methods
RV_LMI_SAFE = 1      // Safe by LMI (Lyapunov) check
RV_SIM_SAFE = 2      // Safe by simulation
RV_RTREACH_SAFE = 3  // Safe by reachability analysis
```

## Usage Examples

### Command Line
```bash
# ./rtreach <runtime_ms> <x0> <x1> <x2> <x3>
./rtreach 100 -0.1 0.0 0.0 1.1

# State vector: [position_error, velocity, angle, angular_velocity]
```

### MATLAB
```matlab
% Note: Cannot use space-separated args like CLI
rtreach(100.0, -0.1, 0.0, 0.0, 1.1)
```

### Plot Generation
```bash
cd src/plot_linear_pendulum
./make_paper_plots.sh  # Generates reach_large.png, reach_med.png, reach_small.png
```

## Code Conventions

### Style Guidelines
- **C Standard:** GNU99 (`-std=gnu99`)
- **Header guards:** `#ifndef FILENAME_H_` / `#define FILENAME_H_`
- **Author/date comments:** `// Stanley Bak` / `// 4-2014`
- **Indentation:** Tabs
- **Braces:** Opening brace on same line for functions and control structures
- **Debug output:** Use `DEBUG_PRINT()` macro (active when `-DDEBUG` defined)

### Platform Abstraction
The code supports multiple platforms via preprocessor:
```c
#ifdef MATLAB
    // MATLAB MEX code
#elif defined(ARDUINO)
    // Arduino AVR code
#else
    // Standard Linux/CLI code
#endif
```

### Adding New Dynamics
To add a new dynamical system:

1. Create `dynamics_newsystem.c` and `dynamics_newsystem.h`
2. Define `NUM_DIMS` in the header
3. Implement `get_derivative_bounds(HyperRectangle* rect, int faceIndex)`
4. Add compile flag to geometry.h conditional includes
5. Add Makefile target with appropriate `-D` flag

### Error Handling
- Use `error_exit(const char* msg)` for fatal errors
- Debug assertions via `DEBUG_PRINT()` macro

## Testing

### Manual Testing
```bash
# Build and run with various initial conditions
make x86
./rtreach 100 -0.1 0.0 0.0 1.1  # Should return safe (3)
./rtreach 100 -0.1 0.9 0.0 0.0  # Test different state
```

### Batch Runtime Testing
```bash
python batch_rtreach_runtimes.py
# Tests multiple runtime values: [5, 20, 40, 50, 75, 100, 200, 500, 1000, 2000, 3000, 4500, 6000] ms
```

### MATLAB Testing
```matlab
rtreach(100.0, -0.1, 0.0, 0.0, 1.1)
test_violation  % Run violation detection tests
```

### Dynamics Validation
The `test_dynamics()` function in dynamics files compares optimized vs. original implementations.

## Dependencies

### Required
- GCC compiler
- Standard C library (math.h, stdio.h, stdlib.h, stdbool.h)
- Make

### Optional
- **ARM cross-compiler:** `arm-linux-gnueabi-gcc` for ARM builds
- **MATLAB:** For MEX compilation and Simulink models
- **Arduino IDE:** For AVR deployment
- **Gnuplot:** For visualization
- **YALMIP + SDPT3:** MATLAB toolboxes for offline LMI controller synthesis

## Common Development Tasks

### Modifying Safety Conditions
Edit `pendulum.c`:
- `potential()` - Lyapunov function for LMI safety check
- `isSafe()` - Main safety verification logic
- `runReachability()` - Reachability computation wrapper

### Changing Controller Gains
Edit `dynamics_pendulum.c` or `dynamics_pendulum_nonlinear.c`:
```c
static const REAL K[4] = {0.4072, 7.2373, 18.6269, 3.6725};
```
Controller gains are synthesized offline using `pendulum_control_lmi.m`.

### Adjusting Reachability Parameters
In `face_lift.c`, key parameters in `LiftingSettings`:
- `initialStepSize` - Starting step size for face lifting
- `maxRectWidthBeforeError` - Maximum rectangle width threshold
- `maxRuntimeMilliseconds` - Computation time budget
- `reachTime` - Time horizon for reachability

## Important Notes for AI Assistants

1. **Build Location:** Always run `make` from the `src/` directory
2. **Dynamics Selection:** Remember to use correct `-D` flag when building
3. **State Dimensions:** Most examples use 4D state (pendulum); some oscillators use 2D
4. **REAL Type:** `REAL` is typedef'd to `double` in `main.h`
5. **Face Indexing:** Face index encodes both dimension and min/max - be careful with index math
6. **Static Linking:** ARM builds use `-static` for BeagleBoard compatibility
7. **Debug Mode:** Add `-DDEBUG` to enable debug output
8. **MATLAB Args:** MATLAB MEX interface requires all arguments as scalars, not strings
