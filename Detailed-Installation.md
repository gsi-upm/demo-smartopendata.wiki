We also provide the source package for the SmartOpenData project. This version includes the SmartOpenData code application as well as its libraries. Before following this guide, make sure you meet the requirements listed in table 15. This document should not describe the installation and configuration process of each of them. However, a list of links is provided for explaining how users can install and configure them.

### 1.  DOWNLOAD THE SEFARAD PACKAGE
* Download or clone the SEFARAD master package from our github repository (https://github.com/gsi-upm/demo-smartopendata/). Uncompress and move it to {$path}.
             
Where: $path corresponds to apache web directory. 

### 2. FUSEKI CONFIGURATION

Make the following changes to the config.ttl file located in {$pathfuseki}  

Where: $pathfuseki corresponds to the fuseki directory of your system.

* Edit the service section by adding a description for the linked data resource to be included. Listing 18 shows the values to be included.

________________________________________
           <#serviceName> rdf:type fuseki:Service ;
        fuseki:name                     "SmartOpenData demo" 
        fuseki:serviceQuery             "query" ;      
        fuseki:serviceReadGraphStore    "get" ;                
        fuseki:dataset                  <#smartopendata> ;
________________________________________

