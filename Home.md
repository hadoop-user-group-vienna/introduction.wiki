# Hadoop - Getting Started

## The Hadoop Ecosystem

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

Data Routing and transformations

### Oozie

Hard to use, weird to write

Job Scheduler with XML syntax, triggers services like PIG, Hive, etc. at a certain time

### Falcon

Abstraction on Oozie, because XML is ugly; it has a nice user interface (Falcon UI) and a command line tool

### Sqoop

Query relational database and put into HDFS

### Atlas

Data governance, where does the data come from, how does it transform, etc.

### Knox

REST API Gateway for applications in the Hadoop ecosystem

### Solr

distributed indexing, replication and search engine

### Zookeeper

Quorum based meta data management system

* tracks the availability of name nodes and checks which is the active one
* integrates with Kafka, to manage the topics (channels) of the queue per node
* integrates with HBase, Solr, etc.

## Hadoop Distributions

### Hortonworks Data Platform

### Cloudera

### MapR
