* [Supported Platforms](Installation#supported-platforms)
    * [Operating Systems](Installation#operating-systems)
    * [System Hardware (Compute Environment)](Installation#system-hardware-compute-environment)
    * [System Hardware (Processor Architectures)](Installation#system-hardware-processor-architectures)
* [Software Prerequisites](Installation#software-prerequisites)
* [HipGISAXS Directory Layout](Installation#hipgisaxs-directory-layout)
* [Installing HipGISAXS](Installation#installing-hipgisaxs)

---   
### Supported Platforms
The following are the platforms on which HipGISAXS has been tested.   
It may support other platforms as well, but has not been tested. Give it a try.

#### Operating Systems
+ GNU/Linux x86_64: Ubuntu, Red Hat Linux, SUSE Linux, Cray Linux Environment (XT5, XE5, XK7, XE6, XC30).
+ Darwin x86_64: Mac OS X (Lion, Mountain Lion, Mavericks).   

You could try HipGISAXS on any 64-bit UNIX based OS, but it may or may not support it. Please let us know about your platform (except Windows!) so that we can include it in our support list.

#### System Hardware (Compute Environment)
+ Clusters/Supercomputers without any accelerators.
+ Clusters/Supercomputers equipped with Nvidia GPUs as accelerators on each node.
+ Clusters/Supercomputers equipped with Intel Phi coprocessor (MIC) on each node.
+ AMD/Intel based generic servers/desktops without any accelerators.
+ AMD/Intel based generic servers/desktops equipped with CUDA-enabled Nvidia GPUs.
+ Intel based generic servers/desktops equipped with Intel Phi coprocessors (MIC).

#### System Hardware (Processor Architectures)
+ AMD/Intel 64-bit processors. We have not extensively tested on various types of processors yet.
+ _Optional._ Fermi or Kepler based Nvidia GPUs with compute capability >= 2.0.
+ _Optional._ Intel MIC based Intel Phi coprocessors. Requires Intel compilers version >= 13.1.0.146.

___
### Software Prerequisites
The HipGISAXS software uses several third-party libraries, and they need to be installed and available on your system in order to compile and run HipGISAXS. First check if these are already available on your system before proceeding to installation. If any of these are not installed, you can download and install them yourself.   
The following are the dependencies of HipGISAXS software:
1. GNU C/C++ compilers, version >= 4.3 and <= 4.7, for CPU and GPU versions, OR Intel C/C++ compilers, version >= 13.1.0.146, necessary for MIC version. Can be used for other versions. 2. Nvidia CUDA version > 4.x. (>= 5.0 recommended). CUDA can be obtained from: http://developer.nvidia.com/cuda/cuda-downloads NOTE: CUDA is NOT required if compiling for CPU-only or MIC versions. 3. GNU (Intel) compiled (depending on your compilers) OpenMPI version > 1.4.4. OpenMPI can be obtained from: http://www.open-mpi.org/software NOTE: Currently, even if you do not plan to use MPI, the compilation process still needs MPI. This requirement will be removed in future. Alternative implementations of MPI can also be used, such as MPICH2 and MVAPICH. 4. Boost and numeric extension to Boost GIL. Boost can be obtained from: http://www.boost.org Numeric extension to Boost GIL can be obtained from the following (file name 'numeric.zip'): http://sourceforge.net/adobe/genimglib/wiki/Downloads http://gil-contributions.googlecode.com/svn/trunk After downloading, unzip the file, generating a directory named 'numeric'. Copy this directory under boost/gil/extensions/ at your Boost installation location. 5. Parallel HDF5 library. HDF5 can be obtained from: http://www.hdfgroup.org/downloads NOTE: HDF5 depends on zlib and szip. zlib can be obtained from: http://www.zlib.net szip can be obtained from: http://www.hdfgroup.org/doc_resource/SZIP 6. Tiff Library (libtiff). Tiff library can be obtained from: http://www.libtiff.org 7. Scons version >= 2.0, for installation. It can be obtained from http://www.scons.org

---
### HipGISAXS Directory Layout

---
### Installing HipGISAXS