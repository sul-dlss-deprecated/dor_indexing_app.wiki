There is an `/is_it_working` route that is monitored by Nagios by both the IT load balancer (for verifying that the node is working?) and our Nagios (old version?).

It does two checks:

1. Fedora connectivity (establishes a connection to verify it can connect, then loads the profile for the repository).
2. Solr connectivity (establishes a connection and pings the `admin/ping` route)