![logo](https://github.com/gnomeCreative/HYBIRD/assets/15344978/4bc51b3d-d131-4907-b12f-2daea4688933)

## **Overview**

Most output files are meant to be loaded using the open-source visualization program Paraview, which can be obtained at [www.paraview.org/download](https://www.paraview.org/download). Paraview is relatively easy to use and has a large number of users, meaning finding answers on the Internet is usually quick. Once Paraview is downloaded and installed, the files can be opened by selecting File → Open and selecting the sequence of gather files in one of the data folders, such as fluidData or particleData. All files to be opened with Paraview are written using the Visualization ToolKit (VTK) standard. Useful information about how these files are structured can be found at [www.vtk.org](https://www.vtk.org/).

## **The fluid files**

The fluid output files appear in the folder fluidData and are named with the format fluidIIIIII.vti, with the iteration at the time of printing appearing in place of IIIIII. These files cannot be used to restart the fluid simulation from a specific iteration; they are only for visualization purposes.

The data contained in the Paraview fluid is:

* v: The fluid velocity (vector, 3 components).
* pressure: The fluid pressure (scalar).
* dynVisc: The dynamic viscosity (scalar, for non-Newtonian or turbulent flows).
* friction: The friction coefficient (scalar, for frictional rheologies).
* type: A scalar helpful to identify the different types of nodes in the domain (0: fluid, 2: gas, 3: interface, 4: periodicity, 5: slip static wall, 6: slip moving wall, 7: no-slip static wall, 8: no-slip moving wall, 9: cylinder, 10: object, 11: topography, 12: outlet).

When loaded, the data looks initially as an empty cuboid. To visualize variables, it is very useful to use slices or stream tracers.
4.2 The Lagrangian fluid files

The Lagrangian fluid output files also appear in the folder fluidData and are named with the format fluidLagIIIIII.vti, with the iteration at the time of printing appearing in place of IIIIII. These files cannot be used to restart the fluid simulation from a specific iteration; they are only for visualization purposes.

The data contained in the Lagrangian fluid file is identical to the ordinary fluid file:

* v: The fluid velocity (vector, 3 components).
* pressure: The fluid pressure (scalar).
* dynVisc: The dynamic viscosity (scalar, for non-Newtonian or turbulent flows).
* friction: The friction coefficient (scalar, for frictional rheologies).
* type: A scalar helpful to identify the different types of nodes in the domain (0: fluid, 2: gas, 3: interface, 4: periodicity, 5: slip static wall, 6: slip moving wall, 7: no-slip static wall, 8: no-slip moving wall, 9: cylinder, 10: object, 11: topography, 12: outlet).

When loaded, the data looks initially as a collection of points. These points are the centroid of the LBM lattice nodes for all fluid and interface nodes. To visualize variables, it is very useful to use either colourful glyphs spheres or a point gaussian representation (for scalar quantities), or arrow glyphs for vectors.
4.3 The particle and object Paraview file

These files are useful for tracking the location, velocity, forces applied on, and any other relevant characteristic for all particles. They are unstructured files, where every particle/object is represented as an independent point. Each point comes with the following information:

* radius: The radius of the particle.
* particleIndex: The particle index.
* clusterIndex: The cluster index. Ghost particles share the same cluster index with their mirror particle.
* coordinationNumber: The number of contacts each sphere is currently engaged in.
* v: The translational velocity (vector, 3 components).
* w: The rotational velocity (vector, 3 components).
* FParticle: The resultant force on the particle coming from the collision with other particles (vector, 3 components).
* FWall: The resultant force on the particle coming from the collision with walls and objects (vector, 3 components).
* FGrav: The particle weight (vector, 3 components).
* FHydro: The resultant force on the particle coming from the fluid (vector, 3 components).
* MParticle: The resultant torque on the particle coming from the collision with other particles (vector, 3 components).
* MWall: The resultant torque on the particle coming from the collision with walls and objects (vector, 3 components).
* MFluid: The resultant torque on the particle coming from the fluid (vector, 3 components).

The visualization can be enhanced using the representation style called Point Gaussian, which can be activated using the representation toolbar. To achieve a nice visualization, one can use the properties toolbar, selecting the field radius as input for the option Gaussian Scale Array. The Scale Transfer Function should be already set, otherwise a unitary scale does the trick. The particles can be coloured using the field clusterIndex, which attaches the same colour to the original particle and their corresponding ghost particles.