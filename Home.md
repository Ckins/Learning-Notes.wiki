*** 
Welcome to the Learning-Notes wiki!  

## i386 and amd64
i386 means 32 bit architecture, also called x86, IA32.
amd64 is also known as x86_64, x64, Intel 64, referring to the 64-bit version of the x86 instruction set.

## Linux distribution
* debian, uses dpkg tool and .deb packages.
* red hat, uses rpm packages and yum tool.
* others, like arch - packman.

## Open source license
* strict - AGPL, CPAL, OSL
* cautious - GPL, LGPL
* feel free - BSD, MIT, Apache 2.0, Zlib, CDDL

## centos
### check version
cat /etc/redhat-release
### check users
cat /etc/passwd


## python2 and python3
python2 uses ascii as default encoding,
python3 uses unicode and avoid encoding problems.

## compress and extract
tar –czf jpg.tar.gz *.jpg
tar -xf jpg.tar.gz