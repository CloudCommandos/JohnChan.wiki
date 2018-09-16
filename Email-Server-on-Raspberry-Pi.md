### Welcome to John Chan's journey in figuring out how to set up an email server on a Raspberry Pi!


# 04-09-2018
Used raspi-config to set up keyboard layout for Raspberry Pi.
## Set up Raspberry Pi Wireless Connection
Enabling “predictable network interface names” under raspi-config causes interface name to incorporate MAC address. For the sake of following tutorials, “predictable network interface names” is not enabled so that interfaces have generic names (wlan0, eth0 …).
Set up wlan0 as dhcp with ssid and password inside “/etc/network/interfaces”.

## Set up Raspberry Pi Ethernet Connection
Set up eth0 as static with ip address and netmask inside “/etc/network/interfaces”.

## Attempt to Set up Email Server using Citadel
Do not install citadel-suite and pick apache2 as server if apache2 is not set up yet! Otherwise it will cause the setup process to hang.
running 
```
dpkg --configure -a
```
does not solve the problem.
Unable to use apt-get because dpkg must be fixed first.
Restoring of system is deemed necessary.

# 05-09-2018
Reformatted Raspberry Pi memory card to solve the citadel-suite installation issue. 
Set up Wireless and Ethernet connections again.
Set up Email Server using Postfix and Dovecot following the tutorial on https://samhobbs.co.uk/raspberry-pi-email-server.
Postfix is an open source mail transfer agent (MTA) for email sending and receiving.
Dovecot is an open source IMAP/POP3 server.
Stuck at setting Router Port Forwarding because there is no router available for experimentation.

# 16-09-2018
Home router set to port forward ports 25, 993, and 465 to Raspberry Pi's wlan dynamic IP as a temporary set up.
decided to flash Raspberry Pi again but with "raspbian-stretch" this time (previously was raspbian-stretch-lite) because online tutorial for setting up Thunderbird requires GUI.
