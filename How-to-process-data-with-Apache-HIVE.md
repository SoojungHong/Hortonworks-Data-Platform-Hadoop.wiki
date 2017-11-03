1. Reference : https://hortonworks.com/tutorial/how-to-process-data-with-apache-hive/

2. We can also use Hive to perform SQL queries on the data stored in HBase tables.
Apache Hive is a component of Hortonworks Data Platform(HDP). Hive provides a SQL-like interface to data stored in HDP. We will use storage handler mechanism to create HBase tables via hive. HBaseStorageHandler allows Hive DDL for managing table definitions in both Hive metastore and HBase catalog simultaneously and consistently.

3. For example, to create HBase table via HIVE, HIVE and HBase should be integrated. 
To set up the integration, there are some jar files which need to be added to value of hive.aux.jars.path property. There are 3 jars in the lib directory of Hive:

zookeeper-*.jar
guava-*.jar
hive-hbase-handler-*.jar
And 6 jars in the lib directory of HBase:

hbase-client-*.jar,
hbase-common-*.jar,
hbase-protocol-*.jar,
hbase-server-*.jar,
hbase-shell-*.jar,
hbase-thrift-*.jar
