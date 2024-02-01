# Robot Raconteur on Windows XP

Windows XP is an obsolete version of Windows first released in August 2001. Microsoft stopped supporting Windows XP in 
April 2014. Despite Windows XP being unsupported for over a decade, it is still widely used in the automation industry
due to the limitations of legacy software and equipment. Windows XP presents unique challenges to the industry
due to its age, including dwindling software support and security vulnerabilities due to the lack of
updates from Microsoft. While it is not recommended, the Robot Raconteur team understands the realities of 
Windows XP use and has developed the core libraries to be compatible.

The following instructions describe how to use Robot Raconteur with Windows XP. Most features of Robot Raconteur
will work on Windows XP, however the Local and Hardware transport do not work. C++, Python, and C\# are supported
on Windows XP.

These instructions assume that the software using Robot Raconteur is developed on a "development" computer
running a modern version of Windows, and deployed to a "target" computer running Windows XP.

Releases may contain a `RobotRaconteur-<ver>-winxp-x86.zip` archive containing Python and C\# binaries. C++ will
need to be built from source.

**Using Windows XP and old versions of dependency libraries used in this build is not recommended. Use at your
own risk!**

- [Windows XP Setup](#windows-xp-setup)
- [Python](#python)
- [C\#](#c)
- [C++ and Build From Source](#c-and-build-from-source)
  - [Install Visual C++ 2010 Express](#install-visual-c-2010-express)
  - [Install Modern Visual Studio](#install-modern-visual-studio)
  - [Build Boost 1.58.0](#build-boost-1580)
  - [Build OpenSSL 1.0.2](#build-openssl-102)
  - [Install CMake](#install-cmake)
  - [Install SWIG](#install-swig)
  - [Build Robot Raconteur](#build-robot-raconteur)

## Windows XP Setup

Robot Raconteur requires Windows XP Service Pack 3 to be installed. Service Pack 3 adds several required operating 
system level functions. If Service Pack 3 is not installed, attempting to use Robot Raconteur will
raise errors about missing symbols.

The cdrom disc image (iso file) for Service Pack 3 can be found here: 
https://www.catalog.update.microsoft.com/Search.aspx?q=XP%20service%20pack%203 Look for 
"Windows XP Service Pack 3 (KB936929)".

Robot Raconteur requires IPv6 to be enabled. Windows XP supports IPv6, but it is not enabled by default. Run
the following in a command prompt to enable IPv6:

```cmd
netsh interface ipv6 install
```

The Microsoft Visual C++ 2010 Redistributable  must be installed. 
Download from: https://www.microsoft.com/en-us/download/details.aspx?id=26999

## Python

Python version 2.7.9 is the last version to support Windows XP. It can be downloaded from: 
https://www.python.org/downloads/release/python-279/

NumPy must be installed. PyPi does not contain the correct version of NumPy, so it must be downloaded from:
http://sourceforge.net/projects/numpy/files/NumPy/1.9.1/numpy-1.9.1-win32-superpack-python2.7.exe/download

Install these two files normally on the Windows XP target machine.

It is recommended that Python 2.7.9 be installed in `C:\winxp\Python27` on the development computer
and configured to not modify the system environment. This version of Python is very old and should not be used
for normal development.

Install the core interpreter for Python 2.7.9 on the development computer using the path `C:\winxp\Python27`. On the 
"Customize Python 2.7.9" Deselect all the available options. Only the core interpreter is necessary, unless your 
application requires specific features such as TK.

Install "numpy-1.9.1-win32-superpack-python2.7". It will find the
correct directory automatically.

The Robot Raconteur release archive `RobotRaconteur-<ver>-winxp-x86.zip` contains a `Python` directory.
This directory contains a Python module that has been built for Python 2.7.9 x86. Run `python setup.py install`
to install the module. All features are available, except for the Local and Hardware Transports.

The Python module can be built from source using the instructions below.

## C\#

The .NET Framework v4.0 is the last version supported on Windows XP. Any projects that will run on Windows XP must
target the v4.0.x framework. While the old v4.0 framework is used, a modern version of Visual Studio is required.
Newer versions of the C\# language specification can be targeted to older frameworks, and this feature is used
to build Robot Raconteur applications.

The Robot Raconteur release archive `RobotRaconteur-<ver>-winxp-x86.zip` contains a `NET` directory containing
`RobotRaconteurNET.dll` and `RobotraconteurNETNative.dll`. Add `RobotRaconteurNET.dll` to your c\# project targeting
framework v4.0.x, and ensure `RobotRaconteurNETNative.dll` is in the same directory or in the `PATH` at runtime. It
contains the native library that is used by `RobotRaconteurNET.dll` at runtime.

Projects using `RobotRaconteurNET.dll` for framework v4.0.x must include three special nuget packages: `Microsoft.Bcl`,
`Microsoft.Bcl.Async`, and `Microsoft.Bcl.Build`. These packages backport async/await features to framework v4.0.x.
Your project `packages.config` should contain:

```xml
<packages>
  <package id="Microsoft.Bcl" version="1.1.8" targetFramework="net40" />
  <package id="Microsoft.Bcl.Async" version="1.0.168" targetFramework="net40" />
  <package id="Microsoft.Bcl.Build" version="1.0.14" targetFramework="net40" />
</packages>
```

Robot Raconteur can now be used normally. All features are available, except for the Local and Hardware Transports.

The NET libraries can be built from source using the instructions below.

## C++ and Build From Source

The C++ Robot Raconteur library for Windows XP must be built from source. Building from source requires the following:

* Microsoft Visual C++ 2010, or msvc14_xp toolchain
* Modern Visual Studio with Desktop C++ and Desktop .NET Framework workloads installed
* Modern CMake
* Swig version 4.0.2+
* OpenSSL v1.0.x (build from source)
* Boost 1.58.0 (build from source)
* Python 2.7.9 and NumPy

Once the dependencies are ready, the library can be built and used normally. The following steps will
go through setting up the dependencies and building the library.

The build procedure steps use the "development" computer. It is not recommended to attempt to build
the software on the Windows XP "target" computer.

### Install Visual C++ 2010 Express

A compiler capable of targeting Windows XP is required. There are three options available:

* Visual C++ 2010
* Visual C++ 2015 v140_xp Toolchain
* Visual C++ 2017 v141_xp Toolchain

These instructions will install and use Visual C++ 2010 Express. The other compilers may also work but have
not been tested.

Visual C++ 2010 Express can be downloaded from the 
[Microsoft Dev Essentials Program](https://visualstudio.microsoft.com/dev-essentials/). Complete registration,
and enter the download portal. Click "Downloads", and search for "Visual Studio Express 2010 for Visual C++".
Download the DVD image. Double click on the DVD file to mount as a virtual drive and install.

### Install Modern Visual Studio

Install a modern version of Visual Studio. At the time of this writing Visual Studio 2022 is the most recent
version available. Academic and independent developers can us the freely available "Community" edition: 
https://visualstudio.microsoft.com/vs/community/

During installation, select the ".NET desktop development" and "Desktop Development with C++" workloads.

It may also be necessary to install the .NET framework v4.0.x. In most cases this is already installed, but if
the option for framework v4.0.x is not available in your project install from Microsoft: 
https://dotnet.microsoft.com/en-us/download/dotnet-framework/net40

### Build Boost 1.58.0

Boost version 1.58.0 is the last version that supports Windows XP. It requires Windows XP Service Pack 3, although
with some patching it may be possible to run on Service Pack 2. Create a GitHub Issue if this is required.

Start a Visual C++ 2010 command prompt by clicking "Start" -> "Microsoft Visual Studio 2010 Express"
 -> "Visual Studio Command Prompt (2010)" and run:

```cmd
cd \
mkdir /q \winxp
cd winxp
curl -LJO https://sourceforge.net/projects/boost/files/boost/1.58.0/boost_1_58_0.zip/download
unzip -q boost_1_58_0.zip
cd boost_1_58_0
bootstrap
b2 toolset=msvc-10.0 link=static variant=debug,release threading=multi link=static cxxflags="-D_WIN32_WINNT=0x0501" --with-date_time --with-filesystem --with-system --with-regex --with-chrono --with-atomic --with-thread --with-random --with-program_options
```

### Build OpenSSL 1.0.2

Boost version 1.58.0 requires OpenSSL version 1.0.x. These instructions will build OpenSSL version 1.0.2u. Check
https://www.openssl.org/source/old/1.0.2/index.html to see if a newer version is available.

Perl is required to build OpenSSL. Use `choco install strawberryperl` if you use Chocolatey package manager 
(recommended) or download and install from https://strawberryperl.com/ .

Start a Visual C++ 2010 command prompt by clicking "Start" -> "Microsoft Visual Studio 2010 Express"
 -> "Visual Studio Command Prompt (2010)" and run:

 ```cmd
cd winxp
curl -LJO https://www.openssl.org/source/old/1.0.2/openssl-1.0.2u.tar.gz
tar xf openssl-1.0.2u.tar.gz
cd openssl-1.0.2u
perl Configure --prefix=c:\winxp\openssl_install threads no-shared no-asm VC-WIN32
ms\do_ms
nmake -f ms\nt.mak
nmake -f ms\nt.mak install
```

### Install CMake

Install a modern version of CMake. Use `choco install strawberryperl` if you use Chocolatey package manager 
(recommended) or download and install from https://cmake.org/download/ .

### Install SWIG

SWIG version 4.0.2 or greater is required. Use `choco install strawberryperl` if you use Chocolatey package manager 
(recommended) or download `swigwin-<version>` from https://www.swig.org/download.html . Extract the package
and make sure the folder containing `swig.exe` is in the path of the command prompt for the next steps.

**Note: SWIG is not required for C++ only builds**

### Build Robot Raconteur

Now build Robot Raconteur:

Start a Visual C++ 2010 command prompt by clicking "Start" -> "Microsoft Visual Studio 2010 Express"
 -> "Visual Studio Command Prompt (2010)" and run:

```cmd
cd \winxp
git clone https://github.com/robotraconteur/robotraconteur.git
cd robotraconteur
"C:\Program Files\CMake\bin\cmake.exe" -GNinja -DCMAKE_BUILD_TYPE=Release -DBoost_USE_STATIC_LIBS=ON -DBUILD_GEN=ON -DBUILD_TESTING=OFF -DBUILD_NET=ON -DBUILD_JAVA=OFF-DBUILD_PYTHON=ON -DBUILD_PYTHON_WHEEL=OFF    -DBUILD_PYTHON3=OFF -DBUILD_PYTHON3_WHEEL=OFF -DCMAKE_DISABLE_PRECOMPILE_HEADERS=ON -DROBOTRACONTEUR_USE_OPENSSL=ON -DPYTHON_EXECUTABLE=C:/winxp/Python27/python.exe      -DOPENSSL_ROOT_DIR=c:/winxp/openssl_install -DBOOSTROOT=C:/winxp/boost_xp/boost_1_58_0 -DBOOST_INCLUDEDIR=C:/winxp/boost_1_58_0 -DBOOST_LIBRARYDIR=C:/winxp/boost_1_58_0/stage/lib  -DBoost_USE_STATIC_LIBS=ON -DCMAKE_EXE_LINKER_FLAGS="/MANIFEST:NO" -DCMAKE_SHARED_LINKER_FLAGS="/MANIFEST:NO" -DCMAKE_MODULE_LINKER_FLAGS="/MANIFEST:NO" -DRR_NET_BUILD_NATIVE_ONLY=ON -S . -B build
"C:\Program Files\CMake\bin\cmake.exe" --build build --config Release
```

Set `-DBUILD_PYTHON=OFF` and `-DBUILD_NET=OFF` if only C++ is required.

The compiled files can be found it `C:\winxp\robotraconteur\build\out`

The `RobotRaconteurNET.dll` .NET assembly needs to be built with a modern version of C\#.

Start a Visual Studio 2022 (or other modern) command prompt by clicking "Start" -> "Visual Studio 2022"
 -> "Developer Command Prompt for VS 2022" and run:

```cmd
cd \winxp\robotraconteur\RobotRaconteurNET\RobotRaconteurNET\net4.0
nuget restore -PackagesDirectory .
msbuild /p:Configuration=Release RobotRaconteurNET.csproj
```

`RobotRaconteurNET.dll` can be found in `C:\winxp\robotraconteur\RobotRaconteurNET\RobotRaconteurNET\net4.0\bin\Release`.
