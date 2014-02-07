Frequently Asked Questions

1. [General/Getting Started] (FAQ#generalgetting-started)
2. [Architecture](FAQ#architecture)
3. [Setup/Configuration](FAQ#setupconfiguration)
4. [Development](FAQ#development)

## General/Getting Started
### How can I contribute to the project?
We welcome contributions to the project in any form; from fixing issues to adding new features. We have a [backlog of features](./Backlog) that we need help with implementing, and also welcome your own ideas and experience from the field in how SI4T can be improved whilst staying true to the [project mission statement](../wiki#project-mission-statement). Contact the project owners if you wish to contribute: si4towners@gmail.com

### I am having trouble setting up SI4T, who can I contact to help?
Please read the documentation in this Wiki thoroughly, including the [quickstart guide](./Quickstart-Guide) and this FAQ. If you still have problems, then try posting a question on the [Tridion stack exchange site](http://tridion.stackexchange.com/) tagged with the tag **si4t**. As a last resort you can contact the project owners (si4towners@gmail.com) stating clearly the issue you are having and the things you have tried already and we will do our best to help you out if we have time. 

### I am not technical, but want to try this out/I need someone to do a Tridion/Search integration project for me - who can help?
Hopefully there is enough information within this site for any experienced Tridion developer with some knowledge of your chosen search engine to help you. You can also contact the following people/organizations to request assistance:
* [Will Price (independent consultant)](http://nl.linkedin.com/in/willpriceamsterdam/)
* Raimond Kempees (independent consultant)

### What versions of Tridion can I use this with?
SI4T is compatible with SDL Tridion 2011 and later versions. SI4T uses storage extensions a new feature in SDL Tridion 2011 to ensure indexing directives are executed, so it is not possible to use SI4T with 2009 or previous versions.

### What Search Engines can I use with SI4T?
You can use any search engine which has an API for indexing directives that can be accessed from a Java development environment (including web services and HTTP APIs). SI4T has a [generic framework](../../SI4T) which is search engine independent, and currently has a pre-built [indexing implementation for Apache Solr](../../Solr)

## Architecture
### What Indexing strategies are possible?
Currently SI4T enables you to directly push content into the search engine index when content is published. We also have the ambition to enable the following strategies under the same framework in the near future:
* Notifying a crawler to index the content by visiting your website
* Publishing index data as XML and binaries to filesystem to be picked up by a crawler

### Can I index content published as Dynamic Component Presentations (DCPs)?
The short answer is yes, however if your implementation uses DCPs, which contain content that you wish to be indexed, and are present on pages that are also indexed, then there is some complexity to be addressed. It is worth reading this [discussion on how to handle common DCP usage scenarios.](./Dynamic-Component-Presentations)

### Can I have my deployer/web application and search engine on separate servers?
Yes - provided the search engine you implement has a remote API (eg a web service or HTTP API), then the search engine can be on any server that ther deployer/web app can communicate with.

### Can I scale out to use several different search indexes and/or servers?
Yes - the indexer is configured as part of the deployer storage configuration, so following standard SDL Tridion Deployer scale-out scenarios: You can have multiple deployers with different indexers or a single deployer with different storage configurations (and thus indexers) for different publications. We also provide the ability to configure publication specific indexers within the same storage configuration, to add another level of scalability.

### Can I publish my content to several deployers, but only to a single central search index?
Yes - the indexer uses standard SDL Tridion publishing and deployment so you can configure a deployer for search indexing only, and set it as a destination on your publication target, along with multiple content deployers, or even create a dedicated publication target for search indexing (although we would recommend the former, so Editors do not need to know about it).

##Setup/Configuration

###How can I control which pages get indexed?
By default, all pages which use a Page Template (PT) using the indexing TBBs will be indexed. You can obviously omit the TBBs from page templates that you do not wish to be indexed, however if you require a finer level of control you can add a NoIndex metadata field value to individual pages. More on configuring indexing behaviour can be found in the [Template Configuration documentation](./Configuring-Templates-:-What-Gets-Indexed%3F).

###How can I control which component fields get indexed?
By default, all text fields will be indexed into the catch all _body_ field. If there are fields you do not wish to be indexed, you can configure these at a global or template level using TBB parameters, or using template metadata. You can also reverse the default behaviour so that only specified fields are indexed. More on configuring indexing behaviour can be found in the [Template Configuration documentation](./Configuring-Templates-:-What-Gets-Indexed%3F).

###Can I defined my own indexing schema/field definitions?
Yes. SI4T automatically indexes standard useful fields like url, title, publicationid however you can define whatever fields you like in your index schema/field definition, and map schema fields to them by using template parameters/metadata. More on configuring indexing behaviour can be found in the [Template Configuration documentation](./Configuring-Templates-:-What-Gets-Indexed%3F).

###How do I remove a page from the index?
If you do not need the page anymore, then simply un-publish it, and it will be removed from the index. If you want to keep the page on your site, but no longer want to index it, simply configure the page not to be indexed and republish it. The absence of indexing directives will ensure that SI4T removes the page from the index.

##Development

###Can I use SI4T with VBScript templates?
SI4T comes with modular templating TBBs to generate indexing directives, which cannot be integrated into VBScript templates. You could write your own VBScript TBBs to generate indexing directives in the same format and still make use of the storage extension and indexer parts of the project.

###Can I use SI4T with templates that do not produce HTML output (for example DD4T)?
Yes - you can use SI4T with any type of modular templates, using whatever model (Dreamweaver, DD4T, Razor etc.). SI4T simply adds indexing directives into the rendered Output, which are then removed on deployment.

###Where is the code to query the index from my website?
SI4T focusses on the generic parts of search engine integration, in particular configuring and publishing indexing directives and communicating these to the search engine. Functionality to query and display results tends to vary from one search engine to the other, and from one project to another, so falls outside the [Mission statement](../wiki#project-mission-statement) of the project. We aim to provide some simple code examples for Apache Solr but its up to you to implement querying and displaying results based on the requirements of your project.