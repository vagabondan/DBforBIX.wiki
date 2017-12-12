# Described below is the logic of DBforBix.

1. Being started DBforBix finds file **config.properties** (_local config_) in _$BASEDIR/conf_ directory and reads it. 
2. DBforBix connects as Zabbix Proxy to Zabbix Servers described in _local config_. It uses Zabbix Proxy names defined there. Let's suppose you've defined **DBforBIX.Proxy.1** as its proxy name. You also should define exactly this name in appropriate Zabbix Web Interface as new Zabbix Proxy name and attach several hosts to it. _Hosts monitored through DBforBix represent Database Management Systems Instances (or Database instances or just Databases)_. The use of separate host for separate DB instance is a really good start to go.
3. DBforBix requests full info about all hosts configured to be monitored through it (attached to appropriate Zabbix Proxy name, **DBforBIX.Proxy.1** in our example).
4. Having received its configuration, DBforBix finds through enabled hosts items with keys ending with `.*DB4bix.config` (dot and star represent any symbols). You can specify any other config suffix in  DBforBix _local config_ as you wish (use syntax ).  This key have to have 2 parameters:<br> 
`.*DB4bix.config[<someid>,{$DSN}]`
<br>where <br>
`<someid>` - some your identifier (whatever you want), <br>
`{$DSN}` - macro (or direct DB name), which should be defined in host macros and it value should be present in local configuration file in DBList (ZabbixServer.Zabbix1.DBList=**MYSQLDB1,ORADB1**).<br>

Items with keys `.*DB4bix.config` should be of type **Database monitor** and should contain DBforBix-like XML configuration in SQL query field, e.g.:<br>
Below is an example of usual Zabbix item which should have key mysql.version.DB4bix.config and type dbmonitor. Since it has DB4bix.config suffix, it is the DBforBix config item at the same time.
<br>
`  <parms type="mysql" prefix="mysql.">`<br>
` 	<server>`<br>
` 		<query time="600" item="version.DB4bix.config">SHOW VARIABLES LIKE "version"</query>`<br>
` 	</server>`<br>
`     </parms>`
<br>or
<br>
Below is an example of Zabbix discovery item that should have item key oracle.discovery.DB4bix.config[instanceid,{$DSN}]. Since it has DB4bix.config suffix, it is the DBforBix config item at the same time.
<br>
`<parms type="oracle" prefix="oracle.">`<br>
`  <server>`<br>
`    <discovery time="120" item="discovery.DB4bix.config[instanceid,{$DSN}]" names="INST_ID">select inst_id from gv$instance</discovery>`<br>
`    <query time="60" item="stats[%1,%2]">SELECT inst_id, REPLACE(name,' ','_'), value FROM gv$sysstat WHERE name IN ('user I/O wait time','physical read total bytes','physical write total bytes','lob reads','lob writes','db block changes','db block gets','consistent gets','physical reads')</query>`<br>
`  </server>`<br>
`</parms>`<br>
See imported Zabbix templates for details. 

You can place in SQL field of DBforBix config item full XML config with root element - parms.
You can make it so complex as you wish. DBforBix creates separate thread to serve every single config item to avoid mutual influence of different config items.
But do not forget to create items - receivers of data. For config item above you should create item prototypes with keys:
oracle.stats[{#INST_ID},user_I/O_wait_time]
oracle.stats[{#INST_ID},physical_read_total_bytes]
...
oracle.stats[{#INST_ID},physical_write_requests_optimized]

For more information, please see Zabbix templates for DBforBix.