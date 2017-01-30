# Welcome to DB4bix wiki!
DB4bix is the DB monitoring tool for Zabbix. It works like an active **Zabbix Proxy** by getting configuration from Zabbix Server and sending the results back.<br>
It was initially based on [DBforBix by SmartMarmot](http://www.smartmarmot.com/product/dbforbix/) and forked from version [2.1-beta from sourceforge](https://sourceforge.net/projects/dbforbix/files/?source=navbar). But I've decided to move it on separate project since many changes were made on sources and the main idea is the closest integration with Zabbix Web interface. I very appreciate previous author contribution and tend to keep his Author tags unchanged where it's possible.<br>
## Key features/aims of DB4bix
1. Closest integration with Zabbix Web interface. You can control DB monitoring with DB4bix just like it were ordinary Zabbix Proxy.
2. As a consequence of p.1, DB4bix updates its configuration and behaviour on the fly.
3. DB4bix supports Low Level Discovery.
4. DB4bix supports multirow and multicolumn selects from databases. This feature greatly improves effeciency of DB monitoring.
5. DB4bix understands and resolves Host/Templates macros (i.e. {$DSN}, {$ANY_OTHER_STUFF}, etc.)
6. DB4bix checks hosts statuses and stop monitoring for disabled hosts and start for enabled.
7. DB4bix process nodata events by returning default configurable values.
8. DB4bix is able to monitor as many different DB types as JDBC technology can, but tested only on MySQL and Oracle DBs for now.
9. One instance of DB4bix can handle several different Zabbix Servers with different hosts/items configurations at a time, i.e. it can be a Zabbix Proxy for multiple Zabbix Servers.

## Known drawbacks
1. Not all useful fields in Zabbix items Web Interface are used, e.g. "Update interval". 
2. Main configuration is situated in "SQL query field" of "Database monitor" item type in XML format which is not very convenient for humans.
3. Symbols ">" and "<" in SQL queries should be converted to HTML equivalents `&gt;` and `&lt;`.

## Configuration milestones
1. Create new Proxy in Zabbix Web interface for DB4bix, e.g. name it DB4bix.
2. Choose server and location on filesystem where DB4bix are to be placed. It will be BASE DIRECTORY for DB4bix, where main dbforbix_run.jar has to be placed. 
3. Unpack db4bix-1.3-alpha.zip there to create files and subdirectories, or manually create in BASE DIRECTORY (for reference convenience let's name it in Unix shell variables way as $BASEDIR):
4. Subdirectory **conf** where main local DB4bix configuration file have to be placed config.properties (take it from db4bix-1.3-alpha.zip). Local configuration file is used basically for hiding the user/passwords of DB accounts from Zabbix Web interface and defining of Zabbix Servers instances.
5. Subdirectory **items** where param.dtd file have to be placed (take it from db4bix-1.3-alpha.zip). It is used for XML parse got from Zabbix Server configuration (kept from DBforBix project).
6. Log4j configuration: log4j.properties (take it from db4bix-1.3-alpha.zip)
7. Edit configuration files $BASEDIR/log4j.properties and $BASEDIR/conf/config.properties:
8. $BASEDIR/log4j.properties controls [log4j logger subsystem](https://logging.apache.org/log4j/1.2/manual.html)
9. In $BASEDIR/conf/config.properties you have to define: 
10. Zabbix server host (ZabbixServer.Zabbix1.Address). Zabbix1 here is formal name of Zabbix Server instance. You may choose any other identifier you want, but keep it the same through the Zabbix Server options definition. Also you can create several Zabbix Servers (e.g. Zabbix2, Zabbix3, etc.) definitions. DB4bix will try to handle (became their Zabbix Proxy) them all.
11. Zabbix Server trapper port (ZabbixServer.Zabbix1.Port, 10051 by default)
12. Zabbix Proxy name, in accordance with p.1 - DB4bix (ZabbixServer.Zabbix1.ProxyName). It should be the same as you created in Zabbix Web Interface.
13. List of predefined DB names, which you will describe later in this file and declare in Zabbix Web Interface as value of host/template macro {$DSN} (ZabbixServer.Zabbix1.DBList=MYSQLDB1,ORADB1). Here we name DBs MYSQLDB1 and ORADB1 for example. You can choose any other name you want. You may create any longer list of databases.
14. Define each database that you have included in DB list above: see examples for MySQL, Oracle DBs in db4bix-1.3-alpha.zip
15. Import templates for MySQL and Oracle DB types to your Zabbix Server through Zabbix Web interface (take templates from db4bix-1.3-alpha.zip)
16. Create hosts in Zabbix Web interface each representing DBs that you want to monitor and apply templates imported in previous paragraph in accordance with their database types (MySQL, or Oracle). Templates you can take from db4bix-1.3-alpha.zip. You can name hosts whenever you want. They are not important for identifying DBs. Important is to define that theese **hosts have to be monitored via Zabbix Proxy DB4bix**.
17. Define macro {$DSN} in each created host. The macro value should be one from the DBList (ZabbixServer.Zabbix1.DBList=MYSQLDB1,ORADB1) defined earlier in local configuration file for this Zabbix instance.
18. That's all. Run DB4bix from $BASEDIR with the following command:

      java -jar db4bix_run.jar -b \`pwd\` -a start

## Some explanation
After start DB4bix finds file config.properties in $BASEDIR/conf directory and read it. Then it connects to defined Zabbix Server as Zabbix Proxy and find enabled hosts with item keys ending with `.*DB4bix.config` (dot and star here represent any symbols). This key have to have 2 parameters:<br> 
`.*DB4bix.config[<someid>,{$DSN}]`
<br>where <br>
`<someid>` - some your identifier (whatever you want), <br>
`{$DSN}` - macro (or direct DB name), which should be defined in host macros and it value should be present in local configuration file in DBList (ZabbixServer.Zabbix1.DBList=**MYSQLDB1,ORADB1**).<br>
Items with keys `.*DBforbix.config` should be of type **Database monitor** and should contain DBforBix-like XML configuration in SQL query field, e.g.:<br>
`  <parms type="mysql" prefix="mysql.">`<br>
` 	<server>`<br>
` 		<query time="600" item="version">SHOW VARIABLES LIKE "version"</query>`<br>
` 	</server>`<br>
`     </parms>`
<br>or<br>
`<parms type="oracle" prefix="oracle.">`<br>
`  <server>`<br>
`    <discovery time="120" item="discovery.DB4bix.config[instanceid,{$DSN}]" names="INST_ID">select inst_id from gv$instance</discovery>`<br>
`    <query time="60" item="stats[%1,%2]">SELECT inst_id, REPLACE(name,' ','_'), value FROM gv$sysstat WHERE name IN ('user I/O wait time','physical read total bytes','physical write total bytes','lob reads','lob writes','db block changes','db block gets','consistent gets','physical reads')</query>`<br>
`  </server>`<br>
`</parms>`<br>
See imported Zabbix templates for details. 