This section explains how to use and configure widget features on the SmartOpenData application. SEFARAD provides users the capability to create own widgets without being worried about they are going to display the correct information. Thanks to the Knockout.js framework,  it is really easy to develop widgets without consider how the filtered data and updating mechanisms can be instanced. To deploy the SmartOpenData application by using a map widget please follow the steps described below.

### 1.	CONFIGURATING THE SEFARAD TOOL AND FUSEKI SERVER

* Configure the fuseki server, the SEFARAD tool and grunt utility by following the procedures explained in steps 2, 3 and 4 of section [_detailed installation_](https://github.com/gsi-upm/demo-smartopendata/wiki/Detailed-Installation).

### 2.	CREATING A MAP WIDGET

Create a file named smartopendatawidget.js in the {$path}/demo-smartopendata/d3 directory and make the following changes:

* Create  a section named general configuration by adding a description for  the type and  widget category. Next listing shows the values to be included.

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
