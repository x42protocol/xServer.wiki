This step is automated on Linux and no further action is required from the user.

We highly advise all Linux users to close all ports that are not in use, below you can find an easy guide on how to do that.
If you have full access to your router, we advise you close all unused ports on the hardware side as well, not just the on the operational system side.

The default firewall configuration tool for Ubuntu is [UFW](https://help.ubuntu.com/community/UFW).

UFW stands for uncomplicated firewall and helps ease IP-tables firewall configuration, and provides a user-friendly way to create an IPv4 or IPv6 host-based firewall. You can use any other firewall software you choose; we just advise you use UFW, commands will vary if you go with other software.

xServer related ports are the following:

- 22 (TCP)
- 443 (TCP)
- 4242 (TCP)
- 52342 (TCP)

To configure firewall ports to allow SSH and Validator service to communicate you need to input the following commands in your terminal:

sudo ufw allow 22

sudo ufw allow 443

sudo ufw allow 4242

sudo ufw allow 52342

sudo ufw allow ntp

sudo ufw enable

Setup Fail2Ban


**Warning**: If you are running your xServer client on a machine with 8gb of RAM or less we highly advise that you set up a high swap RAM, you can find a [guide](https://linuxhint.com/add-swap-space-ubuntu-22-04/) on how to do it by clicking [here](https://linuxhint.com/add-swap-space-ubuntu-22-04/).

**Disclaimer**: This is only valid if the VPS or local hardware was setup using the [provisioner tool](https://www.youtube.com/watch?v=1heZrvaJTes) built-in your [xCore](https://github.com/x42protocol/xCore/wiki) client.