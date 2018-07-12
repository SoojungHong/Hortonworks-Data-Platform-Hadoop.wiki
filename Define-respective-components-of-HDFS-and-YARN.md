### Main components in HDFS 

he two main components of HDFS are-

* NameNode – This is the master node for processing metadata information for data blocks within the HDFS
* DataNode/Slave node – This is the node which acts as slave node to store the data, for processing and use by the NameNode

In addition to serving the client requests, the NameNode executes either of two following roles –

* CheckpointNode – It runs on a different host from the NameNode
* BackupNode- It is a read-only NameNode which contains file system metadata information excluding the block locations


### Main components in YARN

The two main components of YARN are–

* ResourceManager– This component receives processing requests and accordingly allocates to respective NodeManagers depending on processing needs.
* NodeManager– It executes tasks on each single Data Node


![](https://www.whizlabs.com/blog/wp-content/uploads/sites/2/2017/11/Hadoop-core-components.jpg)