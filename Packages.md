
## Debian Package

Use `dpkg-buildpackage -b -rfakeroot -us -uc` from the snorkel git root dir.

## Snapcraft package

Use [this repo](https://github.com/logv/snapcraft) and the makefile to generate a snapcraft package.

## AppImage package

The above snapcraft package can then be turned into an AppImage package with the external [appimagetool](https://github.com/probonopd/AppImageKit). The makefile for the snapcraft repo has an automated method of doing this. 