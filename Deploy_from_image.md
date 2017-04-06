### Deploying FalconGate from a supported image

This is the fastest way to get FalconGate up and running in your network. 

- Download the correct system image for your device from the [downloads page](https://github.com/A3sal0n/FalconGate/wiki/Downloads).

- Extract the image to a folder in your computer.

- Write the image to your SD card.

You can use the guides below as reference for Raspberry Pi:

[Linux](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md)

[Mac OS](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md)

[Windows](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md)

- Insert the SD card in your device and plug it to any available ethernet port in your router.

- Power on your device and wait few minutes until it will acquire the correct configuration for your network.

- Login to your router and disable its DHCP server function

- Login to FalconGate's web app and configure the email address(es) to be used as recipients for alerts and your VirusTotal API key
```
https://[FalconGate IP address]
Username: admin
Password: falcongate
```
*Usually FalconGate will assign to its administration interface an IP ending in ".2" (e.g. 192.168.0.2) which is derived from the network's gateway IP*
*Change the default password after the first logon to the application*

- Navigate to the "Configuration" page and fill in the correct fields

This configuration it's not mandatory but highly desired if you want to unleash FalconGate's full power.
In order to obtain a free VirusTotal API key you must register at (https://www.virustotal.com/).

**Important!**
- Always change the default SSH password in your Raspberry Pi
- Always regenerate the openssh-server certificates for SSH encryption