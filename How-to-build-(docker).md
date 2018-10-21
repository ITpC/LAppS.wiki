### Prerequisites

1. Docker installed
2. Docker daemon is running


## Choose what CPUs to support in your build

There are two options right now: making a build for CPUs with SSSE3 support (almost any CPU on the market) or build for CPUs with AVX2 support.

## Build steps

* NOTE: ** if you do not wish to build the deb packages yourself, skip this step **

1. Create a directory  /opt/lapps-builds/latest
2. Clone LAppS repository

Within root directory of the LAppS clone you will find **runDockerBuild** shell script. This script will create the build environment for you as well as build the packages.

This script has 2 mandatory arguments:
 * --ubuntu {xenial|bionic}
 * --build {generic|avx2}

To build the deb package for Ubuntu bionic with AVX2 instructions set you'll need to execute runDockerBuild from within LAppS clone directory:

```bash
./runDockerBuild --ubuntu bionic --build avx2
```

NOTE: The package will be build for latest master repository.

## Create a docker environment for LApps

There is a script **buildRunEnv.sh** which will create docker images with LAppS installed.

This script has 2 mandatory arguments (same as **runDockerBuild**):
 * --ubuntu {xenial|bionic}
 * --build {generic|avx2}

To access the image you can use **runLAppSEnv.sh** script, which has same 2 mandatory arguments as above scripts.