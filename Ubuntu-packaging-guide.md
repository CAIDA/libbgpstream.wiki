Mostly follow the steps here:
http://packaging.ubuntu.com/html/packaging-new-software.html

Better build guide:
https://www.debian.org/doc/manuals/maint-guide/build.en.html

Detailed guide on writing the `debian` subfolder files:
- https://www.debian.org/doc/manuals/maint-guide/dreq.en.html
- http://codica.pl/2008/10/12/making-debian-library-package-with-dh_make/

Disable wandio dependency check:
https://stackoverflow.com/questions/11238134/dpkg-shlibdeps-error-no-dependency-information-found-for

# important notes:

- need to select `library` when initialize the package
  - `single` binary doesn't really do anything

package requirements:
```
sudo apt-get install zlib1g-dev libbz2-dev libcurl4-openssl-dev
```
# What's in the `debian` directory

https://feeding.cloud.geek.nz/posts/whats-in-a-debian-directory/

# Build Steps:

1. download bgpstream tar file
2. type command similar to `bzr dh-make hello 2.10 hello-2.10.tar.gz` to extract tar file and create temporary `debian/` directory
3. remove `*ex` `*EX` files
4. modify `control` file
5. create and modify `install` file to specify what files to be included in deb
6. build package by `dpkg-buildpackage -us -uc`

# Important configuration files

## `debian/bgpstream.install`

```
debian/tmp/usr/bin/* usr/bin
```

## `debian/bgpstream-dev.install`

```
debian/tmp/usr/include/* usr/include
debian/tmp/usr/lib/* usr/lib
```

## `debian/control`

```
Source: bgpstream
Priority: optional
Maintainer: Mingwei Zhang <mingwei@caida.org>
Build-Depends: debhelper (>=9),autotools-dev
Standards-Version: 3.9.6
Section: libs
Homepage: https://bgpstream.caida.org

Package: bgpstream
Section: libs
Architecture: any
Description: BGPStream main package
Inlculde bgpreader, bgpcorsaro, and libraries needed to run pybgpstream

Package: bgpstream-dev
Section: libdevel
Architecture: any
Description: BGPStream developer package
Inlculde bgpreader, bgpcorsaro, libraries needed to run pybgpstream, and all header files.
```

## `debian/files`

```
bgpstream-dev_1.2.0-1_amd64.deb libdevel optional
bgpstream_1.2.0-1_amd64.deb libs optional
```

## `debian/rules`

```
#!/usr/bin/make -f

%:
	dh $@  --with autotools_dev


override_dh_shlibdeps:
	dh_shlibdeps --dpkg-shlibdeps-params=--ignore-missing-info
```