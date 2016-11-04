This is a list of recommendation for development we could do to improve performance. They are not in any order, and they are all dependant on implementing monitoring before we deploy these improvements.

### Cache `Dor::Workflow` objects

A majority of the objects being fetched from `/dor/reindex/:pid` are actually `Dor::Workflow` objects which very rarely change. We could cache these within the `Dor.load_instance` method.

### Reuse connections for Fedora HTTP client

We have ~30+ requests to Fedora for *each* `/dor/reindex/:pid` transaction, but we are not using "Keep-Alive" connections to Fedora (need to double check this in `rubydora`). We could implement to persistent connections and connection caching.