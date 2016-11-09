This page contains a list of **DRAFT** recommendation for development we could do to improve performance and/or stability. They are currently _**NOT IN ANY ORDER**_, and our goal is to use them to prompt discussion and keep track of any brainstorming we do. Note that they are all dependent on implementing monitoring, as we want to establish a baseline before we deploy any improvements.

### Cache `Dor::Workflow` objects

A majority of the objects being fetched from `/dor/reindex/:pid` are actually `Dor::Workflow` objects which very rarely change. We could cache these within the `Dor.load_instance` method.

(cache collection and APO titles since they are looked up for every object? lynn)

### Reuse connections for Fedora HTTP client

We have ~30+ requests to Fedora for *each* `/dor/reindex/:pid` transaction, but we are not using "Keep-Alive" connections to Fedora (need to double check this in `rubydora`). We could implement to persistent connections and connection caching.

### Extract reindexing code from Argo

Argo has its own `/dor/reindex/:pid` route that calls `dor-services`, etc. It's currently used for Bulk Reindexing and the Reindex blue button in the Argo UI. We could implement the internals of that route to use an HTTP GET on `dor-indexing-app`'s `/dor/reindex/:pid` to consolidate our code and streamline performance analysis (i.e., ensure _all_ reindexing is going through the same process).

### Reduce duplication in pipeline

When objects are active in the workflows, they change frequently. We could research whether our de-duplication of update messages are being collapsed effectively. That is, if messages are occuring in such rapid succession, then it may be that we can consider some messages "duplicates" if the queue is slow.

### Relocating workflow-service off of lyberservices

This may improve performance and reduce confusion as so many services are deployed on lyberservices.