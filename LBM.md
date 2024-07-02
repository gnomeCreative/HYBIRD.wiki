![logo](https://github.com/gnomeCreative/HYBIRD/assets/15344978/4bc51b3d-d131-4907-b12f-2daea4688933)

## Outline of the LBM model

In more traditional CFD solvers like the Finite Element Method or the Finite Volume Method, the conservation of mass and momentum is imposed directly on macroscopic quantities, i.e. velocity and pressure, through a solution of the Navier-Stokes equations. In LBM, the fluid is represented as a collection of particles moving in space, conceptually similar to the real composition of a fluid as a molecular system. Like in a real fluid, mass and momentum conservation are applied at the microscopic level whenever a collision occurs. However, the number of molecules present in any practically relevant volume of fluid is so large, that there is no hope to simulate it using computers. LBM solves this problem by drastically reducing the number of degrees of freedom, describing time, space, and velocity in a discrete form. While time and space are discrete also in traditional CFD solvers, the discretization of the velocity space is peculiar to LBM, and is inherited by Lattice Automata, from which LBM stems McNamara & Zanetti (1988).

![lattice](https://github.com/gnomeCreative/HYBIRD/assets/15344978/e7e5d1ca-0604-4ac9-af0d-73a561449a5b) <br>
_The LBM cubic lattice and the set of discrete velocity used in the D3Q19.]{The LBM cubic lattice (a), and the set of discrete velocity used in the D3Q19 (b)._

The theoretical foundations of LBM lies within the kinetic theory of gases. Imagine a system of gas particles, following a chaotic motion typical of particles. This system can be described by employing a probability density function, $f(x,t,c)$, which represent the probability of finding a particle in the position $x$ at time $t$, moving with speed $c$. As mentioned before, the overwhelming amount of degrees of freedom in this description is drastically reduced by employing a discretized time-space. In the LBM formulations presented here, a cubic lattice is used, as represented in the figure above (a). At every time step, the particles located in a node $x_0$ are allowed to move to a neighbor node $x_i$. Since the time step $\Delta t$ is fixed, every movement corresponds to a specific velocity, calculated as

$c_i=\frac{x_i-x_0}{\Delta t}$.

LBM limits the eligible neighbors to a fixed set. The more neighbors are allowed, the higher the resolution power of LBM becomes, together with an increase in computational time, iterations, and complexity of the code. For the simulation of fluid dynamics, a very common compromise consist in choosing the 19 neighbors depicted in the figure above (b), which correspond to the set of velocities:

$\left(0,0,0\right)~\textrm{for}~i=0$,

$\left(\pm1,0,0\right)~\textrm{for}~i=1,2$,

$\left(0,\pm1,0\right)~\textrm{for}~i=3,4$,

$\left(0,0,\pm1\right)~\textrm{for}~i=5,6$,

$\left(\pm1,\pm1,0\right)~\textrm{for}~i=7\textrm{..}10$,

$\left(0,\pm1,\pm1\right)~\textrm{for}~i=11\textrm{..}14$,

$\left(\pm1,0,\pm1\right) \textrm{for}~i=15\textrm{..}18$.

A lattice defined in this way is commonly named D3Q19 (3 dimensions, 19 velocity vectors). At every node $x$ and time $t$, 19 probabilities distribution functions $f_i$ are defined, each corresponding to one of the discrete velocities: $f_i(x,t)=f(x,t,c_i)$. Each of these functions can be imagined as a population of particles streaming with the same velocity and in the same direction. In the following, time and space discretizations are considered unitary, i.e. $\Delta S=1$ and $\Delta t=1$, which greatly simplifies the notation, since the lattice speed $c=\Delta S / \Delta t$ is also unit. The reference density $\rho_\textrm{ref}$ is also unitary, yielding a system of completely dimensionless variables. In an actual simulation, the equations are indeed solved with unit discretizations, and the results are scaled during post-processing. In the following, we will express all units in dimensionless forms, and a few notes on scaling will be given later on.

Once the lattice is defined, the macroscopic variables density $\rho_\textrm{f}$ and velocity $u_\textrm{f}$ are reconstructed at every node by simple summation: 

$\rho_\textrm{f}(x,t)=\sum\limits_i f_i(x,t)$,

$u_\textrm{f}(x,t)=\left(\sum\limits_i f_i(x,t) c_i\right)/\rho_\textrm{f}(x,t)$.


The density of the fluid is therefore treated as a variable, and the medium is granted a limited compressibility. The pressure can be reconstructed as

$p_\textrm{f}(x,t) =c_\textrm{s}^2 \cdot \rho_\textrm{f}(x,t)$,

where $c_\textrm{s}$ is the norm of the lattice speed of sound, defined as

$c_\textrm{s} =\frac{c}{\sqrt{3}}=\frac{1}{\sqrt{3}}$.

At every time step, the populations converging to the same node are colliding at that position. The dynamics of the collisions is governed by the Boltzmann equation, another result from the kinetic theory. The evolution equation, in absence of body forces, reads

$\frac{\partial f}{\partial t}+c\nabla f=\Omega_\textrm{coll}$,

where the term $\Omega_\textrm{coll}$ implements the effect of collisions. In the lattice, the Boltmann equation appears in a discretized form

f_i (x+ c_i,t+1) = f_i (x,t)+\Omega_{\textrm{coll},i} (x,t).

The definition of $\Omega_\textrm{coll}$ is a crucial point in the development of a LBM formulation. Its precise expression, as given by Boltzmann, is of no practical use in this case. Fortunately, Bhatnagar, Gross, and Krook (1954) proposed an alternative approximate form of $Omega_\textrm{coll}$ as an operator simply driving the system towards thermodynamics equilibrium. Its expression reads 

$\Omega_{\textrm{coll},i}=\frac{f^\textrm{eq}_i-f_i}{\tau}$,

where $\tau$, is a time constant that governs how hard the system is pushed towards equilibrium. The expression of $f^\textrm{eq}$ follows a Maxwell-Boltzmann equilibrium distribution. 

f^\textrm{eq}=\frac{\rho_\textrm{f}}{(2\pi R T)^{3/2}}e^{\frac{-(c-u_\textrm{f})^2}{2 R T}}

with $R$ denoting the universal gas constant and $T$ the temperature. The discretized form of the equilibrium distribution is obtained after a Taylor expansion on $u_\textrm{f}$ up to the second order. Considering that $c=\sqrt{3RT}$, one obtains

$f_i^\textrm{eq} (u_\textrm{f},\rho_\textrm{f}) = \rho_\textrm{f} w_i \left(1+3 c_i\cdotu_\textrm{f} +\frac{9}{2}
\left(c_i\cdotu_\textrm{f}\right)^2 -\frac{3}{2}u_\textrm{f}\cdotu_\textrm{f}\right)$.

The set of weights $w_i$ is chosen so that the collision operator conserves mass and momentum. The values for the D3Q19 are

$w_i = 1/3~\textrm{for}~i=1$
$w_i = 1/18~\textrm{for}~i=2\textrm{..}7$
$w_i = 1/36~\quad \textrm{for}~i=8\textrm{..}19$.

With the LBM presented so far, the dynamics of a Newtonian fluid can be solved. A realization of LBM can be proven to be analogous to the solution of the Navier-Stokes equation if the Knudsen number is small, i.e. provided that the size of an element is much smaller than the length scale of the system~ (Chapman & Cowling, 1991). Stability and accuracy are however limited to the range of small Mach numbers, i.e. in the simulation the condition $\textrm{Ma} = u_\textrm{f}/c_s \ll 1$ should always be respected. The viscosity of the fluid is directly related to the relaxation time $\tau$, according to

$\nu(x,t)=\frac{\tau(x,t)-1/2}{3}$.

If a volumetric force is acting on the system (e.g. gravity), an additional operator $\Omega_\textrm{force}$ needs to be added to the system. There exist different techniques for the implementation of such an operator. Commonly employed is the procedure suggested in Ref.~\cite{Guo2002}, which, given a uniform force field $F$, consists of the addition of the following operator to the right hand of Eq.~\ref{eq:latticeBoltzmann}

$\Omega_{\textrm{force},i}=w_i\left(1-\frac{1}{2\tau}\right)  \left[3\left(c_i-u_\textrm{f}\right)+ c_i\left(c_i\cdotu_\textrm{f}\right)\right]F$.

The reconstruction of the macroscopic velocity also needs to be modified, becoming

$\rho_\textrm{f}(x,t)=\sum\limits_i f_i(x,t)$,

$u_\textrm{f}(x,t)=\left(\sum\limits_i f_i(x,t) c_i+F/2\right)/\rho_\textrm{f}(x,t)$.

This basic formulation needs to be extended with a few more terms in order to model debris flow. These represent the effects from the non-Newtonian rheology, the free surface and the interaction with particles, and are addressed in this order in the following.

## Non-Newtonian fluids

In LBM, a non-Newtonian fluid requires a formulation with a variable viscosity. The code uses a simplified approach to this problem, adapting Eq.~\ref{eq:mu} so that it can take into account the spatial variability of $\nu$. Before doing that, it is useful to express the lattice viscosity in dimensional terms, i.e. using the spacial discretization $\Delta S$, the time step $\Delta t$ and the reference density $\rho_\textrm{ref}$:

$\nu(x,t)=\frac{\tau(x,t)-1/2}{3} \frac{\rho_\mathrm{ref}\Delta S^2}{\Delta t}$.

Inverting this equation, one obtains a constitutive law for the relaxation time:

\tau(x,t)=\frac{1}{2}+3\nu(x,t) \frac{\Delta t }{\rho_\mathrm{ref}\Delta S^2}.

For many non-Newtonian rheologies, the viscosity is defined as a function of the shear rate $\dot{\gamma}$. Unlike in traditional CFD solvers, where the computation of $\dot{\gamma}$ needs the reconstruction of spatial derivatives, in LBM it can be computed locally from the distribution function as

$\dot{\gamma}_{ab} (x,t) = \frac{3}{2\tau(x,t)} \sum_i c_{i,a} c_{i,b} \left( f_i (x,t) -f_i^\textrm{eq}(x,t)\right)$,

where the Einstein notation convention has been used for the indices $a$ and $b$. The capability of LBM to compute the shear rate locally gives a great computational advantage, again simplifying its implementation in parallel architectures.

Many non-Newtonian models, however, require the viscosity to vary within very large ranges, often diverging to $+\infty$ or vanishing to zero. In LBM term, this means that the relaxation time would need also to vary within the range $\left[0.5,+ \infty\right]$. This however causes stability issues, because the relaxation time should not be larger than $1$, and always strictly larger than $0.5$.  In the literature, various alternative solution to this problem are available~\cite{Papanastasiou1987,Ginzburg2001,Wang2008,Vikhansky2008,Tang2011}. The simplest solution, and the easier to implement, is to limit $\tau$ between two values $\tau_\textrm{min}$ and $\tau_\textrm{max}$~\cite{Svec2012}. The limit values are determined empirically, and are taken to be $\tau_\textrm{min}=0.5005$ and $\tau_\textrm{max}=1.0$. Using Eq.~\ref{eq:muDimensional}, we can also determine the related minimum and maximum values of viscosity:
%
\begin{equation}
\label{eq:muMin}
\mu_\mathrm{min}=\frac{\tau_\mathrm{min}-1/2}{3} \frac{\rho_\mathrm{ref}\Delta S^2}{\Delta t}.
\end{equation}
%
\begin{equation}
\label{eq:muMax}
\mu_\mathrm{max}=\frac{\tau_\mathrm{max}-1/2}{3} \frac{\rho_\mathrm{ref}\Delta S^2}{\Delta t}.
\end{equation}
%
Note that, while the values of  $\tau_\textrm{min}$ and $\tau_\textrm{max}$ are fixed (or, at least, have limited variability), the values of  $\mu_\textrm{min}$ and $\mu_\textrm{max}$ can be controlled by the user by changing the time and space discretizations $\Delta S$ and $\Delta t$. A discussion about this and its effect on the accuracy of the simulations is given in Sec.~\ref{sec:tutorial_binghamFlow}.


\subsection{The mass-tracking algorithm for the free-surface resolution}
\label{sec:freeSurface}

Debris flows are free-surface flows, a feature that needs a treatment in the LBM. Strictly speaking, this would require the solution of two fluid phases, the liquid and the gas. However, the motion of the gas is of no practical interest, and its influence on the motion of the liquid is minimal. Because of this, K\"{o}rner \textit{et al.}~\cite{Korner2005} created a multiphase version of LBM where the dynamics of the gas phase is neglected. Their method, called mass-tracking algorithm, is employed here because of its accuracy and its concise formulation. More applications of the same method can be found in Refs.~\cite{Chen1998,Mendoza2010a}.

%
\begin{figure}[tbh]
  \centering
  \includegraphics[]{images/sketch.pdf}
  \caption{The division of the lattice nodes into categories, according to their location in the flow.}
  \label{fig:sketch}
\end{figure}
%
The lattice nodes are divided into three categories: liquid, gas, and interface. An illustration of the categories is provided in Fig.~\ref{fig:sketch}.  The state of a node is determined by an additional variable, the liquid fraction $\lambda$:
%
\begin{equation}
\left\{
  \begin{array}{l l}
    \lambda=1 & \quad \textrm{if the node is liquid,}\\
    0<\lambda<1 & \quad \textrm{if the node is interface,}\\
    \lambda=0 & \quad \textrm{if the node is gas.}\\
  \end{array} \right.\
\end{equation}
%
The liquid mass contained in a node can be obtained by multiplying the liquid fraction to the fluid density, i.e. $m_\textrm{f}=\lambda\rho_\textrm{f}$, and is updated by tracking the populations streaming in and out of every node using the equation
%
\begin{equation}
\label{eq:massEvolution}
 m_\textrm{f} (x,t+1) = m_\textrm{f} (x,t) + \sum_i \alpha_i \left[ f_{i'} (x+c_i,t)
   - f_{i} (x,t)\right] ,
\end{equation}
%
where $i'$ is the direction opposite to $i$ (see Fig.~\ref{fig:lattice}). The conservation of mass is guaranteed by the parameter $\alpha_i$, which is a function of the liquid fraction of the neighbor nodes (located at $x+c_i$) as
%
\begin{equation}
  \alpha_i = \left\{
  \begin{array}{l l}
    \frac{1}{2}\left[\lambda (x,t) + \lambda (x+c_i,t)\right] & \quad \textrm{if the neighbor node is interface,}\\
    1 & \quad \textrm{if the neighbor node is liquid,}\\
    0 & \quad \textrm{if the neighbor node is gas.}\\
  \end{array} \right.\
\end{equation}
%

An interface node will evolve into a gas node if its mass falls below zero, and into a liquid node if it rises above unit. Whenever an event of this sort happens, the neighbor nodes also evolve, so that liquid and gas nodes are always separated by interface nodes. While the theoretical algorithm conserves mass exactly, the discrete integration and the evolution of the nodes result in small losses and gains of mass. The surplus (or shortfall) of mass is then computed at every time step and is corrected by distributing an opposite quantity of mass among all interface nodes.

The LBM equations are solved only for liquid and interface nodes. Gas nodes are supposed to have no mass, and are therefore neglected. This creates a problem since the populations streaming to the interface nodes from beyond the interface, necessary for Eq.~\ref{eq:massEvolution}, are not defined. The missing distributions are computed by assuming that the gas node has the same velocity of the interface node $u_\textrm{int}$ and a constant atmospheric density $\rho_\textrm{atm}$, obtaining
%
\begin{equation}
 f_{i'} (x+c_{i'},t+1) =
 f^{eq}_{i} (u_\textrm{int},\rho_\textrm{atm})
 +f^{eq}_{i'} (u_\textrm{int},\rho_\textrm{atm})
- f_{i} (x,t) .
\end{equation}
%
This is analogous to applying a fixed-pressure boundary condition at the interface, and local symmetry conditions for the velocity. In the simulations, $\rho_\textrm{atm}=1$ in lattice units, implying that $\rho_\textrm{f}>1$ everywhere in the liquid.


\subsection{Solid boundaries and the fluid-particle coupling}
\label{sec:coupling}

The particles constituting the granular phase are solved using the DEM (see Sec.~\ref{sec:DEM}). However, the computation of the hydrodynamic interaction forces is performed within the LBM framework. The traditional way to handle the fluid-particle coupling is by considering the surface of the particles as a moving no-slip boundary condition. This method is based on the bounce back mechanism and is reviewed in Sec.~\ref{sec:dryCoupling}. However, this method is unstable if the particles are moving quickly inside the lattice, a fact that motivated the development of alternative methods. Among the many available possibilities, the Immersed Boundary Method with Direct Forcing seems to be the most suitable for debris flow simulations, because of its efficiency and stability.

The discretization of particles in the lattice, regardless of the coupling method, follows the same logic used for the resolution of the free surface. Nodes are divided into two categories: solid and fluid. Fluid nodes can be either of the three categories already described (i.e. liquid, interface, or gas), while solid nodes are all the nodes that are located inside the volume of a grain. The main difference between the ``dry'' and the ``wet'' coupling scheme is in the treatment of the solid nodes. The dry scheme works with fluid only in the exterior of the particles, and therefore the solid nodes are inactive and do not contain fluid. In the wet coupling the fluid is also present inside the solid nodes.

\subsubsection{The bounce-back condition and the dry coupling scheme}
\label{sec:dryCoupling}

The dry coupling is based on the no-slip boundary condition, which is commonly implemented in LBM through the bounce-back rule. This states that whenever a population is streaming towards a wall, this population is reflected and bounced back in the opposite direction. In LBM notation
%
\begin{equation}
\label{eq:noVelBB}
 f_{i'} (x,t+1) = f_{i} (x,t),
\end{equation}
%
where $x$ is the position of the fluid node close to the wall, $i$ the streaming direction that points at the wall, and $i'$ the opposite direction. If the wall is moving, the reflection has to take into account the momentum transfer between population and wall. The correction is implemented by imposing 
%
\begin{equation}
\label{eq:BB}
 f_{i'} (x,t+1) = f_{i} (x,t)
 - 6 w_i \rho_\textrm{f} u_\textrm{w} \cdot c_i,
\end{equation}
%
where $u_\textrm{w}$ is the velocity of the wall at the bounce-back location. To achieve second-order accuracy, the bounce-back location should be located exactly halfway between the solid node and fluid node. In a debris-flow simulation, this rule is applied whenever the fluid is at contact with a wall, e.g. the channel bed. The same rule can also be applied to grains~\cite{Ladd1994,Ladd1994a}, with the additional complexity of calculating the velocity of the grain surface at every time step. The grains never undergo large deformations, and can therefore be safely assumed to be rigid bodies for what concerns the determination of $u_\textrm{w}$. If $u_\textrm{p}$ and $\omega_\textrm{p}$ are the translational and rotational velocities of the particle, respectively, the velocity of the particle at the bounce back-location can be determined as
%
\begin{equation}
 u_\textrm{w}=u_\textrm{p} + r_\textrm{BB} \times \omega_\textrm{p},
\end{equation}
%
where $r_\textrm{BB}$ is the vector connecting the centre of the grain to the bounce-back location.

The momentum exchange described by Eq.~\ref{eq:BB} results in a force applied to the wall, in the $i$ direction. The resultant of all forces given by momentum exchange on a wall can be written as
%
\begin{equation}
\label{eq:hydroForce}
 F_\textrm{hydro}=\sum \left( 2 f_{i} (x,t)
 - 6 w_i \rho_f u_w \cdot c_i \right) c_i,
\end{equation}
%
and the resultant moment 
%
\begin{equation}
\label{eq:hydroMoment}
 M_\textrm{hydro}=\sum \left( 2 f_{i} (x,t)
 - 6 w_i \rho_f u_w \cdot c_i \right) c_i  \times r_\textrm{BB}.
\end{equation}
%

This implementation was initially suggested by Aidun and Lu~\cite{Aidun1995}, who published a scheme that improved the previous method by Ladd~\cite{Ladd1994} removing the requirement that particles are filled with fluid. This method converges at the limit of $\Delta x \rightarrow 0$, since the zig-zag description of the particle surface becomes closer to the exact shape for finer lattice resolutions. This is not an important problem in a debris-flow simulation because the force on the grains does not need to be computed exactly. In fact, the spherical shape of the particles is anyway only a crude approximation of the actual shape of the grains, which is irregular. 

The motion of the particles in the lattice requires a continuous update of the state of the nodes. A moving particle creates new solid nodes at its front and new fluid nodes at its rear. This is problematic for two reasons. The newly created fluid nodes need to be initialized, and their velocity, density, and liquid fraction are in general unknown. The easiest way to deal with this is by computing the new variables using their averaged value over the surrounding liquid and interface nodes. Another problem is the appearance and disappearance of mass whenever a fluid node is created or destroyed. While the total mass is likely to only slightly oscillate around its initial value, the transfer of mass between wake and front can strongly affects the dynamics of the flow. These problems motivated the search for more precise coupling method, and many alternatives have been developed in the last two decades. Particularly successful are the application that use the Immersed Boundary Method~\cite{Feng2007,Leonardi2011,Leonardi2012a,Owen2011,Leonardi2012b} or the fictitious domain technique~\cite{Glowinski1999,Glowinski2001}. The drawback of these methods is that, the higher their precision, the more complex and computationally expensive their implementation becomes. For this reason, the next section presents a technique, the simplified direct forcing, which is a compromise between precision and speed. Note that even though the dry scheme described here is unsuitable for the coupling with the particle, it is still used for any other stationary object, like the bottom of the flow and in general any other stationary wall. 

\subsubsection{The wet coupling scheme: the direct forcing}
\label{sec:directForcing}

The Immersed Boundary Method (IBM) and similar schemes have enjoyed lately increasing popularity because they allow a more precise resolution of the particle shapes without a small lattice spacing. The method proposed by Feng and Michaelides~\cite{Feng2002,Feng2002a,Feng2004,Feng2005} uses an additional discretization of the particles into a set of segments, each characterized by its center of mass $x_\textrm{seg}$, velocity $u_\textrm{seg}$ and volume $V_\textrm{seg}$. For every segment, the velocity of the fluid calculated at the position $x_\textrm{seg}$ is computed with an interpolating function $\mathcal{F}$ running over every lattice node $n$ in the neighborhood 
%
\begin{equation}
\label{eq:interpolatedVel}
 u_\textrm{f}(x_\textrm{seg},t)=\sum_n \mathcal{F}(u_ {\textrm{f},n}(x,t)).
\end{equation}
%
This velocity is used to compute a force $F_\textrm{hydro,seg}$ for every segment as
%
\begin{equation}
 F_\textrm{hydro,seg}(x_\textrm{seg},t)=\rho_\textrm{f}(x,t)\left[ u_\textrm{f}(x_\textrm{seg},t) - u_\textrm{seg}(x_\textrm{seg},t)\right] V_\textrm{seg}.
\end{equation}
%
This force is transmitted to the DEM for solution of the particle dynamics. Its counterpart for the LBM is a volumetric force $e(x,t)$, whose determination  is carried on using the same interpolation function $\mathcal{F}$, this time running over every $m$ segment $x_{\textrm{seg},m}$ in the proximity of a lattice node locations $x$:
%
\begin{equation}
\label{eq:interpolatedForce}
 e(x,t)=-\sum_m \mathcal{F}(F_\textrm{hydro,seg}(x_{\textrm{seg},m},t)).
\end{equation}
%
This force $e(x,t)$ is then applied to the fluid together with the other volumetric forces using Eq.~\ref{eq:forceLBM}. Note that this approach requires the interior of the particle to be filled with fluid, whose velocity quickly relaxes to the velocity of the particle. To fasten the relaxation, the interior of the particle can be assigned a higher viscosity (e.g. $\mu_\textrm{max}$).

The direct forcing described so far has the great advantage of allowing the resolution of particles of arbitrary shapes, and has been used with success for the simulation of fiber-reinforced fresh concrete~\cite{Svec2012,Svec2012a}. For the simulations of debris flows, where particles are mostly rounded, the additional complexity given by the generation of the segments might be unjustified. For this reason, a simplified version is used, where the segments correspond to the cubic cells of the lattice, and their center of mass to the lattice nodes $x_\textrm{cell}=x$. This results in a simpler and faster algorithm, at the price of a less precise resolution of the particle shape, and a less smooth evolution in time of the force. No interpolation is required, the volume of a cubic cell is unitary, and the force can be computed directly for the particle as
%
\begin{equation}
 F_\textrm{hydro,cell}(x,t)=\rho_\textrm{f}(x,t)\left[ u_\textrm{f}(x,t) - u_\textrm{p}(x,t)\right],
\end{equation}
%
and for the fluid as 
%
\begin{equation}
\label{eq:directForcing}
 e(x,t)=-F_\textrm{hydro,cell}(x,t).
\end{equation}
%
This approach works well if the particle is large enough to cover a significant number of lattice nodes. The resultant force on the particle is then computed by simple summation over each of the $l$ covered nodes
%
\begin{equation}
\label{eq:hydroForceParticle}
 F_\textrm{hydro}=\sum_l F_ {\textrm{hydro},l},
\end{equation}
%
together with the resultant moment
%
\begin{equation}
\label{eq:hydroMomentParticle}
 M_\textrm{hydro}=\sum_l F_{\textrm{hydro},l}\times r_{\textrm{DF},l},
\end{equation}
%
where $r_{\textrm{DF},l}$ is the vector connecting the center of mass of the particle and the node location $x_l$.