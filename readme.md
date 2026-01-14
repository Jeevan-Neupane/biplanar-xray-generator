# DRR Generation from CT (MetaImage)

Generate Digitally Reconstructed Radiographs (DRRs) from CT volumes in MetaImage format (.mhd + .raw). This C++ pipeline simulates X-ray projections using ray-marching through volumetric CT data.

## Features

- MetaImage (.mhd/.raw) format support
- Configurable projection axes (+X, -X, +Y, -Y, +Z, -Z)
- Default AP (Anteroposterior) and Lateral views
- Trilinear interpolation for smooth sampling
- Beer-Lambert attenuation model
- PNG output via stb_image_write

## Quick Start

### Prerequisites

- CMake ≥ 3.10
- C++17 compiler (GCC/Clang/MSVC)

### Build

```bash
mkdir build
cd build
cmake ..
make
```

Executable: `build/drr_gen`

### Usage

**Generate default views (AP + Lateral):**
```bash
./build/drr_gen mhd_files/patient_01/patient_01.mhd
```

**Generate single axis view:**
```bash
./build/drr_gen mhd_files/patient_01/patient_01.mhd +Z
```

Valid axes: `+X` `-X` `+Y` `-Y` `+Z` `-Z`

## Data Organization

**Input:** Place MetaImage pairs in subdirectories
```
mhd_files/
└── patient_01/
    ├── patient_01.mhd
    └── patient_01.raw
```

**Output:** Generated automatically
```
outputs/
└── patient_01/
    ├── AP.png
    └── Lat.png
```

## MetaImage Format

Required header fields in `.mhd` file:
- `DimSize` - Volume dimensions (nx, ny, nz)
- `ElementSpacing` - Voxel size (mm)
- `Offset` - Origin coordinates
- `TransformMatrix` - Orientation (supports non-identity)
- `ElementType` - Data type (e.g., MET_SHORT)
- `ElementDataFile` - Raw data filename

## How It Works

1. **Load Volume** - Parse MHD header and load raw voxel data
2. **Setup Camera** - Position virtual X-ray source and detector
3. **Ray Marching** - Cast rays from detector through volume to source
4. **Attenuation** - Convert HU to linear attenuation coefficient (μ)
5. **Integration** - Accumulate attenuation: I = I₀ exp(-∫ μ(s) ds)
6. **Post-process** - Normalize and optionally invert intensity
7. **Export** - Save as 8-bit PNG

## Architecture

**Core Components:**
- [CTVolume](src/CTVolume.cpp) - Volume loading, interpolation, transforms
- [XRayCamera](src/XRayCamera.cpp) - Projection geometry and detector setup
- [RayMarcher](src/RayMarcher.cpp) - Ray-box intersection and attenuation
- [DRRGenerator](src/DRRGenerator.cpp) - Pipeline orchestration and output
- [main.cpp](src/main.cpp) - CLI and view generation

**Headers:**
- [include/CTVolume.h](include/CTVolume.h)
- [include/XRayCamera.h](include/XRayCamera.h)
- [include/RayMarcher.h](include/RayMarcher.h)
- [include/DRRGenerator.h](include/DRRGenerator.h)
- [include/MathUtils.h](include/MathUtils.h)

**Libraries:**
- [libs/stb_image_write.h](libs/stb_image_write.h) - PNG export

## Configuration

**In [src/main.cpp](src/main.cpp):**
- `RAY_STEP_SIZE` - Ray marching step (0.0 = auto, uses min voxel spacing)
- `OUTPUT_PNG` - Enable/disable PNG export

**In [src/XRayCamera.cpp](src/XRayCamera.cpp):**
- `SOURCE_DISTANCE_FROM_CT` - Source-to-isocenter distance
- `DETECTOR_DISTANCE_FROM_CT` - Detector-to-isocenter distance
- `DETECTOR_ROWS` / `DETECTOR_COLS` - Detector resolution
- `DETECTOR_PIXEL_SIZE` - Physical pixel size (mm)

**In [src/DRRGenerator.cpp](src/DRRGenerator.cpp):**
- `INVERT_INTENSITY` - Toggle intensity inversion

## Customization

- **Detector geometry:** Edit constants in [XRayCamera.cpp](src/XRayCamera.cpp)
- **Attenuation model:** Modify [RayMarcher::huToMu](src/RayMarcher.cpp)
- **Post-processing:** Extend [DRRGenerator::postProcess](src/DRRGenerator.cpp)
- **Step size:** Set `RAY_STEP_SIZE` in [main.cpp](src/main.cpp)

## Technical Notes

- HU-to-μ conversion uses linear water-based approximation
- Trilinear interpolation for sub-voxel sampling
- Supports arbitrary orientation via direction matrix
- Auto step size uses minimum voxel spacing for accuracy

