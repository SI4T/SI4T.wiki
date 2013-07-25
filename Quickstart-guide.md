Follow the following four steps to get started with SI4T:

1. **Install your search engine**
We recommend you use Apache Solr, as then you can use the Solr indexer provided in the [Solr sister project](../../Solr), but you can use another search engine (this will require a little Java coding to create an indexer implementation).
2. **Add TBBs to your Page Templates**
Upload the TBBs to your CMS, and create a component _Enable Search Indexing_ TBB - adding in _Generate Index Data_ and _Add Index Data To Output_. Add this TBB to the end of your Page Templates.
3. **Configure your Deployer**
You will need to add some jar files and update the cd_storage_conf.xml file for your deployer application. Check this page for [instructions for configuring this for Solr](../../Solr/wiki/SI4T-Solr-Configuration-101)
4. **Publish content**
You should see index data appear in the index, you are now ready to write some code to query and display the results...

If you have problems setting up, check the [Installation instructions](./Installation) or [FAQ](./FAQ). Once you are set up, check out the [Template Configuration instructions](./Configuring-Templates-:-What-Gets-Indexed%3F) to give more control over what gets indexed.