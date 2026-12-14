# 3D FinFET Fabrication and TCAD Process Simulation

![Domain](https://img.shields.io/badge/Domain-Semiconductor%20Fabrication-blue)
![Technology](https://img.shields.io/badge/Technology-FinFET-green)
![Simulation](https://img.shields.io/badge/Simulation-3D%20TCAD-red)
![Layout](https://img.shields.io/badge/Layout-OASIS-orange)

## Project Overview

This project focuses on the three-dimensional process simulation
of a dual-fin Fin Field-Effect Transistor (FinFET), covering
semiconductor fabrication from initial fin formation to
Metal-1 interconnect integration.

The project investigates the influence of fabrication parameters
on device geometry, spacer critical dimensions, fin sidewall
profiles and source/drain epitaxial growth.

The fabrication sequence is visualized using 3D structures
and cross-sectional views.

## Project Objectives

- Develop a complete 3D FinFET fabrication process flow.
- Understand advanced semiconductor manufacturing techniques.
- Analyze spacer critical dimension (CD) loss.
- Investigate the effect of etch rate and fin height.
- Study fin sidewall angles and etch anisotropy.
- Analyze source/drain epitaxial growth.
- Implement contact formation and Metal-1 metallization.

## Target Device Specifications

| Parameter | Value |
|---|---|
| Device Architecture | Dual-fin FinFET |
| Number of Fins | 2 |
| Target Fin Width | 10 nm |
| Target Fin Height | 35 nm |
| Approximate Fin Separation | 50 nm |
| Target Spacer Thickness | 3 nm |
| Sidewall Angles Studied | 65°, 75°, 85° |
| Layout Format | OASIS |
| Interconnect | Copper Metal-1 |
| Barrier Material | TaN |

## Fabrication Process Flow

```mermaid
flowchart TD
    A[Substrate Preparation] --> B[Hard Mask Deposition]
    B --> C[Fin Lithography]
    C --> D[Anisotropic Fin Etching]
    D --> E[Deposition and CMP]
    E --> F[Spacer and Gate Processing]
    F --> G[Gate Lithography and Etching]
    G --> H[Fin Reveal]
    H --> I[Profile Engineering]
    I --> J[Source and Drain Epitaxy]
    J --> K[Interlayer Dielectric Deposition]
    K --> L[Contact Formation]
    L --> M[Metal-1 Patterning]
    M --> N[TaN Barrier Deposition]
    N --> O[Copper Filling]
    O --> P[Final CMP]
    P --> Q[Completed 3D FinFET Structure]
```

## Fabrication Techniques

### 1. Fin Formation

- Hard mask deposition
- Fin lithography
- Anisotropic etching
- Photoresist stripping
- Fin height and width definition
- Trench formation

### 2. Deposition and Planarization

- Isotropic deposition
- Anisotropic deposition
- Chemical Mechanical Planarization (CMP)
- Dielectric layer formation

### 3. Gate and Spacer Engineering

- Gate material deposition
- Gate mask patterning
- Directional gate etching
- Sidewall spacer formation
- Spacer critical dimension control
- Fin reveal processing

### 4. Source/Drain Engineering

- Ellipsoidal etching
- Chamfer etching
- Ellipsoidal deposition
- Selective epitaxial growth
- Raised source/drain formation

### 5. Contact Formation

- Interlayer dielectric deposition
- Contact lithography
- Contact hole etching
- Contact metal deposition
- Chemical Mechanical Planarization

### 6. Metal-1 Interconnect Formation

- Silicon nitride layer deposition
- Interlayer dielectric deposition
- Metal-1 lithography
- Trench etching
- TaN barrier deposition
- Copper seed deposition and filling
- Final CMP

## Process Parameter Analysis

### Effect of Etch Rate on Spacer CD Loss

The spacer critical dimension loss was investigated by
varying the etch rate.

CD loss is defined as:

Delta CD = Initial CD - Final CD

The reported simulation trend indicates that increasing
the etch rate increases spacer CD loss due to lateral
erosion of the spacer profile.

### Effect of Fin Height on Spacer CD

The effect of fin height was investigated while maintaining
a constant spacer deposition thickness.

The simulation results indicate:

- Increased fin height results in greater spacer CD loss.
- Remaining spacer thickness decreases with fin height.
- Excessive spacer loss can compromise dimensional control.

### Effect of Etch Ratio on Fin Sidewall Angle

The etch ratio is defined as the ratio of vertical etching
to lateral etching.

| Sidewall Angle | Calculated Etch Ratio |
|---|---:|
| 65° | 2.16 |
| 75° | 3.95 |
| 85° | 11.35 |

A higher etch ratio produces a more vertical fin sidewall,
whereas a lower ratio produces a more tapered fin profile.

### Effect of Epitaxial Growth Rate

The source/drain geometry was investigated under different
epitaxial growth conditions.

| Growth Condition | Observed Geometry |
|---|---|
| Low Growth Rate | Smaller source/drain region |
| Normal Growth Rate | Raised source/drain structure |
| High Growth Rate | Expanded, rounded profile |
| Excessive Growth | Potential merging of adjacent regions |

The study highlights the importance of controlling epitaxial
growth to maintain the desired source/drain geometry and
limit potential parasitic capacitance.

## Key Achievements

- Developed a multi-step 3D FinFET fabrication process flow.
- Simulated a dual-fin transistor structure.
- Investigated spacer critical dimension variation.
- Analyzed the relationship between fin height and CD loss.
- Characterized fin sidewall profiles at different etch ratios.
- Investigated source/drain epitaxial growth variations.
- Implemented contact and Metal-1 interconnect formation.
- Visualized intermediate and final fabrication structures.

## Technical Skills

- Semiconductor Process Technology
- TCAD Process Simulation
- FinFET Technology
- Semiconductor Device Fabrication
- 3D Process Modeling
- Semiconductor Layout
- Photolithography
- Isotropic and Anisotropic Etching
- Thin Film Deposition
- Chemical Mechanical Planarization
- Critical Dimension Metrology
- Selective Epitaxial Growth
- Process Parameter Analysis
- FEOL, MOL and BEOL Process Integration
- Copper Interconnect Technology
- OASIS Layout Format


## Repository Contents

| File | Description |
|---|---|
| FinFET_Process_Simulation_Report.pdf | Detailed fabrication process, 3D structures and process parameter analysis |
| FinFET_Device_Layout.oas | FinFET device layout in OASIS format |
| README.md | Project documentation |

## Project Files

- [Detailed FinFET Process Simulation Report](FinFET_Process_Simulation_Report.pdf)
- [FinFET OASIS Layout File](FinFET_Device_Layout.oas)


## Future Work

- Optimize fin geometry and spacer dimensions.
- Investigate fabrication process variability.
- Optimize source/drain epitaxial growth.
- Perform electrical device simulations.
- Extract Id-Vg and Id-Vd characteristics.
- Investigate threshold voltage and subthreshold swing.
- Analyze short-channel effects and DIBL.
- Evaluate parasitic resistance and capacitance.

## Author

**Manax Anand**

Indian Institute of Technology Gandhinagar (IITGN)

Semiconductor Technology | IC Fabrication | TCAD

