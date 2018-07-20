### Prerequisites

1. Docker installed
2. Docker daemon is running

## Choose what CPUs to support in your build

There are two options right now: making a build for CPUs with SSSE3 support (almost any CPU on the market) or build for CPUs with AVX2 support.

The default [Dockerfile](https://github.com/ITpC/LAppS/blob/master/dockerfiles/Dockerfile) is with AVX2 support.
The [Dockerfile.ssse3](https://github.com/ITpC/LAppS/blob/master/dockerfiles/Dockerfile.ssse3) is with SSSE3 support.


## Build steps

First we need a base docker image. This step is done only once and after you've got the base image lapps:luadev, you will not require to do this step anymore.
Download one of the above listed dockerfiles and place it somewhere. Change the directory to that *`somewhere'*. And then run one of two following commands (depends on a build type):


```bash
docker build -t lapps:build -f dockerfiles/Dockerfile --force-rm .
```

or
```bash
docker build -t lapps:build.ssse3 -f dockerfiles/Dockerfile.ssse3 --force-rm .
```

  
This will create base image for your experimentation/development. Check it with **docker image ls** and you will see your base image with name *lapps* and tag *luadev* listed between the images.


Download the [Dockerfile.lapps-build](https://github.com/ITpC/LAppS/blob/master/dockerfiles/Dockerfile.lapps-build) file now and place it again `somewhere'. Assuming it is the same directory as the last time run the command:

*docker build -t lapps:build -f Dockerfile.lapps-build  .*

Which will build the LAppS and create docker image with name lapps and tag build.

One more step before we run it. Lets install LAppS somewhere:


*docker run -it --rm --name myldev -h ldev -v /opt/lapps-builds/latest:/opt/lapps lapps:build  make install-examples clone-luajit clone-libressl*

For any subsequent build you will need to run:

```bash
docker run -it --rm --name myldev -h ldev -v /opt/lapps-builds/latest:/opt/lapps lapps:build bash
(cd ../ITCLib && git pull) && (cd ../ITCFramework && git pull) && (cd ../utils && git pull)
git pull
make install-examples clone-luajit clone-libressl
```

This command will install LAppS, related luajit-2.0.5 and libressl files as well an example app into /opt/lapps-build/latest/

## Running the LAppS

Lets make a separate clean container without anything we do not need. Download the [Dockerfile.lapps-runenv](https://github.com/ITpC/LAppS/blob/master/dockerfiles/Dockerfile.lapps-runenv.0.6.2) file and run following command:

*docker build -t lapps:runenv -f Dockerfile.lapps-runenv.0.6.2 .*

*docker run -it --rm --name myrun -h lapps -p 5083:5083 -v /opt/lapps-builds/latest:/opt/lapps lapps:runenv env LD_LIBRARY_PATH=/opt/lapps/lib LUA_PATH="${LUA_PATH};/opt/lapps/apps/echo/?.lua" /opt/lapps/bin/lapps*

Now LAppS is up and running on port 5083, you may test it against autoban-testsuite fuzzing-client. Suppose your container has an IP address 172.17.0.1, the fuzzingclient.json config file for autoban-testsuite would look like:

```json
{
    "outdir": "./reports/servers",
    "servers": [
        {
          "agent": "LAppS TLS-enabled",
          "url": "wss://172.17.0.1:5083/echo"
        }
    ],
    "cases": ["*"],
    "exclude-cases": [],
    "exclude-agent-cases": {}
}
```
