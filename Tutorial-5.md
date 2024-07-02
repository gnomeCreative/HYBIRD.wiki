![logo](https://github.com/gnomeCreative/HYBIRD/assets/15344978/4bc51b3d-d131-4907-b12f-2daea4688933)

## *Tsunami wave with DEM-LBM*

In this tutorial, we will use both DEM and LBM. To be able to run this tutorial, it is necessary to have the results of [Tutorial 4](https://github.com/gnomeCreative/HYBIRD/wiki/Tutorial-4). The goal is to back-analyse the experiments published by Cabrera et al. (2020). The experiments use a small-scale apparatus to simulate the generation of a tsunami wave by a landslide. The landslide is reproduced using the collapse of a granular column of height $H_0$. The column is similar to the one created in Tutorial 4. The granular column is partially immersed in a fluid of level $H_\textrm{w}$, and by collapsing will disturb it. The disturbance generates different types of waves depending on the level of submergence of the column $H_\textrm{w}/H_0$. The figure below is an extract from their paper, showing the collapse dynamics observed for a relative submergence of $H_\textrm{w}/H_0=0.23$. Many more details are reported in the paper.

![cabrera_fig4](https://github.com/gnomeCreative/HYBIRD/assets/15344978/f30fd039-dc6c-4f4b-8e94-e86a66d6bc04) <br>
_Tsunami wave generation, as investigated by Cabrera et al. (2020). The figure shows (A) snapshots, (B) an outline of the regions, and (C) the velocity field (m/s)._

The landslide part of the experiments is simulated using a column of granular particles. We will use the one generated in [Tutorial 4](https://github.com/gnomeCreative/HYBIRD/wiki/Tutorial-4). The fluid is simulated using LBM. Because it is water, we will use a Newtonian model.

## Setting the Environment

All configuration files should be set inside the tutorials/tsunami_wave folder. Here both DEM and LBM are active. We will use the final (=last) recycle file from the simulation performed in [Tutorial 4](https://github.com/gnomeCreative/HYBIRD/wiki/Tutorial-4). There are no immobile particles, so the object file will be empty, as in the previous simulations (objectFile=./null.dat). Therefore, a null.dat file must still be provided. The configuration file is already ready for use (`tsunami_wave.cfg`), and from the DEM perspective, is very similar to the one in the previous tutorial (granular_column.cfg). The key differences are:

* `lbSolver=1`: The LBM solver is on.
* `freeSurfaceSolver=1`: We need the free-surface algorithm.
* `staticFrictionSolver=1`: We need static friction to halt the collapsing landslide.
* `fluidExpTime=0.01`: We want to be able to visualize the fluid as well.

The domain needs to be changed as well. Since we want the column to collapse on the right, the domain needs to be widened in $x$.

* `latticeSpacing=0.00024`: This is a very important parameter here. We choose it to have ten lattice nodes to cover the width of the simulation domain.
* `domainSizeX=0.39`: The domain in $x$ needs to be larger than in the previous tutorial. We choose .39~\mathrm{m}$, which is the length of the experimental apparatus.
* `domainSizeZ=0.12`: The actual size of the domain in $z$ is irrelevant, but it should be as small as possible to save memory. Since our initial sample is about .11~\textrm{m}$ height, a value just above that is sufficient.

The physical parameters for DEM are largely the same as in the previous simulation, but friction must be activated. Also, a new initial particle file needs to be specified:

* `frictionCoefPart=0.3`, `frictionCoefWall=0.3`: These parameters correspond to an internal friction angle of about 0^\circ$.
* `rollingCoefPart=0.0`: The particles are spherical, so no rolling coefficient is needed. However, a small value might be beneficial, to account for imperfections.
* `particleFile=./partRecycle0000020001.dat`: This is the particle file generated in Tutorial 4 and copied from the results folder.

Finally, the LBM parameters need to be set:

* `latticeSpacing=0.00024`: This is a very important parameter here. We choose it to have ten lattice nodes to cover the width of the simulation domain.
* `rheologyModel=NEWTONIAN`: We use a simple Newtonian model.
* `fluidDensity=1.0`: The fluid mass density of water.
* `initVisc=0.001`: The dynamic viscosity of water.
* `turbulenceSolver=1`: For improved stability, the turbulence model is active.
* `turbConst=0.0256`: The Smagorinsky constant for the turbulence model.

The geometry of the fluid requires setting up the initial interface. To impose a water level of $H_\textrm{w}=0.034$, the following setup is necessary:

* `fluidMinZ=0.0`: The fluid starts at the bottom of the tank (in $z$).
* `fluidMaxZ=0.0345`: The water level (in $z$).
* `fluidMinX=-100.0` and `fluidMaxX=100.0`: Since we set the minimum and maximum borders of the fluid to be beyond the domain borders, the fluid will fill the whole space (same for directions $y$).

## Running the code and visualizing the results

To visualize the results, both particles and fluid should be visualized. For the particles, the technique described in the previous tutorial can be used here as well. For the fluid, a good strategy is to visualize the shape of the free surface, as this will allow visualizing the wave(s). To do so, it is necessary to load the VTI Paraview files contained in the `fluidData` folder. The files are quite large and will require some time to load. Once loaded, the "Contour" filter should be applied, as shown in the figure below with a blue marker. This filter creates an iso-surface at a specified value of a scalar field. To visualize the free surface, the variable "amass" should be selected, as shown with a red marker. This variable contains the value of density for the fluid and is set to zero on all gas cells. An iso-value of $500$ will therefore visualize the surface that separates fluid and gas. Finally, to be able to visualize the particles immersed in the fluid, the contour can be made transparent by setting an opacity value to $0.5$.

Once the particles have been visualized, Paraview should show a setup similar to the one shown in the figure below. Note that in this figure, the particles have been coloured based on their radius, so they can be easily distinguished even when static.

![initial_tsunami_wave](https://github.com/gnomeCreative/HYBIRD/assets/15344978/1d8afbcd-ba05-4f76-b7f9-81def21896a2) <br>
_Mixed fluid-particle visualization setup, used to visualize the waves generated by the column collapse._