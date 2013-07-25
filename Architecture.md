## Goals
The main goals of the SI4T architecture are:

1. To extend/build using standard SDL Tridion architectural elements
2. To be highly scalable
3. To provide out-of-the-box functionality on a generic level, but capability to extend/customize to suit project or technology specific requirements

## High level overview
* Template Building Blocks (TBBs) are used to generate indexing directives (typically a chunk of XML data) which get added to the rendered output of a page or component presentation. 
* This output (the published content + indexing directive data) is then published as normal, using the standard Tridion publishing process.
* Storage extensions are used to extract the indexing directives from the output, and build up a set of indexing actions for all items in that publish transaction.
* The content is stored as normal to the file system and/or database, and the set of indexing actions is passed to a indexer object
* This (configurable) indexer object is responsible for passing the indexing actions to the search engine itself. Thus we can plug in different indexers for different search engines, whilst reusing all other elements of the architecture
* When content is unpublished it is removed from the index. If content is re-published, but with no indexing directives added, previous versions will be removed from the index (this enables content to be removed from the index without unpublishing).

Note that as mentioned in the [Project Mission Statement](../wiki#project-mission-statement) the SI4T framework does not concern itself with querying and display of search results. This is functionality which varies greatly from one search engine to another, and from one project to another, so cannot form part of a generic integration framework. 

## Scaling

As the architecture makes use of standard SDL Tridion Content Delivery architecture elements, it scales in the same ways:

![SI4T Scalability](https://raw.github.com/SI4T/SI4T/master/docs/wiki-images/scaling.png)