## Results

See this [issue](https://github.com/sul-dlss/dor_indexing_app/issues/67)

## Tools

We're primarily using [New Relic](http://newrelic.com) for performance analysis.

New Relic offers a dashboard with many metrics:

- Request time metrics over time (ms-per-request)
- Throughput metrics over time (requests-per-min)
- Network-level summary metrics for external services called within a request (e.g., HTTP traffic)
- A performance index metric over time ([Apdex score](https://docs.newrelic.com/docs/apm/new-relic-apm/apdex/apdex-measuring-user-satisfaction))
- Error rates
- Method-level metrics
- Isolating specific [slow transactions](https://docs.newrelic.com/docs/apm/transactions/transaction-traces/viewing-transaction-traces) and seeing code traces
- Creating events for [custom metrics](https://docs.newrelic.com/docs/agents/ruby-agent/features/ruby-custom-metrics)
- Ruby VM memory usage

We also have some metrics from our own logging:

- Time spent in `Dor.load_instance` (ms)
- Time spent in `.to_solr` (ms)

We also have system-level metrics for memory, swap, and CPU usage. Our production machines are 16x16GB.