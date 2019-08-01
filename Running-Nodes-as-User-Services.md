# User Services

Robot Raconteur services are exposed by "Server Nodes". The only difference between a normal client node and a server node is that the server nodes are configured to accept connections and expose services. These services can be started manually, but it is often desirable for these services to run at startup and run continuously in the background. These are typically called "System Services", and are managed by the operating system. Newer operating systems also support "User Services", which are managed by individual users. These "User Services" are an ideal way to run Robot Raconteur server nodes since they are configured and executed by a low privilege user (reduced security risk), are easy to configure, and do not require additional support software since these services are managed directly by features of the operating system.

*Note that this paradigm is very different than ROS which uses `roslaunch` scripts to execute nodes. Robot Raconteur prefers having each node exist independently with a minimum of additional support software.*

## Linux

There are a variety of service managers on Linux. The most common are `init.d`, `upstart`, and `systemd`. `init.d` is nightmarishly complex to configure, and `upstart` is rarely used. `systemd` is the most common on newer Linux distributions, and provides the ability for users to easily run services. This section will demonstrate the required configuration to enable the Create robot example to run as a `systemd` user service. In these examples, it is assumed the username is "ubuntu".

### Configure the Robot Raconteur node to wait for signals

Linux communicates with services using "signals", which are part of the operating system. The most common are `SIGTERM` (terminate now), `SIGKILL` (immediate program termination), and `SIGINT` (interrupt, sent when Ctl-C is pressed).
The `SIGHUP` signal is technically used for "hangup", but normally used to notify the service that the configuration has changed and should be reloaded.

The [iRobotCreateService.py](https://github.com/robotraconteur/RobotRaconteur_Python_Examples/blob/master/iRobotCreateService.py) example has the flag `--wait-signal`, which will wait until a signal is received to terminate the program. (By default it waits for the "Enter" key.) The following lines in Python do the signal wait:

    import signal
    signal.sigwait([signal.SIGTERM,signal.SIGINT])

### Enable User Linger

By default, user services are only run when the user is logged in. Allowing services to always run requires "linger" to be enabled. (This one command requires sudo privileges)

    loginctl enable-linger ubuntu

Create the user service config directory.

    mkdir -p ~/.config/systemd/user

Create the systemd user service config file `~/.config/systemd/user/create_service.service`.
  
    [Unit]
    Description=iRobot Create Controller Service
    
    [Service]
    ExecStart=/usr/bin/python3 /home/ubuntu/robotraconteur_examples/RobotRaconteur_Python_Examples/iRobotCreateService.py --wait-signal
    WorkingDirectory=/home/ubuntu/robotraconteur_examples/RobotRaconteur_Python_Examples

    [Install]
    WantedBy=default.target
    
The entries in this file should be self explanatory. If more details are needed, see the References below.

### Enable service

Enable the service using the `systemctl` command. Note that this is **not** run using sudo.

    systemctl --user enable create_service

The service will now be started at boot. The service can started and stopped if needed:

        systemctl --user start create_service
        systemctl --user stop create_service

### References

https://wiki.archlinux.org/index.php/Systemd/User
https://www.brendanlong.com/systemd-user-services-are-amazing.html


## Windows

Windows unfortunately requires admin rights to add a service, but the service can run under another user account. More details will be provided in the future.

## Mac OSX

TBD



