1. Reference : https://hortonworks.com/hadoop-tutorial/introduction-apache-hbase-concepts-apache-phoenix-new-backup-restore-utility-hbase/

2. HBASE : HBase is a distributed column-oriented database built on top of the Hadoop file system. It is an open-source project and is horizontally scalable. HBase is a data model that is similar to Google’s big table designed to provide quick random access to huge amounts of unstructured data. It leverages the fault tolerance provided by the Hadoop File System (HDFS). The components of HBase data model consist of tables, rows, column families, columns, cells and versions. Tables are like logical collection of rows stored in separate partitions. A row is one instance of data in a table and is identified by a rowkey. Data in a row are grouped together as Column Families. 

3. HBase shell commands
$>ambari-admin-password-reset
password for 'admin' is 'admin'

4. HBase is Hadoop database for structured or semi-structured data. To use HBase, of course, you need use Hadoop. And you need execute the hbase shell like following.  
$ hbase shell

5. Creating table in HBase
Once you execute Hbase shell. create table. 
hbase(main):001:0> create 'users', 'info'

6. Establish connection to the table in HBase
HTableInterface usersTable = new HTable("users");
 