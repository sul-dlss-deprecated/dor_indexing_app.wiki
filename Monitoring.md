We have the following systems that need monitoring. Note that we also want some support for monitoring performance and throughput.

### SulMQ

As of 11/8, there's system-level monitoring and app-level for the homepage ("`/`"). 

We'd like [better app-level monitoring](https://github.com/sul-dlss/devops-concerns/issues/130) endpoints, including flow/throughput monitoring.

### SulSolr

As of 11/8, there's system-level and app-level monitoring for the Sul Solr Cloud -- there's a `_healthcheck` core that we do a ping on.

For `dor_indexing_app`, however, we need to do app-level monitoring on the DOR Solr core (see below).

### DOR

As of 11/8, there's only system-level monitoring (e.g., free disk space) for Fedora.

The [blocking problem](https://github.com/sul-dlss/devops-concerns/issues/133) is Nagios support for certificates.

### Workflow Service

As of 11/8, there's a workflow queue query we send via old nagios for monitoring.

We have an [open issue](https://github.com/sul-dlss/devops-concerns/issues/141) to review the intent of the app-level monitoring.

### `dor_indexing_app`

#### In production on 11/9

There are the following monitoring routes for the application:

- `/status/default` simply pings the rails app
- `/status/version` simply echos the version number of the deployed app
- `/status/external-fedora` retrieves the repository description from DOR
- `/status/external-solr` pings the specific Solr core in the Solr cloud
- `/status/external-queue-size` retrieves the incoming queue size from ActiveMQ message broker and fails if it's over a threshold (50,000 right now).

There's also a log file check to detect an old timestamp on the `log/indexing.log` file, but we'd like to have a [content based](https://github.com/sul-dlss/devops-concerns/issues/130) check instead.

#### Previous implementation

There is an `/is_it_working` route that is monitored by Nagios by both the IT load balancer and our Nagios (old version?).

It does two checks:

1. Fedora connectivity (establishes a connection to verify it can connect, then loads the profile for the repository).
2. Solr connectivity (establishes a connection and pings the `admin/ping` route)

### Performance

Monitoring performance is TBD
