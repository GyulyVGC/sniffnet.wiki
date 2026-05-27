**_Would you like to install Sniffnet on Linux?_**

You can easily do that by following the next steps:

1. download a Linux-compatible version of the application, available from the [official website](https://sniffnet.app/download/) or [GitHub releases](https://github.com/GyulyVGC/sniffnet/releases)

2. open the downloaded package (DEB or RPM depending on your distribution) with the native `Software Install` utility and click `Install`

3. and... you are finally ready to comfortably monitor your Internet traffic with Sniffnet! 🕵️‍♂️

***

> [!NOTE]
> Installing Sniffnet via the provided packages should automatically add all the needed dependencies; if this is not the case, check the [required dependencies page](https://github.com/GyulyVGC/sniffnet/wiki/Required-dependencies).

> [!WARNING]
> If you decide to download Sniffnet in an alternative way (e.g., using a dedicated package manager), remember that you may need to set capabilities to correctly inspect a network adapter:
> ```sh
> sudo setcap cap_net_raw,cap_net_admin=eip <your/Sniffnet/executable/path>
> ```
>
> Alternatively, you can run the app with sudo privileges (required if you have installed the AppImage):
> ```sh
> sudo -E sniffnet
> ```


 