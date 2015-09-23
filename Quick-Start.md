The engine cannot be run without setting up the config and registering the database you wish to work with. See [Configuration Options](https://github.com/charlesjohannisen/php-database-engine/wiki/Configuration-Options).<br><br>
$config = array();
$config['type'] = DATABASE::MYSQL;
$config['host'] = "localhost";
$config['db'] = "theworldwarriormc"; #database name
$config['user'] = "root";
$config['password'] = "dbpassword";
$config['casesensitive'] = true; #optional - default true
$config['usePDO'] = true; #optional - default true, for Oracle use false PDO::OCI is unstable
$config['tmp'] = "/tmp"; #optional - default "/tmp" directory must be writable and accessible by php/apache
<br><br>
DATABASE::register_database( "MYSQLDB",  $config );
<br><br>
Now the database functions can be accessed using the class "MYSQLDB"
<br><br> 
