In this repository, we provide the source package for the SmartOpenData project. This version includes the SmartOpenData code application as well as its libraries. Before following this guide, make sure you meet the requirements listed next. This document should not describe the installation and configuration process of each of them. However, a list of links is provided for explaining how users can install and configure them.

### 1. INSTALL PACKAGES
***
**Important:** It is not required to install MongoDB to run this software. The MongoDB utilities are only for administration of the app, that does not affect its normal behaviour.
***


The necessary packages to install this demo are:
* apache2
* default-jre
* default-jdk
* mongodb (optional)
* php5
* libapache2-mod-php5 
* php5-mongo (optional)
* php-pear 
* php5-dev

***
Optional: After installing them (with `apt-ger install`), run `pecl install mongo` and then add the `mongo.so` extension to the proper `php.ini`. For example, if you are using Apache, run
```
echo "extension=mongo.so" >> /etc/php5/apache2/php.ini
```
***

### 2.  DOWNLOAD THE SmartOpenData PACKAGE
* Download or clone the SmartOpenData master package from our github repository (https://github.com/gsi-upm/demo-smartopendata/). Uncompress and move it to {$path}.

***
Also, you can download a zip file in which all the necessary files are enclosed in [here](http://lab.gsi.dit.upm.es/SmartOpenDataDemoBundle/demo-smartopendata-bundled-package.zip).
***
             
Where: $path corresponds to apache web directory. 

### 3. FUSEKI CONFIGURATION
***
Note: The fuseki configuration official documentation can be found in [here](http://jena.apache.org/documentation/serving_data/). Note that the Fuseki v1 is being used in this project.
***
Make the following changes to the config.ttl file located in {$pathfuseki}  

Where: $pathfuseki corresponds to the fuseki directory of your system.

* Edit the service section by adding a description for the linked data resource to be included. Next listing shows the values to be included.

________________________________________
           <#serviceName> rdf:type fuseki:Service ;
        fuseki:name                     "SmartOpenData demo" 
        fuseki:serviceQuery             "query" ;      
        fuseki:serviceReadGraphStore    "get" ;                
        fuseki:dataset                  <#smartopendata> ;
________________________________________

* Edit the configuration section by specifying the location of the RDF file to be included. A RDF file named sod.rdf is provided in the data folder of the SmartOpenData package. Next listing shows the values to be included.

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

### 4.	SMARTOPENDATA CONFIGURATION

Make the following changes to the mvvs.js file located in {$path}/demo-smartopendata/js

* Edit the application-context section by adding a description for the application to be deployed. Next listing shows the values to be included.

________________________________________
        contextResource= "SmartOpenDataDemo" ;
        applicationName= "SmartOpenData" ;   
________________________________________

* Edit the query-definition section by adding the SPARQL query and URLENDPOINT to be used. Next listing shows the values to be included. 

________________________________________
    Urlendpoint= "http://localhost:3030/sod/query" ;
    Sparqlquery= " 
    PREFIX drf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> 
    PREFIX j.0: <http://inspire.jrc.ec.europa.eu/schemas/gn/3.0/>    
    PREFIX j.1: <http://inspire.jrc.ec.europa.eu/schemas/ps/3.0/>    
       ?res   j.3:hasGeometry ?fGeom . 
       ?fGeom j.3:asWKT ?fWKT . 
       ?res j.1:siteProtectionClassification ?spc  . 
       ?res   j.1:LegalFoundationDate ?lfd .   
       ?res j.1:LegalFoundationDocument ?lfdoc .  
       ?res j.1:inspireId ?inspire . 
       ?inspire j.2:namespace ?namespace ." ;        
________________________________________

### 5.	GRUNT CONFIGURATION

* Move the grunt.js file  located in {$path}/grunt directory to {$pathgrunt}.

Where: $ pathgrunt corresponds to the grunt directory of your system.

* Next,  generate a SEFARAD binary package by typing the commands listed below:

________________________________________
                    %shell%> cd {$pathgrunt} 
                %shell%> grunt smartopendataapp 
________________________________________

### 6. RUN FUSEKI

To run fuseki, place the `fuseki` folder into a proper system path (for example, in `/opt`). To run easily a Fuseki server, run 
```
java -jar fuseki-server.jar --update --config=config.ttl /geo
```
Where `config.ttl` is the configuration file or assembler file and `/geo` is the name of the datapath. With this, Fuseki should be running in port 3030. For more information related to configuring or running a Fuseki server, see the [official manual](http://jena.apache.org/documentation/serving_data/).


* To check if the SmartOpenData app was successfully deployed, access the URL listed below:  

________________________________________
           http:/$SERVER$/demosmartopendata/index.html#/sparql/slovakiaPolygonsDemo
________________________________________

Where: 
        $SERVER$ corresponds the server in which you have installed the apache.
        /demosmartopendata/ corresponds to apache web directory used for deploy the application.

Now, you should be on the webpage shown on the next figure.