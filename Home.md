The `dor_indexing_app` is the primary API for indexing DOR objects into the DOR Index in the Solr cloud. Its purpose is to keep data consistent between DOR objects and the Solr index via an automated pipeline. Its challenges are to ensure that _all_ DOR objects can be indexed (i.e., handling unexpected data problems) and to keep the latency down and throughput up.

### Architecture

- All incoming requests are synchronous (i.e., blocks until finished)
- All DOR objects are indexed in parallel (i.e., not batched).
- All DOR objects are read from Fedora and the Workflow service
- All Solr documents are written to the Solr cloud

![](https://raw.githubusercontent.com/wiki/sul-dlss/dor_indexing_app/dor-indexing.png)

### Reindexing

The `/dor/reindex/:pid` route (see [API documentation](https://github.com/sul-dlss/dor_indexing_app/blob/master/README.md#reindexing-api)) basically does the following:

```ruby
obj = Dor.load_instance pid # initializes an ActiveFedora, e.g., Dor::Item, Dor::Collection, Dor::AdminPolicyObject
solr_doc = obj.to_solr      # loads all datastreams and related objects via ActiveFedora
Dor::SearchService.solr.add(solr_doc, options) # updates the Solr index via RSolr
```

We have [a detailed description](https://github.com/sul-dlss/argo/wiki/Fedora-to-Solr-Indexing-Diagram) of the indexing itself. Note that that documentation addresses "bulk indexing" in great detail, which is outside the normal reindexing pipeline processes, and is used for building an index "from scratch."

We have logging for the time taken by each API call to `/dor/reindex/:pid`. There is some instrumentation (i.e., benchmarking, metrics, etc.) at the sub-route level. The logic has these 3 main parts:

- (a) reading the object from Fedora and the Workflow Service,
- (b) converting the object into a Solr document, and 
- (c) updating the Solr index. 

Notably the distinction between (a) and (b) is blured due to the "lazy loading" approach that ActiveFedora uses to load all the datastreams for a given object. You can view a [sample Solr document](https://argo.stanford.edu/catalog/druid:bb021tj7970.json) for an object by adding "`.json`" to the end of the Argo object view page, e.g., `https://argo.stanford.edu/catalog/druid:bb021tj7970.json`

### Messaging

The `dor_indexing_app`'s incoming traffic is solely from an ActiveMQ consumer. Fedora sends ActiveMQ messages on every update or delete to an object to the [`fedora.apim.update` topic](https://github.com/sul-dlss/puppet/blob/production/modules/fedora/templates/fedora_installer_properties.erb#L17-L18), as does the Workflow Service on [every change in status](https://github.com/sul-dlss/workflow-service/blob/d828468070c0c3d4340cede2639d558de031f92c/src/edu/stanford/sulair/dlss/dor/service/WorkflowServiceImpl.java#L50-L57). 

There is a single consumer of those messages that translates them into GET requests on `/dor/reindex/:pid`. 
You can see in the ActiveMQ [configuration](https://github.com/sul-dlss/dor-camel-routes/blob/master/deploy/edu_stanford_dor-indexing-app-prod.indexing.xml) that the [`fedora.apim.update` topic is consumed](https://github.com/sul-dlss/dor-camel-routes/blob/master/deploy/apim_routing.xml) by doing a reindexing API call to dor-indexing-app. The messages are [aggregated into batches](https://github.com/sul-dlss/dor-camel-routes/blob/master/deploy/edu_stanford_dor-indexing-app-prod.indexing.xml#L20-L38) by this ActiveMQ consumer, but its effectiveness and ability to de-duplicate messages is unknown (as of 11/4/16).

The `fedora.apim.update` topic also receives delete object messages (called [`purgeObject`](https://github.com/sul-dlss/dor-camel-routes/blob/master/deploy/apim_routing.xml#L75-L82)). These messages are consumed and then do a GET request on `/dor/delete_from_index/:pid` API.

Note that we have two ActiveMQ brokers running (and "a" and a "b" node) and they are not actively load balanced but are [configured for failover](https://github.com/sul-dlss/puppet/blob/085fd12b0ac0b10b2860bfac8563129d15120762/hieradata/project/dor.eyaml#L16). That is, if sending a message to the "a" node fails, then the messsage is sent to the "b" node. This failover method is configured in the Fedora and Workflow Service ActiveMQ configuration files:

```
failover:(tcp://mqhost1,tcp://mqhost2)?timeout=5000
```

There are ActiveMQ dashboards available at `/activemqweb/` and `/hawtio/`, and dor-indexing-app has a `/dor/queue_size` route that will return the current incoming queue size.

### Stack

#### Gems

These are some of the notable gems in the stack (versions listed here are correct as of 11/9/16 -- see [`Gemfile.lock`](https://github.com/sul-dlss/dor_indexing_app/blob/master/Gemfile.lock) for current ones):

- [`dor-services`](https://github.com/sul-dlss/dor-services) (5.14.2, the latest):
  - This holds all the application logic for converting a DOR object into a Solr document
- [`dor-workflow-service`](https://github.com/sul-dlss/dor-workflow-service) (2.1.0, the latest):
  - Used by `dor-services` to get information about the workflows datastream
  - This is the API to our Workflow Service HTTP API
- [`ActiveFedora`](https://github.com/projecthydra/active_fedora) (8.2.1, the latest for the Fedora 3 releases):
  - Used by `dor-services` to do CRUD operations on Fedora objects
  - This is the ActiveRecord-like API to objects stored in Fedora
- [`rubydora`](https://github.com/projecthydra/rubydora) (1.9.0, the latest):
  - Used by `ActiveFedora`
  - This is the API to Fedora's HTTP API -- Fedora v3 only
- [`RSolr`](https://github.com/rsolr/rsolr) (1.1.2, the latest is 1.1.2 but 2.x is in pre-release):
  - Used by `dor-services`, `ActiveFedora` to query and index Solr documents
  - This is the API to Solr's HTTP API
- [`rest-client`](https://github.com/rest-client/rest-client) (2.0.0, the latest):
  - Used by several gems for HTTP request/response processing
  - This is an HTTP client gem
- [`rails`](https://github.com/rails/rails) (5.0.0.1, the latest):
  - The webapp platform

#### External services

- Fedora (for reading)
- Workflow Service (for reading)
- Solr (for writing, although it apparently uses a read/query too)
- ActiveMQ (generates incoming traffic)