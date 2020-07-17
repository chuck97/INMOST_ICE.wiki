Ani-2D is library contains Advanced Numerical Instruments for PDE systems in 2D-space. This library is written in Fortran and developed in Russian Institute of Numerical Mathematics (INM RAS).

You can download an archive via [link](https://sourceforge.net/projects/ani2d/).

This library contains different modules:

aniAFT - generation of triangular meshes using the advanced front
            technique. It generates a mesh for other packages starting
            from either a set of curvilinear polylines or a set of 
            mesh edges.

   aniRCB - local hierarchical refinement and coarsening of triangular 
            meshes using the bisection method. It takes on input any 
            conformal mesh, refines and/or coarsens it preserving the 
            shape quality of the input triangles.

   aniMBA - generation (or re-generation) of adaptive triangular
            meshes which are quasi-uniform in a metric. The metric may
            be given analytically, to generate a mesh with desired
            properties, or may be computed from a discrete solution, 
            to generate a mesh adapted to this solution.

   aniFEM - generation of finite element matrices for different types
            of finite elements, bilinear and linear forms.

   aniLU  - a black box solver for sparse linear systems based on the
            package UMFPACK, version 4.1.

   aniILU - an incomplete LU iterative solver for sparse linear systems 
            with non-singular matrices. It is the alternative to 
            package aniLU.

   aniINB - a black box iterative solver for systems of nonlinear 
            equations based on the inexact Newton-Krylov backtracking 
            method.

   aniLMR - generation of nodal tensor metrics from either a nodal 
            discrete solution (via a discrete Hessian recovery) or from
            cell-based or edge-based error estimates.

   aniPRJ - interpolates finite element data from one mesh to another 
            using a supermesh, which is intersection of two meshes. 

   aniVIEW- a simple visualizing library producing Postscript-files 
            of a mesh and isolines of a discrete solution.

   aniC2F - a simple C-wrapper to call mesh generation routines from
            package aniMBA in a C or C++ program.


