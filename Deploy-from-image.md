### Deploying FalconGate from a supported image

This is the fastest way to get FalconGate up and running in your network. 

1. Download the correct system image for your device from the [downloads page](https://github.com/A3sal0n/FalconGate/wiki/Downloads).

2. Extract the image to a folder in your computer.

3. Write the image to your SD card.

You can use the guides below as reference for Raspberry Pi:

[Linux](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md)

[Mac OS](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md)

[Windows](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md)

4. Insert the SD card in your device and connect it to the Ethernet port in your laptop or desktop computer

*Note: This step is not required if your network is in the IP range 192.168.0.X and you don't have any device with static IP assigned to 192.168.0.2. If this is the case you can jump to step number 10* 

5. Power on your device and wait few minutes until it boots and the Ethernet interface in the laptop will acquire an IP address from the FalconGate device

6. Login to your FalconGate device (192.168.0.2) over SSH to configure it


In a Linux system:
`$ ssh pi@192.168.0.2`

In Windows use an SSH client like [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)

Use the credentials below to connect:

Username: pi 
Password: raspberry

7. Edit the file /etc/network/interfaces

Open the file in the editor.

`$ sudo nano /etc/network/interfaces`

Change the existing values of IP address, netmask and gateway of "eth0" for the correct values for your network.

```
auto eth0
iface eth0 inet static
    address <NEW IP ADDRESS>
    netmask <NEW NETWASK>
    gateway <NEW GATEWAY>
```

Save the file and exit (Ctrl+O, Enter, Ctrl+X)

8. Edit the file /etc/dnsmasq.conf

Open the file in the editor.

`$ sudo nano /etc/dnsmasq.conf`

- Locate the line starting with "listen-address=" and update the value of the IP address to the new IP assigned to the interface eth0 in step 7.

- Locate the line starting with "dhcp-range=" and update the values of the starting IP and ending IP to new IP addresses based on the network mask configured in step 7.
 
- Locate the line starting with "dhcp-option=" and change the value of the IP address to the new IP assigned to the interface eth0 in step 7.

Save the file and exit (Ctrl+O, Enter, Ctrl+X)

9. Edit the file /etc/nginx/sites-available/default

Open the file in the editor.

`$ sudo nano /etc/nginx/sites-available/default`

- Locate the two lines starting with "listen" and replace the IP address "192.168.0.2" by the IP you want to assign to your device.

Save the file and exit (Ctrl+O, Enter, Ctrl+X)

10. Power off your device

`$ sudo poweroff`

11. Connect to your network router and disable its DHCP function

12. Connect your FalconGate device to an empty Ethernet port in the router

13. Power on your FalconGate device

14. Login to your device's admin web interface and configure your FalconGate API key (if you requested it) and other important parameters

```
https://<FalconGate IP address>]
Username: admin
Password: falcongate
```

*We strongly advise to change the default password after the first logon to the application*

**Important!**

- Always change the default SSH password in your Raspberry Pi

- Always regenerate the openssh-server certificates for SSH encryption