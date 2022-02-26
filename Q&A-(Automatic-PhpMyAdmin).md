### Q: Why do the database host IDs of Pterodactyl have to be in line with those defined in the PHPMyAdmin configuration?
The Pterodactyl database host ID is the number at the very beginning of the host information line (highlighted in red):

![Database Hosts](https://raw.githubusercontent.com/AktiCube/themes-and-addons-documentation/main/images/automatic-phpmyadmin/databasehosts.png)

Let's say the host IDs are 5, 6 and 7 like this:

![Database Hosts Example](https://raw.githubusercontent.com/AktiCube/themes-and-addons-documentation/main/images/automatic-phpmyadmin/databasehostsexample.png)

The PHPMyAdmin configuration of the database hosts will therefore look like this:
```PHP
/**
 * Servers configuration
 */
$i = 4; // We start at 4 to make sure that the next host ID is 5

// You can then configure your hosts normally

/**
 * Fift server
 */
$i++;
$cfg['Servers'][$i]['verbose'] = 'example-1'; 
$cfg['Servers'][$i]['host'] = 'localhost';
$cfg['Servers'][$i]['auth_type']     = 'signon';
$cfg['Servers'][$i]['SignonSession'] = 'TokenSession';
$cfg['Servers'][$i]['SignonURL']     = 'token.php';
$cfg['Servers'][$i]['LogoutURL']     = 'token-logout.php';

/*
* Sixth server
*/
$i++;
$cfg['Servers'][$i]['verbose'] = 'example-2';
$cfg['Servers'][$i]['host'] = 'localhost2';
$cfg['Servers'][$i]['auth_type']     = 'signon';
$cfg['Servers'][$i]['SignonSession'] = 'TokenSession';
$cfg['Servers'][$i]['SignonURL']     = 'token.php';
$cfg['Servers'][$i]['LogoutURL']     = 'token-logout.php';


/*
* Seventh server
*/
$i++;
$cfg['Servers'][$i]['verbose'] = 'example-3'; 
$cfg['Servers'][$i]['host'] = 'localhost3';
$cfg['Servers'][$i]['auth_type']     = 'signon';
$cfg['Servers'][$i]['SignonSession'] = 'TokenSession';
$cfg['Servers'][$i]['SignonURL']     = 'token.php';
$cfg['Servers'][$i]['LogoutURL']     = 'token-logout.php';
```

If you got any idea of a good question to add here, don't hesitate to tell use on our [Discord](https://discord.gg/we3WzvFM5C)