### Q: Why do the database host IDs of Pterodactyl have to be in line with those defined in the phpMyAdmin configuration?
The Pterodactyl database host ID is the number at the very beginning of the host information line (highlighted in red):

![Database Hosts](https://raw.githubusercontent.com/AktiCube/themes-and-addons-documentation/main/images/automatic-phpmyadmin/databasehosts.png)

Let's say the host IDs are 5, 6 and 7 like this:

![Database Hosts Example](https://raw.githubusercontent.com/AktiCube/themes-and-addons-documentation/main/images/automatic-phpmyadmin/databasehostsexample.png)

The phpMyAdmin configuration of the database hosts will therefore look like this:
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

### Q: How can I connect with the basic interface of phpMyAdmin ?
With the use of `signon` for the authentication mode, it is impossible to put in addition the `cookie` mode which is the one which allows the usual connection. To solve this problem, you have to make a new connection host but not specify the authentication mode. 

Example : 
```PHP
$i = 0;

/**
 * First server used for connection with Pterodactyl
 */
$i++;
$cfg['Servers'][$i]['verbose'] = 'example-1'; 
$cfg['Servers'][$i]['host'] = 'localhost';
$cfg['Servers'][$i]['auth_type']     = 'signon';
$cfg['Servers'][$i]['SignonSession'] = 'TokenSession';
$cfg['Servers'][$i]['SignonURL']     = 'token.php';
$cfg['Servers'][$i]['LogoutURL']     = 'token-logout.php';

/**
 * Second server to use for normal connection
 */
$i++;
$cfg['Servers'][$i]['verbose'] = 'example-2'; 
$cfg['Servers'][$i]['host'] = 'localhost2';
```
Now you can connect normally to your Database Host by adding `?server=X` at the end of your url.

For our example, the url will look like this : `https://database.example.xyz?server=2`

### Q: Why should I put a . at the beginning of my domain name when my Pterodactyl and phpMyAdmin installation are on a different subdomain?
Let's say your Pterodactyl installation is on the subdomain `panel.example.xyz`, and your phpMyAdmin installation is on the subdomain `database.example.xyz`. 

So you will need to put in the `DatabaseRow.tsx` file of your Pterodactyl installation on line 44 like this:
```JS
const domain = '.example.xyz';
```

And in the `token.php` file of your phpMyAdmin installation at line 20 like this :
```PHP
$host = '.example.xyz';
```

Like this, the addon will be able to work on your two installations on two different subdomains.