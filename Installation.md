# Installation

Instructions can be found here [VOTCA/VOTCA](https://github.com/votca/votca/blob/master/share/doc/INSTALL.md)

# Compiler options #

the standard compiler Release build is `-O3`

you can use for GCC: `-mtune=native -march=native`
which should enable higher vectorization

for ICC: `-ofast` and maybe `-ipo`
