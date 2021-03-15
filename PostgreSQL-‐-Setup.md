**Install xServer on your VPS or dedicated PC**

**_The x42 Core development team **highly** advises users to create vps' that have at least 2 gb of RAM for dedicated hosting of xServers on Linux [TUX], for newer Windows [WIN] systems like Windows 10 or Windows Server 2019 we advise 4 gb of RAM or above._**

_**Smaller systems can be used but the results may be less than satisfactory, the xServer owner also has to take into consideration that each and every new DApp hosted on this machine will take resources, make sure you have enough CPU, RAM and network bandwidth to properly host all applications you want to support.**_


First, we will install xServer’s database using PostgreSQL.

PostgreSQL Installation Steps:

1. Download the latest version of PostgreSQL for your operating system [here](https://www.postgresql.org/download/).

2. Install PostgreSQL by following these steps:

a. Open the file you have downloaded, if you are prompted to run the program click ‘Yes’ or ‘Allow’, then click ‘Next >’

![pgre1](https://user-images.githubusercontent.com/59352730/85170750-367e7980-b244-11ea-8b7b-a74c91a475cf.png)

b. Select the default Installation Directory, click ‘Next >’

![pgre2](https://user-images.githubusercontent.com/59352730/85170824-53b34800-b244-11ea-9d1b-2740e7f947b8.png)

c. Stack Builder does not need to be installed, uncheck it, click ‘Next >’

![pgre3](https://user-images.githubusercontent.com/59352730/85171354-40ed4300-b245-11ea-8484-975fba4bd74a.png)

d. Use the default Data Directory, click ‘Next >’

![pgre4](https://user-images.githubusercontent.com/59352730/85171552-99244500-b245-11ea-9bc1-d874ae64159a.png)

e. This section will only show for machines that had previously installed PostgreSQL, if it does not show up for you that is not a problem, click ‘Next >’

![pgre5](https://user-images.githubusercontent.com/59352730/85171589-ab9e7e80-b245-11ea-92e1-a954a6120ca8.png)

f. Choose a password you will remember and retype it, for this example we will be using ‘123456’ as a password for ease of configuration, your password should be stronger than that, click ‘Next >’

![pgre6](https://user-images.githubusercontent.com/59352730/85171686-d5f03c00-b245-11ea-8837-aaf19910422d.png)

g. You can use the default PostgreSQL port, if you don't save that port selection somewhere, you will need it later, click ‘Next >’

![pgre7](https://user-images.githubusercontent.com/59352730/85171766-00da9000-b246-11ea-8f0c-8f37efe7d35b.png)

h. You can change the default locale, if you do save that selection somewhere, you will need it later, click ‘Next >’

![pgre8](https://user-images.githubusercontent.com/59352730/85171787-0fc14280-b246-11ea-9f45-6698a2620027.png)

i. You will receive a Pre Installation Summary, click ‘Next >’

![pgre9](https://user-images.githubusercontent.com/59352730/85171941-675fae00-b246-11ea-9061-996db34b4716.png)

j. Click ‘Next >’

![pgre10](https://user-images.githubusercontent.com/59352730/85171971-78102400-b246-11ea-9f19-aea9b4d1ec78.png)

k. PostgreSQL will begin to install, this will take a few minutes.

![pgre11](https://user-images.githubusercontent.com/59352730/85171997-84947c80-b246-11ea-9304-e59472d3c160.png)

l. You are done with the installation of PostgreSQL, click ‘Finish’

![pgre12](https://user-images.githubusercontent.com/59352730/85172047-a2fa7800-b246-11ea-9e66-1cccd45302a3.png)

o. Now you will be prompted to reboot your computer, save your work and click ‘Yes’.

![pgre13](https://user-images.githubusercontent.com/59352730/85172090-bc032900-b246-11ea-86c3-6335d59776e9.png)

Optional steps proposed by buta on discord (installation check and errors):

a. [WIN] Open this webpage: http://127.0.0.1:49684/ and enter your chosen PostgreSQL password.

b. [WIN] Click on 'Servers', if no error pis shown than you can initiate the installation of your xServer client. If you get any errors restart your PC/VPS again.

c. [WIN] If there is still an error the installation may have been corrupted. Uninstall PostgreSQL then delete all remaining files located here 'C:\Program Files\PostgreSQL'

d. Restart your computer.

e. Reinstall PostgreSQL with the steps given above.

The PostgreSQL database is now installed, you can move on to the next step of installation, the guide can be found [here](https://github.com/x42protocol/xServer/wiki/xServer-%E2%80%90-Installation-and-Configuration-Guide).