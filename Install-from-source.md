### Installing Falcongate from source on Raspberry Pi with Raspbian

Follow the steps below to configure your device and install Falcongate from this repository.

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
- Clone Falcongate's repository to a local folder
```
$ cd /opt
$ sudo git clone https://github.com/A3sal0n/FalconGate.git
```
- Navigate to Raspbian's install folder and run the installation script

```
$ cd FalconGate/install/Raspbian
$ sudo python install.py
```

Note: The README file for each platform contains some information on which specific OS and devices the install script has been tested.

Now you can go for a walk and prepare a coffee or any other beverage of your choice because the installation usually takes some time. The script will print the progress to the console.

The script should finish without issues if you're using the supported platforms. If you're attempting to install Falcongate experimentally to a new hardware platform/OS and you get some errors during the installation you could try to correct the issues manually and continue to execute the steps listed in the installation script.

- Login to your router and disable its DHCP server function

Falcongate was designed to work connected to a router over ethernet. It does not replaces the functions of your router. Instead it becomes a layer of security between your devices and your router. Disabling your router's DHCP allows Falcongate to become the new gateway for all the devices connected to the same router in your VLAN.

- Reboot your device to apply all the configuration changes

- Login to Falcongate's web admin console and configure all the required parameters (e.g. Falcongate's API key, VirusTotal API key, email address(es) to be used as recipients for alerts, etc. 


**Important!**
- Always change the default SSH password in your Raspberry Pi
- Always regenerate the openssh-server certificates for SSH encryption

### Installing Falcongate from source on Ubuntu 16.04

- Install Python 2.7
```
$ sudo apt-get update
$ sudo apt install python-minimal -y
```

- Install Git if you don't have it yet
```
$ sudo apt-get update
$ sudo apt-get install git
```
- Clone Falcongate's repository to a local folder
```
$ cd /opt
$ sudo git clone https://github.com/A3sal0n/FalconGate.git
```

- Navigate to Ubuntu's install folder

Raspbian:
```
$ cd FalconGate/install/Ubuntu
```
- If necessary update the interfaces, IP address and DHCP range in the installation script "install.py"

```
# Edit the variables below to reflect your own configuration
# Static interface
IFACE0 = "[Your interface]"
# DHCP interface
IFACE1 = "[Your interface]"
# IP address of the static interface
STATIP = "[Your static IP]"
# Gateway for the static interface
GATEWAY = "[Your gateway]"
# Network mask for the static interface
NETMASK = "[Your network mask]"
# Start IP for Falcongate DHCP range
DHCPSTART = "[Your start IP for DHCP]"
# Final IP for Falcongate DHCP range
DHCPEND = "[Your final IP for DHCP]"
```

- Run the installation script

```
$ sudo python install.py
```

- After the installation will finish, login to your router and disable its DHCP server function

- Reboot your device to apply all the configuration changes

- Login to Falcongate's web admin console and configure all the required parameters (e.g. Falcongate's API key, VirusTotal API key, email address(es) to be used as recipients for alerts, etc. 
