# What is AEM Solr Search?

AEM Solr Search is an open source reference integration between AEM and Apache Solr. It allows content authors and developers to build rapid front-end search interfaces easily.

# Announcements

* March, 30, 2016 [AEM Solr Search 2.0.0 released](https://github.com/headwirecom/aem-solr-search/wiki/Release-Notes). 

## Getting Started

1. Clone this project.

        $ git clone https://github.com/headwirecom/aem-solr-search.git

2. Follow [README.md](https://github.com/headwirecom/aem-solr-search/blob/master/README.md) in the project root.

## Demos

### 2.0.0 Demo 
[![http://img.youtube.com/vi/G8oqyMG6Mo4/0.jpg](http://img.youtube.com/vi/G8oqyMG6Mo4/0.jpg)](https://www.youtube.com/watch?v=G8oqyMG6Mo4)

### 1.0.4 (legacy) Demo
[![http://img.youtube.com/vi/TUhMbD4DUSU/0.jpg](http://img.youtube.com/vi/TUhMbD4DUSU/0.jpg)](https://www.youtube.com/watch?v=TUhMbD4DUSU)

### An Example Integration 

We (headwire) had the pleasure of speaking at CIRCUIT 2016 on a new architecture for indexing AEM content and external content using ActiveMQ, Apache Camel and Solr. Our slides are available on [SlideShare](http://www.slideshare.net/therealgaston/consuming-external-content-and-enriching-content-with-apache-camel). The demo code for indexing both products and AEM content are available on [GitHub](https://github.com/GastonGonzalez/aem-solr-search-product-sample).
 
[![http://img.youtube.com/watch?v=tLhGdStVJsg/0.jpg](http://img.youtube.com/watch?v=tLhGdStVJsg/0.jpg)](https://www.youtube.com/watch?v=tLhGdStVJsg)

## Next Steps

After completing the _Getting Started_ section, the following guides should be consulted.

1. [Architecture Overview](https://github.com/headwirecom/aem-solr-search/wiki/Architecture-Overview)
2. [Deploying AEM Solr Search](https://github.com/headwirecom/aem-solr-search/wiki/Deploying-AEM-Solr-Search)
3. [Extending AEM Solr Search](https://github.com/headwirecom/aem-solr-search/wiki/Extending-AEM-Solr-Search)

## Project Roadmap

### 2.1.0

* Surface the `score` and `explain` pseudo fields in the search results component for relevancy tuning
* Provide a generic indexing OSGi interface/abstract bundle
* Provide a document processing framework and indexing implementation
* Provide a new product-based reference site.
  * Develop a Solr configuration designed around product relevancy
* Integrate other contributions from AEM Solr Search forks (TBD)

## 2.2.0 

* Redesign the client-side implementation (i.e., move away from AJAX Solr).

## Related Projects

1. [Infield Solr Indexer] (https://github.com/infielddesign/aem-id-solrindexer) - An AEM UI extension for performing indexing operations.
