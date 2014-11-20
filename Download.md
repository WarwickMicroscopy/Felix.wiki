You can of course download Felix' source from GitHub directly.
***
Alternatively, you can also use pre-build RPM for Linux distributions. Point your Yast or zypper to

http://anorien.csc.warwick.ac.uk/mirrors/OBS/warwick.ac.uk:/Physics:/Felix/

and select the appropriate target architecture for your system. For example, for SuSe 13.1, type
```
zypper addrepo http://anorien.csc.warwick.ac.uk/mirrors/OBS/warwick.ac.uk:/Physics:/Felix/openSUSE_13.1 felix
```
This gives
```
Adding repository 'Felix'
....................................................................................................[done]
Repository 'Felix' successfully added
Enabled: Yes
Autorefresh: No
GPG check: Yes
URI: http://anorien.csc.warwick.ac.uk/mirrors/OBS/warwick.ac.uk:/Physics:/Felix/openSUSE_13.1
```
Then, install it via
```
zypper install felix
```
You can now run 'felixsim'! In order to do so, you need 
* felix.inp, the input file describing your diffraction experiment (how many beams, what energy, etc.) 
* felix.sca, the scattering factor data and
* felix.cif, the .cif file describing your crystal to be diffracted from.

***
felix provides some sample file which you might want to use as a starting point (and to check the it works). You can find the location of these via
```
aquarius ~>find /usr -name "Si"
/usr/share/doc/packages/felix/samples/Si
```
and similarly for "GaAs" and "NaBiTiO3". For "Si", the directory contains
```
aquarius ~>ls /usr/share/doc/packages/felix/samples/Si
EntryWithCollCode51688 - Si.cif  felix.sca
felix.cif                        F-WI-M-T01000-P00539-sampleimage-highq.jpg
felix-highq.inp                  F-WI-M-T01000-P00539-sampleimage-quick.jpg
felix.inp                        F-WI-M-T01000-P00539-sampleoutput-highq.bin
felix-quick.inp                  F-WI-M-T01000-P00539-sampleoutput-quick.bin
```
Here "highq" and "quick" indicate sample input and output for a high-quality and a quick run.
***
Running felix is simple, just type in the directory with the .inp, .cif and .sca files
```
aquarius>felixsim
 --------------------------------------------------------------
 FelixSim: Version 1.9, Build 1.0
           Date Thu, 13 Nov 2014, 10:06:0
           Status alpha, Author RAR
           on rank=            0  of            1  in total.
 --------------------------------------------------------------
 Input()
 IWriteFLAG =            1
.
.
.
FelixSim(           0 ) Entering BlochLoop()
aquarius>
```
Similarly, for a parallel startup, type
```
aquarius>mpirun -n 4 felixsim
 --------------------------------------------------------------
 FelixSim: Version 1.9, Build 1.0
           Date Thu, 13 Nov 2014, 10:06:0
           Status alpha, Author RAR
           on rank=            0  of            4  in total.
 --------------------------------------------------------------
 Input()
.
.
.
 FelixSim(           0 ) Entering BlochLoop()
 FelixSim(           1 ) Version 1.9, Build 1.0        , used time=           0 hrs            0 mins            0 Seconds
 FelixSim(           2 ) Version 1.9, Build 1.0        , used time=           0 hrs            0 mins            0 Seconds
 FelixSim(           3 ) Version 1.9, Build 1.0        , used time=           0 hrs            0 mins            0 Seconds
aquarius>
```
where we have used 4 processors.