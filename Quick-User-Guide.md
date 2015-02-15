_Felix_ is a Bloch wave simulation code, specifically for D-LACBED diffraction patterns. Written and compiled using Fortran 95.

##Installation and Compilation

Code freely available to download from:

Github: https://github.com/RudoRoemer/Felix  
Linux: http://anorien.csc.warwick.ac.uk/mirrors/OBS/warwick.ac.uk:/Physics:/Felix/

_Felix_ requires the use of LAPACK & FFTW3 libraries

For more information see the [**Download**](https://github.com/RudoRoemer/Felix/wiki/Download) page

  
##Input files

_Felix_ requires three separate input files and one optional input file:
  
###felix.inp  
_**Only file required to be manually changed**_

This is the main input file. All possible user controlled parameters are initiated here through a 'FLAG' and value system.
	
The format must be the same as the sample input files [(e.g. /Felix/samples/Si)] (https://github.com/RudoRoemer/Felix/tree/master/samples/Si). The simplest way to construct an input file is to simply run _Felix_ without felix.inp in the working directory. _Felix_ will print a sample one out for you to the screen (in the format required).

Otherwise, it is recommended the user copies one of the sample input files, and modifies the values for their intended purpose. In the majority of simulations, only a few parameters should need changing. A description of each of them is given below.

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

**IOutputFLAG**  
Determines the amount of calculated variables which will be saved during the simulation.

*Not implemented yet, please select 0*

0 - Nothing is saved (Fastest)  
1 - Ug Matrix will be saved in binary format  
2 - Eigenspectra is saved in binary format  
3 - Wavefunctions are saved in binary format  

Any combination (in any order) of up to three of these options can be specified to suit the user’s requirements. See IImageFLAG example for format

**IBinorTextFLAG**  
Select binary or text output files. Binary files are smaller and faster to read/write. Text files on the other hand are easier to import into other programs (for later use).

*Text Flag not implemented yet*  
0 - Binary  
1 – Text  

**IScatterFactorMethodFLAG**  
Determines method by which to calculate potentials. Kirkland, option zero, is recommended.

0 - Kirkands Method (103 elements)  
1 - Peng (98 elements)  
2 - Doyle and Turner (68 elements)  

**ICentralBeamFLAG**  
*Not yet implemented – please select 1*

Exclude the [000] beam from the final image(s). This improves the relative intensity

0 - No central beam  
1 - Central beam included  

**IMaskFLAG**  
Choose either a circular or square input beam. 

Neither setting affects the physics of the simulation. The square beam simplifies the computation, although there is no discernible slow down with the circular beam. It is recommended the user selects the circular beam.

0 - Circular  
1 - Square  

**IZolzFLAG**  
Choose to limit the simulation to the zeroth order laue zone.

0 - No (Includes HOLZ, slower)  
1 - Yes (ZOLZ only, faster)  

_N.B.  **IZolzFLAG** is also dependent on the number of reflections (you need a high enough setting of **IReflectOut** to ‘reach’ the HOLZ). In most cases (i.e. in most analysis), the user shouldn't require HOLZ._

**IAbsorbFLAG**  
Choose to include absorption in the simulation.

*Currently, only the proportional model is available (or none).*

0 - None  
1 - Proportional Model  
2 - Einstein Model (Perturbative approach)  
3 - Einstein Model (Exact Approach)  

**IAnisotropicDebyeWallerFLAG**  
Choose to use anisotropic Debye-Waller factors (if available).

0 - No  
1 - Yes  

**IBeamConvergenceFLAG**  
*Not Yet Implemented, please set as 1*

**IPseudoCubicFLAG**  
Indicates whether the given directions are expressed in Pseudocubic or Orthorhombic notation.

*Pseudocubic coordinates not yet implemented, please select 0.*

0 - Orthorhomnic  
1 – PseudoCubic  

**IXDirectionFLAG**  
If set to zero, _Felix_ will ignore any specified X Direction (**IXDirectionX/Y/Z**). It will then take the shortest g-vector as the X direction.

0 - Ignore X Direction  
1 - Use X Direction  

**IPixelCount**  
Pixel Radius of images, simulation scales as the square of this number but primary parallelisation is over pixels (i.e. more pixels, more cores can be used effectively). 64 is good for images, 128+ is better for quantitative analysis.


**IMinReflectionPool**\* (IMPORTANT)  
Controls the minimum number of reflections accessible in the Bloch problem (i.e. during diagonalisation). Ideally this value should be 2-4 times the value of **IMinStrongBeams**.

**IMinStrongBeams**\* (IMPORTANT)  
This parameter sets the minimum number of beams over which the diagonalisation is pre-formed; increasing it will result in greater accuracy of the final diffraction pattern. This will, on the other hand, increase the simulation time.

_N.B. As the material complexity increases (size of the unit cell/number of reflections), so does the simulation time. The approximate (simple material, **IReflectOut** = 7) simulation times for a single core machine are given below:_

|IMinReflectionPool	|IMinStrongBeams	|Time (s)|	Quality of pattern|
|---|---|---|---|
10 - 50|	7 - 20|	Under 1 minute (Usually Seconds)|	Poor – usually to check correct position of diffraction spots
50 - 150|	20 - 50	|Under 10 minutes|	Okay – Produces nice pictures. Still not great for quantitative analysis
150 – 500†|	50 – 125|	Under 30 minutes|	Produces high quality data, can be used to discern various symmetries of the material

†*For a material of serious complexity, a very high quality dataset requires up to 1000 IMinReflectionPool & up to 300 IMinStrongBeams – this may take hours.*

**IMinWeakBeams**  
Minimum number of weak beams with which to perturb the Strong beams.

**RBSBmax**  
Maximum weak beam perturbation strength before the beam is considered strong.

**RBSPmax**  
Maximum weak beam perturbation of a prior weak beam.

**RConvergenceTolerance (%)**  
_Not yet implemented._
	       

**RDebyeWallerConstant**  
If no Debye-Waller factor is found in the .cif file, this value will be used for all atomic species missing the factor. It determines the effect of thermal vibrations on the final diffraction pattern.
Note: this is the B factor not U

**RAbsorptionPer**  
Defines the percentage of absorption applied to the potentials when using the proportional model, this value will be used for all atomic species.

**ROuterConvergenceAngle**\*  
Defines the outer convergence angle of the beam (in units of half the minimum g-vector magnitude).  At a value of 1, all beams will touch at their edges. Values greater than 1 will (experimentally) cause beams to overlap. In the simulation, this will not occur.

**RInnerConvergenceAngle**  
Defines the inner convergence angle of the beam (same units as outer convergence angle). For most/all simulations it should be set to zero. This parameter cuts out the central convergence angle of the beam (creating a ‘doughnut’ shaped convergent incident beam). This has the effect of cutting out the central portion of the each D-LACBED reflection.

**IIncidentBeamDirectionX**\*  
X Component of the incident beam direction (Zone axis) expressed in the crystal reference frame in real space.

**IIncidentBeamDirectionY**\*  
Y Component of the incident beam direction (Zone axis) expressed in the crystal reference frame in real space.

**IIncidentBeamDirectionZ**\*  
Z Component of the incident beam direction (Zone axis) expressed in the crystal reference frame in real space.

**IXDirectionX**†  
X component of the chosen X-axis expressed in the crystal reference frame in reciprocal space

**IXDirectionY**†  
Y component of the chosen X-axis expressed in the crystal reference frame in reciprocal space

**IXDirectionZ**†  
Z component of the chosen X-axis expressed in the crystal reference frame in reciprocal space

† _N.B. If  **IXDirectionFLAG** is set to zero, the above will be disregarded. The x-axis will be defined by the shortest g-vector._

**INormalDirectionX**\*  
X component of the plane normal to the surface of crystal in real space

**INormalDirectionY**\*  
Y component of the plane normal to the surface of crystal in real space

**INormalDirectionZ**\*   
Z component of the plane normal to the surface of crystal in real space

*N.B. Most of the time, the normal direction will be the same as the incident beam direction*

**RAccelerationVoltage**   
Acceleration voltage of the microscope expressed in KV

**RInitialThickness**  
Lower bound thickness to be applied (Angstroms)

**RFinalThickness**   
Upper Bound Thickness to be Applied (Angstroms)

**RDeltaThickness**  
Step between thicknesses (Angstroms)

**IReflectOut**  
The number of the reflections to be included in the final image(s)


**_The remaining parameters apply to FelixRefine only_**

**IImageOutputFLAG**  
Choose whether _FelixRefine_ will output images at the conclusion of the refinement

0 - No  
1 - Yes  

**IDevFLAG**  
*Unused, awaiting removal*

**IRefineModeFLAG**  
Choose the refinement variable(s)

0 - Refine Debye-Waller Factor  
1 - Refine Structure Factors (UGs)  
2 - Refine Thickness  



***
###felix.cif

In order to run a diffraction pattern simulation, or refinement, a crystallographic information file (CIF) is required. This provides _Felix_ with the required structural information of the crystal in question.

Unfortunately, CIF files have no strictly agreed standard. Many of the problems encountered in the output images are caused by a CIF file written outside the general standard _Felix_ expects.  As explained in the Read CIF File section, measures have been taken to negate the effects of a wide range of CIF file formats. It is still on the other hand, the root problem of most simulation difficulties.

**Read CIF File**† also contains a section defining the CIF file parameters _Felix_ uses.

Three sample files under the folder: /Felix/samples are provided. These are the recommended styles of CIF file for the _Felix_ user.

They were taken from: http://cds.rsc.org/   (Under the ICSD)
***  
###felix.sca
  
This contains the scattering factors, of which _Felix_ uses to calculate the Structure Factors. The User has a choice of three methods:

1.	Kirkland (_1_)  
2.	Doyle & Turner (_2_)   
3.	Peng (_3_)  

The suggested (and most recent) scattering factor method is Kirkland. All three will work, with a limited effect on the final diffraction pattern.

*N.B. _Felix_ will soon be updated with the most recent scattering factors*

It is NOT recommended the user defines, or changes the .sca file, unless they have the required expertise and have thoroughly read the section on **Read Sca File**†.

† To be uploaded soon


***
###felix.hkl (Optional Input file)


Occasionally, the user may want to look at a certain reflection(s) output by _Felix_. This file provides the means to do so. _FelixSim_ will run perfectly without the existence of this file. It is therefore not provided. If the user requires it, an example is given below:

The filename has to be called felix.hkl, and placed in the working directory (in the /samples/Si, samples/GaAs etc. directory when using one of the sample materials)

The format is three coordinate numbers, all separated by a line, within square brackets:
i.e.



    [1,0,0]  
    [2,1,0]  
    [0,0,1]	 

***
##Output
 
_Felix_ outputs a binary image file (montage/individual reflections/amplitude and phase combination) in the working directory (for samples, it is the same directory as the input files). Reflections and amplitude images will be stored in their own directory (which is created in the working directory)  Instructions on how to convert .bin files to an image can be found on the [**Examples**](https://github.com/RudoRoemer/Felix/wiki/Examples) page.

##References
1. _Kirkland, E. J., Advanced Computing in Electron Microscopy, New York: Springer, (1998)._  
2. _Peng, L.-M., Ren, G., Dudarev, S. L. & Whelan, M. J. ActaCryst. A52, 257–276 (1996)._  
3. _Doyle, P. A. & Turner, P. S. Acta Cryst. A24, 390–397, (1968)._
