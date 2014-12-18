![Logo](http://demos.gsi.dit.upm.es/smartopendata/img/logoSmartOpenData.png)

## **Introduction**

SmartOpenData map demo (SODMD) is a Linked geospatial data visualization tool based on the [SEFARAD](https://github.com/gsi-upm/Sefarad) tool, which enables users to explore and represent spatial data for the [SmartOpenData](http://www.smartopendata.eu) (SOD) European project. SODMD provides users a faceted browsing utility able to apply filtering capabilities from different geographical description resources. Furthermore, SODMD provides an utility  for creating and processing  human-readable SPARQL queries which can be used as geo linked data representations. Our default SODMD experiment uses data from [Slovak Environment Agency](http://www.sazp.sk/public/index/index.php?lang=en) (SEA). 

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
                    self.sparql = ko.observable(true);
                    vm.getResultsfromSPARQL();
                    configuration.template.language = "English";
                    configuration.template.pageTitle = "SLOVAKia Demo";
                });   
b. Once you have defined the aforementioned method, you need to create the getResultsfromSPARQL() method by applying the following instructions:

  a. Create a variable for defining the SPARQL query by using the PREFIX and operations that you consider needed for you query. It is according to the dataset that you have configured previously on the data configuration section. For instance:
   
       var polygonsfromSpain_query = 'PREFIX drf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> PREFIX j.0:     <http://inspire.jrc.ec.europa.eu/schemas/gn/3.0/> PREFIX j.1: <http://inspire.jrc.ec.europa.eu/schemas/ps/3.0/>    PREFIX j.2: <http://inspire.jrc.ec.europa.eu/schemas/base/3.2/> PREFIX j.3:   <http://www.opengis.net/ont/geosparql#> SELECT * WHERE { SERVICE <http://localhost:3030/slovakia/query> { ?res   j.3:hasGeometry ?fGeom . ?fGeom j.3:asWKT ?fWKT . ?res j.1:siteProtectionClassification ?spc  . ?res   j.1:LegalFoundationDate ?lfd .   ?res j.1:LegalFoundationDocument ?lfdoc .  ?res j.1:inspireId ?inspire . ?inspire   j.2:namespace ?namespace . ?inspire j.2:namespace ?localId . ?res j.1:siteDesignation ?siteDesignation .  ?  siteDesignation j.1:percentageUnderDesignation ?percentageUnderDesignation . ?siteDesignation j.1:designation ?  designation . ?siteDesignation j.1:designationScheme ?designationScheme . } } LIMIT 10';

if you are not familiar with the SPARQL technologies and would like to create query from your dataset in a easy-conventional way, you can use the SPARQL editor utility explained in section usage. Try to create a query by following the indications provides from the SPARQL editor functions and copy the query on the variable used for defining the SPARQL query. 

  b.  Once you have defined the SPARQL query, the next step is to use it for getting the results from the SPARQL URL endpoint that you have configured previously.  It is necessary to create a variable in which you involves the query and SPARQL URL endpoint, the defined query and the point of the exploration that you have defined for the dataset. For instance:

    var connection = 'http://alpha.gsi.dit.upm.es:3030/slovakia/query?query=' + encodeURIComponent(polygonsfeuro_query);

where

    http://alpha.gsi.dit.upm.es:3030/ is the previously configured SPARQL URL endpoint
    /slovakia/                        is the point of the exploration that you have defined in data configuration section
    query?query='                     is the method used for fuseki to execute the SPARQL query, please consider does not change it. 
    + encodeURIComponent(polygonsfromSpain_query);    method to encode the query previously defined.
    
   c. Next, you need to define a method for establish the connection, we recommend to use the XMLHttpRequest method from Javascript API. You can try alternative solution like Ajax callings. You can use the following piece of code :
    
      var req = new XMLHttpRequest();
        req.open("GET", temporal, true);
        var params = encodeURIComponent(polygonsfromSpain_query);
        req.setRequestHeader("Content-type", "application/x-www-form-urlencoded");
        req.setRequestHeader("Accept", "application/sparql-results+json");
        req.setRequestHeader("Content-length", params.length);
        req.setRequestHeader("Connection", "close");
        req.send();
        req.onreadystatechange = function() {
            if (req.readyState == 4){
                if (req.status == 200) {
                    //console.log(req.responseText);
                    var res = eval ("(" + req.responseText + ")");
                    var data = JSON.stringify(res.results.bindings);
                    ko.mapping.fromJSON(data, self.viewData);
                    updateWidgets(true);
                } else {
                }
            }
        };

Please consider to keep the use of the ko.mapping  and updateWidgets methods from the JSON response. 

   d. The next step is to create and configure widgets for applying filtering capabilities on the results from the SPARQL query. It is basically an procedure in which the variables / field got from the SPARQL query are involved in a filtering function by using widgets components. Our  SODMD app use a function from the SEFARAD core to implement it. For adding a SPARQL variable for the filtering capabilities it is necessary to instances the templateWidgetsLeft.push method by applyting the following indications:

    templateWidgetsLeft.push({
                        id: 1,
                        title: 'Protection Classification',
                        type: 'tagcloud',
                        field: 'spc',
                        collapsed: false,
                        query: '',
                        value: [],
                        values: [],
                        limits: '',
                        layout: 'horizontal',
                        showWidgetConfiguration: false,
                        help: ''
        });
	
It is possible to add more widgets are you likes. 

Important notes: 
	
  1. Every widget needs to use a different id.
  2. You can use different kind of the widgets representation. Among those: "tagcloud", "" and "".
  3. It is necessary to specific the name of the field that you need to include on the widget.  The field on the last example is just called "spc".

The final step is to use the load function for updating in real time the changes applied from the widgets filtering utility to map.  inside this method, please consider to include the following calling 

     openLayers.render("Right");

You can check our provided mvvm.js file for following the structure for the creation of  a new route resource and its configuration.

You can check other interestings demo app created by using the aforementioned methods:

http://demos.gsi.dit.upm.es/sefarad-new/restaurantes/build/index.php#/sparql/restaurantsDemo

For more information contact us through: http://gsi.dit.upm.es