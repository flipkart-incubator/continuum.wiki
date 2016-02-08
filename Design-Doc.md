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
Connects different storage systems together into tiers according to age of data. Note that a single storage system can be used to store data for multiple tiers. Tiering service is uses ingestion and checkpoint services to reliably move data between storages.

### Data Access API
Provides an iterator API over a collection - a collection can be an infinite list (equivalent of a stream) or a bounded list (equivalent of a bucket/set of data). It provides API to iterate/query collections as well.

### Data Recorder API
Library to ingest data into data bus. It is a primary interface to ingestion service.

### Meta Data API
A set of getters to get meta data such as checkpoints, bucket stats etc