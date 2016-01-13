AEM Solr Search consists of two types of components: the core platform and the user-specific extensions. The core platform is deployed to AEM as a series of OSGi bundles delivered in a single AEM package (`aemsolrsearch-all-VERSION.zip`) and includes the following:
* `aemsolrsearch-solrj` - An OSGi wrapped version of the SolrJ JAR file.
* `aemsolrsearch-config` - A collection of Sling run mode configuration settings for configuring the various AEM Solr Search OSGi services
* `aemsolrsearch-services` - Core AEM Solr Search OSGi services
* `aemsolrsearch-search-services` - AEM Solr Search query services
* `aemsolrsearch-taglib` - AEM Solr Search Tag Library
* `aemsolrsearch-view` - AEM Solr Search template and components

AEM Solr Search does not currently provide any indexing services as part of the core platform. There are a number of AEM/Solr indexing patterns that are suggested (See [Integrating Apache Solr with Adobe CQ / AEM](http://www.gastongonzalez.com/tech-blog/2013/9/13/integrating-apache-solr-with-adobe-cq-aem.html). However, two example indexing approaches are included using the Geometrixx sites as an example:

* `aemsolrsearch-geometrixx-media-sample` and `aemsolrsearch-geometrixx-media-sample-content`
* `aemsolrsearch-geometrixx-sample` and `aemsolrsearch-geometrixx-sample-content`  

The above example provides a real-time indexing approach using Sling Eventing as well as sample Servlets that generate [SolrJSON output](https://wiki.apache.org/solr/SolJSON). It should be noted that the latter should only be used for very small document corpuses.  

![AEM Solr Search Architecture](https://raw.githubusercontent.com/headwirecom/aem-solr-search/develop/design-artifacts/aem_solr_search_architecture.png)