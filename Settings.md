There are several settings you can adjust to fit your project:

**RPC Connection Settings**
* "rpc_ip"           The IP address to be used to connect to the wallet
* "rpc_port"	   The port to be used to connect to the wallet
* "rpc_user"         The username to be used to connect to the wallet
* "rpc_password"     The password to be used to connect to the wallet
* "rpc_protocol"	   Can either be "HTTPS" or "HTTP"

**Database Settings**
* "db_server"        The Database IP-address
* "db_username"	   The username to be used to connect to the database
* "db_password"      The password to be used to connect to the database
* "db_port"          The port used to connect to the MySQL Database
* "db_database"      The name of the database to be selected
* "db_userTable"     The name of the table containing the user informatiob
* "db_userIdColumn"  The name of the column in the userTable containing the user ID

**General Settings**
* "minconf"          The minimun number of confirmations by the network required to count a deposit as valid. Default is 3. If you're handling transactions with high value or you consider yourself a "high-profile" website you might want to consider increasing this numer to anywhere between 6 and 10+ confirmations. NOTE: increasing this number means increasing the time it takes for a deposit to show up to a user (1 confirmation = 1 min approx.)