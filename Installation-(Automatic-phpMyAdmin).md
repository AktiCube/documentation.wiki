# Prerequisites

For the sake of this tutorial, we will assume that Pterodactyl, phpMyAdmin and the database hosts are already configured and installed. If this is not the case, here are some tutorials that may help you from other sources:
- [Pterodactyl](https://pterodactyl.io/project/introduction.html)
- [Database Hosts](https://www.youtube.com/watch?v=C7Xo7WvHTYk)
- [phpMyAdmin](https://github.com/AktiCube/themes-and-addons-documentation/wiki/Installation-(phpMyAdmin))

Please note that if you get a problem during a step, feel free to join our [Discord](https://discord.gg/we3WzvFM5C) to open a ticket.

# Checking content
In the .zip file downloaded after the purchase, and once unzipped, you will find three folders:
- phpmyadmin : The files contained in this folder will allow the connection to phpMyAdmin
- pterodactyl : It contains all the modifications brought to Pterodactyl

If you are missing folders, download the addon again.

# Installing Pterodactyl Side
First, upload all the files present in the folder `pterodactyl` of the downloaded .zip into the folder `/var/www/pterodactyl` of your machine.
**If you have a version of Pterodactyl prior to 1.8, use the files contained in the `pterodactyl/1.X.X` folder, if your version of Pterodactyl is 1.8 use the files contained in the `pterodactyl/1.8.X` folder, finally, if your version of Pterodactyl is 1.9 or more use the files contained in the `pterodactyl/1.9.X` folder.**

**If you already have addons or themes installed on your Pterodactyl panel, follow the contents of `PanelEdit.txt` to add manually the content used for the button**

Then, we will install NodeJS and yarn, if you already have these two elements, you can go to [the next step](#configuration).

## Installing NodeJS and yarn
Execute these commands :

### Ubuntu and Debian :
```BASH
sudo curl -sL https://deb.nodesource.com/setup_14.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### CentOS 7 :
```BASH
sudo curl -sL https://rpm.nodesource.com/setup_14.x | sudo -E bash -
sudo yum install -y nodejs yarn
```

### CentOS 8 :
```BASH
curl -sL https://rpm.nodesource.com/setup_14.x | sudo -E bash -
sudo dnf install -y nodejs yarn
```

## Installing dependencies
In your SSH terminal, run these commands :
```BASH
npm i -g yarn 
cd /var/www/pterodactyl
yarn install
```
## Configuration
### Front-end
Now that everything is installed, there is only one file to modify to your needs before applying modifications to the panel. In the `/var/www/pterodactyl/resources/scripts/components/server/databases/DatabaseRow.tsx` file, change these variables to your need :
1. `cookieName` (line 43) : The name of the Cookie stored in the browser of the client
2. `domain`     (line 44) : The domain set for the Cookie. **If your Pterodactyl panel and phpMyAdmin are on two different subdomains, add a dot at the beginning of your domain. More information [here](https://github.com/AktiCube/themes-and-addons-documentation/wiki/Q&A-(Automatic-phpMyAdmin)#q-why-should-i-put-a--at-the-beginning-of-my-domain-name-when-my-pterodactyl-and-phpmyadmin-installation-are-on-a-different-subdomain)**
3. `pmaURL`     (line 47) : The URL of your phpMyAdmin installation. Don't remove the /token.php at the end.

![Variables to change](https://raw.githubusercontent.com/AktiCube/themes-and-addons-documentation/main/images/automatic-phpmyadmin/variablestoedit.png)

Now that everything is set, you can build Pterodactyl to apply modifications :
```BASH
cd /var/www/pterodactyl
yarn build:production
```
⚠️ It could take up to 5 minutes to build the panel. **Do not forget that any modification that you will make to DatabaseRow.tsx will have to be updated by running these commands again**

The front-end of Pterodactyl is now ready. You should see the button to access the database displayed : 
![Database Row](https://raw.githubusercontent.com/AktiCube/themes-and-addons-documentation/main/images/automatic-phpmyadmin/databaseexample.png)

### Back-end
For the back-end modification, there is also only one file to modify to your needs. In the `/var/www/pterodactyl/app/Http/Controllers/Api/Client/Servers/DatabaseController.php` file, change these variable to your needs :
1. `$encryption_key` (line 134) : For this variable, you will have to generate a sequence of letters of the length of your choice. This sequence of letters will allow the encryption of the connection information to the database. You must not give it to anyone under any circumstances. To generate one, use the site [passwordsgenerator.net](https://passwordsgenerator.net) and select only upper and lower case letters.
2. `$encryption_iv`  (line 136) : Like the other variable, you will have to generate a sequence of 16 random numbers. You can use the same site as before but select only the numbers.

Then, you just need to save the files, and the back-end of Pterodactyl is now finished.

# Installing phpMyAdmin side
Like Pterodactyl side, upload all the files of the folder `phpmyadmin` of the .zip that you downloaded in the folder of your phpMyAdmin installation.
Then, you will need to modify configuration for the host in `config.inc.php` by adding these lines : 
```PHP
$cfg['Servers'][$i]['auth_type']     = 'signon';
$cfg['Servers'][$i]['SignonSession'] = 'TokenSession';
$cfg['Servers'][$i]['SignonURL']     = 'token.php';
$cfg['Servers'][$i]['LogoutURL']     = 'token-logout.php';
```

A server configuration should now look like this for example:
```PHP
$i++;
$cfg['Servers'][$i]['verbose']       = 'example'; 
$cfg['Servers'][$i]['connect_type']  = 'tcp';
$cfg['Servers'][$i]['host']          = 'localhost';
$cfg['Servers'][$i]['compress']      = false;
$cfg['Servers'][$i]['AllowRoot']     = false;
$cfg['Servers'][$i]['ForceSSL']      = true;
$cfg['Servers'][$i]['auth_type']     = 'signon';
$cfg['Servers'][$i]['SignonSession'] = 'TokenSession';
$cfg['Servers'][$i]['SignonURL']     = 'token.php';
$cfg['Servers'][$i]['LogoutURL']     = 'token-logout.php';
```

You can now edit the file token.php that you just uploaded to your needs : 

1. `$encryption_key` (line 14) and `$encryption_iv` (line 16) : These variables must have the same values set in the Pterodactyl side.
2. `$cookie_name`                                   (line 18) : The name of the cookie to get data from, must be the same as in Pterodactyl side.
3. `$host`                                          (line 20) : The domain of the cookie, like the cookie name, must be the same as in Pterodactyl side.

⚠️ Please note that the database host ID configured in Pterodactyl must have the same ID as for the host in the phpMyAdmin configuration. More information [here](https://github.com/AktiCube/themes-and-addons-documentation/wiki/Q&A-(Automatic-phpMyAdmin)#q-why-do-the-database-host-ids-of-pterodactyl-have-to-be-in-line-with-those-defined-in-the-phpmyadmin-configuration).

The addon is now fully configured. You can use it perfectly.