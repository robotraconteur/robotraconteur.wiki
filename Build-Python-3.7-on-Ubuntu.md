To build Python 3.7 Robot Raconteur module on Ubuntu 20.04:

```
sudo add-apt-repository ppa:deadsnakes/ppa

sudo apt-get install zlib1g zlib1g-dev libssl-dev libusb-1.0-0 libusb-1.0-0-dev libdbus-1-3 libdbus-1-dev libbluetooth3 libbluetooth-dev zlib1g zlib1g-dev git cmake g++ make libboost-all-dev python3.7-dev -y

python3.7 -m pip install --ignore-installed --user numpy setuptools wheel

wget https://github.com/robotraconteur/robotraconteur/releases/download/v0.14.3/RobotRaconteur-0.14.3-Source.tar.gz

tar xf RobotRaconteur-0.14.3-Source.tar.gz

cd RobotRaconteur-0.14.3-Source.tar.gz

mkdir build

cd build

cmake .. -DBUILD_PYTHON3=ON -DPYTHON3_EXECUTABLE=/usr/bin/python3.7 -DUSE_PREGENERATED_SOURCE=ON -DPREGENERATED_SOURCE_DIR=`pwd`/../generated_src -DCMAKE_BUILD_TYPE=Release

make -j8

cd out/Python3

# Create a symlink to the built directory. Leave out -e to copy to the local user install
python3.7 -m pip install --ignore-installed --user -e .

```