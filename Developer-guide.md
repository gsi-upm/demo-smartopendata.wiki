# This section offers an description about how developers can use the SSODMD for adapting geo linked data visualization features on geographical information and how they can use the framework for the inclusion of new plugin functions. This section offers a guide about how to deploy geo spatial data or create plugins from the framework. Please consider follow the following steps if you are trying to use some of the aforementioned features:

# Customizing Geo Linked Data Resources.

SSODMD enables user to adapt different Geospatial linked data resources to be represented with visualization features. To adapt linked Geospatial data on SSODMD involves two important process: (1) data configuration and  (2) configuration processes.

## Data configuration

This section explains how developers can include geo linked data resources on the SSODMD. Data configuration process involves a set of procedures in which some code adaptations are needed on the fuseki server configuration.  One of them, is to include  a service definition for every defined services.  The first step is to edit the config.ttl file, which is located on "fuseki" folder. Look for the "fuseki" service tag and add a name for your service. Basically, it is a process for defining a name for identifying the new one data source resource. Listing 1 shows an example  about how users can add services definition on the  "fuseki:service" tag section. 

________________________________________________________________________________________________
                                      
     fuseki:services (
                   <#service1>
                   <#service2>
                  ) 

_________________________________________________________________________________________________________________

Listing 1: Adding a new service on fuseki configuration

Once the name service has been defined,  a set of definitions are required. Among those, to define features related to querying model and storing model.   Listing 2 shows an example  about attributes used for a service definition. This example is using default values.  

________________________________________________________________________________________________
                                      
        <#service2> rdf:type fuseki:Service ;
        fuseki:name                     "slovakia" 
        fuseki:serviceQuery             "query" ;      
        fuseki:serviceReadGraphStore    "get" ;                
        fuseki:dataset                  <#slovakia> ; 

_________________________________________________________________________________________________________________

Listing 2:  Service specification on fuseki configuration


