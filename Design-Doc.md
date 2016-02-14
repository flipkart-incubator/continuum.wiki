# Design
Overall design can be divided into 'storage layer' and 'processing layer'.

## Storage Layer
<img src="https://github.com/flipkart-incubator/continuum/blob/master/docs/images/design-layers-storage.jpg" width=600 height=341 />

### Storage Services
There are multiple storage technologies which cater to different access patterns (and data retention requirements). At the very least, this layer will contain stream data store and a batch data store.
Stream data store act as a ''bus'' that help transport data to multiple consumers - including a consumer that stores data into batch data store. This store should also provide an ''index'' (array-like index) to it's elements such that an element can be extracted at the index or one can iterate over any arbitrary index range.
Batch data stores are required for long term storage and meant to process data for a much longer window.

### Ingestion Services
Ingestion services are meant to reliably store data into all storage layers (stream, batch, backup, archive etc) and across DC. Some of the primary responsibilities include 
* Schema repository that manages schema evolution
* Stream data store endpoint where the data for a schema (and a version) needs to be ingested
* Validation services to validate the ingested data; invalid data should be sidelined into a separate location
* Monitoring services to keep a tab on volume and rate of data ingested and sidelined
* Back-pressure policies in case of resource constraints or over-resource utilisation
* Ability to plugin processes for various other use cases (either transform data or collect meta data)

### Checkpoint Services
Hooks into ingestion services and checkpoint data. Any two consecutive checkpoints define a bucket. Different storage tier will have different checkpoints but will strictly maintain a relationship between checkpoints as shown below:
<img src="https://github.com/flipkart-incubator/continuum/blob/master/docs/images/design-checkpoint.jpg" width=1080 height=340 />
* S<sub>i</sub> is the checkpoint for Stream storage
* B<sub>j</sub> is the checkpoint for Batch storage
* B<sub>Si</sub> and B<sub>Bi</sub> are buckets for Stream and Batch Storage respectively

The checkpointing system should enforce following constraints:
* A bucket (defined by 2 consecutive checkpoints) within various tiers are ''mappable'' and that any bucket in one tier can only be associated to only and only one bucket in another tier (many to one mapping)
* The checkpoints are strictly ordered
Checkpointing will also collect metadata and stats for the buckets - such as min(event-time) and max(event-time), num messages etc. This information can be used to build incremental joins with higher correctness.
``<TODO>`` define the concept of watermarking as described in Google's millwheel paper.

### Tiering Services
Connects different storage systems together into tiers according to age of data and space requirements. Note that a single storage system can be used to store data for multiple tiers. Tiering is required to 
* minimise resource utilisation in a resource constrained data store
* port data to a datastore more efficient/suitable for a particular type of processing
* copy data over to backup/archive stores

Tiering should maintain the checkpoint boundaries in different tiers such that the data can be selectively moved between tiers (in case of recovery) efficiently. Note that, a datum can reside in multiple tiers at any given point in time.

Note:
* A process requiring a larger data may be scheduled in a batch system (like Map-Reduce) and hence the data needs to be present in a batch store (HDFS).
* A process may be scheduled in a stream processing layer but the need to re-run data which has been aged and moved to next tier. 
In both cases, tiering service should help make data accessible in compatible store. Or enable Data Access API to provide a uniform interface to access data across data storage tech.

### Data Access API
Provides API to iterate over data from a bucket (in a data store) - iterator of iterators. Algorithmically, client start an iterator over buckets of a store. Each bucket iterator than provides a new iterator to iterate over bucket data. In practice, this layer provides integration with multiple compute paradigms such as storm, map-reduce, hive etc. An example: for a map-reduce compute, orchestrator such as Oozie uses the Bucket Iterator to iterate over available bucket and spawn map-reduce jobs for the files belonging to each bucket (Data Access integrations provide meta data to access bucket data file locations). In a storm compute, spouts will iterate over buckets (each kafka partition is an independent stream for all practical purposes) and read stream data for each bucket to bolts.

### Data Recorder API
Library to ingest data into data bus. It is a primary interface to ingestion service.
Provides API to ingest event stream and entity changes.

### Meta Data API
A set of getters to get meta data such as checkpoints, bucket stats etc.

## [WIP] Processing Layer
Processing Layer has to take care of the following concerns:
* **State** Consumer state; Execution Orchestration State (which execution instance and low watermarks in case of chained execution)
* Join
* Output and Query
* Compute Abstraction

As with Storage layer, there are multiple compute alternatives for streaming and batch compute. 