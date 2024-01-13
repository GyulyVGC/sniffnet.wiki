**_Would you like to install Sniffnet on Linux?_**

You can easily do that by following the next steps:

1. download a Linux-compatible version of the application, available from the [official website](https://sniffnet.net/download/) or [GitHub releases](https://github.com/GyulyVGC/sniffnet/releases)

2. open the downloaded package (DEB or RPM depending on your distribution) with the native `Software Install` utility and click `Install`

3. and... you are finally ready to comfortably monitor your Internet traffic with Sniffnet! 🕵️‍♂️

***

> [!NOTE]
> Installing Sniffnet via the provided packages should automatically add all the needed dependencies; if this is not the case, remember that the following dependencies are needed to run the application:
> - On [Debian-based](https://en.wikipedia.org/wiki/List_of_Linux_distributions#Debian-based) distributions:
>    - `libpcap`
>    - `libasound2`
>    - `libfontconfig1`
> - On [RPM-based](https://en.wikipedia.org/wiki/List_of_Linux_distributions#RPM-based) distributions:
>    - `libpcap`
>    - `alsa-lib`
>    - `fontconfig`

> [!WARNING]
> If you decide to download Sniffnet in an alternative way (e.g., using a dedicated package manager), remember that you may need to set capabilities to correctly inspect a network adapter:
> ```sh
> sudo setcap cap_net_raw,cap_net_admin=eip <your/Sniffnet/executable/path>
> ```


 