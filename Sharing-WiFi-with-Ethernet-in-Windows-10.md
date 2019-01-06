# Sharing WiFi with Ethernet in Windows 10

From [ChrisH_24 Microsoft Community post](https://answers.microsoft.com/en-us/windows/forum/windows_10-networking/how-to-bridge-wifi-with-ethernet-in-windows-10/7c11691c-3ad4-403e-b934-8e7f0d899d5a):

1. Download and install the latest drivers for your Ethernet adapter directly from the manufacturer's web site.
   - For some reason, Microsoft made some kind of change in Windows 10 that causes bridged connections to fail, so drivers have to be updated.

1. Open Settings
1. Click on Network & Internet and select Change adapter options.
1. Remove any current bridged connections
1. Create a new bridge by first selecting the WiFi adapter and then the Ethernet adapter.
1. Right-click on the WiFi adapter (while both are selected) and select Bridge Connection.
1. This is optional but I like to make sure there are no IP conflicts. Right-click the Network Bridge adapter and select Properties. Select TCP/IP v4 and click Properties to configure a static IP Address.