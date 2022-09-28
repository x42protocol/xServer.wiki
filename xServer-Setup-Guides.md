# Here you will find the guides necessary to setting up your xServer.

The x42 Core Development team highly encourages anyone that wants to host an xServer to do so, we also advise the new xServer owners to use Linux machine for this process, it streamlines the hosting immensely and it is also more cost-effective and uses less computing resources in general.

_**DISCLAIMERS: A cabled, stable internet connection is paramount for the setup and maintenance of xServer, we highly advise YOU DO NOT setup your xServer on a Wi-Fi (or any other wireless) connection.**_

_**We also advise users to not setup their xServer client on their home PCs or servers if they do not have full control over their network, many ISPs implement blocks of various types on regular home networks. Users should also be aware that xServers hosted outside Data Centers (where VPS' are hosted) will not have the same internet and electricity stability as the ones that are.**_

_**You will also need full control over your firewall and router settings to open the required ports.**_

_**Warning: Do not install and/or run both xCore and xServer clients on the same computer.**_

_Before you start on the xServer side of the configuration make sure you have a properly setup xCore client on a secondary machine to delegate the cold funds to xServer, you have find the guide on how to do this [here](https://github.com/x42protocol/xCore/wiki/How-to-host-a-xServer-using-xCore)_.

Steps listed below have a [WIN] or [TUX] designation for Windows and Linux machines respectively.

Root Folder for WIN systems: %appdata%, you will see three x42 related folders here, Blockcore, xServer and xServerData.

Root Folder for TUX systems: ., you will see three x42 related folders here, .Blockcore, .xServer and .xServerData.


You'll need to install the following prerequisites before getting started, click on your operating system for each of the steps below.

- xServer [Tier I](https://github.com/x42protocol/xServer/wiki/xServer-%E2%80%90-Tier-I), [II](https://github.com/x42protocol/xServer/wiki/xServer-%E2%80%90-Tier-II) and [III](https://github.com/x42protocol/xServer/wiki/xServer-%E2%80%90-Tier-III):

1. _**PostgreSQL**_
   * [Linux (TUX)](https://www.youtube.com/watch?v=j4pmpxKs6bU)
   * [Windows (WIN)](https://github.com/x42protocol/xServer/wiki/PostgreSQL-%E2%80%90-Setup)

2. _**Download, Install and Configure xServer**_
   * [Linux (TUX)](https://github.com/x42protocol/xServer/wiki/Linux-and-the-xServer-Setup-Process)
   * [Windows (WIN)](https://github.com/x42protocol/xServer/wiki/xServer-%E2%80%90-Installation-and-Configuration-Guide)

3. _**Wallet Creation**_
   * [Linux (TUX)](https://github.com/x42protocol/xServer/wiki/Linux-and-the-xServer-Setup-Process)
   * [Windows (WIN)](https://github.com/x42protocol/xServer/wiki/xServer-%E2%80%90-Wallet-Creation)

4. _**xServer setup using [xCore](https://github.com/x42protocol/xCore/wiki)**_
   * [Linux (TUX)](https://github.com/x42protocol/xCore/wiki/How-to-host-a-xServer-using-xCore)
   * [Windows (WIN)](https://github.com/x42protocol/xCore/wiki/How-to-host-a-xServer-using-xCore) 

_**[WIN] After your xServer client is installed and configured we highly advise you synchronize it without unlocking it, doing that will speed up the syncing and indexing process immensely.**_

If you have found any issues not listed on our [Troubleshooting Guides](https://github.com/x42protocol/xServer/wiki/Troubleshooting-&-Known-Issues) head to our [Discord Support Channel for xServer](https://discord.gg/P9xpjeFhSz).