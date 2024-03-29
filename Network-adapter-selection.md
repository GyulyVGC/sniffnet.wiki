After having installed the application, you're finally ready to use it!

Sniffnet's initial page displays different options to **configure the network traffic analysis** before actually starting to capture data. <br>
The first option we focus on is the **selection of the network adapter**, visible in the left portion of the page.

<div align="center">
<img width="70%" src="https://raw.githubusercontent.com/GyulyVGC/sniffnet/main/resources/repository/wiki/clip_adapter.png">
</div>

There you can find a scrollable column containing the **list of all the available network adapters** on your machine. <br>
This list is **dynamically kept up to date**: this means that if you disconnect one of the adapters or bring up a new one, the relative changes will be reflected here.

Each item of the list represents a possible **traffic source**, that is a device (either physical or virtual) from which data will be captured and analysed by Sniffnet. <br>
For each entry are reported:
- its **name** and/or **description**
- the list of all its active **IPv4** and **IPv6** **addresses**

The currently selected adapter has its border highlighted, and you can select a different one simply by clicking on the corresponding entry.

By **default**, Sniffnet will select the adapter that's marked as the main network interface by the system, but this is not guaranteed to be the traffic source you actually want to inspect.<br>
Typically, you'll want to inspect your Ethernet adapter, that's the one exchanging most of the traffic _incoming to_ or _outgoing from_ your machine.

> [!TIP]
>
> A possible, easy way to **choose the correct adapter** is to look at the list of its addresses: there are good chances that the interface you want to monitor has an active IPv4 address; you can easily recognise them because composed of 4 numbers separated by a _dot_ character (`.`) — in the picture above this is the case of the `en0` adapter with IPv4 address `192.168.1.113`.

In case the default adapter is not what you meant to inspect, **Sniffnet will remember your selection** so that when you'll restart again the app you won't have to worry about this aspect any longer.