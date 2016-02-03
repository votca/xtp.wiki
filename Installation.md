# From Source #
Check the csg and tools [dependencies](https://github.com/votca/csg/wiki/Dependencies) first. Do **NOT** download anything yourself, this done by `build.sh` below.

When installing for the first time, run the following commands in bash:
```
prefix=WHERE/TO/INSTALL/VOTCA
mkdir -p ${prefix}/src
cd ${prefix}/src
wget https://raw.githubusercontent.com/votca/buildutil/master/build.sh
chmod +x build.sh
./build.sh --prefix ${prefix} --dev tools csg xtp
```
Replace the _WHERE/TO/INSTALL/VOTCA_ with directory where you want to install votca, usually ${HOME}/votca is good choice.

This commands will:
  * Create a directory, where the sources are store (above `${prefix}/src`)
  * Go there
  * Download our build script
  * Make the build script executable
  * Run the build script to download all votca modules using git, it uses the development version, as xtp still undergoes extensive development and no release yet exists.
