# I Beam Analysis

A repository containing finite element analysis (FEA) models, CAD parts, and simulation project files for engineering components like I-beams and bicycle crank arms.

## Project Structure

- `I beam analysis not good.wbpj` - Main ANSYS project file containing simulation workflows and setups.
- `I beam analysis not good_files/` - Directory containing solver data, design points, project caches, and mechanical output files (`.rst`, `.xml`, `.out`).
- `I Beam FEA.STEP` - STEP exchange file for the I-beam FEA geometry.
- `Bicycle Crank Arm.SLDPRT` - SolidWorks part file for the bicycle crank arm.

## Tech Stack

- **CAD/Modeling:** SolidWorks (`.SLDPRT`), STEP (`.STEP`)
- **Simulation & FEA:** ANSYS Workbench (`.wbpj`, `.mechdb`, `.rst`, XML metadata)

## Getting Started

1. Ensure [ANSYS Workbench](https://www.ansys.com) is installed on your system to open and interact with the simulation files.
2. Open `I beam analysis not good.wbpj` within ANSYS Workbench to load the project tree, mechanical models, and result data.
3. Import `I Beam FEA.STEP` or `Bicycle Crank Arm.SLDPRT` into your CAD software or ANSYS DesignModeler/SpaceClaim for geometry modifications.

## Notes

- Large solver results, binary data, and specific dataset files (`.dat`) are excluded from version control or large archives.
