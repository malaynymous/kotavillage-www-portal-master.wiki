Some people are having problems with the hardware setup, so hopefully this will assist.
![](https://github.com/GraseHotspot/grase-www-portal/wiki/images/Hotspot_Hardware_Setup.png)


First, you need a computer that can run Ubuntu or Debian. Packages in the stable build are compiled for 32 and 64 bit x86. Packages in the nightly build are compiled for 32 and 64 bit x86, as well as ARM. 

The computer needs 2 Network cards at least. One network card needs to be connected and configured for the internet. This might be via DHCP to a ADSL Modem, or static direct to your ISP.
The other network card needs to be setup with NO configuration. This means no static ip, and no dhcp. If you have a GUI installed, you probably have network manager which will attempt DHCP on all network cards when plugged in.

You can ether disable the network card in Network Manager, or prevent Network Manager even touching the card.

To prevent Network Manager touching the card, you need to edit /etc/network/interfaces as root (use sudo under Ubuntu) and add the interface as a manually configured card. For example if your network card that the Hotspot is going to run off is eth1, add the following to /etc/network/interfaces
```sh
iface eth1 inet manual
```

If you are using Network Manager, then you need to "Edit Connections" (depending on the Ubuntu version, this can be done through the System -> Preferences -> Network Connections menu, or by (right) clicking the network icon in the panel and selecting Edit Connections. Find the correct connection (might be something like "Auto eth1" and click edit. Unselect "Connect Automatically". This should allow Coova Chilli to find and use the correct connection without Network Manager interfering.
