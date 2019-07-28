# Prerequisites for 0.8.0 and above

* Linux (any distribution with 4.x kernel)
* C++17 (GCC-5.4 and above, GCC > 7 is recommended)
* crypto++ (8.2 is recommended with GCC > 7, bionic binaries include all required libraries)
* wolfssl (3.15.7)
* LuaJIT (latest available for your distribution)

**Please refer to Dockerfiles, for the build instructions, these files are self-explanatory and differ only for arch support flags:** 
  * [avx2](https://github.com/ITpC/LAppS/blob/master/dockerfiles/Dockerfile.bionic.avx2), 
  * [avx](https://github.com/ITpC/LAppS/blob/master/dockerfiles/Dockerfile.bionic.avx),
  * [sse2](https://github.com/ITpC/LAppS/blob/master/dockerfiles/Dockerfile.bionic.sse2),
  * [ssse3](https://github.com/ITpC/LAppS/blob/master/dockerfiles/Dockerfile.bionic.ssse3) 
