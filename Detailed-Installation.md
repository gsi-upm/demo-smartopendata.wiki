We also provide the source package for the SmartOpenData project. This version includes the SmartOpenData code application as well as its libraries. Before following this guide, make sure you meet the requirements listed in table 15. This document should not describe the installation and configuration process of each of them. However, a list of links is provided for explaining how users can install and configure them.

### 1.  DOWNLOAD THE SmartOpenData PACKAGE
* Download or clone the SmartOpenData master package from our github repository (https://github.com/gsi-upm/demo-smartopendata/). Uncompress and move it to {$path}.
             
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

* Edit the configuration section by specifying the location of the RDF file to be included. A RDF file named sod.rdf is provided in the data folder of the SmartOpenData package. Listing 19 shows the values to be included.

________________________________________
        <#smartopendata>    rdf:type ja:RDFDataset ;
    rdfs:label "Smart Open Data" ;                                                   
    ja:defaultGraph 
      [ rdfs:label "Smart Open Data" ;                              
         ja:MemoryModel ;
                ja:graphName <http://sod.localhost/sod> ; 
         ja:content [ja:externalContent <file: {$path}/demo-smartopendata/data/sod.rdf>] ;     
      ] ;
________________________________________

### 3.	SMARTOPENDATA CONFIGURATION

Make the following changes to the mvvs.js file located in {$path}/demo-smartopendata/js

* Edit the application-context section by adding a description for the application to be deployed. Listing 20 shows the values to be included.

________________________________________
        contextResource= "SmartOpenDataDemo" ;
        applicationName= "SmartOpenData" ;   
________________________________________

* Edit the query-definition section by adding the SPARQL query and URLENDPOINT to be used. Listing 21 shows the values to be included. 

________________________________________
    Urlendpoint= "http://localhost:3030/sod/query" ;
        Sparqlquery= 
"
PREFIX drf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> PREFIX j.0:     <http://inspire.jrc.ec.europa.eu/schemas/gn/3.0/>    PREFIX j.1: <http://inspire.jrc.ec.europa.eu/schemas/ps/3.0/>    PREFIX j.2:
       ?res   j.3:hasGeometry ?fGeom . 
   	  ?fGeom j.3:asWKT ?fWKT . 
       ?res j.1:siteProtectionClassification ?spc  . 
       ?res   j.1:LegalFoundationDate ?lfd .   
       ?res j.1:LegalFoundationDocument ?lfdoc .  
       ?res j.1:inspireId ?inspire . 
       ?inspire j.2:namespace ?namespace .
" ;        
________________________________________