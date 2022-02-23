# Prerequisites

For the sake of this tutorial, we will assume that Pterodactyl, PhpMyAdmin and the database hosts are already configured and installed. If this is not the case, here are some tutorials that may help you from other sources:
- [Pterodactyl](https://pterodactyl.io/project/introduction.html)
- [Database Hosts](https://www.youtube.com/watch?v=C7Xo7WvHTYk)
- [PhpMyAdmin](https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-with-nginx-on-an-ubuntu-20-04-server)

Please note that if you get a problem during a step, feel free to join our [Discord](https://discord.gg/we3WzvFM5C) to open a ticket.

# Checking content
In the .zip file downloaded after the purchase, and once unzipped, you will find three folders:
- phpmyadmin : The files contained in this folder will allow the connection to PhpMyAdmin
- phpmyadmin-api : This folder contains the different files allowing the API to work
- pterodactyl : It contains all the modifications brought to Pterodactyl

If you are missing folders, download the addon again.

# Installing the API
Let's start by installing the API. As the API is made in Python, we will need Python and PIP, the Python utility that allows dependencies management :

## Ubuntu 18.04 or 20.04 : 
By default, Python is already installed on Ubuntu. To check if this is the case, run this command : `python3`. Afterwards you should see a result like that :

![What you should be getting](https://raw.githubusercontent.com/AktiCube/themes-and-addons-documentation/main/images/automatic-phpmyadmin/python3.png)

(To exit python3, enter `exit()`)

If the command does not exist, do : 
```bash
sudo apt-get install python3 python3-pip
```
You should be able to do the python3 command now.

## Debian 9.4, 10 or 11 : 
- [Debian 9.4 & 10](https://linuxize.com/post/how-to-install-python-3-8-on-debian-10/)
- [Debian 11](https://www.linuxcapable.com/how-to-install-python-3-8-on-debian-11-bullseye/)

## CentOS 8 and 9
- [CentOS 8 & 9](https://computingforgeeks.com/install-latest-python-on-centos-linux/)
- - - 
Now that `python3` is installed, we will install the dependencies of this API, to do this, start by creating the folder where the different API files will be stored:

```bash
mkdir /var/www/pma_api && cd /var/www/pma_api
```

Afterwards you can upload all the files contained in the `phpmyadmin-api` folder of the downloaded .zip to the `pma_api` folder created just before.

Then, install the dependencies :
```bash
python3 -m pip install -r requirements.txt
```

You can now upload the `pma_api.service` file located in the `phpmyadmin_api` folder in the `/etc/systemd/system/` folder.

The service once set can then be activated:
```
sudo systemctl daemon-reload
sudo systemctl enable pma_api.service
```

And that's it, the API is now installed.