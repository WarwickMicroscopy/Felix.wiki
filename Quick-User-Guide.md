_Felix_ is a Bloch wave simulation/refinement code, specifically for D-LACBED diffraction patterns. Written and compiled using Fortran 95.

## Installation and Compilation

* Freely available to download from [Github](https://github.com/RudoRoemer/Felix) or [Linux](http://anorien.csc.warwick.ac.uk/mirrors/OBS/warwick.ac.uk:/Physics:/Felix/)

* [LAPACK](http://www.netlib.org/lapack/) & [FFTW3](http://www.fftw.org/) libraries required.

* For more information see the [**Download**](https://github.com/RudoRoemer/Felix/wiki/Download) page
  
## Input files

_Felix_ requires two separate input files and one optional input file:
  
### felix.inp  
_**Only file required to be manually changed**_

This is the main input file. All possible user controlled parameters are initiated here through a 'FLAG' and value system.
	
The format must be the same as the [sample input file](https://github.com/RudoRoemer/Felix/blob/master/samples/FR-GaAs/felix.inp). The simplest way to construct an input file is to simply run _Felix_ without felix.inp in the working directory. _Felix_ will print a sample one out for you to the screen in the format required.

Otherwise, it is recommended the user copies one of the sample input files and modifies the values. In the majority of simulations, only a few parameters may require changing. A description of each is given below.

(\*) *Indicates variables which generally change for different simulations.*

**IWriteFLAG**  
Controls the amount of information printed to the screen (or log file) during the simulation.
0 - No information is printed to the screen, apart from start and stop messages  
1 - Only information in subroutines successfully entered are printed  
2 - 1st level of info is printed: key information is printed  
3 - 2nd level of info: additional information is printed  
10 - Final level of info: All information is printed to the screen  

_Developers note: Some messages have been printed to aid with debugging. To access the debug messaging mode, simply add 100 to the **IWriteFLAG** (i.e. 1st level of info in debug mode would be 102). More output allows for easier debugging, but will slow the execution._

**IImageFLAG**  
Determines the type(s) of output images to be produced by _Felix_.
0 - Montages of diffraction patterns. Produces one pattern per thickness (per **RDeltaThickness**) in .bin file format    
1 - Individual reflections saved in .bin file format. Reflections will be bundled into separate folders for each thickness  
2 - Amplitude and phase images will be saved. Phase and amplitude images will be saved individually for each reflection and labelled -A or -P respectively  
Any combination (in any order) of up to three of these options can be specified to suit the user’s requirements. For example: `IImageFLAG                = 012` will output all three types of images. 

**IScatterFactorMethodFLAG**  
Determines method by which to calculate potentials. Kirkland, option zero, is recommended.
0 - Kirkland Method (103 elements)  
1 - Peng (98 elements)  
2 - Doyle and Turner (68 elements)  

**IMaskFLAG**  
Choose either a circular or square incident beam. Neither setting affects the physics of the simulation. The square beam simplifies the computation, although there is no discernible slow down with the circular beam. 
0 - Circular  
1 - Square  

**IHolzFLAG**  
Choose to limit the simulation to the zeroth order Laue zone.                          
0 - No (ZOLZ only, faster)                                              
1 - Yes (Includes HOLZ, slower)  


**IAbsorbFLAG**  
Choose to include absorption in the simulation.                                                           
0 - None                                                                                                    
1 - Proportional Model                                                               
2 - Bird and King Model (note this means that absorption is no longer an independent parameter and is determined by the isotropic Debye-Waller factors). 


**IAnisoDebyeWallerFLAG**  
Choose to use anisotropic Debye-Waller factors (if available).
0 - No  
1 - Yes  

**IPixelCount**  
Pixel Radius of images, simulation scales as the square of this number but primary parallelisation is over pixels (i.e. more pixels, more cores can be used effectively). 64 is good for images, 128+ is better for quantitative analysis.


**IMinReflectionPool**  
Controls the minimum number of reflections accessible in the Bloch problem (i.e. during diagonalisation). This value should be 2-4 times the value of **IMinStrongBeams**.

**IMinStrongBeams**  
This parameter sets the minimum number of beams over which the diagonalisation is performed; increasing it will result in greater accuracy of the final diffraction pattern. The simulation time increases in proportion to the cube of this number.
N.B. As the material complexity increases (size of the unit cell/number of reflections), so does the simulation time. The approximate (simple material, **IReflectOut** = 7) simulation times for a single core machine are given below:_

|IMinReflectionPool	|IMinStrongBeams	|Time (s)|	Quality of pattern|
|---|---|---|---|
10 - 50|	7 - 20|	Under 1 minute (Usually Seconds)|	Poor – usually to check correct position of diffraction spots
50 - 150|	20 - 50	|Under 10 minutes|	Okay – Produces nice pictures. Still not great for quantitative analysis
150 – 500†|	50 – 125|	Under 30 minutes|	Produces high quality data, can be used to discern various symmetries of the material

†*For a material of serious complexity, a very high quality dataset requires up to 1000 IMinReflectionPool & up to 300 IMinStrongBeams – this may take hours.*

**IMinWeakBeams**  
Minimum number of weak beams with which to perturb the Strong beams. In practice this has almost no useful effect on the simulations.

**RDebyeWallerConstant**  
If no Debye-Waller factor is found in the .cif file, this value will be used for all atomic species missing the factor. It determines the effect of thermal vibrations on the final diffraction pattern.
Note: this is the B factor, not U.

**RAbsorptionPer**  
Defines the percentage of absorption applied to the potentials when using the proportional model, this value will be used for all atomic species.

**RConvergenceAngle**
Defines the convergence angle of the beam (in units of half the minimum g-vector magnitude).  At a value of 1, discs in a CBED pattern will touch at their edges. 

**IIncidentBeamDirection**\*  
Incident beam direction (Zone axis) expressed in the crystal reference frame in integer Miller indices. A real space vector. Requires square brackets and separation between indices by commas, e.g. [1,1,1]

**IXDirection**
Chosen X-axis (horizontal right in the output patterns) expressed in integer Miller indices. A reciprocal space vector. Requires square brackets and separation between indices by commas, e.g. [-1,1,0]

**INormalDirection** 
Plane normal to the surface of crystal in integer Miller indices. A real space vector. Requires square brackets and separation between indices by commas, e.g. [1,1,1]

**RAccelerationVoltage**   
Acceleration voltage of the microscope expressed in kV

**RInitialThickness**  
Lower bound thickness to be applied (Angstroms)

**RFinalThickness**   
Upper Bound Thickness to be Applied (Angstroms)

**RDeltaThickness**  
Step between thicknesses (Angstroms)

**IReflectOut**  
The number of the reflections to be included in the final image(s)
  
  
**_The remaining parameters apply to FelixRefine only_**  

**IRefineModeFLAG**  
Variables to refine. There are currently 12 options:  
A - Structure factors                  
B - Atomic coordinates  
C - Occupancies  
D - Isotropic Debye-Waller factors  
E - Anisotropic Debye-Waller factors   
F - Lattice lengths   
G - Lattice angles  
H - Convergence angle  
I - Absorption  
J - Accelerating voltage  
K - Scale factor  
L - Structure factors by the bisection method  
  
And one simulation option:  
S - Simulation only: will output all thicknesses in the specified range rather than the one best fit to experimental data  


**IWeightingFLAG**  
Order g-vectors significance according to the following:  
0 - Uniform weighting  
1 - Smaller g-vectors more significant  
2 - Larger g-vectors more significant  

**IContinueFLAG**  
Choose to continue a previous incomplete refinement  
0 - New refinement  
1 - Continue previous refinement  


**ICorrelationFLAG**   
Experimental to simulated image fit method:                
0 - Phase Correlation           
1 - Residual sum of squares (non-functional)  
2 - Normalised cross correlation  
3 - Masked cross-correlation  


**IImageProcessingFLAG**  
Apply one of the following operations before correlating the experimental-simulation image set:  
0 - No processing
1 - Square root all pixels                                    
2 - Natural logarithm of all pixels  


**RBlurRadius**  
Radius of Gaussian blur to simulated images to obtain a good fit to experimental data  


**INoofUgs**\*  
For refinements A and L only.  The number of structure factors to change during each refinement iteration  


**IAtomicSites**  
For refinements B,C,D and E only.  The ID of atoms that will be changed during each refinement iteration accoring to their position in the input .cif


**IPrint**  
Felix will output data every 'IPrint' iterations


**RSimplexLengthScale**  
Initial vertex length of the simplex in parameter space  


**RExitCriteria**  
Quit value: Defines the minimum simplex size or improvement per iteration needed to continue.  


***
### felix.cif

In order to run a diffraction pattern simulation or refinement, a crystallographic information file (CIF) is required. This provides _Felix_ with the structural information of the crystal.

Unfortunately, CIF files have no strictly agreed standard. Some of the problems encountered during simulation are caused by a CIF file written outside the standard _Felix_ expects. Measures have been taken to negate the effects of a wide range of CIF file formats.

[Three sample materials](https://github.com/RudoRoemer/Felix/tree/master/samples) have been provided. These are the recommended styles of CIF file for the _Felix_ user.

They were taken from the [ICSD](http://cds.rsc.org/).
***  

### felix.hkl (Refine:Required, Sim:Optional Input file)
In refine mode the user will need to define the reflection(s) output by _Felix_ according to the number of experimental images. This file provides the means to do so. Sim mode will run without the files existence. It is therefore not provided in the simulation samples. For refine mode, please see the [sample file](https://github.com/RudoRoemer/Felix/blob/master/samples/FR-GaAs/felix.hkl)

The filename has to be called felix.hkl, and placed in the working directory (in the /samples/Si, samples/GaAs etc. directory when using one of the sample materials)

The format is three coordinate numbers, all separated by a line, within square brackets:
i.e.

    [1,0,0]  
    [2,1,0]  
    [0,0,1]	 

***
## Experimental Images
Please see the [FR-GaAs](https://github.com/RudoRoemer/Felix/tree/master/samples/FR-GaAs) sample page. The file names must be in the following format:

felix.hkl.img  (e.g. felix.010.img)

***
## Output
 
_Felix_ outputs a binary image file (montage/individual reflections/amplitude and phase combination) in the working directory (for samples, it is the same directory as the input files). Reflections and amplitude images will be stored in their own directory (which is created in the working directory)  Instructions on how to convert .bin files to an image can be found on the [**Examples**](https://github.com/RudoRoemer/Felix/wiki/Examples) page.

## References
1. _Kirkland, E. J., Advanced Computing in Electron Microscopy, New York: Springer, (1998)._  
2. _Peng, L.-M., Ren, G., Dudarev, S. L. & Whelan, M. J. ActaCryst. A52, 257–276 (1996)._  
3. _Doyle, P. A. & Turner, P. S. Acta Cryst. A24, 390–397, (1968)._