The next step, is to specify a set of descriptions related to mentioned dataset (<#slovakia>). This process  involves descriptions about how dataset can be named, queried and stored.  Listing 3 shows an example of some attributes defined for data services configuration. 

________________________________________________________________________________________________
                                      
     <#slovakia>    rdf:type ja:RDFDataset ;
    rdfs:label "Slovakia" ;                                                   
    ja:defaultGraph 
      [ rdfs:label "Open Smart Data Demo" ;                              
        a ja:MemoryModel ;
                ja:graphName  <http://opensmart.gsi.dit.upm.es/osdata> ; 
         ja:content [ja:externalContent <file:Data/slovakia.rdf> ] ;     
      ] ;
     . 
_________________________________________________________________________________________________________________

Listing 3: Dataset service configuration

Save the changes on config.ttl file. The data is ready to use. Now, some modifications on the code are needed:  

## Data configuration visualization

This section explains how developers can visualize the geo linked data resources  previously configured. In order to reach it,  some code modifications are needed.  After to move to "/src/js " folder  and edit the mvvm.js  file, please consider to apply the following set of indications:


1.	Look for the route method and specific a new resource for the url route of your data. This procedure allows users to define the url resource to be explored for end-users. Basically, it is a process in which a resource is defined for a url route, that is, a url point access. It can be a resource something like this: "/sparql/slovakiaPolygonsDemo". Please consider to create a get method that involves the resource and other options configurations. Listing 4 shows an example about it.   

________________________________________________________________________________________________
                                      
     this.get('#/sparql/slovakiaPolygonsDemo', function () {
                self.sparql = ko.observable(true);                	    
                vm.getResultsfromSPARQL();
                configuration.template.language = "English";
                configuration.template.pageTitle = "SLOVAKIAN Demo";               
               }); 
_______________________________________________________________________________________________

Listing 4: Dataset service configuration


2.	After to create the aforementioned get method, the next step is to define the getResultsfromSPARQL() method by applying the following instructions:  


3.	Creates a variable for defining the SPARQL query to be involved in the geo spatial data representation. Include the prefix and operations that you consider needed for the query. Listing 5 shows an example of a SPARQL query defined on a variable named " polygonsfromSpain_query "   

________________________________________________________________________________________________
                                      
     var polygonsfromSpain_query = '

PREFIX drf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> PREFIX j.0:     <http://inspire.jrc.ec.europa.eu/schemas/gn/3.0/>    PREFIX j.1: <http://inspire.jrc.ec.europa.eu/schemas/ps/3.0/>    PREFIX j.2: <http://inspire.jrc.ec.europa.eu/schemas/base/3.2/>  PREFIX j.3:   <http://www.opengis.net/ont/geosparql#> 

SELECT * 
WHERE 
  {  SERVICE <http://localhost:3030/slovakia/query> 
    {  ?res   j.3:hasGeometry ?fGeom . 
   	  ?fGeom j.3:asWKT ?fWKT . 
       ?res j.1:siteProtectionClassification ?spc  . 
       ?res   j.1:LegalFoundationDate ?lfd .   
       ?res j.1:LegalFoundationDocument ?lfdoc .  
       ?res j.1:inspireId ?inspire . 
       ?inspire j.2:namespace ?namespace . 
       ?inspire j.2:namespace ?localId . 
       ?res j.1:siteDesignation ?siteDesignation .  
       ?siteDesignation j.1:percentageUnderDesignation    ?percentageUnderDesignation . 
       ?siteDesignation j.1:designation ?  designation . 
       ?siteDesignation j.1:designationScheme ?designationScheme . 
     } 
   }   LIMIT 10';


_______________________________________________________________________________________________


Listing 5: geospatial SPARQL query

4.	If you are not familiar with the SPARQL technologies and would you like to create queries in a easy-conventional way, you can use the SPARQL editor utility explained in section usage. Try to create a query by following the indications provides from the SPARQL editor functions and copy and paste the query on the variable used for defining the SPARQL query.

5.	Once the SPARQL query has been defined, the  next step is to get the results  from  the previously configured  SPARQL URL endpoint. In order to do that, it is necessary  to  create a variable which involves the SPARQL query, SPARQL URL endpoint, as well as the defined exploration point of the dataset. Listing 6 shows an example how to get results from a SPARQL query.

________________________________________________________________________________________________
                                      
     var connection = 'http://alpha.gsi.dit.upm.es:3030/slovakia/query?query=' + encodeURIComponent(polygonsfeuro_query);
_______________________________________________________________________________________________

Listing 6: defining a variable for consuming geo spatial data


6.	Next, it is necessary to define a method for establish the connection, we recommend to use the XMLHttpRequest method from JavaScript API. Also, it is possible to use alternative solution like Ajax callings. Listing 7 shows an example how to implement a function for consuming the Geospatial data.

________________________________________________________________________________________________
                                      
     var connection = 'http://alpha.gsi.dit.upm.es:3030/slovakia/query?query=' + encodeURIComponent(polygonsfeuro_query); var req = new XMLHttpRequest();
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

_______________________________________________________________________________________________

Listing 7: JavaScript function to consume Geospatial data


In order to keep the relation between the Geospatial data and filtering capabilities, please consider to include the JSON response inside the  ko.mapping.fromJSON variable. We should not worry about obtaining the filtered data and updating the widget when a new facet is selected thanks to Knockout framework. By using this approach, it is possible to adopt an strategy for updating in real time the changes produced on the Geospatial data every time a filtering task is made.

The Geospatial data is ready to be visualized . Now, it is necessary to adapt some configurations are needed for widget generation.

# Widget configuration


The next step is to create and configure widgets for applying filtering capabilities on the attributes achieved from the SPARQL query. It is basically an procedure in which a filtering function is involved to be applied on the aforementioned attributes. For adding SPARQL attributes to filter capabilities, it is necessary to instance the templateWidgetsLeft.push method. Three of the most important values to be configured are: i) id. Every widget needs to use a different id , ii) type. it is possible to use different kind of widget representation. Among those:  "tagcloud", "" and "scroll". and iii) field. It is necessary to specific the name of the  SPARQL field to be included on the widget. Listing 8 shows an example how to specific a tagcloud widget for data filtering.

________________________________________________________________________________________________
                                      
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

_______________________________________________________________________________________________

Listing 8: Configuring a widget for data filtering feature

The final step is to use the load function for updating in real time the changes applied from the widgets filtering utility to map. inside this method, please consider to include the following calling:


________________________________________________________________________________________________
                                      
                              openLayers.render("Right");
_______________________________________________________________________________________________

You can check our provided mvvm.js file for following the structure for the creation of a new route resource and its configuration.