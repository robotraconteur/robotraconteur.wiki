# Robot Raconteur Port Sharer

The Robot Raconteur Port Sharer is designed to allow multiple nodes to listen on the official TCP Robot Raconteur
port 48653. This reduces the number of public ports exposed by the computer, and prevents annoying problems
like `TIME_WAIT` socket issues that can occur when a server node is stopped and restarted. The port
sharer accepts TCP, TCP TLS, and WebSocket incoming connections, and analyzes the target node by NodeID and NodeName.
It will then attempt to forward the incoming connection to the correct listening node. The incoming connection
must specify either or both a NodeId or NodeName so the connection can be forwarded. The socket is forwarded to the
node, so there is no performance penalty to using the port sharer.

Note that while the port sharer will accept the TCP connection, each node will still independently use UDP port
48653 for discovery. For this reason the individual nodes will still require network access.

By default, the TCP transport of Robot Raconteur will attempt to bind to a specified port for each node.
Use the command line option when starting a node to use the port sharer:

```
--robotraconteur-tcp-start-server-sharer=true
```

If the Node Setup classes are used to create the service, this command line option will use the port sharer instead
of binding to the specified port. (Note that the `--robotraconteur-tcp-port=` option can be used to change the
listen port of the sharer is not being used.)

## Windows Setup

Download and extract the following zip file:

https://drive.google.com/uc?export=download&id=1BXMnXwtJOsuMHNLPhMflKzV9cZdUEwDG

Run "RobotRaconteurPortSharerInstaller.msi". Click "OK" or "Next" through the installer. The installer
will install the port sharer as a service and start the service. The port sharer creates files in
`C:\ProgramData\RobotRaconteur\run\transport\tcp\portsharer` that are used by the nodes to locate the port
sharer. Services and users with administrative privileges can access the sharer.

## Linux Setup

The Linux port sharer application is a dotnet core application that installs as a systemd service. It will
automatically run at boot in the background. A unix socket 
`/var/run/robotraconteur/transport/tcp/portsharer/portsharer.sock` is created to accept incoming connections.
By default, the group of this socket will be set to `robotraconteur` if a `robotraconteur` group is available, or `sudo`
if not available. It is recommended that a `robotraconteur` user be created, but `sudo` will cover most
normal users if it is not. Only root or members of the group will be able to use the port sharer.

### Install .NET 6.0 Runtime

The .NET 6.0 Runtime is required. 

On Ubuntu 22.04 and greater, the dotnet runtime is included in the package manger. Simply run: 

```
sudo apt-get install dotnet-runtime-6.0 -y
```

On older versions of Ubuntu, installation is a little more difficult.

On Ubuntu x64, install using:

```
wget https://packages.microsoft.com/config/ubuntu/20.04/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb
sudo apt-get update
sudo apt-get install dotnet-runtime-6.0 -y
```

On other architectures, packages are not available. See https://dotnet.microsoft.com/en-us/download/dotnet/6.0
In most cases, installation can use the packaged install script:

```
wget https://dotnet.microsoft.com/download/dotnet/scripts/v1/dotnet-install.sh
chmod +x dotnet-install.sh
sudo ./dotnet-install.sh --version 6.0 --runtime dotnet
```

For distributions other than Ubuntu see https://dotnet.microsoft.com/en-us/download/dotnet/6.0

### Install Port Sharer

The port sharer is distributed as a binary tar file.

```
wget https://drive.google.com/uc?export=download&id=1BTXiW2HU_ozVHrD0uztB63pnebhjJT2L
tar xf robotraconteur-portsharer-linux-0.1.0.tar.gz
cd robotraconteur-portsharer-linux-0.1.0/
sudo ./install.sh
```

The files are installed to `/opt/robotraconteur-portsharer`

The service should be started by systemd if the install was successful. Use 
`sudo systemctl status robotraconteur-portsharer.service` to check the status.
`sudo systemctl stop robotraconteur-portsharer.service` and 
`sudo systemctl start robotraconteur-portsharer.service` can be used to stop and
start the service. Use `netstat -an | grep 48653` to check if the port is listening.
It should show a `TCP` socket is listening (ignore UDP, that is discovery).

Use `sudo ./uninstall.sh` to remove the port sharer.
