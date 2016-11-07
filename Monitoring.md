We have 4 main systems that need monitoring.

### SulMQ

TBD

### SulSolr

TBD

### DOR

TBD

### Workflow Service

TBD

### DORIndexingApp

There is an `/is_it_working` route (OkComputer-based routes are pending) that is monitored by Nagios by both the IT load balancer (for verifying that the node is working?) and our Nagios (old version?).

It does two checks:

1. Fedora connectivity (establishes a connection to verify it can connect, then loads the profile for the repository).
2. Solr connectivity (establishes a connection and pings the `admin/ping` route)

We also want some support for monitoring performance and throughput.
