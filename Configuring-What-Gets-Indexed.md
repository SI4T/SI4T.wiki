## Before you start
Before you start, you need to make sure you have installed/uploaded the SI4T.Templating.dll into your CMS, so that the SI4T Template Building Blocks are available for use. 

## Basic setup
The SI4T.Templating.dll contains the following TBBs:
* **Generate Index Data** - builds XML containing indexing data, and pushes it into the package
* **Add Index Data To Output** - takes the indexing data XML and inserts it in the published Output
Both _Generate Index Data_ and Add _Index Data To Output_ are required to configure indexing. Its a good idea to create a new modular TBB: _Enable Search Indexing_ containing these (in the order mentioned) so that you do not have to add and configure both of these for every template you wish to use them in.

Once you have created this TBB, add it to the **end** of any Page Templates for which you want search indexing to be enabled. If you run the Page Template in the template builder, you should see a package item created containing the indexing XML, and that the Output contains this XML data, as an HTML/XML comment at the beginning of the output (or as the first child of the root element if the output is XML). You will notice that a set of standard fields are generated:

*url – the URL of the page
*title – a value that is derived from a list of possible fields to query the metadata/component content
*publicationid – the id of the publication the content is being published from
*schemaid – the schema of the first component on the page
*itemtype – 64, for pages
*parentsgid – the parent structure group id 
*sgid – a multivalue list of parent structure group ids
*type – a utility field that can be used to partition the indexed data for different types of search. The default is 0, but others can be used if you create custom indexing logic (see below)
*body – the catch all field for text content

The default behaviour is to include all text content, so the **body ** field should contain a combination of all content from text fields in:
* The page metadata
* Components on the page (content and metadata fields)

It is possible to be more selective about what is indexed, see below for how to do this.
 
## Preventing individual pages from being indexed
A common requirement is for certain pages not to show up in search results (perhaps the search results page itself, or pages that can only be accessed by moving through a specific navigational flow in your site). This is easily configured on a page-by-page basis using page metadata. If you already have a page metadata schema, or schemas, add a new field with XML name _NoIndex_ and description _Suppress Content From Search Index_. Make the field a check box with single value Yes. If this check box is checked, then indexing data will not be generated for the page. Note that you can give this field a different description if you like, but you should ensure that the value is _Yes_ (case insensitive).

## Preventing certain component presentations from being indexed
Quite often, not all component presentations on the page should be indexed. Your page might for example contain an article component, which is the main content for the page. Editors may add promotion and widget components to enrich the page, however this content may not be relevant from a search point of view. A _NoIndex_ Component Template metadata field, configured in the same way as the page metadata field above will enable you to prevent certain Component Templates from being indexed. Before you create it yourself, check out the [Example Component Template Metadata Schema](../blob/master/tbbs/xsd/Search%20Indexing%20Template%20Metadata.xsd) which contains this and other configuration metadata fields, which will be described in the following sections.

## Including/Excluding individual component fields
As mentioned before, by default all text fields are added to the **body** catch all indexing data field. It may be that you want to exclude certain fields (for example, if they are used for editorial purposes, or not displayed on the website), or even exclude all fields by default, and explicitly list the fields that we should include. This behaviour can be set either on TBB level (by adding parameters to your TBB), or at Component Template level, by adding metadata fields to your Component Templates. The parameters/metadata fields to add are as follows:

*
*

The [Example Component Template Metadata Schema](../blob/master/tbbs/xsd/Search%20Indexing%20Template%20Metadata.xsd) contains these fields, as does the [Example TBB Parameters Schema](../blob/master/tbbs/xsd/Search%20Indexing%20TBB%20Parameters.xsd)

## Custom field mapping

## Embedding linked content

## Custom indexing logic
The previously mentioned configuration options will probably cover 95% of your requirements, however there are always cases where very bespoke logic is required when generating the index data. The SI4T TBBs have been designed with this in mind. In order to have complete control over the index data generated, you can create your own TBB to generate the indexing data XML, and reuse the Add Index Data To Output TBB. It is recommended to add the SI4T.Templating source fields to your templating project (or add the SI4T.Templating.dll to the CMS server GAC), as there are many useful helper classes, which you can use or extend. For starters check out:
* SearchData.cs - class used to serialize content to XML
* FieldProcessor.cs - class used to control how component/metadata fields are processed
* ExtensionMethods.cs - extension methods on Tridion objects to aid indexing logic, for example bool RepositoryLocalObject.IsIndexed()