## Required system packages

1. System packages found in this [Dockerfile](https://github.com/DUNE-DAQ/daq-docker/blob/develop/sl7-minimal/Dockerfile);
2. Additional packages: `python3 python3-devel python3-libs java-1.8.0-openjdk java-1.8.0-openjdk-devel java-1.8.0-openjdk-headless gcc gcc-c++ gcc-gfortran libgcc bzip2 bzip2-devel bzip2-libs unzip librdmacm libuuid-devel python36-setuptools_scm python36-pip python3-apipkg python2-pip`

A docker image has been built with the system packages listed above: `dunedaq/sl7-minimal:spack`

## Steps to build the whole external and DAQ packages stack with spack

### Prepare for the installation

* Start the docker container
```bash=
docker run --rm -it -v <local-disk-area>:/cvmfs/dunedaq-development.opensciencegrid.org  dunedaq/sl7-minimal:spack
```

* Install spack and DUNE-DAQ repos.

```bash=
mkdir -p /cvmfs/dunedaq-development.opensciencegrid.org/sandbox/spack/
cd /cvmfs/dunedaq-development.opensciencegrid.org/sandbox/spack/
git clone -c feature.manyFiles=true https://github.com/spack/spack.git
cd spack; git checkout 7134cab8; cd ..
git clone -c feature.manyFiles=true https://github.com/DUNE-DAQ/proto-spack
. spack/share/spack/setup-env.sh
spack compiler find  # Should add the /usr/bin gcc compiler to ~/.spack/linux/compilers.yaml
cd proto-spack/
spack repo add dune-build
spack repo add dune_daqpackages
```

* Modify default spack settings

In `$SPACK_ROOT/etc/spack/defaults/config.yaml`, remove `${ARCHITECTURE}/` in the `config.install_tree.projections.all` field.
```yaml=
config:
  # This is the path to the root of the Spack install tree.
  # You can use $spack here to refer to the root of the spack instance.
  install_tree:
    root: $spack/opt/spack
    projections:
      all: "${COMPILERNAME}-${COMPILERVER}/${PACKAGE}-${VERSION}-${HASH}"
      #all: "${ARCHITECTURE}/${COMPILERNAME}-${COMPILERVER}/${PACKAGE}-${VERSION}-${HASH}"
```


### Build and load `gcc 8.2.0`

```bash=
spack install gcc@8.2.0 +binutils
spack load gcc@8.2.0
spack compiler find
```


### Build `dunedaq-v2.9.0`

```bash=
spack install dune-daqpackages@dunedaq-v2.9.0
```
