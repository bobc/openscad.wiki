# Guide to implementing a CSG backend for OpenSCAD

## Introduction

OpenSCAD uses a CSG backend for executing CSG operations on polyhedra. CGAL is the main engine used. CGAL produces robust and reliable meshes but is somewhat slow in the form used in OpenSCAD. Therefore it is desirable to evaluate other CSG backends.

## Scope

OpenSCAD creates a geometry tree containing all the nodes in the model to be evaluated. The geometry can be a mix of 2D, 3D polysets (an internal polyhedron type) and 3D polyhedra in a form native to the CSG backend (e.g. CGAL_Nef_Polyhedron for CGAL).

The CSG tree is then evaluated to create a final set of objects. These are rendered via OpenGL for display. Additionally the objects may be exported in a variety of file formats, e.g. STL, AMF, OFF.

An OpenSCAD backend must implement the following main features:

- CSG operations: union, intersection, difference. Also transform, resize.
- conversions to/from the internal polyset format
- rendering of polyhedrons for display
- export of polyhedrons

[ architecture diagram ]

# CSGIF layer

Some general purpose classes.

This is comprised of : 

- header file CSGIF.h
- CSG geometry cache (CSGIF_Cache.[ch])
- CSG worker thread for tree evaluation (CSGIF_worker[.ch])

## Modules specific to CSG backend

For each backend, an interface specific to the backend is required.

## CSGIF-CGAL interface

## Implementing a new CSG backend

- openscad.pro
- <backend>.pri
- <backend>_Renderer
- <backend>_Utils
- <backend>_export

   

