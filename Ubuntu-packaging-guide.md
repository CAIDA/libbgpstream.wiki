# Package requirements

Mostly `wandio` dependecies:

```
sudo apt-get install zlib1g-dev libbz2-dev libcurl4-openssl-dev debhelper autotools-dev

```

# Build Steps:

1. download bgpstream tar file
1. type command similar to `bzr dh-make hello 2.10 hello-2.10.tar.gz` to extract tar file and create temporary `debian/` directory
    - **select `single` for package type**
1. remove `*ex` `*EX` files
1. modify `control` file
1. modify `rules` file (mainly to avoid dependency error)
1. build package by `dpkg-buildpackage -us -uc`
1. examine package content by `dpkg --contents ../PACKAGE.deb`

# Important configuration files

## `debian/control`

```
Source: bgpstream
Section: Network
Priority: optional
Maintainer: Mingwei Zhang <mingwei@caida.org>
Build-Depends: debhelper (>=9),autotools-dev
Standards-Version: 3.9.6
Homepage: https://bgpstream.caida.org

Package: bgpstream
Architecture: any
# Depends: ${shlibs:Depends}, ${misc:Depends}
Description: BGPStream main package
BGPStream - An open-source software framework for live and historical BGP data analysis,
supporting scientific research, operational monitoring, and post-event analysis.
```

## `debian/rules`

```
#!/usr/bin/make -f

%:
  dh $@  --with autotools_dev


override_dh_shlibdeps:
  dh_shlibdeps --dpkg-shlibdeps-params=--ignore-missing-info
```

# New Installation Guide

## BGPStream 1.2.0

```
echo "deb http://hammer02.caida.org:18080 $(lsb_release -sc) main" | sudo tee /etc/apt/sources.list.d/bgpstream.list
sudo wget -O /etc/apt/trusted.gpg.d/bgpstream.gpg http://hammer02.caida.org:18080/keyring.gpg
sudo apt-get update
sudo apt-get -y install bgpstream
```

# Reference


Build guide:
- https://www.debian.org/doc/manuals/maint-guide/build.en.html
- http://packaging.ubuntu.com/html/packaging-new-software.html

Detailed guide on writing the `debian` subfolder files:
- https://www.debian.org/doc/manuals/maint-guide/dreq.en.html
- http://codica.pl/2008/10/12/making-debian-library-package-with-dh_make/

Disable wandio dependency check:
- https://stackoverflow.com/questions/11238134/dpkg-shlibdeps-error-no-dependency-information-found-for

What's in the `debian` directory:
- https://feeding.cloud.geek.nz/posts/whats-in-a-debian-directory/
