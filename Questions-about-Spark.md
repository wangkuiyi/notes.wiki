## Spark and Hadoop

According to https://www.tutorialspoint.com/apache_spark/apache_spark_introduction.htm:

> The following diagram shows three ways of how Spark can be built with Hadoop components.

![](https://www.tutorialspoint.com/apache_spark/images/spark_built_on_hadoop.jpg)

Which is the one that people usually follow?


## Spark and Programming Languages

According to https://spark.apache.org/docs/latest/cluster-overview.html

> Next, it sends your application code (defined by JAR or Python files passed to SparkContext) to the executors. Finally, SparkContext sends tasks to the executors to run.

How if we want to run C++ programs on the cluster?


## Spark and Kubernetes

On https://spark.apache.org/docs/latest/cluster-overview.html#cluster-manager-types, Kubernetes is listed as one of the cluster managers in addition to Mesos and YARN. Does this mean that the integration of Spark and Kubernetes is officially supported?

## SparkSQL and Storage

![](https://www.tutorialspoint.com/spark_sql/images/spark_sql_architecture.jpg)

It seems that SparkSQL is a Spark library that accesses data sources in JSON files or Hive and provides APIs for Python, Scala, Java, R, and HiveQL?