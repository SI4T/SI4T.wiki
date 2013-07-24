## Introduction
This project is under way, but by no means finished. The following is a brief list of items not in the current code base that will enable projects using SI4T to be more effective. If you are interested in contributing, we welcome contributions to the project in any form; from fixing issues to adding new features, and also welcome your own ideas and experience from the field in how SI4T can be improved whilst staying true to the [Project mission statement](../wiki#project-mission-statement). Contact the project owners if you wish to contribute: si4towners@gmail.com

## Indexing strategies
* Notifying a crawler to index the content by visiting your website. This would work in much the same way as the current indexer implementation, with crawler specific notification classes being called by a storage extension to send add/update or remove directives for content and binaries.
* Publishing index data as XML and binaries to filesystem to be picked up by a crawler. This would be rather simple and totally independent of the search engine (although could be combined with a crawler specific notification). Instead of stripping the index data from the published content (as for the indexer storage extension), we would strip _everything but the index data_ from the published content, and store it on the FS in the normal way using the published page/binary path. The big advantage of this type of indexing strategy over a push into index strategy is that if you want to rebuild your index, you can just crawl the published files. With a push strategy you have to republish everything.
* Only push search data into the index - dont deploy the content. With the current implementation, the assumption is that your deployer handles both the task of deploying the content and pushing data into the index. For scalability you may want to have a dedicated deployer just for indexing. In which case it would be good to have storage classes which just push data into the index and do not store the content. Note that it may be necessary to store some metadata to ensure that binaries are removed correctly when there are no longer any items published that reference them.

## Code examples
* Javascript/JQuery examples of using Solr with AJAX/JSON
* C# Solr query helper class to be used in .NET projects
* Java Solr query helper class to be used in Java projects
* Example of extending the standard TBBs to do custom indexing which goes beyond the possibilities provided by configturation

## Configuration
* A more user friendly GUI for configuration in the CMS, so that editors can potentially determine what templates and fields get indexed, perhaps using application data and GUI extensions.

## More indexer implementations
Currently there is only an [indexer implementation for Solr](../../Solr). We would welcome projects using other search engines with SI4T to share their code as sister open source projects, to strengthen the SI4T offering, and help others be more efficient in delivering Tridion search integration projects.