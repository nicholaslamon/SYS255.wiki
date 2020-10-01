So this week we set up and configured the DHCP server for our domains. This server was hosted from our Linux CentOS machine and is functioning at 100% The DHCP server is configured to automatically set IP address to hosts that join the domain. To start this whole process, I had to install DCHP onto my CentOS box and configure it. I did this by running the following command:

![installing dhcp](https://user-images.githubusercontent.com/70776282/94867382-29f6e900-040f-11eb-84aa-1249a2c66b2d.png)

After setting up DHCP and configuring it, I checked the status of the config:

![dhcp status](https://user-images.githubusercontent.com/70776282/94867578-7fcb9100-040f-11eb-9212-40e7055e8ab0.png)

Once all was looking good, I enabled DHCP to be active all the time, so that even when the machines restart, it will still be running and be able to assign IP address to devices.

![perm dhcp](https://user-images.githubusercontent.com/70776282/94867822-f5cff800-040f-11eb-959a-d70e655bbfa5.png)

After it was set up to run permanently, I went to my workstation and removed the static IP and let DHCP assign it's own IP.