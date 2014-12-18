Once the SODMD has been deployed, it is possible to use different functions from this tool, among those:  

## Faceted browsing filtering capabilities

Faceted browser utility offers users an interesting and useful feature for applying multiple filtering options on geo spatial data. Thus, they can explore  the geo spatial data with a high level description of classes and properties. This feature able users to choose the facets and properties that they need to show on a map.  Thus, users can visualize nature reserves, natural monuments and site of community importance  for protected areas in Slovakia.

Faceted browsing capabilities can be applied by using an accordion layout element, which offers a set of linked tag cloud widgets related to the geo spatial data properties. Filter option is activated just by doing click on some of them. When user makes click on a facet, it is immediately  activated and changes are showed on the map. One important feature of this function is the ability to apply filtering options on properties previously filtered. Thus, when a user apply a filtering option on a property, it is possible to continue applying filtering capabilities on properties by keeping the "restrictions" and relations between them.  Every time that a filtering capability is applied, it is showed on the map. Figure 1 shows a view when a user has applied the filter option on the following attributes: national parks whose designationScheme is natura2000 and whose protection cassification is natureConservation.

![](http://demos.gsi.dit.upm.es/smartopendata/img/screenapp1.png)


## SPARQL query editor 

This feature allows users to use an human-readable SPARQL editor for generating geo linked data queries. It is basically an editor in which users can customize SPARQL queries according to a defined set of geo spatial parameters. This service provides a simple syntax highlighted text area, bundled with features such as auto completion, and the option to query SPARQL endpoints. Thus, a non-advanced user can edit his own query with the assistance of the application. Figure 2 shows the SPARQL editor. 
 
![](http://demos.gsi.dit.upm.es/smartopendata/img/SPARQLEditor.png)

Figure 1. SPARQL editor


Just for explaining how users can use this features,  we will assume the case in which a user needs to visualize an specific query for showing all the nationals parks located on Slovakia and whose designationScheme is "ICUN".  

The first step to make it, is to select and choose the properties to be involved on the query. There is a combo utility which load different properties and parameters from the Slovakian dataset. Thus, users can combine different options for creating and generating SPARQL queries. In this case, the SPARQL editor process the parameters specified by users and execute an operation for generating a template for  the SPARQL query. That is, to include the name spaces and  the needed SPARQL operations. Figure 2 shows the query generated for the aforementioned case. The generated SPARQL query can be used and downloaded in different formats and representations. As we can see, this function enable users to generate and customize Geospatial queries in easy and contextual way even if users are not skilled about SPARQL language. Thus, it is possible to use the generated queries for included them as a part of the visualization process . This process will be explained in the developer section.