![Logo](http://demos.gsi.dit.upm.es/smartopendata/img/github.png)

## **Introduction**

SmartOpenData map demo (SODMD) is a Linked geospatial data visualization tool based on the [SEFARAD](https://github.com/gsi-upm/Sefarad) tool, which enables users to manipulate and represent spatial data for the [SmartOpenData](http://www.smartopendata.eu) (SOD) European project. SODMD provides users a faceted browsing utility able to apply filtering capabilities from different geographical description resources. Furthermore, SODMD provides an utility  for creating and processing  human-readable SPARQL queries which can be used as geo linked data representations. Our default SODMD experiment uses data from [Slovak Environment Agency](http://www.sazp.sk/public/index/index.php?lang=en) (SEA). 

We are using a dataset that contains 42770 RDF descriptions about protected parcels in Slovakia. SODMD is able to manipulate and represent different kind of geo-spatial data that  follows the OGC standard, in particular the [GEO-SPARQL](http://www.opengeospatial.org/standards/geosparql) standard.

## **Installation Instructions**

Before deploy the SODMS app, please make sure you meet the following requirements:

We assume you are familiar with those technologies. However, we provides links that explain how install and configure them just in case if you are not familiar with those technologies.

1. PHP

http://php.net/manual/en/install.php

2. Mongo DB

http://docs.mongodb.org/manual/installation/

3. Grunt

http://gruntjs.com/installing-grunt

4. Apache server

http://httpd.apache.org/docs/2.2/install.html

5. Java JDK

https://docs.oracle.com/javase/7/docs/webnotes/install/


Once you have accomplished the aforementioned requirements, download or clone the master SODMS package from our [github repository](https://github.com/gsi-upm/demo-smartopendata). Uncompress it and move it to the www directory of your apache server.

6. SPARQL server supporting GEO-SPARQL operations (fuseki)

This is a standalone, light-weight, bundle to publish information as geospatial data from the smart open data project. It is meant as a tool for rapid prototyping and deployment of a linked geo spatial data for the SOD project. 

Move to /fuseki directory and run the following command:  

         java -jar fuseki-server.jar --update --config=config.ttl /slovakia

Note: Please consider install the fuseki server on the same server in which you have installed your LAMP server and try to keep the port number 3030 for deploying it. If you are planning to install the SODMS app and fuseki server on different machines, please consider to check the configuration section. 

Now, you are ready for deploying the SODMS application on your server!. Try to access to the following address:

           http:/$SERVER$/$directory_used_for_hosting_SODMS_app$/index.html#/sparql/slovakiaPolygonsDemo


## **Usage**

Once you have deployed the SODMS app, you can use the different utilities provided by the SODMD app:

1. **Faceted browsing filtering capabilities**: It is possible to use a filter option for showing protected areas in slovakia according to different criteria such as:

   a. Designation scheme

   b. Protection classification

   c. Designation

   d. Site designation

   e. LocalId

Faceted browsing utility also provides a option for showing the geospatial data inside a table, users can apply filtering capabilities on results.

2. **SPARQL query editor**: Users can use an  human-readable SPARQL editor for generating geo linked data representations and show them on maps. It is basically an editor in which users can customize SPARQL queries according to a defined set of geo spatial parameters. SPARQL editor is able to generate a SPARQL result from a predefined SPARQL URL endpoint.

## **Configuration**

**### Data Configuration**

If you are planning to deploy your own geo spatial data on our app it is possible, yes you can!. Please follow the following steps in order to reach it:

1. The first step that you need to do, is to apply a set of special configuration on the fuseki server:

a. Move to fuseki directory and edit the file named config.ttl.

b. Consider to create a service definition by specifying one of them on the section fuseki:services. Try to adapt a configuration for your geo spatial data source : RDF, n3 or ttl file. 
   
In order to show an example, we will assume the creation of a service named #service2

      fuseki:services (
                       <#service1>
                       <#service2>
                      ) .

c. Once you have specified a service, it is neccesary to define some features:

	<#service2> rdf:type fuseki:Service ;
            fuseki:name                     "slovakia" ;   // it is the name of service, it is the point of the  exploration for the dataset
            fuseki:serviceQuery             "query" ;      // type of provided service
            fuseki:serviceReadGraphStore    "get" ;        // method to use to query the graph
            fuseki:dataset                  <#slovakia> ;  // specify  a link service data set 

d. Once you have defined the aforementioned parameters it is neccesary to specify some descriptions for the link service data set:

     <#slovakia>    rdf:type ja:RDFDataset ;
        rdfs:label "Slovakia" ;                                              //  it is just a label
        ja:defaultGraph 
          [ rdfs:label "Open Smart Data Demo" ;                              //  just another label
            a ja:MemoryModel ;
	    	        ja:graphName  <http://opensmart.gsi.dit.upm.es/osdata> ; //  name for a graph IRI
             ja:content [ja:externalContent <file:Data/slovakia.rdf> ] ;      //  location of your semantic linked geo spatial data. 
          ] ;
         .	  // please consider to keep this point at the last line of the link service data set definition. 

You can check the complete example [here](http://demos.gsi.dit.upm.es/smartopendata/fuseki/conf/wiki/config.ttl)

Your data is ready to use. Now we need to apply a simple modification on the code core:

**### App Configuration**

2. The second step is to make a simple modification on the code core:

Go to the www directory in which you have installed the SODMS app, browse for folder /src/js/, once you  are located it, please edit the mvvm.js file by applying the following  indications:  

a. Look for the route method in order to add a new url route on the app. It allows users to define the url resource to be explored for end users, i.e: 

     http://demos.gsi.dit.upm.es/smartopendata/index.html#/sparql/slovakiaPolygonsDemo

Basically you need to define a resource for the url route, something like this :  "/sparql/slovakiaPolygonsDemo"

        this.get('#/sparql/slovakiaPolygonsDemo', function () {
                     
					// this method allows .... ruben.........
                    self.sparql = ko.observable(true);
					// this method allows to control the results from the SPARQL query 
                    vm.getResultsfromSPARQL();
					// Currently our SODMD app is supporting the i18n standard, users can configure the option for English or Spanish language
                    configuration.template.language = "English";
					// Just a simple title for the app 
                    configuration.template.pageTitle = "SLOVAKia Demo";
                });   

