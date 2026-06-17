# Hydraulic & Brake Systems — Design + FEA Portfolio

Three production-style **fluid-power / brake components** designed in CAD and validated with
**structural & thermal FEA** plus closed-form hand calculations. Modeled parametrically in
**FreeCAD (Part API, Python)**; FEA run in the bundled **CalculiX** solver and checked against
**thick-wall (Lamé)** and **force-balance** theory.

> Theme of this work: *let the analysis find the weak link, then redesign.* On the valve block,
> an FEA-driven redesign cut peak stress **37 %** and raised the factor of safety **1.3 → 2.0**.

---

## Components

### 1 · Hydraulic Valve Block (manifold)
A ported control-valve body — the kind used in mobile-equipment and brake-actuation hydraulic
circuits — with cross-drilled flow galleries, a spool bore, and threaded work ports.

| Front | Right | Section (internal galleries) | Cutaway |
|---|---|---|---|
| ![](images/2D/valve_front.png) | ![](images/2D/valve_right.png) | ![](images/2D/valve_INSIDE_section.png) | ![](images/2D/valve_body_cutaway.png) |

**FEA — von Mises under port pressure:**
![](images/2D/valve_FEM_stress.png)

| Item | Value |
|---|---|
| Working pressure | 210 bar (21 MPa) design |
| Body material | Ductile iron / steel manifold |
| Validation | CalculiX von Mises vs. thick-wall Lamé hand-calc |
| FEA-driven redesign | wall + fillet revision → peak stress **−37 %**, FOS **1.3 → 2.0** |

### 2 · Hydraulic Cylinder
Double-acting cylinder — barrel, rod, piston, end caps, ports — sized from pressure × bore.

| Outside | Section |
|---|---|
| ![](images/2D/cyl_front.png) | ![](images/2D/cylinder_SECTION.png) |

| Item | Value |
|---|---|
| Bore / rod | sized for design load at 210 bar |
| Check | barrel hoop stress (thin/thick-wall), rod buckling (Euler) |
| Seals | rod & piston seal glands modeled |

### 3 · Spring-Applied Hydraulically-Released (SAHR) Brake Actuator
A fail-safe parking/emergency brake actuator: springs apply the brake, hydraulic pressure
releases it — standard on construction & highway machinery.

| Outside | Cross-section |
|---|---|
| ![](images/2D/sahr_front.png) | ![](images/2D/sahr_cross_section.png) |

| Item | Value |
|---|---|
| Principle | Spring-apply / pressure-release (fail-safe) |
| Analysis | spring-force vs. release-pressure balance, piston area sizing |
| FEA | housing stress under release pressure |

---

## Engineering methods demonstrated
- **3D parametric CAD** of pressure-containing parts (bores, galleries, glands, ports)
- **FEA** (CalculiX): meshing, constraints, pressure loads, von Mises evaluation
- **Hand-calc validation:** thick-wall Lamé, hoop stress, Euler buckling, spring/pressure balance
- **Thermal FEA** of the valve (conduction, 90 °C fluid)
- **Design-improvement loop:** identify peak-stress site → revise geometry → re-run → quantify gain

## Repository layout
```
cad/        build scripts (*.py) + CAD models (*.FCStd) for valve, cylinder, SAHR
images/3D/  isometric renders
images/2D/  orthographic views, sections, cutaways, FEA contour
analysis/   FEA + hand-calc notes
BOM.md      bill of materials
```

## Reproduce
```bash
freecadcmd cad/hydraulic_valve_body.py   # build the valve
freecadcmd cad/valve_fem.py              # run structural FEA
freecadcmd cad/thermal_valve.py          # run thermal FEA
```

---
*Designed & analyzed by **Madhukar Reddy Janga** — Mechanical Design Engineer.*
