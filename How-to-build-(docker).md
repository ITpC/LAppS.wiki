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

Following images may be build with this script:

```text
lapps                           bionic-generic                47c9d9216fbf        17 hours ago        1.1GB
lapps                           bionic-avx2                   4e20410de7db        17 hours ago        1.1GB
lapps                           xenial-generic                0d78123219e5        17 hours ago        1.12GB
lapps                           xenial-avx2                   fec1708180d1        18 hours ago        1.12GB
```

## Create a docker environment for LApps

There is a script **buildRunEnv.sh** which will create docker images with LAppS installed.

This script has 2 mandatory arguments (same as **runDockerBuild**):
 * --ubuntu {xenial|bionic}
 * --build {generic|avx2}

Following images may be build with this script:

```text
lapps                           runenv.0.7.1.bionic.generic   9c2ad4055de2        10 minutes ago      434MB
lapps                           runenv.0.7.1.bionic.avx2      94df4c4167db        11 minutes ago      434MB
lapps                           runenv.0.7.1.xenial.generic   79c1f16a65b6        12 minutes ago      528MB
lapps                           runenv.0.7.1.xenial.avx2      58e807164bc4        13 minutes ago      528MB
```

To access the image you can use **runLAppSEnv.sh** script, which has same 2 mandatory arguments as above scripts and one additional argument --cprefix, which requires a prefix for container name. 