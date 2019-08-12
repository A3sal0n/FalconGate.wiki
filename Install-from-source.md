### Installing Falcongate from source on Ubuntu 18.04

Before installing Falcongate a freshly installed Ubuntu 18.04 system is required. Falcongate can be installed directly on top of an existing hardware appliance or as a virtual machine using VMWare or VirtualBox.

#### Important requirements

- Ubuntu 18.04
- The device must have 2 physical or virtual Ethernet interfaces available

#### Install Falcongate as a device attached to a router

- Login over SSH to the newly installed system

- Execute the command below to install Falcongate
 
```
$ curl https://raw.githubusercontent.com/A3sal0n/FalconGate/master/install/Ubuntu/easy_install_attached.sh | sudo bash -s <FIRST INTERFACE> <SECOND INTERFACE>
```
See the example below:

```
$ curl https://raw.githubusercontent.com/A3sal0n/FalconGate/master/install/Ubuntu/easy_install_attached.sh | sudo bash -s enp0s3 enp0s8
```
Follow the steps required during the installation.

- Restart device after the installation has been completed

```
$ sudo shutdown -r now
```

#### Install Falcongate as a router

- Login over SSH to the newly installed system

- Execute the command below to install Falcongate
 
```
$ curl https://raw.githubusercontent.com/A3sal0n/FalconGate/master/install/Ubuntu/easy_install_router.sh | sudo bash -s <FIRST INTERFACE> <SECOND INTERFACE>
```
See the example below:

```
$ curl https://raw.githubusercontent.com/A3sal0n/FalconGate/master/install/Ubuntu/easy_install_router.sh | sudo bash -s enp0s3 enp0s8
```

Follow the steps required during the installation.

- Restart device after the installation has been completed

```
$ sudo shutdown -r now
```