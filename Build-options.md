## PPLIST

PPLIST can be used to specify pre-configured build options.  They are set as a space-separated list in `makenek`, e.g.:
```
PPLIST="OPT1 OPT2 OPT3"
```
Below are descriptions of some of the `PPLIST` options.

### XSMM

When `XSMM` is in `PPLIST`, [libxsmm](https://github.com/hfp/libxsmm) is used to implement the matrix multiplies in `mxm`.  When specifying `XSMM`, the libxsmm library must be built externally add added to the `USR_LFLAGS` options in makenek, e.g.:
```
USR_LFLAGS="-L/home/foo/libxsmm/lib -lxsmm"
``` 

libxsmm can be downloaded or checked out [here](https://github.com/hfp/libxsmm/releases) and is built with a plain make:
```
wget https://github.com/hfp/libxsmm/archive/1.4.3.tar.gz -O libxsmm.tgz
tar xf libxsmm.tgz 
mv libxsmm-1.4.3/ libxsmm
cd libxsmm
make
```

### BGQ

When `BGQ` is in `PPLIST`, `mxm` calls of certain sizes are implemented IBM's [QPX intrinsics](https://www.alcf.anl.gov/user-guides/ibm-references#qpx-vector-instruction-set-architecture), significantly improving performance.  When running on the BlueGene/Q architecture, e.g. [Mira](https://www.alcf.anl.gov/mira), this option should always be used.