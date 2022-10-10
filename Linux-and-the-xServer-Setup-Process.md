This step is automated on Linux and no further action is required from the user.

We highly advise all Linux users to close all ports that are not in use, [here](https://docs.swapdex.network/validator-guides/validator/#fundamental-security-measures) you can find an easy guide on how to do that.
If you have full access to your router, we advise you close all unused ports on the hardware side as well, not just the on the operational system side.

xServer related ports are the following:

- 443 (TCP)
- 4242 (TCP)
- 52342 (TCP)


**Warning**: If you are running your xServer client on a machine with 8gb of RAM or less we highly advise that you set up a high swap RAM, you can find a [guide](https://linuxhint.com/add-swap-space-ubuntu-22-04/) on how to do it by clicking [here](https://linuxhint.com/add-swap-space-ubuntu-22-04/).

**Disclaimer**: This is only valid if the VPS or local hardware was setup using the [provisioner tool](https://www.youtube.com/watch?v=1heZrvaJTes) built-in your [xCore](https://github.com/x42protocol/xCore/wiki) client.