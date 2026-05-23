# YInit documentation

'YInit' is designed to boot as bare-metal and in contenerized steups. Contenerized setup is a subset of bermetal since multiple functions are already initilied and provided by host OS.

## 'yInit' targets

`YInit` defines the following targets (targets are presented in the order of boot): 

1. **init** – Does initialization of the following special filesystems: devfs, procfs, sysfs.
2. **launch** – Checks and mounts root and user filesystems, loads drivers, sets up hardware settings, launches logging capability.
3. **network** – Initializes network via [ConnMan](https://github.com/gemian/connman).
4. **network.online** – Brings up network services that require WAN access: NTP client. Successful pass of this target indicates that the machine is considered to be online.
5. **system** – Starts system services such as SSH server and other.
6. **user** – Runs user related services: login manager, task scheduler and other.

If 'YInit' starts as bare metal targets from 1 to 6 are loaded. In contenerized environment: 5 and 6.

### Init #1


### Launch #2

### Network #3
### Network.Online #4
### System #5
### User #6


