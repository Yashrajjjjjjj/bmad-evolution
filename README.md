# BMAD Evolution: Complete Documentation

A comprehensive guide to BMAD (Beam Modelling And Dynamics) from version 1.0 to the latest 5.1.3, documenting features, changes, installation, and expansion pack integration.

## Table of Contents

1. [Introduction](#introduction)
2. [Version History](#version-history)
3. [Installation Guide](#installation-guide)
4. [Expansion Pack Integration](#expansion-pack-integration)
5. [Version-Specific Features](#version-specific-features)
6. [Migration Guide](#migration-guide)
7. [Additional Resources](#additional-resources)

## Introduction

BMAD is a software library for charged particle and X-ray simulations in accelerators and storage rings. This repository provides comprehensive documentation of BMAD's evolution from its first version to the current release.

## Version History

### BMAD 1.0 (Initial Release)
**Release Date:** 2005

**Core Features:**
- Basic beam dynamics simulation
- Linear optics calculations
- Simple element library (drift, quadrupole, dipole)
- Text-based configuration files
- Basic particle tracking

**Installation:**
```bash
# BMAD 1.0 Installation (Historical)
tar -xzf bmad-1.0.tar.gz
cd bmad-1.0
make all
```

### BMAD 2.0 - 2.5 Series
**Release Period:** 2006-2008

**Major Additions:**
- Enhanced particle tracking algorithms
- Improved element library
- Introduction of Tao (Turn-by-turn Analysis and Optimization)
- Support for X-ray simulations
- Multi-particle tracking capabilities

**Key Changes in 2.5:**
- Performance optimizations
- Enhanced lattice file format
- Improved memory management

### BMAD 3.0 - 3.5 Series
**Release Period:** 2009-2012

**Revolutionary Features:**
- Complete rewrite of core algorithms
- Introduction of PTC (Polymorphic Tracking Code) integration
- Advanced nonlinear dynamics
- Space charge effects simulation
- Enhanced GUI tools

**Installation (3.x series):**
```bash
# Prerequisites
export ACC_ROOT_DIR=/path/to/accelerator/libraries

# Build
make clean
make all
make install
```

### BMAD 4.0 - 4.5 Series
**Release Period:** 2013-2018

**Major Enhancements:**
- Multi-threading support
- Enhanced Python bindings (PyBMAD)
- Improved wake field calculations
- Advanced beam-beam interaction models
- Lattice optimization tools

**Notable 4.5 Features:**
- GPU acceleration support (experimental)
- Enhanced Tao functionality
- Improved documentation system
- Better error handling

### BMAD 5.0 Series
**Release Period:** 2019-2023

**Modern Features:**
- Full Python 3 compatibility
- Advanced machine learning integration
- Cloud computing support
- Enhanced visualization tools
- Containerization support

**Installation (5.0+):**
```bash
# Using conda (recommended)
conda install -c conda-forge bmad

# From source
git clone https://github.com/bmad-sim/bmad-ecosystem.git
cd bmad-ecosystem
source bmad_dist_build_system
./build_distribution -python
```

### BMAD 5.1.x (Current Series)
**Current Version:** 5.1.3

**Latest Features:**
- Enhanced performance optimizations
- Improved memory management
- Better integration with Jupyter notebooks
- Advanced beam diagnostics
- Real-time simulation capabilities

## Installation Guide

### System Requirements

**Minimum Requirements:**
- Linux, macOS, or Windows (with WSL2)
- GCC 7.0+ or Intel compiler
- 4 GB RAM minimum (8 GB recommended)
- Python 3.7+ (for Python bindings)

**Recommended Requirements:**
- 16 GB RAM or more
- Multi-core processor
- SSD storage for better performance

### Current Installation (BMAD 5.1.3)

#### Method 1: Conda Package Manager (Recommended)
```bash
# Create a new environment
conda create -n bmad python=3.9
conda activate bmad

# Install BMAD
conda install -c conda-forge bmad
```

#### Method 2: From Source
```bash
# Clone the repository
git clone https://github.com/bmad-sim/bmad-ecosystem.git
cd bmad-ecosystem

# Set up environment
source bmad_dist_build_system

# Configure build
./configure --prefix=/usr/local/bmad

# Build and install
make -j4
make install
```

#### Method 3: Docker Container
```bash
# Pull the official BMAD container
docker pull bmadsim/bmad:latest

# Run interactive session
docker run -it bmadsim/bmad:latest
```

### Verification
```bash
# Test installation
python -c "import bmad; print(bmad.__version__)"
tao --version
```

## Expansion Pack Integration

BMAD supports various expansion packs that extend its functionality:

### Core Expansion Packs

#### 1. Tao (Turn-by-turn Analysis and Optimization)
- **Purpose:** Interactive beam dynamics analysis
- **Integration:** Built into BMAD 3.0+
- **Usage:** `tao -init example.tao`

#### 2. PTC Integration
- **Purpose:** Polymorphic tracking with BMAD
- **Available:** BMAD 3.0+
- **Usage:** Set `bmad_com%use_ptc = .true.`

#### 3. Wake Field Library
- **Purpose:** Advanced wake field calculations
- **Integration:** BMAD 4.0+
- **Configuration:** Wake field files in lattice directory

#### 4. Space Charge Package
- **Purpose:** Space charge effect simulations
- **Available:** BMAD 3.5+
- **Usage:** Enable in tracking parameters

### Third-Party Integrations

#### PyBMAD (Python Interface)
```python
# Example PyBMAD usage
import bmad

# Create lattice
lat = bmad.Lattice('example.bmad')

# Track particles
orbit = bmad.closed_orbit(lat)
```

#### Machine Learning Integration (5.0+)
```python
# ML-enhanced optimization
from bmad.ml import optimize_lattice

result = optimize_lattice(lattice, target_parameters)
```

## Version-Specific Features

### Key Features by Version

| Feature | Version Introduced | Notes |
|---------|-------------------|-------|
| Basic Tracking | 1.0 | Initial implementation |
| Tao Integration | 2.0 | Interactive analysis tool |
| PTC Integration | 3.0 | Advanced tracking algorithms |
| Python Bindings | 4.0 | PyBMAD introduction |
| Multi-threading | 4.0 | Parallel processing support |
| GPU Support | 4.5 | Experimental CUDA support |
| Python 3 Support | 5.0 | Modern Python compatibility |
| ML Integration | 5.0 | Machine learning tools |
| Jupyter Integration | 5.1 | Enhanced notebook support |

### Deprecated Features

- **Text-only configuration (1.0-2.0):** Replaced by enhanced lattice format
- **Old Python 2 bindings (4.0-4.5):** Superseded by Python 3 bindings
- **Legacy GUI tools (3.0-3.5):** Replaced by modern web-based interfaces

## Migration Guide

### Upgrading from 4.x to 5.x

1. **Python Compatibility:**
   ```bash
   # Update Python environment
   conda update python=3.9
   ```

2. **Code Changes:**
   ```python
   # Old (4.x)
   import bmad_python as bmad
   
   # New (5.x)
   import bmad
   ```

3. **Configuration Updates:**
   - Update lattice files for new syntax
   - Review wake field file formats
   - Update Tao initialization files

### Common Migration Issues

1. **Python Path Issues:** Ensure PYTHONPATH includes BMAD libraries
2. **Library Dependencies:** Update all dependent libraries
3. **Configuration Files:** Convert old format files using provided tools

## Additional Resources

### Official Documentation
- [BMAD Manual](https://www.classe.cornell.edu/~dcs/bmad/)
- [API Reference](https://www.classe.cornell.edu/~dcs/bmad/api/)
- [Tao Manual](https://www.classe.cornell.edu/~dcs/bmad/tao/)

### Community Resources
- [BMAD User Forum](https://github.com/bmad-sim/bmad-ecosystem/discussions)
- [Example Repositories](https://github.com/bmad-sim/examples)
- [Community Wiki](https://github.com/bmad-sim/bmad-ecosystem/wiki)

### Development
- [Source Code](https://github.com/bmad-sim/bmad-ecosystem)
- [Issue Tracker](https://github.com/bmad-sim/bmad-ecosystem/issues)
- [Contributing Guide](https://github.com/bmad-sim/bmad-ecosystem/blob/master/CONTRIBUTING.md)

### Version-Specific Examples

#### BMAD 1.0 Example (Historical)
```fortran
! Simple lattice definition (1.0 style)
parameter[geometry] = open
parameter[particle] = electron

d1: drift, l = 1.0
q1: quadrupole, l = 0.5, k1 = 0.5

line: (d1, q1, d1)
use, line
```

#### BMAD 5.1.3 Example (Current)
```python
# Modern Python interface
import bmad

# Create lattice
lat = bmad.Lattice("""
parameter[geometry] = open
parameter[particle] = electron
parameter[E_tot] = 1e9

d1: drift, l = 1.0
q1: quadrupole, l = 0.5, k1 = 0.5

line: (d1, q1, d1)
use, line
""")

# Perform tracking
orbit = lat.closed_orbit()
twiss = lat.twiss()
```

## Version Changelog Summary

### Recent Changes (5.1.0 → 5.1.3)

**5.1.3 (Latest)**
- Bug fixes in space charge calculations
- Improved Jupyter notebook integration
- Performance optimizations for large lattices
- Enhanced error reporting

**5.1.2**
- Fixed Python binding memory leaks
- Updated Tao GUI components
- Improved cross-platform compatibility

**5.1.1**
- Enhanced wake field calculations
- Better GPU acceleration support
- Improved documentation

**5.1.0**
- Major performance improvements
- New machine learning optimization tools
- Enhanced Python API

---

## Contributing

This documentation is maintained by the BMAD community. To contribute:

1. Fork this repository
2. Create a feature branch
3. Submit a pull request

For questions or suggestions, please open an issue.

## License

This documentation follows the same license as BMAD itself. See the main BMAD repository for details.
