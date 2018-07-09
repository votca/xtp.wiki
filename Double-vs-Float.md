Votca-xtp can be compiled with float or double support,

if compiled with float, some GWBSE calculations will speed up and memory usage will be significantly reduced for larger systems. Default is float support as double precison is rarely neeeded.

###  Compile with double support 

execute 
``cmake -DGWBSE_DOUBLE=1 .``

 in the source folder.


