## Before you start
Before you start, you need to make sure you have installed/uploaded the SI4T.Templating.dll into your CMS, so that the SI4T Template Building Blocks are available for use. 

## Basic setup
The SI4T.Templating.dll contains the following TBBs:
* **Generate Index Data** - builds XML containing indexing data, and pushes it into the package
* **Add Index Data To Output** - takes the indexing data XML and inserts it in the published Output
Both _Generate Index Data_ and Add _Index Data To Output_ are required to configure indexing. Its a good idea to create a new modular TBB: **Enable Search Indexing** containing these (in the order mentioned) so that you do not have to add and configure both of these for every template you wish to use them in.

Once you have created this TBB, add it to the **end** of any Page Templates for which you want search indexing to be enabled. If you run the Page Template in the template builder, you should see a package item created containing the indexing XML, and that the Output contains this XML data, as an HTML/XML comment at the beginning of the output (or as the first child of the root element if the output is XML). You will notice that a set of standard fields are generated:

* **url** – the URL of the page
* **title** – a value that is derived from a list of possible fields to query the metadata/component content
* **publicationid** – the id of the publication the content is being published from
* **schemaid** – the schema of the first component on the page
* **itemtype** – 64, for pages
* **parentsgid** – the parent structure group id 
* **sgid** – a multivalue list of parent structure group ids
* **type** – a utility field that can be used to partition the indexed data for different types of search. The default is 0, but others can be used if you create custom indexing logic (see below)
* **body** – the catch all field for text content

The default behaviour is to include all text content, so the **body** field should contain a combination of all content from text fields in:
* The page metadata
* Components on the page (content and metadata fields)

It is possible to be more selective about what is indexed, see below for how to do this.
 
## Preventing individual pages from being indexed
A common requirement is for certain pages not to show up in search results (perhaps the search results page itself, or pages that can only be accessed by moving through a specific navigational flow in your site). This is easily configured on a page-by-page basis using page metadata. If you already have a page metadata schema, or schemas, add a new field with XML name _NoIndex_ and description _Suppress Content From Search Index_. Make the field a check box with single value Yes. If this check box is checked, then indexing data will not be generated for the page. Note that you can give this field a different description if you like, but you should ensure that the value is _Yes_ (case insensitive).

## Preventing certain component presentations from being indexed
Quite often, not all component presentations on the page should be indexed. Your page might for example contain an article component, which is the main content for the page. Editors may add promotion and widget components to enrich the page, however this content may not be relevant from a search point of view. A _NoIndex_ Component Template metadata field, configured in the same way as the page metadata field above will enable you to prevent certain Component Templates from being indexed. Before you create it yourself, check out the [Example Component Template Metadata Schema](../blob/master/tbbs/xsd/Search%20Indexing%20Template%20Metadata.xsd) which contains this and other configuration metadata fields, which will be described in the following sections.

You can also use Component Template priorities to control what gets indexed. If you add a _SearchIndexMinTemplatePrio_ parameter to your _Generate Index Data_ TBB, then only templates on or above a certain priority will be indexed. The values you can use are:

* 100: Low and above
* 200: Medium and above
* 300: High only

So, for example, if you only want to index the content from content detail CTs, and these are always High priority (to ensure dynamic linking always goes to the details page), then you could set this parameter to 300.

## Including/Excluding individual component fields
As mentioned before, by default all text fields are added to the **body** catch all indexing data field. It may be that you want to exclude certain fields (for example, if they are used for editorial purposes, or not displayed on the website), or even exclude all fields by default, and explicitly list the fields that we should include. This behaviour can be set either on TBB level (by adding parameters to your _Generate Index Data_ TBB), or at Component Template level, by adding metadata fields to your Component Templates. The parameters/metadata fields to add are as follows:

* SearchIndexInclude (Field Processing Behaviour) – This field should have 2 values whose text should include the token _[include]_ or _[exclude]_. These correspond to the two possible field processing behaviours:
 * [include] : Index all fields except those explicitly mentioned (note this is the default behaviour if the metadata is missing or not set)
 * [exclude] : Index only fields explicitly mentioned 
* SearchIndexManagedFields (Included/Excluded Fields) – here you specify a comma delimited explicit list of XML field names to be included/excluded when indexing (depending on the value of the previous field). Note only content from text fields is indexed, so don’t worry about specifying date, number, link etc. fields.

The [Example Component Template Metadata Schema](../blob/master/tbbs/xsd/Search%20Indexing%20Template%20Metadata.xsd) contains these fields, as does the [Example TBB Parameters Schema](../blob/master/tbbs/xsd/Search%20Indexing%20TBB%20Parameters.xsd)

## Custom field mapping
For advanced searching, you may want to put the value of certain component fields into separate index fields (for example date fields for date search, or category fields for category filtering). This is possible by defining a field mapping. As with the including/excluding of specific fields, this is controlled by TBB parameter, or Component Template metadata values:

* SearchIndexCustomFieldMap (Custom Field Map)

The [Example Component Template Metadata Schema](../blob/master/tbbs/xsd/Search%20Indexing%20Template%20Metadata.xsd) contains this field, as does the [Example TBB Parameters Schema](../blob/master/tbbs/xsd/Search%20Indexing%20TBB%20Parameters.xsd)

The format of the map definition is as follows:
_indexFieldA:field1,field2|indexFieldB:field3|indexFieldC+:field4,field5_

In the example above content or metadata fields with XML name _field1_ or _field2_ will be put into the search index field with name **indexFieldA**, _field3_ will be put into search field **indexFieldB**, and _field4_ and _field5_ will be put into **indexFieldC**, which allows multiple values (denoted by the +). Note that if multiple CMS fields map to a single-value index field, then the only the first matched field value will be added to the indexing data. For keyword, or component link fields, the indexed value will be the keyword or component (integer) item ID. 

## Embedding linked content
Most content models feature linked content, which often belongs the component that links to it (and is thus rendered as part of the page containing the main component). If you wish to also index this linked content, you need to specify the which component link fields to "embed" content from. Again, this is controlled by TBB parameter, or Component Template metadata values:

* SearchIndexLinkFieldsToEmbed (Link fields to embed content from) 

The [Example Component Template Metadata Schema](../blob/master/tbbs/xsd/Search%20Indexing%20Template%20Metadata.xsd) contains this field, as does the [Example TBB Parameters Schema](../blob/master/tbbs/xsd/Search%20Indexing%20TBB%20Parameters.xsd)

This should contain a comma separated list of the XML names of component link fields to follow and read content from (using the same field mapping and inclusion/exclusion rules as previously outlined).

## Custom indexing logic
The previously mentioned configuration options will probably cover 90% of your requirements, however there are always cases where very bespoke logic is required when generating the index data. The SI4T TBBs have been designed with this in mind. In order to have complete control over the index data generated, you can create your own TBB to generate the indexing data XML, and reuse the Add Index Data To Output TBB. It is recommended to add the SI4T.Templating source code to your templating project (or add the SI4T.Templating.dll to the CMS server GAC), as there are many useful helper classes, which you can use or extend. For starters check out:
* SearchData.cs - class used to serialize content to XML
* FieldProcessor.cs - class used to control how component/metadata fields are processed
* ExtensionMethods.cs - extension methods on Tridion objects to aid indexing logic, for example bool RepositoryLocalObject.IsIndexed()
A simple example of an extended indexing TBB can be found here: https://gist.github.com/willprice76/7203848#file-generateindexdatawithsgmetadata-cs - this adds the page's Structure Group metadata to the indexing data