### Apache Spark:

1. Open source big data framework. It provides faster and more general purpose data processing engine. It is basically designed for fast computation. It covers a wide range of workloads Such as batch, interactive, iterative and streaming.

2. Easy to program and does not require any abstractions.

3. Spark provides low-latency computing.

4. Programmers can perform streaming, batch processing and machine learning ,all in the same cluster.

5. Has in-built interactive mode.

6. Spark is highly fault-tolerant, no need to restart the application from scratch in case of any failure.

### MapReduce

MapReduce is a framework for processing parallelizable problems across large datasets using a large number of computers (nodes), collectively referred to as a cluster (if all nodes are on the same local network and use similar hardware) or a grid (if the nodes are shared across geographically and administratively distributed systems, and use more heterogenous hardware). Processing can occur on data stored either in a filesystem (unstructured) or in a database (structured). MapReduce can take advantage of the locality of data, processing it near the place it is stored in order to minimize communication overhead.
### "Map" step: 

Each worker node applies the "map()" function to the local data, and writes the output to a temporary storage. A master node ensures that only one copy of redundant input data is processed.

### "Shuffle" step: 

Worker nodes redistribute data based on the output keys (produced by the "map()" function), such that all data belonging to one key is located on the same worker node.

### "Reduce" step: 

Worker nodes now process each group of output data, per key, in parallel.


### Apache spark using scala

At a high level, every Spark application consists of a driver program that runs the user’s main function and executes various parallel operations on a cluster. The main abstraction Spark provides is a resilient distributed dataset (RDD), which is a collection of elements partitioned across the nodes of the cluster that can be operated on in parallel. RDDs are created by starting with a file in the Hadoop file system (or any other Hadoop-supported file system), or an existing Scala collection in the driver program, and transforming it. Users may also ask Spark to persist an RDD in memory, allowing it to be reused efficiently across parallel operations. Finally, RDDs automatically recover from node failures.

https://github.com/Sreelakshmi-N/CS5560SreelakshmiPS-ICE/blob/master/KDM-ICE-2/ICE-2B/PS-2B.pdf