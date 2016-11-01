The `dor_indexing_app` is the primary API for indexing DOR objects into the DOR Index in the Solr cloud.

The `/dor/reindex/:pid` route basically does the following:

```ruby
obj = Dor.load_instance pid # initializes an ActiveFedora Dor::Item, Dor::Collection, Dor::AdminPolicyObject
solr_doc = obj.to_solr      # loads all datastreams and related objects via ActiveFedora
Dor::SearchService.solr.add(solr_doc, options) # updates the Solr index via RSolr
```