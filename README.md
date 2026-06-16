# toyota-hilux-bpillar-crashworthiness
# Toyota Hilux B-Pillar Crashworthiness Study
## Automotive Dynamics & Safety — MSc Module
### University of Hertfordshire | 2025

## Overview
Structural design, FEA simulation, and redesign of a Toyota 
Hilux B-pillar to optimise crashworthiness under side-impact 
loading conditions. This project covers the full engineering 
cycle from initial CAD modelling through FEA analysis to 
iterative redesign and performance comparison.

## Vehicle
**Toyota Hilux Double Cab**
- Overall height: 1,815 mm
- B-pillar height: ~1,250 mm (floor to roof rail)
- B-pillar base thickness: 80–100 mm
- Wall thickness (original): 1.2 mm

## Tools Used
- **Fusion 360** — B-pillar CAD modelling
- **ANSYS Mechanical 2024 R2** — Static structural FEA
- **ANSYS Fatigue Tool** — Fatigue life analysis
- **MATLAB** — Results comparison and visualisation

## Material Properties
**Original Design — DP780 Dual Phase Steel (AHSS):**
| Property | Value |
|----------|-------|
| Density | 7,800 kg/m³ |
| Young's Modulus | 210 GPa |
| Yield Strength | 780 MPa |
| Max Tensile Strength | 1,000 MPa |

**Redesigned B-Pillar — AHSS:**
| Property | Value |
|----------|-------|
| Density | 7,850 kg/m³ |
| Young's Modulus | 210 GPa |
| Yield Strength | 600 MPa |
| Max Tensile Strength | 980 MPa |

## FEA Methodology
- **Load:** 500 N lateral impact force at B-pillar mid-height
- **Boundary conditions:** Fixed support at floor and roof 
  junctions to simulate chassis connections
- **Mesh size:** 5 mm (validated through mesh sensitivity 
  analysis — refinement below 5mm changed results by <10%)
- **Analysis types:** Static structural, fatigue life, 
  damage, safety factor

## Redesign Strategy
After initial FEA evaluation, the B-pillar was redesigned in 
Fusion 360 with:
- Reinforced cross-sectional curvature for improved load 
  distribution
- Additional inner channelling to reduce stress concentration
- Gradually tapered joints to reduce abrupt deformation 
  under lateral impact
- Overall height ~270mm, base thickness ~50mm maintained 
  per Toyota Hilux OEM requirements

## Results Comparison

| Parameter | Original Design | Redesigned B-Pillar | Improvement |
|-----------|----------------|---------------------|-------------|
| Max Von Mises Stress | 425 MPa | 312 MPa | 26.6% reduction |
| Max Deformation | 8.4 mm | 5.7 mm | 32.1% reduction |
| Safety Factor | 1.17 | 1.55 | 32.5% increase |
| Energy Absorption | Moderate | High | Significant |
| Structural Integrity | Fair | Excellent | Major improvement |

## Key Findings
- B-pillar midsection identified as critical stress 
  concentration zone
- Original design sustained collision without catastrophic 
  failure — max stress 410 MPa below ultimate tensile strength
- Energy absorption: 486 Joules measured in original design
- Redesigned pillar: stress reduced below AHSS yield 
  threshold with deformation reduced by over one-third
- Fatigue analysis confirmed adequate life under cyclic 
  loading conditions

## Results

### Original B-Pillar CAD
![Original CAD](original-bpillar-cad.png)

### ANSYS Mesh
![Mesh](ansys-mesh.png)

### Von Mises Stress — Original
![Stress Original](stress-original.png)

### Total Deformation — Original
![Deformation](deformation.png)

### Safety Factor
![Safety Factor](safety-factor.png)

### Redesigned B-Pillar
![Redesigned CAD](redesigned-bpillar.png)

### Von Mises Stress — Redesigned
![Stress Redesigned](stress-redesigned.png)

### MATLAB Comparison Chart
![Comparison](matlab-comparison.png)

## Conclusions
The redesigned B-pillar demonstrated significant improvements 
across all evaluated metrics — confirming that internal 
geometry optimisation and cross-sectional curvature 
refinement effectively improve crashworthiness while 
remaining within practical manufacturing constraints.

## Skills Demonstrated
- Automotive structural CAD (Fusion 360)
- Static structural FEA (ANSYS Mechanical)
- Mesh sensitivity analysis and validation
- Fatigue and damage analysis
- Iterative design optimisation
- Results comparison and data visualisation (MATLAB)
- Crashworthiness engineering principles
