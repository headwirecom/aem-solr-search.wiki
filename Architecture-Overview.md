AEM Solr Search consists of two types of components: the core platform and the user-specific extensions. The core platform is deployed to AEM as a series of OSGi bundles delivered in a single AEM package (`aemsolrsearch-all-VERSION.zip`) and includes the following:
* `aemsolrsearch-solrj` - An OSGi wrapped version of the SolrJ JAR file. 
* `aemsolrsearch-config` - A collection of Sling run mode configuration settings for configuring the various AEM Solr Search OSGi services.
* `aemsolrsearch-services` - Core AEM Solr Search OSGi services.
* `aemsolrsearch-search-services` - AEM Solr Search query services.
* `aemsolrsearch-taglib` - AEM Solr Search Tag Library
* `aemsolrsearch-view` - AEM Solr Search template and components.

![AEM Solr Search Architecture](https://raw.githubusercontent.com/headwirecom/aem-solr-search/develop/design-artifacts/aem_solr_search_architecture.png)