`$config = array();`<br>
The configuration must be an array.<br>
***
`$config['type'] = DATABASE::MYSQL;`<br>
**type** is mandatory. currently either MYSQL, ORACLE or SQLITE.<br>
***
`$config['host'] = "localhost";`<br>
**host** is mandatory. Empty string for Oracle and SQLite.<br>
***
`$config['db'] = "theworldwarriormc"; #database name`<br>
**db** is mandatory. <br>
***
`$config['user'] = "root";`<br>
**user** is mandatory. Empty string for SQLite.<br>
***
`$config['password'] = "dbpassword";`<br>
**password** is mandatory. Empty string for SQLite.<br>
***
`$config['casesensitive'] = true;`<br>
**casesensitive** is optional, default true. This option refers to the table names. If false table names will not be quoted, unless it conflicts with reserved names like password or from.<br>
***
`$config['usePDO'] = true;`<br>
**usePDO** is optional, default true, for Oracle use false PDO::OCI is unstable.<br>
***
`$config['tmp'] = "/tmp";`<br>
**tmp** is optional - default "/tmp" directory must be writable and accessible by php/apache<br>
***
`$config['prefix'] = "TBL_";`<br>
**prefix** is optional - default null. the prefix used for all tables.<br>
***
`$config['errorlogcallback'] = null ;`<br>
**errorlogcallback** is optional, default null. If you would like a custom database error handler, eg. "Myclass::function" or "myfunction", Only 1 arg is sent to the callback, the registered class name. Errors can be accessed through REGISTERED_NAME::$error.<br>
The callback does not have a return value.<br>
***
`$config['tablenamecallback'] = null;`<br>
**tablenamecallback** is optional, default null. If for some reason you need to alter the table name before final construction of the sql string. For instance, if the names you are using in the code is different to that in the database, eg in code it's "MCT" and in the database it's "MyCoolTable".<br>
This callback will be called in the following places:<br>
`$users = ORADB::sql("MCT");`<br>
`$sql = "select * from ".ORODB::tf("MCT");`<br>
In both instances "MCT" could be rewritten as "MyCoolTable" via the callback. <br>
The callback must return a string.<br>
***
`$config['use_descriptor'] = false;`<br>
**use_descriptor** is optional, default false. This is for Oracle only. I have encountered problems using the oci_new_descriptor function for large data values. It might just be the php version I was using.<br>
***
`$config['tablecolumns'] = array() ;`<br>
**tablecolumns** is optional, default array(). If not set DB Engine will retrieve the columns from the database per page load. You can put the retrieved columns into a session variable to avoid this.
`$config['tablecolumns'] = isset( $_SESSION["columns"] ) ? $_SESSION["columns"] : array() ;`<br>
`DATABASE::register_database( "MYSQLDB",  $config );`<br>
`$users = MYSQLDB::sql("users");`<br>
`$_SESSION["columns"]["users"] = isset($_SESSION["columns"]["users"]) ? $_SESSION["columns"]["users"] : $users->__available_columns__ ;`<br>
***
`$config['dateformat'] = "%d-%m-%Y";`<br>
**dateformat** is optional, default "%d-%m-%Y". Sets the date format you want returned when using TO_CHAR (MySQL) or DATE_FORMAT (Oracle).