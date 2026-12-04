
# SAV-IHA | Fixed-Wing UAV Engineering Project

![SOLIDWORKS](https://img.shields.io/badge/SOLIDWORKS-CAD-red)
![CFD](https://img.shields.io/badge/Engineering-CFD-blue)
![FEA](https://img.shields.io/badge/Engineering-FEA-orange)
![XFLR5](https://img.shields.io/badge/Aerodynamics-XFLR5-green)
![TEKNOFEST](https://img.shields.io/badge/TEKNOFEST-2026-purple)
![Status](https://img.shields.io/badge/Status-Digital%20Design-yellow)

## Project Overview

SAV-IHA is a fixed-wing unmanned aerial vehicle (UAV) engineering project developed as part of a university engineering team for the TEKNOFEST 2026 competition.

The aircraft features a twin-boom configuration, a rear-mounted pusher propulsion arrangement, and an internally structured wing assembly.

The project involved mechanical design, three-dimensional CAD modeling, preliminary aerodynamic analysis, computational fluid dynamics (CFD), finite element analysis (FEA), and system integration planning.

This repository documents the digital engineering work completed during the design and technical proposal stage.

![Fixed-Wing UAV](Images/fixed-wing-isometric-render.jpg)

---

## Project Information

| Parameter | Description |
|---|---|
| Project | SAV-IHA |
| Aircraft Type | Fixed-Wing UAV |
| Competition | TEKNOFEST 2026 |
| Airframe Configuration | Twin-Boom |
| Propulsion Configuration | Pusher |
| Investigated Airfoil | MH32 |
| Engineering Disciplines | Mechatronics and Aerospace Engineering |
| CAD Software | SOLIDWORKS |
| Aerodynamic Analysis | XFLR5 and SOLIDWORKS Flow Simulation |
| Structural Analysis | SOLIDWORKS Simulation |
| Development Stage | Digital Design and Preliminary Simulation |
| Physical Prototype | Not Manufactured |
| Flight Testing | Not Conducted |

---

## Engineering Development

The engineering development process included:

- Preliminary aircraft configuration development.
- Airfoil characterization and aerodynamic investigation.
- Three-dimensional mechanical design.
- Internal wing structural modeling.
- Aircraft assembly development.
- Mass properties and center-of-mass evaluation.
- Computational fluid dynamics studies.
- Preliminary static structural analysis.
- Technical proposal documentation.

---

## 1. Three-Dimensional CAD Design

The aircraft was modeled in SOLIDWORKS as a complete digital assembly.

The mechanical design incorporated the fuselage, wings, control surfaces, twin-boom tail arrangement, propulsion mounting, and landing gear.

### Aircraft Assembly

![Aircraft CAD Assembly](Images/fixed-wing-cad-assembly.jpg)

### Rear Assembly View

![Aircraft Rear Assembly](Images/fixed-wing-rear-assembly.jpg)

---

## 2. Internal Structural Modeling

The digital assembly includes internal wing structural components and airframe assembly details.

The structural modeling process considered the arrangement of wing ribs, longitudinal structural members, and their integration with the overall aircraft geometry.

![Internal Wing Rib Structure](Images/wing-internal-rib-structure.jpg)

The internal structural configuration was developed as part of the preliminary mechanical design process.

---

## 3. Mass Properties Evaluation

SOLIDWORKS Mass Properties was used to investigate the digital assembly's:

- Calculated mass.
- Center of mass.
- Principal axes of inertia.
- Principal moments of inertia.
- Overall moments of inertia.

![Aircraft Mass Properties](Images/aircraft-mass-properties.jpg)

The displayed values correspond to the CAD configuration used during the study. They should not be interpreted as experimentally verified aircraft specifications or final takeoff mass.

---

## 4. Preliminary Aerodynamic Analysis

XFLR5 was used to investigate the aerodynamic characteristics of the MH32 airfoil.

The preliminary aerodynamic study included:

- Lift coefficient characteristics.
- Drag coefficient characteristics.
- Lift-to-drag relationships.
- Lift coefficient versus angle of attack.
- Pitching moment coefficient characteristics.
- Boundary-layer transition characteristics.

![MH32 Airfoil Polar Analysis](Images/mh32-airfoil-polar-analysis.jpg)

These results represent preliminary numerical airfoil analysis under the selected simulation conditions.

---

## 5. Computational Fluid Dynamics (CFD)

SOLIDWORKS Flow Simulation was used to investigate preliminary airflow behavior around the aircraft geometry.

The studies included surface pressure distribution, velocity contours, and external airflow trajectories.

### 5.1 Surface Pressure Distribution

The surface pressure visualization illustrates the calculated pressure distribution across the aircraft geometry under the modeled flow conditions.

![CFD Surface Pressure Distribution](Images/cfd-surface-pressure-distribution.jpg)

### 5.2 Airfoil Velocity Contours

Velocity contours were generated to visualize local airflow behavior around the wing section and its downstream wake.

![CFD Airfoil Velocity Contours](Images/cfd-airfoil-velocity-contours.jpg)

### 5.3 Aircraft Flow Trajectories

Flow trajectories were generated to visualize external airflow around the complete aircraft assembly.

![CFD Aircraft Flow Trajectories](Images/cfd-aircraft-flow-trajectories.jpg)

### CFD Limitations

The presented CFD results are preliminary numerical visualizations.

Their accuracy depends on the computational domain, mesh resolution, boundary conditions, turbulence modeling, and numerical convergence.

Experimental aerodynamic validation and mesh-independence verification are not documented in this repository.

---

## 6. Finite Element Analysis (FEA)

A preliminary static structural study was conducted using SOLIDWORKS Simulation.

The study was intended to investigate the structural response of the modeled aircraft configuration under a selected numerical load case.

### Von Mises Stress Distribution

![FEA Von Mises Stress](Images/fea-von-mises-stress.jpg)

The visualization presents the calculated von Mises stress distribution for the modeled load case.

The displayed deformation is scaled for visualization and does not represent the actual deformation magnitude.

### Structural Analysis Limitations

The numerical results depend on:

- Assigned material properties.
- Applied loads.
- Structural constraints.
- Component connections.
- Mesh resolution.
- Simulation assumptions.

Physical structural testing was not conducted. Therefore, the results should not be interpreted as certification of structural integrity or flightworthiness.

---

## Technical Skills Demonstrated

| Engineering Discipline | Technical Skills |
|---|---|
| Mechanical Design | Aircraft geometry and mechanical assembly design |
| CAD | SOLIDWORKS part and assembly modeling |
| Structural Modeling | Internal wing and airframe representation |
| Aerodynamics | Preliminary airfoil characterization |
| CFD | External airflow and pressure visualization |
| FEA | Static structural stress analysis |
| Mass Properties | Center-of-mass and inertia evaluation |
| CAE | Numerical engineering simulation |
| Systems Engineering | Preliminary aircraft system integration planning |
| Technical Documentation | Engineering visualization and proposal documentation |

---

## Software and Engineering Tools

| Software | Application |
|---|---|
| SOLIDWORKS | Mechanical design and 3D CAD modeling |
| SOLIDWORKS Simulation | Preliminary finite element analysis |
| SOLIDWORKS Flow Simulation | Computational fluid dynamics |
| XFLR5 | Preliminary airfoil aerodynamic analysis |

---

## Project Status

| Development Activity | Status |
|---|---|
| Aircraft Configuration Design | Completed |
| 3D CAD Modeling | Completed |
| Internal Structural Modeling | Completed |
| Mass Properties Evaluation | Preliminary Study Completed |
| Airfoil Analysis | Preliminary Study Completed |
| CFD Analysis | Preliminary Study Completed |
| FEA Analysis | Preliminary Study Completed |
| Physical Manufacturing | Not Conducted |
| Flight Testing | Not Conducted |
| Autonomous System Implementation | Not Validated |

The project was developed for the TEKNOFEST 2026 technical proposal stage.

The technical proposal did not advance beyond the competition review stage. Consequently, the aircraft was not physically manufactured or flight-tested.

This repository presents the completed digital design work and preliminary numerical engineering studies.

---

## Repository Structure

```text
SAV-IHA/
├── CAD/
├── Images/
│   ├── aircraft-mass-properties.jpg
│   ├── cfd-aircraft-flow-trajectories.jpg
│   ├── cfd-airfoil-velocity-contours.jpg
│   ├── cfd-surface-pressure-distribution.jpg
│   ├── fea-von-mises-stress.jpg
│   ├── fixed-wing-cad-assembly.jpg
│   ├── fixed-wing-isometric-render.jpg
│   ├── fixed-wing-rear-assembly.jpg
│   ├── mh32-airfoil-polar-analysis.jpg
│   └── wing-internal-rib-structure.jpg
├── docs/
└── README.md
```

### Directory Description

| Directory | Purpose |
|---|---|
| CAD/ | Intended for CAD source files and engineering models |
| Images/ | CAD screenshots and numerical simulation visualizations |
| docs/ | Intended for technical reports and engineering documentation |
| README.md | Project overview and engineering documentation |

Additional source models and technical documents may be included when available and authorized for public distribution.

---

## Engineering Experience

This project provided practical experience in integrating mechanical design, aerodynamic analysis, structural simulation, and engineering documentation within a multidisciplinary university engineering environment.

The project demonstrates the application of CAD and CAE tools throughout the preliminary development process of a fixed-wing unmanned aerial vehicle.

---

## Team and Attribution

Developed as part of a university engineering team participating in the TEKNOFEST 2026 technical proposal process.

This repository is maintained as part of a professional mechatronics and UAV engineering portfolio.

---

## References and Engineering Tools

- [SOLIDWORKS](https://www.solidworks.com/)
- [SOLIDWORKS Simulation](https://www.solidworks.com/product/solidworks-simulation)
- [SOLIDWORKS Flow Simulation](https://www.solidworks.com/product/solidworks-flow-simulation)
- [XFLR5](https://www.xflr5.tech/)
- [TEKNOFEST](https://www.teknofest.org/)

---

**Project Category:** Fixed-Wing UAV | Mechanical Design | Aerodynamics | CFD | FEA | CAD/CAE | Mechatronics Engineering
