# YInit documentation

'YInit' is designed to boot on bare-metal and in containerized environment. As in containerized environment host OS already provides multiple sub-systems, 'YInit' is only required to bring up container-specific services.

## 'yInit' services and targets

Each service run by `YInit` belongs to a specific target, the following targets are defined: 

1. **init** – Does initialization of the following special filesystems: devfs, procfs, sysfs.
2. **launch** – Checks and mounts root and user filesystems, loads drivers, sets up hardware settings, launches logging capability.
3. **network** – Initializes network via [ConnMan](https://github.com/gemian/connman) and firewall.
4. **network.online** – Brings up network services that require WAN access: NTP client. Successful pass of this target indicates that the machine is considered to be online.
5. **system** – Starts system services such as SSH server and other.
6. **user** – Runs user related services: login manager, task scheduler and other.

`YInit` ensures to start all active services for a specific target regarding to defined service dependencies. 

The default target to achieve is 'user' (6), targets are executed in the order show above (that is: init, launch, network, network.online, system, user).

Target 'user' is the state of the OS that provides all user desired services.
Targets from 1 to 4 are bare-metal specific, in containerized environment these are to be provided by host OS.
Targets 5 and 6 are common for bare-metal and containerized environments – these are responsible for launching services specified for a given computer/VM.

### Service dependencies

To ensure proper booting specific service starting and stopping order must be ensured.

This can be defined by the following relations:



### Init #1


### Launch #2

### Network #3
### Network.Online #4
### System #5
### User #6


