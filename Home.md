# Hadoop - Getting Started

## The Hadoop Ecosystem

Overview of Big Data Projects
![Big Data Landscape 2016](http://mattturck.com/wp-content/uploads/2016/03/Big-Data-Landscape-2016-v18-FINAL.png)

### Hadoop

* HDFS (we can store all our files in the distributed filesystem)
* YARN
* MapReduce (no one wants to write this)

### Hive

Make SQL queries on top of HDFS

### PIG

Extract, Transform and Load data with this simple scripting language

### HBase

Distributed NoSQL database

Fast in writing data and querying
Stores data in H-files on HDFS

### Kafka

Distributed messaging queue: push serialized data in the queue (for some time), other services can consume it

### Spark

In memory analytics engine

### Storm

Real-time event-processing

Events are triggered, when data arrives in Kafka, does computations, stores it to HDFS

### NiFi

Data Routing and transformations. Reads from a variety of distributed data nodes; a client process runs in the background of the host with a file watcher and sends the update to a connector. Many connectors are supported. NiFi can also pull data from remote hosts. 

### Oozie

Hard to use, weird to write. Job Scheduler and Coordinator with XML syntax; triggers services like PIG, Hive, etc. at a certain time or on a certain event. Better use an abstraction on top, such as Falcon or Hue.

### Falcon

Abstraction on Oozie, because XML is ugly; it has a nice user interface (Falcon UI) and a command line tool

### Sqoop

Ingest batch data from a relational databases into HDFS.

### Atlas

Data governance, where does the data come from, how does it transform, etc.

### Knox

REST API Gateway for applications in the Hadoop ecosystem

### Solr

distributed indexing, replication and search engine

### ElasticSearch


### Zookeeper

Quorum based meta data management system

* tracks the availability of name nodes and checks which is the active one
* integrates with Kafka, to manage the topics (channels) of the queue per node
* integrates with HBase, Solr, etc.

### Flume

Stream log files from a data source into HBase and other services.

### Cassandra

Column-based Key Value Store, find the data with a row key and attach as many columns as you want. In general, HBase is used for consistency, while Cassandra is used for availability; but both are very similar in performance.

## Hadoop Distributions

### Hortonworks Data Platform

### Cloudera

### MapR
