_JCF, Mar-25-2022: the contents below this message haven't been edited in over a year and are now largely obsolete. For instructions on how to install the Spack stack of DUNE DAQ packages, go [here](https://github.com/DUNE-DAQ/proto-spack/wiki/Build-dunedaq-v2.9.0-in-spack-with-docker)_

#  **DUNE DAQ Spack: First results**

These tests are based on the [DUNE-DAQ](https://dune-daq.github.io/dunedaq-spack) document. 

## **Hardware structure**

Centos7 VM machine

### First setup

* Clone the Spack software (v 0.16.1)

> git clone https://github.com/spack/spack.git

> source spack/share/spack/setup-env.sh

* Clone the DUNE DAQ repository

> git clone https://github.com/DUNE-DAQ/dunedaq-spack.git

> spack repo add dunedaq-spack


***

## Building the packages

The set of packages that has been built is included in the [release-manifest](https://github.com/DUNE-DAQ/daq-release/blob/develop/configs/dunedaq-v2.2.0/release_manifest) documentation The fist package to build is the compiler gcc8.2.0 with no additional FLAGS or OPTIONS

> spack install gcc@8.2.0

In addition, the cmake 3.17.2 version has been also built (version included in the previous manifest list). The rest of packages have been built on an individual basis. The result are the following:

### List of packages that are not found

There is an important set of packages that are not accesible with the repository documentation included at the DUNE DAQ Spack document:

* daq_cmake

* restcmd

* readout

* dataformats

* dfmessages

* dfmodules

* minidaqapp

* trigemu

* ipm

* cetlib_except

* cetpkgsupport

* double_conversion

* hep_concurrency

* nlohmann_json

### List of packages that have built 

* boost 1.73.0. There is an inconsistency with the version of boost. The manifest requires version 1.73.0. However cetlib for instance requires 1.75.0. This drives to an installation of 2 versions of boost which should be avoided.

* cppunit 1.15.1a

* cmdlib 1.0.2b. HOWEVER it requires ers1.0.1 and the manifest includes 0.26.00d

* ers 0.26.00d

* fmt 6.2.1

* folly 2020.05.25a

* glog 0.4.0

* highfive 2.2.2b

* libevent 2.1.8

* ninja 1.10.0

* pistache 2020.10.07

* python 2.8.3b. HOWEVER ninja requires python 3.8.8

* sqlite 3.32.03.00

* tbb 2020.2a

* trace 3.16.02

* zmq 4.3.1b

### Packages that fails

There is a number of packages that fail because of assembler problem. This is a well known issue and it comes from the compiler. It is due to the fact that gcc has been built without binutils. This affects for instance the **gdb** and the **hdf5** packages. In particular for hdf5, this package depends on util-linux which cannot build with a gcc compiler without binutils.  

Those packages depending on cetmodules as internal dependency will also fail. This is the case of **appfwk** and **listrev**. The reason is that the version used by the system recognizes the cmake version 2.8, which is deprecated. Changing the code to use cetmodules 2.13.05 implies a modification of the package.py to include a cmake version higher of what the space repo includes. However, an additional dependency on sphinx-doc at least version 3 is required. 


