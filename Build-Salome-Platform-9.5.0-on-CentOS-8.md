# Build Salome-Platform 9.5.0 on CentOS 8 #

This page describes my experience of building Salome-Platform 9.5.0 on CentOS 8 (as of 2020-08-30). Hopefully parts of information shown on this page will be also applicable for other OSs and Salome-Platform versions, but some (like packages needed to be installed) will be quite specific.


## What to download, to build Salome-Platform from sources ##

Note: this is generic info applicable to all OSs (except Windows) and Salome versions.

The answer to this question is not as obvious, as it could seem to be. My first guess was, that I need to download the archive behind the link "SALOME 9.5.0 Sources" (at the end of the download page: https://www.salome-platform.org/downloads/current-version). As you may guess, this was wrong.

In fact the write thing to download is **"Linux CentOS 7 64-bits"** from the first section "SALOME packages" (probably others would also do, like "Fedora" etc., but I decided to choose whatever is closest to my platform).

The reason, why one needs to download platform specific package even though she/he wants to build it from sources is, that the binary package contains not only binaries of the application, but also, sources of the application, all the libraries and (important!!!) all the dependencies and (also important!!!) the build infrastructure, which allows you to build the platform with relatively few effort. If one is more careful, then me, then she/he can find this info also in the description after the list of packages.

Note, that even though we download binary version for CentOS (7 in our case), it will not be runnable on CentOS 8, because it requires some lower versions of .so files. This is not bad, as we want to build it from source anyway. Once we do it, we will be able to run the platform.

It is good idea to read the README file inside the "SALOME-9.5.0-CO7-SRC" after you extract it. It provides basic information about the build. I will also discuss the process below.

I also find, that it may be a good idea to download the documentation package at the end of the download page. All this documentation is available online, but it is scattered in many places and sometimes it is hard to find the link to the right part. Besides, I find, that it is useful to heve the documentation locally. One should notice also, that for version 9.5.0, documentation contained in the "main" package (SALOME-9.5.0-CO7-SRC) is not full or maybe I could not find it.


## Prerequisites of Salome-Platform 9.5.0 on CentOS 8 ##

Note: this section is specific for CentOS 8 and Salome-Platform 9.5.0

TODO: build Salome-Platform on minimal install and check, which exactly dependencies were missing.

One of the missing parts in Salome documentation - it does not tell, which exactly packages are needed to build it on specific OS. For now I don't have the exact minimal list, but I will tell, which packages I installed, which was enough to successfully build and run Salome-Platform.

I started with "Cent OS 8 Server with GUI".

...

# Build Process #

1. Install CentOS 8 Minimal, update: sudo dnf upgrade

2. Get Package "SALOME-9.5.0-CO7-SRC.tar.gz"

3. To extract file: `sudo dnf install tar`

3. To run "sat":

```
$ sudo dnf install python3
```

Note: CentOS 8 does not have executable `python`, thus one needs to run `sat` as `python3 sat`.

```
python3 ./sat -t prepare SALOME-9.5.0
```

Result:

```
 - openssl-devel : KO (package is not installed!)
 - tbb-devel : KO (package is not installed!)

...

 /bin/sh: patch: command not found
```



