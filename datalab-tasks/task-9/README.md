# Robot Simulation Environment

A PyBullet-based simulation for controlling robotic pipetting systems with multiple agents operating on specimen plates with texture mapping and droplet simulation.

## Environment Setup

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Installation

1. **Clone or download the project**
```bash
cd robot_simulation_project
```

2. **Create a virtual environment (recommended)**
```bash
python -m venv blockb
source blockb/bin/activate  # On Windows: blockb\Scripts\activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

## Dependencies

### Core Dependencies
| Package | Version | Purpose |
|---------|---------|---------|
| pybullet | Latest | Physics simulation engine |
| pybullet-data | Latest | PyBullet data files and URDF models |
| numpy | >=1.19.0 | Numerical computations and random velocity generation |

### Standard Library Modules (pre-installed)
- `math` - Mathematical operations
- `logging` - Debug logging and information tracking
- `os` - File system operations
- `time` - Timing and simulation speed control
- `random` - Random texture and parameter selection

### Requirements.txt
```
pybullet>=3.1.0
numpy>=1.19.0
```

## File Structure

```
project_root/
├── task9.ipynb                    # Main Jupyter notebook with simulation tests
├── sim_class.py                   # Simulation class definition
├── textures/                      # Directory containing texture files
│   └── _plates/                   # Plate texture subdirectory
├── ot_2_simulation_v6.urdf        # Robot URDF model file
├── custom.urdf                    # Specimen plate URDF model file
├── plane.urdf                     # Ground plane URDF model file
└── requirements.txt               # Python dependencies
```

## Working Envelope Coordinates

The robot's operational workspace has been determined through empirical testing with the following coordinate system and constraints:

### Coordinate System
- **Origin**: Robot base position at (0, 0, 0)
- **Axes**: Standard Cartesian (X, Y, Z)
- **Unit**: Meters

### Pipette Position Offset
```
X offset: 0.073 m
Y offset: 0.0895 m
Z offset: 0.0895 m (nominal)
```

### Determined Working Envelope

#### X-Axis (Left-Right Motion)
- **Minimum**: -0.26 m
- **Maximum**: +0.25 m
- **Range**: 0.51 m
- **Velocity Range**: -0.1706 to +0.2706 m/s

#### Y-Axis (Front-Back Motion)
- **Minimum**: -0.35 m
- **Maximum**: +0.27 m
- **Range**: 0.62 m
- **Velocity Range**: -0.2706 to +0.2706 m/s

#### Z-Axis (Up-Down Motion - Pipette Height)
- **Minimum**: 0.03 m (fully down position)
- **Maximum**: 0.29 m (fully up position)
- **Range**: 0.26 m
- **Velocity Range**: -1.922 to +6.0 m/s

### Joint Limits (Internal Coordinates)

**Joint 0 (X-axis actuation)**
- Position range: approximately ±0.18 m
- Velocity control: ±500 N force

**Joint 1 (Y-axis actuation)**
- Position range: approximately ±0.26 m
- Velocity control: ±500 N force

**Joint 2 (Z-axis actuation)**
- Position range: approximately 0 to 0.17 m (up from base)
- Velocity control: ±800 N force

### Safe Operating Boundaries

The simulation has been tested at the following corner positions with the pipette:

| Position | X (m) | Y (m) | Z (m) | Description |
|----------|-------|-------|-------|-------------|
| Origin | 0.0 | 0.0 | 0.12 | Center, nominal height |
| Bottom-Right | 0.25 | -0.17 | 0.12 | Right edge, down |
| Top-Right | 0.25 | -0.17 | 0.29 | Right edge, up |
| Top-Left | -0.06 | 0.22 | 0.29 | Left edge, up |
| Bottom-Left | -0.19 | 0.18 | 0.12 | Left edge, down |

## Quick Start

### Basic Usage

```python
import numpy as np
from sim_class import Simulation

# Initialize simulation with 1 agent
sim = Simulation(num_agents=1, render=True, rgb_array=False)

# Generate random velocities within safe envelope
velocity_x = np.random.uniform(-0.1706, 0.1706)
velocity_y = np.random.uniform(-0.1706, 0.1706)
velocity_z = np.random.uniform(-1.222, 0.1706)  # Downward motion
drop_command = 0.4  # Trigger droplet

# Create action: [x_velocity, y_velocity, z_velocity, drop_flag]
actions = [[velocity_x, velocity_y, velocity_z, drop_command]]

# Run simulation for 1500 steps
states = sim.run(actions, num_steps=1500)

# Print robot state
print(states)

# Close simulation
sim.close()
```

### Multi-Agent Simulation

```python
# Initialize with 4 agents in 2x2 grid
sim = Simulation(num_agents=4, render=True)

# Generate actions for each agent
actions = [
    [0.05, 0.05, -0.1, 0],    # Agent 1
    [-0.05, 0.05, -0.1, 0],   # Agent 2
    [0.05, -0.05, -0.1, 0],   # Agent 3
    [-0.05, -0.05, -0.1, 0]   # Agent 4
]

states = sim.run(actions, num_steps=500)
```

## Key Features

- **Multi-agent support**: Simulate multiple robots operating simultaneously
- **Texture mapping**: Random plate textures for realistic visualization
- **Droplet simulation**: Physics-based droplet creation and collision detection
- **Contact detection**: Automatic tracking of droplet landing positions
- **Gripper offset**: Accurate pipette tip position calculation
- **RGB array capture**: Optional camera image capture during simulation

## State Output Format

```python
{
    'robotId_1': {
        'joint_states': {
            'joint_0': {'position': float, 'velocity': float, 'reaction_forces': tuple, 'motor_torque': float},
            'joint_1': {...},
            'joint_2': {...}
        },
        'robot_position': [x, y, z],
        'pipette_position': [x, y, z]
    }
}
```

## Testing Envelope Coverage

The working envelope has been validated through the following test cases:

1. Bottom-right with maximum downward pipette motion
2. Top-right with maximum downward pipette motion
3. Top-left with maximum downward pipette motion
4. Bottom-left with maximum downward pipette motion
5. Top-left with maximum upward pipette motion
6. Top-right with maximum upward pipette motion
7. Bottom-left with maximum upward pipette motion
8. Bottom-right with maximum upward pipette motion

All positions confirmed operational within stated envelope coordinates.

## Troubleshooting

### Import Errors
Ensure all URDF files are in the project root directory and PyBullet data path is correctly configured.

### Texture Loading Issues
Verify the `textures/` directory exists with subdirectory `_plates/` containing texture files.

### Performance Issues
- Reduce `num_steps` parameter
- Disable rendering: `render=False`
- Disable RGB array capture: `rgb_array=False`

## Notes

- The simulation runs at 240 Hz physics update rate when rendering is enabled
- Gravity is set to -10 m/s²
- All robots are fixed in position above the base plane by their base link
- Collision is disabled between robots and specimens to allow free pipette movement