**How to install xServer**

_**Warning: Do not install and/or run both xCore and xServer clients on the same computer.**_

_This guide works for every Tier of xServer (T1, T2 and T3)_.

Before you move on with the installation you need to open two _**TCP**_ ports on your _**router and system firewall**_, your xServer client will tell you if the ports have not been successfully opened. 
This process is unique to each system and our users are expected to be capable of doing this on their own, support won't be provided for this step on our discord support channels.

Only open _**one of those sets of ports**_, if you are _**running your xServer on the main live network (99.9% of users) use ports 52342 and 4242**_.

Mainnet Ports - 52342 and 4242 (TCP)

Testnet Ports - 62342 and 4243 (for alpha and beta testers only) (TCP)

_**These ports only need to be opened on the xServer machine or VPS, xCore doesn't need open ports.**_

Do not do the following steps before you install PostgreSQL, you can find the guide [here](https://github.com/x42protocol/xServer/wiki/PostgreSQL-%E2%80%90-Setup).

When PostgreSQL is fully installed you can start installing the xServer software:

1. Download the latest xServer version [here](https://github.com/x42protocol/xServer/releases).

2. Install xServer by following these steps:

a. Click ‘I Agree’.

![xs1](https://user-images.githubusercontent.com/59352730/85173840-83fde500-b24a-11ea-9ff2-55658bbeea63.png)


b. Use the default Destination Folder, click ‘Install’.

![xs2](https://user-images.githubusercontent.com/59352730/85173969-ca534400-b24a-11ea-97d9-6ce29336f052.png)

c. Check ‘Run xServer’ and click ‘Finish’. xServer will open and you can immediately close it after it loads, this is done so some system files are created for the connections and configuration step.

![xs3](https://user-images.githubusercontent.com/59352730/85174088-02f31d80-b24b-11ea-850f-bb7282097062.png)

3. xServer Database Connection

a. Go to the xServer folder:

Windows [WIN] config location: %AppData%\Roaming\xServerData\Main\YOURDATABASENAME

Linux [TUX] and Mac [MAC] config location: Located in your home directory ~/

b. Edit the xServer.conf file to make any configuration changes for the desired environment.

![xs4](https://user-images.githubusercontent.com/59352730/85174419-b8be6c00-b24b-11ea-8534-33577c4ea09c.png)

Find this string on the text file:

**#connectionstring=User ID=postgres;Password=password;Host=localhost;Port=5432;Database=x42;**

Take out the hashtag/comment (#) at the beginning of the line, edit it with your chosen password, port and database name, for this example we used '123456' as a password, the default '5432' PostgreSQL port and x42 for the database name yours will look similar to this:


**connectionstring=User ID=postgres;Password=_123456_;Host=localhost;Port=5432;Database=x42;**


**Do not forget to take out the line comment (#) otherwise the connection string will not work**.

_**This is the string that allows for PostgreSQL connection with xServer, without the correct information the server will not start**_. 

c. Save the file xServer.conf file after you have made the changes.

d. Open the xServer and let it fully synchronize without creating a wallet. This process may take several hours.

e. Your xServer is now ready to be launched. After you launch the client do not interact with it for a full sixty seconds.

Optional steps (node check):

a. You can monitor the state of your node by accessing this page: http://localhost:42220/logs
If you get a page offline or unreachable page error your node is not properly running, reboot your PC/VPS and launch the client again OR close the xServer client and go to your task manager (or equivalent) and click 'End Task' on all x42 and blockcore-related processes.

b. Relaunch your client, wait a full minute before unlocking it.

You can now proceed to the wallet creation guide that can be found [here](https://github.com/x42protocol/xServer/wiki/xServer-%E2%80%90-Wallet-Creation).