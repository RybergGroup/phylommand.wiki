This project is still no public, but will be shortly.

# Welcome to the phylommand wiki!
Phylommand is a software package including four plus one programs. The four core programs are for creating, manipulating, and/or getting basic statistics from trees or working with pairwise alignments.

## Installation
Phylommand is written in C++ and can be compiled using make and the gnu compilers. The basic version with the four core programs can be compiled executing make on the command line in the folder with the phylommand code (the downloaded files):

    make

Phylommand has been successfully compiled on linux (Ubuntu) and MacOS X, and also on Windows using MinGW, but then with the WIN=YES option:

    make WIN=YES

On Bash on Ubuntu on Windows (available for Windows 10 anniversary update), phylommand has been installed just as on linux (i.e. without the WIN=YES option).
There are three major additional options for phylommand.

PTHREADS=YES enables the use of multi-threading when working with pairwise alignments (not compatible with WIN=YES).

NLOPT=YES require that the library [NLopt](http://ab-initio.mit.edu/wiki/index.php/NLopt) is installed. On Ubuntu 16.04 this is available as a package an can be installed from on the command line by:

     sudo apt-get install libnlopt-dev

This option is needed to optimize model parameters using Maximum Likelihood, if you do not want to do that using phylommand you do not need this option.

RUDISVG=YES will compile a rudimentary SVG viewer (rudisvg) as well. This option require the x11 developmental libraries. If rudisvg is installed on bash on Ubuntu on Windows you will need a X server as well, for example [Xming](https://sourceforge.net/projects/xming/), and set the DISPLAY variable:

    export DISPLAY=localhost:0.0

There is no need to do this on OS X or ordinary linux distributions (like Ubuntu).