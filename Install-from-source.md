### Installing FalconGate from source

Follow the steps below to configure your device and install FalconGate from this repository.

- Download and install the OS image to your Raspberry Pi or other device

This is well documented in multiple sources in the Internet. For Raspberry Pi Use Raspbian's image from the location below:

http://downloads.raspberrypi.org/raspbian/images/raspbian-2017-09-08/2017-09-07-raspbian-stretch.zip

- Connect to your device via SSH
```
$ ssh pi@<IP assigned to your RPi>
```
- Install Git if you don't have it yet
```
$ sudo apt-get update
$ sudo apt-get install git
```
- Clone FalconGate's repository to a local folder
```
$ cd /opt
$ sudo git clone https://github.com/A3sal0n/FalconGate.git
```
- Navigate to the install folder and run the correct installation script for your platform

Raspbian:
```
$ cd FalconGate/install/Raspbian
$ sudo python install.py
```

Ubuntu:
```
$ cd FalconGate/install/Ubuntu
$ sudo python install.py
```

Note: The README file for each platform contains some information on which specific OS and devices the install script has been tested.

Now you can go for a walk and prepare a coffee or any other beverage of your choice because the installation usually takes some time. The script will print the progress to the console.

The script should finish without issues if you're using the supported platforms. If you're attempting to install FalconGate experimentally to a new hardware platform/OS and you get some errors during the installation you could try to correct the issues manually and continue to execute the steps listed in the installation script.

- Login to your router and disable its DHCP server function

FalconGate was designed to work connected to a router over ethernet. It does not replaces the functions of your router. Instead it becomes a layer of security between your devices and your router. Disabling your router's DHCP allows FalconGate to become the new gateway for all the devices connected to the same router in your VLAN.

- Reboot your device to apply all the configuration changes

- Login to FalconGate's web app and configure the email address(es) to be used as recipients for alerts and your VirusTotal API key

**Important!**
- Always change the default SSH password in your Raspberry Pi
- Always regenerate the openssh-server certificates for SSH encryption