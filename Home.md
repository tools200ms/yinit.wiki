# YInit documentation

## 'yInit' targets

`YInit` defines the following targets (targets are presented in the order of boot): 

1. **init** – Does initialization of the following special filesystems: devfs, procfs, sysfs.
2. **launch** – Checks and mounts root and user filesystems, loads drivers, sets up hardware settings, launches logging capability.
3. **network** – Initializes network.
4. **network.online** – Brings up network services that require WAN access: NTP client, successful pass of this target indicates that the machine is considered to be online.
5. **system** – Starts system services such as SSH server.
6. **user** – Runs user related services: login manager, task scheduler.
