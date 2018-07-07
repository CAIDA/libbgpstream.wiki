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