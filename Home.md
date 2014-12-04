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
