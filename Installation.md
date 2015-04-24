There are two main elements to install, the Template Building Blocks that are used to generate indexing directives, and the Content Delivery jar files and configuration to hook your Deployer up to your search engine index.

## Installing the TBBs
Either build the SI4T.Templating.dll assembly yourself from the [source code](../tree/master/tbbs), or take the [latest release] (https://drive.google.com/folderview?id=0B8CJIb81usUANFAwTFd2ZE5aXzQ&usp=sharing)
You can upload the assembly using the standard TcmUploadAssembly.exe application provided by SDL Tridion:

TcmUploadAssembly.exe /verbose /targeturl:http://my.cms.url /username:DOMAIN\user /password:pwd /folder:tcm:x-y-2 SI4T.Templating.dll


## Installing Deployer elements
You can find [details on how to install for Solr here](../../Solr/wiki/SI4T-Solr-Configuration-101).
