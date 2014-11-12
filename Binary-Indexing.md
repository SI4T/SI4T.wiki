> NOTE: This functionality is currently under development so is not yet in the master branch or stable/released. The latest code can be found in this branch: https://github.com/SI4T/SI4T/tree/issues/3

## Overview

The 2.0 release of SI4T aims to address limitations in the indexing of Binaries (see [Issue 3](https://github.com/SI4T/SI4T/issues/3)). We are aiming to give the same level of control on indexing binaries that we have for pages and component presentations, namely:
* Determine via CMS configuration which binaries are indexed (be it on folder metadata, or by configuring allowed extensions per template/tbb)
* Allow (CMS defined) binary metadata to be added to the index alongside the extracted binary content
* Allow the index data generated to be customized

## Templating Update

A new TBB: **Generate Binary Index Data** has been added to the Templating project. This can be used in conjunction with the **Add Index Data to Output** TBB to add indexing data for each binary in the package. As there is no published Output for binary items other than the binary file itself, we add this additional indexing data to the transport package in the form of a binary variant, which has the same file path as the binary itself with the extension .indexdata. 

This index data is generated from the binary metadata in the same way as component index data is generated, so you can parameterize the _Generate Binary Index Data_ in the same way as the _Generate Index Data TBB_ (custom field mappings, include/exclude fields etc.). There is also an additional parameter, _SearchIndexBinaryExtensions_, which should be specified to define a comma separated list of binary extensions allowed for indexing (for example pdf, doc, docx) - this prevents the generation of indexing data for images and other media that you may not want to index. Just like Pages, you can also prevent binaries from being indexed by adding a **NoIndex** metadata value of "Yes" to the binary itself or the folder (or any parent folder) it is in.

Note that as these TBBs operate on the package to find the binaries, rather than inspecting the page/component content, you will need to add them to the templates which add the binaries to the package. For example, a typical simple SI4T implementation would have the _Generate Index Data_ and _Add Index Data to Output_ tbbs in a _Default Page Template Finish Actions_ TBB, however adding _Generate Binary Index Data_ in this TBB will not have the desired output, as the binaries will typically be added to the Component Template package scope. The _Generate Binary Index Data_ (and _Add Index Data to Output_) will thus typically be added to a _Default Component Template Finish Actions_ TBB.

## Storage Update

Not yet implemented.