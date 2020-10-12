<p align="center"><img src="https://robotraconteurpublicfiles.s3.amazonaws.com/RRheader2.jpg"></p>

## Source Download

https://github.com/robotraconteur/robotraconteur/archive/v0.12.0.zip

https://github.com/robotraconteur/robotraconteur/archive/v0.12.0.tar.gz

## Binary Files Installation

Current Release: https://github.com/robotraconteur/robotraconteur/releases/tag/v0.12.0

### Windows

#### C++

Use `vcpkg` to install the Robot Raconteur C++ library.

```
vcpkg install robotraconteur
```

If Robot Raconteur is not found, merge [johnwason/vcpkg](https://github.com/johnwason/vcpkg) into your vcpkg directory.

#### Python

The Python wrappers are distributed using PyPi.

```
pip install robotraconteur
```

#### C\# 

The C\# library is available on NuGet.

https://www.nuget.org/packages/RobotRaconteurNET/

#### Java

The Java library is available on the releases page on github.

https://github.com/robotraconteur/robotraconteur/releases/download/v0.9.0/RobotRaconteur-0.9.0-Java.zip

#### MATLAB

The MATLAB library is available on the releases page on github. Unzip the contents of the archive and add the directory to the MATLAB path.

https://github.com/robotraconteur/robotraconteur/releases/download/v0.9.0/RobotRaconteur-0.9.0-MATLAB-win64.zip

### Ubuntu Xenial and Bionic

A PPA is available for Robot Raconteur. [https://launchpad.net/~robotraconteur/+archive/ubuntu/ppa](https://launchpad.net/~robotraconteur/+archive/ubuntu/ppa)

```
sudo add-apt-repository ppa:robotraconteur/ppa
sudo apt-get update
```

#### C++

```
sudo apt-get install robotraconteur-dev
```

#### Python
```
sudo apt-get install python-robotraconteur
sudo apt-get install python3-robotraconteur

```

#### C\# 

C\# must be built from source

#### Java

Java must be built from source

#### MATLAB

The MATLAB library is available on the releases page on github. Unzip the contents of the archive and add the directory to the MATLAB path.

https://github.com/robotraconteur/robotraconteur/releases/download/v0.9.0/RobotRaconteur-0.9.0-MATLAB-glnxa64.tar.gz

### Mac OSX

#### C++

Use `brew` to install the Robot Raconteur C++ library.

```
brew install johnwason/robotraconteur/robotraconteur
```

#### Python

The Python wrappers are distributed using PyPi.

```
pip install robotraconteur
```

#### C\# 

The C\# library must be built from source.

#### Java

The Java library is available to download from the github release.

https://github.com/robotraconteur/robotraconteur/releases/download/v0.12.0/RobotRaconteur-0.12.0-Java.zip

#### MATLAB

The MATLAB library is available on the releases page on github. Unzip the contents of the archive and add the directory to the MATLAB path.

https://github.com/robotraconteur/robotraconteur/releases/download/v0.12.0/RobotRaconteur-0.12.0-MATLAB-maci64.tar.gz
