### Prerequisites

1. Docker installed
2. Docker daemon is running

## Choose what CPUs to support in your build

There are two options right now: making a build for CPUs with SSSE3 support (almost any CPU on the market) or build for CPUs with AVX2 support.

The default [Dockerfile](https://github.com/ITpC/LAppS/blob/master/dockerfiles/Dockerfile) is with AVX2 support.
The [Dockerfile.ssse3](https://github.com/ITpC/LAppS/blob/master/dockerfiles/Dockerfile.ssse3) is with SSSE3 support.


## Build steps

Create a directory  /opt/lapps-builds/latest

Download one of the above listed dockerfiles and place it somewhere. Change the directory to that *`somewhere'*, and then run one of two following commands (depends on a build type):


```bash
docker build -t lapps:build -f dockerfiles/Dockerfile --force-rm .
```

or
```bash
docker build -t lapps:build.ssse3 -f dockerfiles/Dockerfile.ssse3 --force-rm .
```


Now we can build LAppS within this docker environment, depends on the build type you would run one of these two commands:

```bash
docker run -it --rm --name myldev -h ldev -v /opt/lapps-builds/latest:/opt/lapps lapps:build bash
```
or

```bash
docker run -it --rm --name myldev -h ldev -v /opt/lapps-builds/latest:/opt/lapps lapps:build.ssse3 bash
```

These commands start the docker environment for your build and you will end up with a bash prompt of this environment.

Now within this environment run one of two following commands (depends on your build type):

```bash
./inDockerBuild.sh
```

or

```bash
./inDockerBuild.ssse3.sh
```

Above commands will build a deb file and place it into /opt/lapps-builds/latest/packages/ directory of the host system.

## Running the LAppS

Lets make a separate clean container without anything we do not need. Download the [Dockerfile.lapps-runenv.0.7.0](https://github.com/ITpC/LAppS/blob/master/dockerfiles/Dockerfile.lapps-runenv.0.7.0) file and run following command:

```bash
docker build -t lapps:runenv -f Dockerfile.lapps-runenv.0.7.0 .
```

Now we can start LAppS within docker:

```bash
docker run -it --rm --name runenv -h lapps --network=host -v /opt/lapps-builds/latest:/opt/lapps lapps:runenv /opt/lapps/bin/lapps
```
