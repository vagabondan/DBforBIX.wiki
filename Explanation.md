# Described below is the logic of DBforBix.

1. Being started DBforBix finds file **config.properties** ([_local config_](https://github.com/vagabondan/DBforBIX/blob/master/dist/conf/config.properties)) in _$BASEDIR/conf_ directory and reads it. Example of configuration file you'll find [here](https://github.com/vagabondan/DBforBIX/blob/master/dist/conf/config.properties). File [**config.properties**](https://github.com/vagabondan/DBforBIX/blob/master/dist/conf/config.properties) only describes for DBforBix how to get connected to Zabbix Servers and appropriate Databases that are to be monitored. Yes, **it contains credentials (login/passwords for DB monitoring users/schemas)** and hence should be kept in safe. It has no any SQL statements which are fully moved to Zabbix Web interface and should be configured through Zabbix Web interface only.
2. DBforBix connects as Zabbix Proxy to Zabbix Servers described in [_local config_](https://github.com/vagabondan/DBforBIX/blob/master/dist/conf/config.properties). It uses Zabbix Proxy names defined there. Let's suppose you've defined **DBforBIX.Proxy.1** as its proxy name. You also should define exactly this name in appropriate Zabbix Web Interface as new Zabbix Proxy name and attach several hosts to it. _Hosts monitored through DBforBix represent Database Management Systems Instances (or Database instances or just Databases)_. The use of separate host for separate DB instance is a really good start to go.
3. DBforBix requests full info about all hosts configured to be monitored through it (attached to appropriate Zabbix Proxy name, **DBforBIX.Proxy.1** in our example).
4. Having received its configuration, DBforBix should identify where its SQL requests configuration is. To do so, DBforBix finds items with special suffix in keys. <br>
4.1. This suffix should be defined in **config.properties**. Use the following syntax<br>
`ZabbixServer.Zabbix1.ConfigSuffix=DBforBIX.config`,<br>
where<br>
`ZabbixServer` - fixed keyword,<br>
`Zabbix1` - internal name of separate Zabbix Server (you can use your own name),<br>
`ConfigSuffix` - fixed keyword/parameter,<br>
`DBforBIX.config` - item keys suffix that DBforBix will be looking for (you can define your own suffix per each Zabbix Server instance, _but I recommend you to choose and use everywhere some standard one_). **Case sensitive!**<br>
4.2. So, DBforBix looks through enabled hosts items with keys ending with `.*DBforBIX.config` (dot and star represent any symbols). Such keys should have 2 parameters:<br> 
`.*DBforBIX.config[<someid>,{$DSN}]`<br>
where <br>
`<someid>` - some identifier (whatever you want), <br>
`{$DSN}` - host macro (or direct DB name), which should be defined in host macros of Zabbix Web Interface. Its value should be present in [_local config_](https://github.com/vagabondan/DBforBIX/blob/master/dist/conf/config.properties) at DBList parameter (ZabbixServer.Zabbix1.DBList=**MYSQLDB1,ORADB1**).<br>
4.3. Items with keys `.*DBforBIX.config` should be of type **Database monitor** and should contain _DBforBix_2.X-like_ **XML configuration in SQL query field**, e.g.:<br>


## Few examples
### Dummy example
Below is "dummy" example of SQL query field of usual Zabbix item which is also DBforBix configuration item for only single query and therefore have key _version.**DBforBIX.config**[_some stuff_,**MYSQLDB1**]_ with 2 parameters and has type of _dbmonitor_. SQL field should contain something like this:<br>

`    <parms type="mysql" prefix="">`
`    <server>`<br><br>
`        <query time="600" item="version.DBforBIX.config">SHOW VARIABLES LIKE "version"</query>`<br><br>
`    </server>`
`    </parms>`<br>

This is dummy because uses one query for only single item which is very inefficient. In practice you will use more complex DBforBIX configuration items. Some examples are shown below:
<br>

### Real example
Below is a real example of _Zabbix discovery item_ which is the _DBforBix config item_ at the same time. 
Item key: _discovery.DBforBIX.config[instanceid,{$DSN}]_
<br>
`<parms type="oracle" prefix="">`
`  <server>`<br><br>
`    <discovery time="120" item="discovery.DBforBIX.config[instanceid,{$DSN}]" names="INST_ID">
select inst_id from gv$instance
</discovery>`<br><br>
`    <query time="60" item="stats[%1,%2]">
SELECT inst_id, REPLACE(name,' ','_'), value FROM gv$sysstat WHERE name IN ('user I/O wait time','physical read total bytes','physical write total bytes','lob reads','lob writes','db block changes','db block gets','consistent gets','physical reads')
</query>`<br><br>
`    <multiquery time="60" items="zabbixsessionioread[%1]|zabbixsessioniowrite[%1]" nodata="none" type="column">
	select ash.inst_id, sum((DELTA_READ_IO_BYTES/(DELTA_TIME/1000000))/60), sum((DELTA_WRITE_IO_BYTES/(DELTA_TIME/1000000))/60)
	from GV$ACTIVE_SESSION_HISTORY ash 
	JOIN dba_users u on username=upper('{$DB_USER}') 
	where sample_time &gt; sysdate - 1/24/60 and u.user_id=ash.USER_ID group by ash.inst_id
	</multiquery>`<br><br>
`  </server>`
`</parms>`<br>
Let's consider this configuration in details:<br>
we see 3 configuration elements here: _discovery, query, multiquery_<br>

## Discovery
`    <discovery time="120" item="discovery.DBforBIX.config[instanceid,{$DSN}]" names="INST_ID">select inst_id from gv$instance</discovery>`<br>
_discovery_ configuration element returning data for Zabbix discovery item, contains 3 attributes:<br> 
* _time="120"_ - defines checking (discovery) period in seconds,
* _item="discovery.DBforBIX.config[instanceid,{$DSN}]"_ - Zabbix item key within current Zabbix host where the result of SQL statement should be returned, where _{$DSN}_ - stands for _Data Source Name_ is the ordinary Zabbix [host macro](https://www.zabbix.com/documentation/3.0/manual/config/macros/usermacros), which value (for example **ORADB1**) should be defined in [_local config_](https://github.com/vagabondan/DBforBIX/blob/master/dist/conf/config.properties)
* _names="INST_ID"_ - defines list of LLD macros names separated by vertical dash "|" returning by select. Select should return excatly the same number of columns, which is present in list of _names_ attribute. Each returning row should be unique otherwise Zabbix Server will notify you about multiple identical macros values.

## Query
`    <query time="60" item="stats[%1,%2]">
SELECT inst_id, REPLACE(name,' ','_'), value FROM gv$sysstat WHERE name IN ('user I/O wait time','physical read total bytes','physical write total bytes','lob reads','lob writes','db block changes','db block gets','consistent gets','physical reads')
</query>`<br><br>
Query is element returning only one column interpreted as value. One column but no limit on number of rows. You should fully understand its simple syntax before make a step to more complicated multiquery. Let's look at it closer:
* _time="60"_ - attribute which we are familiar with from above discovery consideration - check period in seconds,
* _item="stats[**%1,%2**]"_ - this is the DBforBix representaion of item keys template. Item keys instantiated from this template by DBforBix will be returned to Zabbix Server in single bulk request in the form of JSON. It rather differs in syntax from Zabbix's item prototypes, but nevertheless should ideally fully coincide with set of item keys created in Zabbix. <br>
### %X - syntax
So, what does **%1, %2** syntax mean? They simply represent column numbers in appropriate select. Have a look:<br>
`    SELECT inst_id, REPLACE(name,' ','_'), value FROM...` <br>
returns 3 columns, but query returns only one column. Which one? **THE LAST**. What does DBforBix do with other 2 columns? <br>

Well, 
* the value from the 1-st column (%1) goes to the first parameter of the resulting item key (stats[%1,...)
* the value from the 2-nd column (%2) goes to the second parameter of the resulting item key (stats[...,%2])<br>

For example, suppose select above returned 2 rows:<br>
* 4, physical_reads, 10241024
* 3, consistent_gets, 258<br>

Given its template (stats[%1,%2]) DBforBix generates from one select two items with the following keys and values:
* stats[4,physical_reads] = 10241024
* stats[3,consistent_gets] = 258<br>

and returns those pairs (key:value) in JSON representation to Zabbix Server, which should already have items existing on current host with keys _stats[4,physical_reads]_ and _stats[3,consistent_gets]_. In case these item keys doesn't exist, appropriate values will be dropped by Zabbix Server.<br>

### How may appropriate items appear in Zabbix Server?
Two options:<br>
1. Manually, by hands<br>
2. Using Zabbix discovery mechanism. We'll consider it in details a bit later because **Real example** uses LLD for items auto creation<br>

## Multiquery
If you read **Query** section carefully this one should be simple for you.<br>
First of all, multiquery can be one of two types (use **type** attribute):
* list
* column<br>

Type _list_ is rather dummy and not very useful in practice (maybe I'll decsribe it later). It just allows you to filter by keys several rows from two column select where first column is kyes column and and the second one contains values.<br>

Multiquery of type **column** is opposite - is very useful and powerful instrument. _Query_ is just the _particular case_ of **multiquery of type column**.
Have a look:<br>
`    <multiquery time="60" items="zabbixsessionioread[%1]|zabbixsessioniowrite[%1]" nodata="none" type="column">
	select ash.inst_id, sum((DELTA_READ_IO_BYTES/(DELTA_TIME/1000000))/60), sum((DELTA_WRITE_IO_BYTES/(DELTA_TIME/1000000))/60)
	from GV$ACTIVE_SESSION_HISTORY ash 
	JOIN dba_users u on username=upper('{$DB_USER}') 
	where sample_time &gt; sysdate - 1/24/60 and u.user_id=ash.USER_ID group by ash.inst_id
	</multiquery>`<br><br>

There are only one major difference in syntax from _query_:
* _items="zabbixsessionioread[%1]|zabbixsessioniowrite[%1]"_ - you can list several columns in attribute _items_ separated by vertical dash "|" which means that you can return as many columns as you wish per single select, i.e. download to Zabbix whole tables per one single select! It's rather cool, isn't it?<br>

### How it works?
We select several columns (ellipsis are used for brevity) - 3 columns here:<br>
`select ash.inst_id, sum(...), sum(...)	from`<br>
* 1-st column is used for construct right item keys (...[%1]) by analogy with _query_
* last item key in _items_ list _zabbixsessioniowrite[%1]_ corresponds to last return column
* previuous item key - previous column and so forth <br>

If select returns more columns than DBforBix template consumes then redundant columns will be ignored. Of course you can return as many "utility/item-construction" columns as you want and reference them appropriately: %2, %3 and so on.

### Example
Let's assume the select in view has returned 2 rows with following values:
*
*

Then ...


See [Zabbix templates](https://github.com/vagabondan/DBforBIX/blob/master/zbx_templates/) for more examples. You should import it to your Zabbix Server Web interface first.


You can place in SQL field of DBforBix config item full XML config with root element - parms.
You can make it so complex as you wish. DBforBix creates separate thread to serve every single config item to avoid mutual influence of different config items.
But do not forget to create items - receivers of data. For config item above you should create item prototypes with keys:
oracle.stats[{#INST_ID},user_I/O_wait_time]
oracle.stats[{#INST_ID},physical_read_total_bytes]
...
oracle.stats[{#INST_ID},physical_write_requests_optimized]

For more information, please see Zabbix templates for DBforBix.