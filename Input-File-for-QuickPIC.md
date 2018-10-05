## Introduction

QuickPIC requires an input file for initializing the simulation. When QuickPIC starts running, it will look for the input file named "qpinput.json" and read parameters from this file. If the file does not exist in the same folder where the executable file is located, the program will stop with an error message.

## The Format of the Input File

The format of the input file is JSON. You can find more information about JSON at [here](http://www.json.org/). It should be noted that JSON does not allow trailing commas. In addition, JSON does not allow comment. However, in QuickPIC we use [JSON-FORTRAN](https://github.com/jacobwilliams/json-fortran) which can ignore all the comments before processing the file. In "qpinput.json", you can add any comment after an exclamation mark "!", and any text following this "!" will be ignored until the end of line is reached.

## Several Concepts

## QuickPIC Input File

In "qpinput.json", there are "simulation", "beam", "species" and "field" sessions. All parameters are using normalized units unless it is specified.

### The "simulation" session

In the "simulation" session, we define several basic simulation parameters:

**"nodes"** :  integer array (2) -- The first component define the MPI processors used in each stage; the second component define the number of stages in the simulation.

**"indx"** : integer -- The number of cells in x diretion is ![2^{indx}](https://latex.codecogs.com/gif.latex?2^{indy}).

**"indy"** : integer -- The number of cells in y diretion is ![2^{indy}](https://latex.codecogs.com/gif.latex?2^{indy}).

**"indz"** : integer -- The number of cells in z diretion is ![2^{indz}](https://latex.codecogs.com/gif.latex?2^{indz}).

`Note that indx and indy should be the same currently.`

**"box"** : session -- The size of the simulation box.
- **"x"** : real array(2) -- Starting and end coordinates in x direction.
- **"y"** : real array(2) -- Starting and end coordinates in y direction.
- **"z"** : real array(2) -- Starting and end coordinates in ![\xi](https://latex.codecogs.com/gif.latex?\xi) direction.

**"boundary"** : string -- The boundary condition for the simulation. The current available option is "conducting".

**"n0"** : real -- The plasma density (in the unit of ![cm^{-3}](https://latex.codecogs.com/gif.latex?cm^{-3})) for the normalized units.

**"time"** : real -- The length the simulation will run for.

`Note that the initial time is always zero.`

**"dt"** : real -- Time step for pushing the relativistic particle beam

**"nbeams"** : integer -- Total number of particle beams.

**"nspecies"** : integer -- Total number of plasma species.

**"dump_restart"** : logical -- If true, the code will dump the restart files during the simulation

**"ndump_restart"** : integer -- If it is equal to n, the code will dump the restart files every n steps.

**"read_restart"** : logical -- If true, the code will read the restart files when it starts.

**"restart_timestep"** : integer -- The number at which step the code will start when **"read_restart"** is true.

**"iter"** : integer -- The number of iterations the code will use when solving the plasma response.

**"verbose"** : integer -- The larger the number is the more information will be writtent in the log files.

### The "beam" session

In "qpinput.json", the "beam" is an array. Each component in "beam" is a session that defines the parameters related to each particle beam. 

#### 1. Tri-Gaussian Beam

**"profile"** : 0 -- The profile ID for Tri-Gaussian beam with the same charge for each beam particle.

**"evolution"** :  logical -- If it is true, the code will push the beam particles every time step.

**"np"** : integer array(3) -- The product of three components is the total number of simulated particles for this beam.

**"npmax"** : integer -- The number of particles the code will allocate memory for  each MPI processors.

**"q"** : real -- The charge for each beam particle. E.g., it is -1.0 for an electron and 1.0 for a proton or positron.

**"m"** : real -- The rest mass for each beam particle. E.g. it is 1.0 for an electron and 1836.15267389 for a proton.

**"gamma"** : real -- The Lorentz facter for the average energy of the particle beam.

**"peak_density"** : real -- The peak beam density 2.5,

**"quiet_start"** : logical -- If it is true, the code will initialize the beam particles using the "quiet start" method.

**"center"** : real array(3) -- The coordinates of the beam center.

**"sigma"** : real array(3) -- The rms values for the beam size in each direction.

**"sigma_v"** : real array(3) -- The rms  values for the beam momentum in each direction.

**"centroid_x"** : real array(3) -- The parameters define the centroid of the beam in x direction. The centroid along ![\xi](https://latex.codecogs.com/gif.latex?\xi)) is ![m](https://latex.codecogs.com/gif.latex?centroid\mbox{_}x(1)*(\xi-\xi_0)^2)+centroid\mbox{_}x(2)*(\xi-\xi_0)+centroid\mbox{_}x(3), where ![m](https://latex.codecogs.com/gif.latex?\xi_0) is the beam center in ![m](https://latex.codecogs.com/gif.latex?\xi) direction.

**"centroid_y"** : real array(3) -- The parameters define the centroid of the beam in y direction. The centroid along ![m](https://latex.codecogs.com/gif.latex?\xi) is ![m](https://latex.codecogs.com/gif.latex?centroid\mbox{_}y(1)*(\xi-\xi_0)^2)+centroidn\mbox{_}y(2)*(\xi-\xi_0)+centroid\mbox{_}y(3), where ![m](https://latex.codecogs.com/gif.latex?\xi_0) is the beam center in ![m](https://latex.codecogs.com/gif.latex?\xi) direction.

**"diag"** : session array(\*), optional -- For the beam, we have three examples for the diagnostic session:

**Example 1 :** 3D beam charge desntiy
```json
{
"name" : ["charge"],
"ndump" : 1
}
```
- **"name"** : string array(\*)-- Available option is "charge" for dumping beam charge density.
- **"ndump"** : ingteger -- For ndump = i, the code will dump the data every i time steps.

**Example 2 :** 2D slice of the beam charge desntiy
```json
{
"name" : ["charge"],
"ndump" : 1,
"slice" : [["xz", 129],["yz",129],["xy",20]]
}
```
- **"name"** : string array(\*) -- Available option is "charge" for dumping beam charge density.
- **"ndump"** : integer -- For ndump = i, the code will dump the data every i time steps.
- **"slice"** : array(\*) -- Each component is a two-componet array containing a string and an integer. The string is "xz", "yz" or "xy" indicating the slice orientation. The integer is the position of that slice in the cell number. 

`Note that the position of the center slice in x (y, z) in the box is ` ![m](https://latex.codecogs.com/gif.latex?2^{indx(y,z)}/2&space;&plus;&space;1).

**Example 3 :** Particle raw data for the beam.
```json
{
"name" : ["raw"],
"ndump" : 1,
"sample" : 10
}
```
- **"name"** : string array(\*) -- Available option is "raw" for dumping beam particla raw data
- **"ndump"** : integer -- For ndump = i, the code will dump the data every i time steps.
- **"sample"** : For sample = i, the code will dump one particle raw data from every i particles.

### The "species" session

In "qpinput.json", the "species" is an array. Each component in "species" is a session that defines the parameters related to each plasma particle. 

#### 1. Transversely Uniform Plasma

**"profile"** : 0 -- The profile ID for the transversely uniform plasma.

**"ppc"** : integer array(2) -- The numbers of simulated particles per cell in x and y directions.

**"q"** : real -- The charge for each plamsa particle. E.g., it is -1.0 for an electron.

**"m"** : real -- The rest mass for each plasma particle. E.g. it is 1.0 for an electron and 1836.15267389 for a proton.

**"density"** : real -- The density of the plasma particle.

**"longitudinal_profile"** : string -- It can be "uniform" or "piecewise".

**"piecewise_density"** : real array(\*) -- The density array for the longitudinal piecewise plasma profile.

**"piecewise_s"** : real array(\*) -- The s array for the longitudinal piecewise plasma profile.

`Note that minimum value of this arry should not be larger than 0.0 and the maximum value should not be smaller than "time" in the "simulation" session. This array should also be monotonically increasing.`

**"diag"** : session array(\*), optional -- For the species, we have two examples for the diagnostic session:

**Example 1 :** 3D desntiy diagnostics for the species
```json
{
"name" : ["charge","jx"],
"ndump" : 1
}
```
- **"name"** : string array(\*)-- Available options are "charge" (for dumping species charge density) and "jx", "jy" and "jz" (for dumping species current densities).

- **"ndump"** : ingteger -- For ndump = i, the code will dump the data every i time steps.

**Example 2 :** 2D slice of the species desntiy
```json
{
"name" : ["charge"],
"ndump" : 1,
"slice" : [["xz", 129],["yz",129]]
}
```
- **"name"** : string array(\*) -- Available options are "charge" (for dumping species charge density) and "jx", "jy" and "jz" (for dumping species current densities).

- **"ndump"** : integer -- For ndump = i, the code will dump the data every i time steps.

- **"slice"** : array(\*) -- Each component is a two-componet array containing a string and an integer. The string is "xz", "yz" or "xy" indicating the slice orientation. The integer is the position of that slice in the cell number. 

`Note that the position of the center slice in x (y, z) in the box is ` ![m](https://latex.codecogs.com/gif.latex?2^{indx(y,z)}/2&space;&plus;&space;1).

### The "field" session

In the "field" session, we have the "diag" sessions for setting the diagnostics for field quantities.

**"diag"** : session array(\*), optional -- For the fields, we have two examples for the diagnostic session:

**Example 1 :** 3D field diagnostics
```json
{
"name" : ["ex","ez"],
"ndump" : 1
},
```
- **"name"** : string array(\*)-- Available options are "ex", "ey", "ez", "bx", "by", "bz" and "psi" (which is the pseudo potention of the plasma wake).

- **"ndump"** : ingteger -- For ndump = i, the code will dump the data every i time steps.

**Example 2 :** 2D slice of the field.
```json
{
"name" : ["ex","by","ez","psi"],
"ndump" : 1,
"slice" : [["xz", 129],["yz", 129]]
}
```
- **"name"** : string array(\*)-- Available options are "ex", "ey", "ez", "bx", "by", "bz" and "psi" (which is the pseudo potention of the plasma wake).

- **"ndump"** : ingteger -- For ndump = i, the code will dump the data every i time steps.

- **"slice"** : array(\*) -- Each component is a two-componet array containing a string and an integer. The string is "xz", "yz" or "xy" indicating the slice orientation. The integer is the position of that slice in the cell number. 

`Note that the position of the center slice in x (y, z) in the box is ` ![m](https://latex.codecogs.com/gif.latex?2^{indx(y,z)}/2&space;&plus;&space;1).


