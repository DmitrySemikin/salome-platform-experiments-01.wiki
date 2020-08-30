# Build Salome-Platform on CentOS 8 #

This page describes my experience of building Salome-Platform 9.5.0 on CentOS 8 (as of 2020-08-30). Hopefully parts of information shown on this page will be also applicable for other OSs and Salome-Platform versions, but some (like packages needed to be installed) will be quite specific.


## What to download, to build Salome-Platform from sources ##

Note: this is generic info applicable to all OSs (except Windows) and Salome versions.

The answer to this question is not as obvious, as it could seem to be. My first guess was, that I need to download the archive behind the link "SALOME 9.5.0 Sources" (at the end of the download page: https://www.salome-platform.org/downloads/current-version). As you may guess, this was wrong.

In fact the write thing to download is "Linux CentOS 7 64-bits" (probably others would also do, like "Fedora" etc., but I decided to choose whatever is closest to my platform).

The reason, why one needs to download binary package even though she/he wants to build it from sources is, that the binary package contains not only binaries of the application, but also, sources of the application, all the libraries and (important!!!) all the dependencies and (also important!!!) the build infrastructure, which allows you to build the platform with relatively few effort.


## Prerequisites of Salome-Platform 9.5.0 on CentOS 8 ##

Note: this section is specific for CentOS 8 and Salome-Platform 9.5.0

