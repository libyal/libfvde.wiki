# Introduction
The libfvde source code can be build with different compilers:
* Using GNU Compiler Collection (GCC)
  * Using Cygwin

Or directly packaged with different package managers:
* Using Debian package tools (DEB)
* Using RedHat package tools (RPM)
* Using Mac OS X pkgbuild

# Getting the source
## Source package
To retrieve the source package go to the [downloads](https://googledrive.com/host/0B3fBvzttpiiSLUVJYl9XRWhKSjg/) page and download the file named:
```
libfvde-experimental-<version>.tar.gz
```

To extract the source package run:
```
tar xfv libfvde-experimental-<version>.tar.gz
```

This will create the source directory:
```
libfvde-<version>
```

## Git
**Note that the git repository holds the development version of the source code.**

**If you are not developing it is recommended that you download a source package instead.**

To retrieve the source from the git repository make sure to install:
* git
* aclocal
* autoconf
* automake
* autopoint or gettextize
* libtoolize
* pkg-config


To download and prepare the source for building run:
```
git clone https://github.com/libyal/libfvde.git
cd libfvde/
./synclibs.sh
./autogen.sh
```

The source from the git repository will not work without synchronizing the library dependencies "./synclibs.sh" and having the autotools generate the necessary files "./autogen.sh".

### Mac OS X
On Mac OS X the XCode command line tools no longer provide the autotools you can obtain them e.g. via [MacPorts](https://www.macports.org/).
Install the following packages:
```
sudo port install autoconf automake gettext libtool pkgconfig
```

# Using GNU Compiler Collection (GCC)

Before you build the libfvde source code using the GNU Compiler Collection (GCC) you'll need to have compilation and build tools installed.
* On a Linux system make sure you have build-essential (Debian-based) or the Development Tools (RedHat-based) packages installed.
* On a Mac OS X system make sure you have XCode (with command line tools) or MacPorts (or equivalent) installed.

If you want to be able to use fvdemount, make sure that:
* on a Linux system you have libfuse-dev (Debian-based) or fuse-devel (RedHat-based) installed.
* on a Mac OS X system, you have OSXFuse (http://osxfuse.github.com/) installed.

To build the libfvde source code change into the source directory and run the following commands:
```
./configure
make
```

You can install the binaries that were build by running:
```
sudo make install
```

By default this will install the binaries in /usr/local. If you want to change this to e.g. /usr, add the configuration option --prefix=/usr, e.g.
```
./configure --prefix=/usr
```

On Linux make sure libfvde.so is in the library cache. Normally it suffices to run:
```
sudo ldconfig
```

## Verbose and debug output
To troubleshoot issues or for low-level format analysis libfvde supports verbose and debug output.

To enable verbose and debug output support add --enable-verbose-output and --enable-debug-output to configure, e.g.
```
./configure --enable-verbose-output --enable-debug-output
```

This will generate vast amounts of debug information on stderr when the tools are run with -v.

## Static library
To make a static library add --enable-shared=no to configure, .e.g:
```
./configure --enable-shared=no
```

## Static executables
Some distributions provide separate packages for static versions of libraries. Make sure you have a static versions of:
* glibc
* fuse (optional, can be disabled by --with-libfuse=no)

To make static executables add --enable-static-executables=yes to configure, .e.g:
```
./configure --enable-static-executables=yes
```

## Cygwin
If you want to use Cygwin to build libfvde make sure to have the following packages installed:
* autoconf
* automake
* binutils
* gcc-core
* gettext
* libiconv
* libtool
* make
* pkg-config


After following the GNU Compiler Collection (GCC) build instructions you should end up with the following DLL:
```
libfvde/.libs/cygfvde-0.dll
```
And the following executables:
```
fvdetools/.libs/fvdeinfo.exe
fvdetools/.libs/fvdemount.exe
```


### Using the DLL
Make sure you use define LIBFVDE_DLL_IMPORT before including <libfvde.h>.

To be able to use the DLL on other systems than the build system you'll also need to provide:
* cygwin1.dll

## Mac OS X
### Universal binary
With XCode you can build a Mac OS X universal binary to run on multiple architectures. The supported architectures and exact command differs per version of Mac OS X.

#### Mac OS X 10.4
E.g. on Mac OS X 10.4 to build an PPC and Intel 32-bit multi binary, run the following commands:
```
CFLAGS="-isysroot /Developer/SDKs/MacOSX10.4u.sdk -arch ppc -arch i386" \
LDFLAGS="-Wl,-syslibroot,/Developer/SDKs/MacOSX10.4u.sdk -arch ppc -arch i386" \
./configure --disable-dependency-tracking
make
make install
```

#### Mac OS X 10.6
E.g. on Mac OS X 10.6 to build an Intel 32-bit and 64-bit multi binary, run the following commands:
```
CFLAGS="-isysroot /Developer/SDKs/MacOSX10.6.sdk -arch x86_64 -arch i386" \
LDFLAGS="-Wl,-syslibroot,/Developer/SDKs/MacOSX10.6.sdk -arch x86_64 -arch i386" \
./configure --disable-dependency-tracking
make
make install
```

#### Mac OS X 10.7
E.g. on Mac OS X 10.7 to build an Intel 32-bit and 64-bit multi binary, run the following commands:
```
CFLAGS="-isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.7.sdk -arch x86_64 -arch i386" \
LDFLAGS="-Wl,-syslibroot,/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.7.sdk -arch x86_64 -arch i386" \
./configure --disable-dependency-tracking
make
make install
```

### libtoolize
If you find that libtoolize is missing use glibtoolize instead.

## Sun Solaris
To build libfvde on Sun Solaris make sure that /usr/ccs/bin and /usr/sfw/bin are defined in the PATH environment variable.

# Using Debian package tools (DEB)

To build libfvde using the Debian package tools make sure you have the following packages installed:
```
sudo apt-get install build-essential debhelper fakeroot autotools-dev libfuse-dev
```

If you downloaded the source using git make sure to run ./configure at least once to generate the dpkg packaging files.

To build the Debian packages change into the source directory and run:
```
cp -rf dpkg debian
dpkg-buildpackage -rfakeroot
```

This will create the following files in the parent directory:
```
libfvde_<version>-1_<arch>.deb
libfvde-dev_<version>-1_<arch>.deb
libfvde-tools_<version>-1_<arch>.deb
```

To install, e.g. the library:
```
sudo dpkg -i libfvde_<version>-1_<arch>.deb
```

# Using RedHat package tools (RPM)
To build libfvde using the RedHat package tools make sure you have the following packages installed:
```
yum install rpm-build fuse-devel
```

To build:
```
mv libfvde-experimental-<version>.tar.gz libfvde-<version>.tar.gz
rpmbuild -ta libfvde-<version>.tar.gz
```

This will create the following files in the rpmbuild directory:
```
~/rpmbuild/RPMS/<arch>/libfvde-<version>-1.<arch>.rpm
~/rpmbuild/RPMS/<arch>/libfvde-devel-<version>-1.<arch>.rpm
~/rpmbuild/RPMS/<arch>/libfvde-tools-<version>-1.<arch>.rpm
~/rpmbuild/SRPMS/libfvde-<version>-1.src.rpm
```

To install, e.g. the library:
```
sudo rpm -ivh libfvde-<version>-1.<arch>.rpm
```

# Mac OS X package
pkgbuild can be used to create a Mac OS X package.

The following instructions show how to build libfvde.pkg and libfvde.dmg from the command line.

First build libfvde with Python-bindings:
```
./configure --prefix=/usr
make
```

Next install the build files using DESTDIR
```
make install DESTDIR=$PWD/tmp
```

This will make sure that library paths in the dylib file is set correctly for distribution.
This is not the case when you use:
```
./configure --prefix=$PWD/tmp
```

You can check the library paths in the dylib by running:
```
otool -LT tmp/usr/lib/libfvde.1.dylib
```

After running "make install" the binaries are installed in:
```
$PWD/tmp/
```

If you are planning to distribute libfvde.pkg make sure it contains a copy of LGPL license:
```
mkdir -p $PWD/tmp/usr/share/doc/libfvde
cp AUTHORS COPYING NEWS README $PWD/tmp/usr/share/doc/libfvde
```

To create the package (directory):
```
pkgbuild --root $PWD/tmp --identifier com.github.libyal.libfvde --version <version> --ownership recommended ../libfvde-<version>.pkg
```

To create a distributable disk image:
```
hdiutil create ../libfvde-<version>.dmg -srcfolder ../libfvde-<version>.pkg -fs HFS+
```

