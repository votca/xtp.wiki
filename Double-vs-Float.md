Votca-xtp can be compiled with float or double support,

if compiled with float, some GWBSE calculations will speed up and memory usage will be significantly reduced for larger systems. Default is float support as double precison is rarely neeeded.

###  Compile with double support 

execute 
``cmake . -DGWBSE_DOUBLE=1 ``

 in the source folder.

Benchmark:
4 core Intel(R) Core(TM) i5-4690 CPU @ 3.50GHz compiled with intel 15 compiler an mkl
4-threads  Alq3
double 2:08 min float 1.49 min
