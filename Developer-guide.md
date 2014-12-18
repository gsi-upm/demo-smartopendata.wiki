This section offers an description about how developers can use the SSODMD for adapting geo linked data visualization features on geographical information and how they can use the framework for the inclusion of new plugin functions. This section offers a guide about how to deploy geo spatial data or create plugins from the framework. Please consider follow the following steps if you are trying to use some of the aforementioned features:

## Customizing Geo Linked Data Resources.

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


3.	Creates a variable for defining the SPARQL query to be involved in the geo spatial data representation. Include the prefix and operations that you consider needed for the query. Listing 5.15 shows an example of a SPARQL query defined on a variable named " polygonsfromSpain_query "   

________________________________________________________________________________________________
                                      
     this.get('#/sparql/slovakiaPolygonsDemo', function () {
                self.sparql = ko.observable(true);                	    
                vm.getResultsfromSPARQL();
                configuration.template.language = "English";
                configuration.template.pageTitle = "SLOVAKIAN Demo";               
               }); 
_______________________________________________________________________________________________

Listing 5: geospatial SPARQL query

4.	If you are not familiar with the SPARQL technologies and would you like to create queries in a easy-conventional way, you can use the SPARQL editor utility explained in section usage. Try to create a query by following the indications provides from the SPARQL editor functions and copy and paste the query on the variable used for defining the SPARQL query.

5.	Once the SPARQL query has been defined, the  next step is to get the results  from  the previously configured  SPARQL URL endpoint. In order to do that, it is necessary  to  create a variable which involves the SPARQL query, SPARQL URL endpoint, as well as the defined exploration point of the dataset. Listing 6 shows an example how to get results from a SPARQL query.

____________________________________________________________________
                                      
     this.get('#/sparql/slovakiaPolygonsDemo', function () {
                self.sparql = ko.observable(true);                	    
                vm.getResultsfromSPARQL();
                configuration.template.language = "English";
                configuration.template.pageTitle = "SLOVAKIAN Demo";               
               }); 
_______________________________________________________________________________________________


	