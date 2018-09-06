Welcome to the JohnChan wiki!

# 04-09-2018
Used raspi-config to set up keyboard layout for Raspberry Pi.
## Set up Raspberry Pi Wireless Connection:
Enabling “predictable network interface names” under raspi-config causes interface name to incorporate MAC address. For the sake of following tutorials, “predictable network interface names” is not enabled so that interfaces have generic names (wlan0, eth0 …).
Set up wlan0 as dhcp with ssid and password inside “/etc/network/interfaces”.

## Set up Raspberry Pi Ethernet Connection:
Set up eth0 as static with ip address and netmask inside “/etc/network/interfaces”.

