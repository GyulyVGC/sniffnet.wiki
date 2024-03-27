The bottom portion of the _Overview_ page features interesting details about the **network hosts** our machine is exchanging data with.

[pic]

A **bunch of information** can be obtained by carefully examining this section, and this is the reason why I think it's necessary to dedicate a whole Wiki page to this aspect.

Let's start by defining what Sniffnet qualifies as a _network host_. <br>
A network host is intended as an entity participating in a data exchange with the monitored machine; such an entity is **identified by 3 different parameters**:
* [geographical location](#Geographical-location)
* [domain name](#Domain-name)
* [Autonomous System Name](#Autonomous-system-name)

These 3 parameters, in the order, are displayed for each of the hosts in this section, and are better described in the following. <br>

## Geographical location

The geolocation of an host has **country-wide granularity** and is represented by the corresponding **flag**. <br>
Hovering over the flag will display the country code, in case you are having troubles to recognise it.

The geographical location is determined based on the host IP address, performing lookups against an [MMDB](https://maxmind.github.io/MaxMind-DB/) database natively integrated in Sniffnet.

> [!NOTE]
>
> The MMDB (MaxMind database) format has been developed especially for IP lookups. <br>
> It is optimized to perform lookups on data indexed by IP network ranges quickly and efficiently. <br>
> It permits the best performance on IP lookups, and it's suitable for use in a production environment. <br>
> 
> This application includes GeoLite2 data created by MaxMind, available from https://www.maxmind.com/