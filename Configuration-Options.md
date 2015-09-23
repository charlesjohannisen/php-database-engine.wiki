`$config = array();`
The configuration must be an array.

`$config['type'] = DATABASE::MYSQL;`
**type** is mandatory. currently either MYSQL, ORACLE or SQLITE.

`$config['host'] = "localhost";`
**host** is mandatory. Empty string for Oracle and SQLite.

`$config['db'] = "theworldwarriormc"; #database name`
**db** is mandatory. 

`$config['user'] = "root";`
**user** is mandatory. Empty string for SQLite.

`$config['password'] = "dbpassword";`
**password** is mandatory. Empty string for SQLite.

`$config['casesensitive'] = true;`
**casesensitive** is optional, default true. This option refers to the table names. If false table names will not be quoted, unless it conflicts with reserved names like password or from.

`$config['usePDO'] = true;`
**usePDO** is optional, default true, for Oracle use false PDO::OCI is unstable.

`$config['tmp'] = "/tmp";`
**tmp** is optional - default "/tmp" directory must be writable and accessible by php/apache

`$config['prefix'] = "TBL_";`
**prefix** is optional - default null. the prefix used for all tables.

`$config['errorlogcallback'] = null ;`
**errorlogcallback** is optional, default null. If you would like a custom database error handler, eg. "Myclass::function" or "myfunction", Only 1 arg is sent to the callback, the registered class name. Errors can be accessed through REGISTERED_NAME::$error.
The callback does not have a return value.

`$config['tablenamecallback'] = null;`
**tablenamecallback** is optional, default null. If for some reason you need to alter the table name before final construction of the sql string. For instance, if the names you are using in the code is different to that in the database, eg in code it's "MCT" and in the database it's "MyCoolTable".
This callback will be called in the following places:
`$users = ORADB::sql("MCT");`
`$sql = "select * from ".ORODB::tf("MCT");`
In both instances "MCT" could be rewritten as "MyCoolTable" via the callback. 
The callback must return a string.

`$config['use_descriptor'] = false;`
**use_descriptor** is optional, default false. This is for Oracle only. I have encountered problems using the oci_new_descriptor function for large data values. It might just be the php version I was using.

`$config['tablecolumns'] = array() ;`
**tablecolumns** is optional, default array(). If not set DB Engine will retrieve the columns from the database per page load. You can put the retrieved columns into a session variable to avoid this.
`$config['tablecolumns'] = isset( $_SESSION["columns"] ) ? $_SESSION["columns"] : array() ;`
`DATABASE::register_database( "MYSQLDB",  $config );`
`$users = MYSQLDB::sql("users");`
`$_SESSION["columns"]["users"] = isset($_SESSION["columns"]["users"]) ? $_SESSION["columns"]["users"] : $users->__available_columns__ ;`

`$config['dateformat'] = "%d-%m-%Y";`
dateformat is optional, default "%d-%m-%Y". Sets the date format you want returned when using TO_CHAR (MySQL) or DATE_FORMAT (Oracle).