
### `dor_indexing_app`

#### In production on 11/9

There are the following monitoring routes for the application:

- `/status/default` simply pings the rails app
- Not active: `/status/version` simply echos the version number of the deployed app
- Not active: `/status/external-fedora` retrieves the repository description from DOR
- Not active: `/status/external-solr` pings the specific Solr core in the Solr cloud
- `/status/external-queue-size` retrieves the incoming queue size from ActiveMQ message broker and fails if it's over a threshold (50,000 right now).

There's also a log file check to detect an old timestamp on the `log/indexing.log` file, but we'd like to have a [content based](https://github.com/sul-dlss/devops-concerns/issues/130) check instead.

### Performance

Monitoring performance is via New Relic.
