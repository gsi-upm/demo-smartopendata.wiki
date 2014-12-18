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

