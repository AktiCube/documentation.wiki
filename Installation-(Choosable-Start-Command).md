# Prerequisites

For the sake of this tutorial, we will assume that Pterodactyl is already configured and installed. If this is not the case, here are some tutorials that may help you from other sources:
- [Pterodactyl](https://pterodactyl.io/project/introduction.html)

Please note that if you get a problem during a step, feel free to join our [Discord](https://discord.gg/we3WzvFM5C) to open a ticket.

## Checking content

In the .zip file downloaded after the purchase, and once unzipped, you will find three folders:
- phpmyadmin : The files contained in this folder will allow the connection to phpMyAdmin

If you are missing folders, download the addon again.

# Installing Pterodactyl Side

## Installing NodeJS and yarn

Execute these commands :

### Ubuntu and Debian :

```BASH
curl -sL https://deb.nodesource.com/setup_16.x | sudo -E bash -
apt install -y nodejs
```

### CentOS 7 :

```BASH
curl -sL https://rpm.nodesource.com/setup_16.x | sudo -E bash -
sudo yum install -y nodejs yarn
```

### CentOS 8 :

```BASH
curl -sL https://rpm.nodesource.com/setup_16.x | sudo -E bash -
sudo dnf install -y nodejs yarn
```

## Installing dependencies

In your SSH terminal, run these commands :
```BASH
npm i -g yarn 
cd /var/www/pterodactyl
yarn install
```

## Installing the addon
Follow the PanelEdit_EN.txt or the PanelEdit_FR.txt file contained in the .zip file that you have downloaded.

The addon is now fully configured. You can use it perfectly.

# Configuration

This section will be done later, for now, please join our [Discord](https://discord.gg/we3WzvFM5C) and open a ticket.