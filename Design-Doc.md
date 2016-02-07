## Design
Overall design can be divided into 'storage layer' and 'processing layer'.

### Storage Layer
<img src="https://github.com/flipkart-incubator/continuum/blob/master/docs/images/design-layers-storage.jpg" width=600 height=341 />
#### Services
* **Storage Services** There are multiple storage technologies which cater to different access patterns (and data retention requirements). At the very least, this layer will contain a stream data store and a batch data store. Stream data store act as a ''bus'' that help transport data to multiple consumers - one such consumer stores the data into batch data store (more reliable and capacity).
* **Ingestion Services** The purpose of ingestion service is to reliably store the data into all storage layers (stream, batch, backup, archive etc) - across DC. It provides schema repo, stream data store endpoint info, validations (functional as well as NFR) and finally ability to plugin processes wherever required.
* **Checkpoint Services** Hooks into ingestion services and checkpoint data. Can be used by processing layer to checkpoint recovery or use it to define data windows useful in batching, exactly once processing, joins etc. Checkpoint service adds meta such as min-max event-time within the checkpoint, certain stats etc to provide processing systems information required for optimization.
* **Tiering Services** Connects different storage systems together into tiers according to age of data. Effectively, it provides a mechanism to reliably move data from one data store into another at fixed intervals. While doing so, it maintains the checkpoint boundaries and provides meta to locate a data set within a particular tier.

#### API
* **Data Access API** Primarily, it provides an iterator API over a collection - a collection can be an infinite list (equivalent of a stream) or a bounded list (equivalent of a set/batch of data).
* **Data Recorder API** API to ingest data into data bus
* **Meta Data API** A set of getters to get meta data such as checkpoint info, stats info etc
