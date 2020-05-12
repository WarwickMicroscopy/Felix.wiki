We provide three test examples with the distribution of Felix, see [here](https://github.com/RudoRoemer/Felix/tree/master/samples). You can run them and then convert the binary output images into  a JPEG using the Linux/Unix convert routine.
```
> felixsim
> convert -size 539x539 -depth 64 -define quantum:format=floating-point -define quantum:scale=65535.0 -endian lsb GRAY:F-WI-M-T01000-P00539-sampleoutput-highq.bin F-WI-M-T01000-P00539-sampleoutput-highq.jpg
```
The examples containing SHORT in their names should finish in minutes while those with LONG provide high-precision results and runs on a time-scale of hours.

##Si##

The following output is produced from the input file [felix.inp](https://github.com/RudoRoemer/Felix/blob/master/samples/Si/felix.inp).

![felixsim example: Si](http://www2.warwick.ac.uk/fac/sci/physics/research/theory/research/disqs/projects/si-t01000-p00539-sampleimage-highq.jpg)

##GaAs##

The following output is produced from the input file [felix.inp](https://github.com/RudoRoemer/Felix/blob/master/samples/GaAs/felix.inp).

![felixsim example: GaAs](http://www2.warwick.ac.uk/fac/sci/physics/research/theory/research/disqs/projects/gaas-t01000-p00539-sampleimage-highq.jpg)

##NaBiTiO3##

The following output is produced from the input file [felix.inp](https://github.com/RudoRoemer/Felix/blob/master/samples/NaBiTiO3/felix.inp).

![felixsim example: NaBiTiO3](http://www2.warwick.ac.uk/fac/sci/physics/research/theory/research/disqs/projects/nabitio3-t01000-p01169-sampleimage-highq.jpg)