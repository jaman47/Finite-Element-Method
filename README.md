# Linear Finite Element Method (FEM) in Python for Solid Mechanics

A Python implementation of the **linear finite element method** for a two-dimensional solid mechanics problem. The project calculates nodal displacements in a rectangular plate containing a circular hole under an applied point load, and compares the results with **ANSYS Mechanical**.

## Problem overview

The model considers an **80 mm × 40 mm** rectangular plate with a central circular hole. The material is assumed to be homogeneous, isotropic and linearly elastic, and a **plane-stress** formulation is used.

- **Young's modulus:** 200,000 MPa
- **Poisson's ratio:** 0.30
- **Thickness:** 5 mm
- **Applied load:** 1,000 N downwards at the upper-left corner
- **Mesh:** 384 three-node triangular elements and 219 nodes
- **Degrees of freedom:** Two displacements per node (438 total)

The model uses displacement constraints at three corner nodes to prevent rigid-body motion.

## Methodology

1. Generate the triangular mesh in ANSYS Mechanical and export nodal coordinates and element connectivity.
2. Define linear shape functions on a reference triangle and transform their derivatives using the Jacobian.
3. Construct the plane-stress constitutive matrix and the strain-displacement matrix for each element.
4. Calculate element stiffness matrices and assemble the global stiffness matrix.
5. Apply prescribed displacements and the external point load.
6. Solve the assembled linear system for nodal displacements.
7. Compare selected displacement results against ANSYS Mechanical.

For each triangular element, the stiffness matrix is

$$
\mathbf{K}^{(e)} = t A_e\mathbf{B}^{T}\mathbf{C}\mathbf{B},
$$

where $t$ is thickness, $A_e$ is element area, $\mathbf{B}$ is the strain-displacement matrix, and $\mathbf{C}$ is the plane-stress constitutive matrix. The global system is

$$
\mathbf{K}\mathbf{u}=\mathbf{F}.
$$

## Results and validation

The Python FEM displacement predictions were compared with ANSYS Mechanical at four selected locations. The reported percentage differences are small, with a **maximum reported difference of 1.418%** across the listed displacement components.

| Point | Python x-displacement (mm) | ANSYS x-displacement (mm) | Python y-displacement (mm) | ANSYS y-displacement (mm) |
| --- | ---: | ---: | ---: | ---: |
| 1 | -0.000139 | -0.000141 | -0.001740 | -0.001738 |
| 2 | 0.000484 | 0.000482 | -0.001733 | -0.001730 |
| 3 | 0.000723 | 0.000720 | -0.001546 | -0.001543 |
| 4 | 0.000740 | 0.000738 | -0.000071 | -0.000071 |

These comparisons support the accuracy of the implementation for the selected test case; they do not establish mesh-independent accuracy for other geometries or loads.

## Tools and dependencies

- Python
- NumPy
- pandas
- An Excel reader compatible with pandas (for example, `openpyxl`)
- ANSYS Mechanical for mesh generation and independent validation

## Running the analysis

1. Place the Python FEM script and the mesh workbook (`Mesh.xlsx`) in the same directory.
2. Ensure the workbook contains the nodal coordinate columns `X Location (mm)` and `Y Location (mm)` and the element connectivity columns `Node 1`, `Node 2`, and `Node 3`, in the layout expected by the script.
3. Install the required Python packages:

   ```bash
   pip install numpy pandas openpyxl
   ```

4. Run the Python script using its filename, for example:

   ```bash
   python fem.py
   ```

   Rename `fem.py` in this example to match the actual script in the repository.

The implementation described in the report exports global stiffness matrices and the modified load vector as text files and prints the calculated nodal displacements.

## Project scope

This is an educational implementation of **small-displacement, linear-elastic, two-dimensional plane-stress FEM** using constant-strain triangular elements. The primary computed quantity is displacement; strain and stress can be recovered from the displacement field but are not the main reported validation outputs.

## Author

**Md Asaduzzaman Sourov**  
Mechanical Engineering, Texas A&M University

## Reference

*An Application of Linear Finite Element Method Using Python Coding for Solid Mechanics Problem*, project report, December 2025.
