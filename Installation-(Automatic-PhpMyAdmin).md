## Checking content
In the .zip file downloaded after the purchase, and once unzipped, you will find three folders:
- phpmyadmin : The files contained in this folder will allow the connection to PhpMyAdmin
- phpmyadmin-api : This folder contains the different files allowing the API to work
- pterodactyl : It contains all the modifications brought to Pterodactyl

If you are missing folders, download the addon again.

## Installation of dependencies
Let's start by installing the API. As the API is made in Python, we will need Python and PIP, the Python utility that allows dependencies management :

### Ubuntu 18.04 or 20.04 : 
##### Update the repository cache : `sudo apt update`
- - Install software-properties-common to have access to add-apt-repository command : `sudo apt install software-properties-common`
- - Add python3.8 repository : `sudo add-apt-repository ppa:deadsnakes/ppa`
- - Update the repository cache again : `sudo apt update`
- - Finally install python3.8 : `sudo apt install python3.8`

- Debian : 