# From Source #

## New installation ##
**This is bugged at the moment for installations for with mkl, use old version**
```
git clone --recursive https://github.com/votca/votca.git SOURCEDIR
cd SOURCEDIR
mkdir build
cd build
cmake -DBUILD_CSGAPPS=ON -DBUILD_CTP=ON -DBUILD_XTP=ON ..
make -j4
```

To change the installation directory to /PATH/TO/DIRECTORY

```
cmake -DBUILD_CSGAPPS=ON -DBUILD_CTP=ON -DBUILD_XTP=ON -DCMAKE_INSTALL_PREFIX=/PATH/TO/DIRECTORY ..
```


To get the newest version, run

```
cd votca
git submodule foreach git checkout master
git submodule foreach git pull
```



Using this code via docker:
```
docker pull votca/votca
docker run -it votca/votca /bin/bash
```
## Old installation ##

Check the csg and tools [dependencies](https://github.com/votca/csg/wiki/Dependencies) first. Do **NOT** download anything yourself, this done by `build.sh` below.

When installing for the first time, run the following commands in bash:
```
prefix=WHERE/TO/INSTALL/VOTCA
mkdir -p ${prefix}/src
cd ${prefix}/src
wget https://raw.githubusercontent.com/votca/buildutil/master/build.sh
chmod +x build.sh
./build.sh --prefix ${prefix} --dev tools csg ctp xtp
```
Replace the _WHERE/TO/INSTALL/VOTCA_ with directory where you want to install votca, usually ${HOME}/votca is good choice.

This commands will:
  * Create a directory, where the sources are store (above `${prefix}/src`)
  * Go there
  * Download our build script
  * Make the build script executable
  * Run the build script to download all votca modules using git, it uses the development version, as xtp still undergoes extensive development and no release yet exists.


# Running the program

To run the program, source the VOTCARC file, i.e. in bash
```
source ~/votca/bin/VOTCARC.bash
```
In csh
```
source ~/votca/bin/VOTCARC.csh
```

# Dependencies
The following packages should be installed (Ubuntu)
```
cmake git g++ libexpat-dev libfftw3-dev libgsl-dev libboost-all-dev txt2tags libsqlite3-dev wget libhdf5-dev graphviz pkg-config psmisc libeigen3-dev libxc-dev libceres-dev
```

# Compiling the manual
To compile the manual you will need additionally (Ubuntu)
```
xfig inkscape gsfonts-X11 ghostscript texlive texlive-latex-extra texlive-humanities
```

#If you want to use the Intel/MKL compiler/library 

```
set DIR WHEREINTELINSTALLATIONIS

prepend-path PATH                  $DIR/bin:$DIR/mpirt/bin/intel64:$DIR/bin/intel64:$DIR/bin/intel64_mic:$DIR/debugger/gui/intel64
prepend-path LIBRARY_PATH          $DIR/lib/intel64:$DIR/ipp/lib/intel64:$DIR/mkl/lib/intel64:$DIR/tbb/lib/intel64
prepend-path LD_LIBRARY_PATH       $DIR/lib/intel64:$DIR/ipp/lib/intel64:$DIR/mpirt/lib/intel64:$DIR/mkl/lib/intel64:$DIR/tbb/lib/intel64
prepend-path MANPATH               $DIR/man/en_US
prepend-path INTEL_F_DOC           $DIR/composerxe/Documentation/en_US/compiler_f
prepend-path INTEL_C_DOC           $DIR/composerxe/Documentation/en_US/compiler_c
prepend-path INTEL_D_DOC           $DIR/composerxe/Documentation/en_US/idb
prepend-path INCLUDE               $DIR/mkl/include
prepend-path FPATH                 $DIR/mkl/include
prepend-path CPATH                 $DIR/mkl/include:$DIR/tbb/include
prepend-path MIC_LD_LIBRARY_PATH   $DIR/lib/mic:$DIR/mkl/lib/mic:$DIR/tbb/lib/mic
prepend-path NLSPATH               $DIR/lib/intel64/locale/%l_%t/%N:$DIR/ipp/lib/intel64/locale/%l_%t/%N:$DIR/mkl/lib/intel64/locale/%l_%t/%N:$DIR/debugger/intel64/locale/%l_%t/%N

setenv INTEL_LICENSE_FILE          WHERELICENSEFILEIS
setenv MKLROOT                     $DIR/mkl
setenv IPPROOT                     $DIR/ipp
setenv TBBROOT                     $DIR/tbb
setenv COMPILER intel15

setenv CC       icc
setenv CXX      icpc
setenv F77      ifort
setenv FC       ifort
setenv F90      ifort
```

# Compiler options #

the standard compiler Release build is `-O3`

you can use for GCC: `-mtune=native -march=native`
which should enable higher vectorization

for ICC: `-xhost `and maybe `-ipo`
is enough 
do not use `-fast` or `-ofast` as it seriously screws up results