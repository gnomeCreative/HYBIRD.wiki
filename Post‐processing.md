![logo](https://github.com/gnomeCreative/HYBIRD/assets/15344978/4bc51b3d-d131-4907-b12f-2daea4688933)

## **Overview**

Each run of the code creates a simulation subfolder inside the folder specified by the option -d path_to_result_directory in the command line.

![folder](https://github.com/gnomeCreative/HYBIRD/assets/15344978/e2f47601-9f5c-4bc7-8f75-384d18ad1ab4) <br>
_Sample of a home directory filled with simulation folders automatically names._

The subfolder is named after the string given by the option `-n simulation_name`, always in the command line. If not specified, or if the name is set to time, the name will follow the format `YYYYMMDD_HHMMSS` with `YYYY` the year, `MM` the month, `DD` the day, `HH` the hour, `MM` the minute, and `SS` the second of the launching time.


![subfolder](https://github.com/gnomeCreative/HYBIRD/assets/15344978/37d079f6-2c93-4e29-a197-b2483e255742) <br>
_Sample of a simulation directory with the output files and folders._

Inside the simulation folder, a set of directories are automatically created, each containing one or more types of output. These are:

`fluidData`: Folder that contains the fluid Paraview visualization files and the fluid restart files.

`particleData`: Folder that contains the particle restart files, the particle Paraview files, and the object Paraview files.

A number of additional files are created and updated within the simulation folder. These are useful to track the state of a simulation and for post-processing. Setting a ProblemName might activate the generation of additional files. The subfolder also contains a copy of the configuration file. Note that any modification of the configuration files executed via the command line is not visible here.

* `energy.dat`: Contains the energy of fluid and particles, listed in columns with this order: time, particle mass, particle translational kinetic energy, particle rotational kinetic energy, particle potential energy, fluid mass, fluid kinetic energy, fluid potential energy, fluid mass inside particles, fluid kinetic energy inside particles, fluid potential energy inside particles.
* `export.dat`: A generic file that reports some of the info that are printed on screen by the code.
* `fluidCenterOfMass.dat`: Contains the position of the fluid centre of mass, at each instant.
* `particleCenterOfMass.dat`: Contains the position of the particle centre of mass, at each instant.
* `fluidFlowRate.dat`: Contains the total fluid flow rate in each direction, at each instant.
* `particleFlowRate.dat`: Contains the total particle flow rate in each direction, at each instant.
* `fluidMass.dat`: Contains the total fluid mass, at each instant.
* `force.dat`: Contains the integral of all collisional forces exchanged by the particles, and of all hydrodynamic forces exchanged by particles and fluid at each instant.
* `maxOverlap.dat`: Contains the maximum and mean overlaps between particles (both in absolute terms, and scaled by the particle radius), registered at the printing time.
* `maxDtOverlap.dat`: Contains the maximum and mean overlaps between particles (both in absolute terms, and scaled by the particle radius), registered within two consecutive visualization intervals.
* `maxFluidVel.dat`: Contains the maximum fluid speed recorded at each instant.
* `maxParticleVel.dat`: Contains the maximum particle speed (translational and rotational) recorded at each instant.
* `wallForce.dat`: For each wall included in the simulation (e.g. boundary walls), reports the total force exerted by particles and fluid, at each instant.
* `maxWallForce.dat`: For each wall included in the simulation (e.g. boundary walls), reports the maximum total force exerted by particles and fluid, registered within two consecutive visualization intervals.
* `plasticity.dat`: Shows which percentage of the fluid cells is currently in a plastic state (pre-yield). The code defines nodes in a plastic state as those whose viscosity is more than 95% of the maximum allowed viscosity.

## **Paraview**

![paraview](https://github.com/gnomeCreative/HYBIRD/assets/15344978/0d1844bc-ec88-413f-927f-478df4a870d4) <br>
_Initial state of visualization after loading a Paraview fluid file._

Most output files are meant to be loaded using the open-source visualization program Paraview, which can be obtained at [www.paraview.org/download](https://www.paraview.org/download). Paraview is relatively easy to use and has a large number of users, meaning finding answers on the Internet is usually quick. Once Paraview is downloaded and installed, the files can be opened by selecting File → Open and selecting the sequence of gather files in one of the data folders, such as fluidData or particleData. All files to be opened with Paraview are written using the Visualization ToolKit (VTK) standard. Useful information about how these files are structured can be found at [www.vtk.org](https://www.vtk.org/).

A somewhat outdated documentation (but still valid for the output files as generated by HYBIRD) is here:
[Kitware - 2012 - VTK File Formats.pdf](https://github.com/user-attachments/files/16057178/Kitware.-.2012.-.VTK.File.Formats.pdf)

## **The fluid files**

The fluid output files appear in the folder fluidData and are named with the format fluidIIIIII.vti, with the iteration at the time of printing appearing in place of IIIIII. These files cannot be used to restart the fluid simulation from a specific iteration; they are only for visualization purposes.

The data contained in the Paraview fluid is:

* `v`: The fluid velocity (vector, 3 components).
* `pressure`: The fluid pressure (scalar).
* `dynVisc`: The dynamic viscosity (scalar, for non-Newtonian or turbulent flows).
* `friction`: The friction coefficient (scalar, for frictional rheologies).
* `type`: A scalar helpful to identify the different types of nodes in the domain (0: fluid, 2: gas, 3: interface, 4: periodicity, 5: slip static wall, 6: slip moving wall, 7: no-slip static wall, 8: no-slip moving wall, 9: cylinder, 10: object, 11: topography, 12: outlet).

When loaded, the data looks initially as an empty cuboid. To visualize variables, it is very useful to use slices or stream tracers.

## **The Lagrangian fluid files**

The Lagrangian fluid output files also appear in the folder `fluidData `and are named with the format `fluidLagIIIIII.vti`, with the iteration at the time of printing appearing in place of `IIIIII`. These files cannot be used to restart the fluid simulation from a specific iteration; they are only for visualization purposes.

The data contained in the Lagrangian fluid file is identical to the ordinary fluid file:

* `v`: The fluid velocity (vector, 3 components).
* `pressure`: The fluid pressure (scalar).
* `dynVisc`: The dynamic viscosity (scalar, for non-Newtonian or turbulent flows).
* `friction`: The friction coefficient (scalar, for frictional rheologies).
* `type`: A scalar helpful to identify the different types of nodes in the domain (0: fluid, 2: gas, 3: interface, 4: periodicity, 5: slip static wall, 6: slip moving wall, 7: no-slip static wall, 8: no-slip moving wall, 9: cylinder, 10: object, 11: topography, 12: outlet).

When loaded, the data looks initially as a collection of points. These points are the centroid of the LBM lattice nodes for all fluid and interface nodes. To visualize variables, it is very useful to use either colourful glyphs spheres or a point Gaussian representation (for scalar quantities), or arrow glyphs for vectors.

## **The particle and object Paraview file**

![particleParaview](https://github.com/gnomeCreative/HYBIRD/assets/15344978/a5b7587b-33c4-4c19-8180-85c27e2b8467)
Structure of a particle file once loaded in Paraview.

These files are useful for tracking the location, velocity, forces applied on, and any other relevant characteristic for all particles. They are unstructured files, where every particle/object is represented as an independent point. Each point comes with the following information:

* `radius`: The radius of the particle.
* `particleIndex`: The particle index.
* `clusterIndex`: The cluster index. Ghost particles share the same cluster index with their mirror particle.
* `coordinationNumber`: The number of contacts each sphere is currently engaged in.
* `v`: The translational velocity (vector, 3 components).
* `w`: The rotational velocity (vector, 3 components).
* `FParticle`: The resultant force on the particle coming from the collision with other particles (vector, 3 components).
* `FWall`: The resultant force on the particle coming from the collision with walls and objects (vector, 3 components).
* `FGrav`: The particle weight (vector, 3 components).
* `FHydro`: The resultant force on the particle coming from the fluid (vector, 3 components).
* `MParticle`: The resultant torque on the particle coming from the collision with other particles (vector, 3 components).
* `MWall`: The resultant torque on the particle coming from the collision with walls and objects (vector, 3 components).
* `MFluid`: The resultant torque on the particle coming from the fluid (vector, 3 components).

The visualization can be enhanced using the representation style called Point Gaussian, which can be activated using the representation toolbar, highlighted in red in the figure below. To achieve a nice visualization, one can use the properties toolbar (green in the figure), selecting the field `radius `as input for the option Gaussian Scale Array. The Scale Transfer Function should be already set; otherwise, a unitary scale does the trick. In the figure, the particles have been coloured using the field `clusterIndex`, which attaches the same colour to the original particle and their corresponding ghost particles.

![particleParaviewGaussian](https://github.com/gnomeCreative/HYBIRD/assets/15344978/a691e508-7f2c-4c73-b684-e192cb5e971a) <br>
_Visualization of particles and objects using the Point Gaussian representation._