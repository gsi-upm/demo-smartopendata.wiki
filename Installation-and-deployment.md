This section explains how users can install, configure and deploy the SSODMD. Before follow this guide, please make sure you meet requirements listed in table 1. We will not describe the installation and configuration processes of each them.  However, we provide links for explaining how install and configure them just in case if you are not familiar with those technologies.

![](http://demos.gsi.dit.upm.es/smartopendata/img/table1.png)

After requirements have been accomplished, please download or clone the SSODMD package from our github repository (https://github.com/gsi-upm/demo-smartopendata/). Uncompress and move it into a folder of the www directory of your apache server.

In order to support semantic capabilities on the Geospatial data, it is necessary to use a SPARQL server supporting GEO-SPARQL standard . We will consider to use the fuseki tool.  We have a provided a customized SSODMD  version for the SmartOpenData project. This version includes a standalone, light-weight, bundle to publish information as Geospatial data. It is meant as a tool for rapid prototyping and deployment of a linked geo spatial data for the SmartOpenData project. 

Next step is to move to "fuseki" directory and run the following command:


__________________________________________________________________________________________________________________
      
                        java -jar fuseki-server.jar --update --config=config.ttl /slovakia
_________________________________________________________________________________________________________________


Note: Please consider to install the fuseki server on the same server in which you have installed your LAMP server  and try to keep the port number 3030 for deploying it. If you are planning to install the linked data visualization tool and fuseki server on different machines, please consider to check the developer configuration section.

For deploying the SSODMD, please  access to the following address:


__________________________________________________________________________________________________________________
                                      
                http:/$SERVER$/$directory_used_for_hosting_SSODMD_app$/index.html#/sparql/slovakiaPolygonsDemo
_________________________________________________________________________________________________________________
where: 

1.	**$SERVER$**  corresponds to server in which you have installed the apache and fuseki tool

2.	**$directory_used_for_hosting_SSODMD_app$**  corresponds to www used on the apache server for deploy the application.

3.	**$index.html#/sparql/slovakiaPolygonsDemo$**  default used resource value for the SSODMD app

By assuming that you installed apache and fuseki on localhost and you have used a www directory named smartodata, your link access would looks like:

__________________________________________________________________________________________________________________
      
                        http:/localhost/smartodata/index.html#/sparql/slovakiaPolygonsDemo
_________________________________________________________________________________________________________________

Now, you should be on the webpage shown on the figure 1.

![](http://demos.gsi.dit.upm.es/smartopendata/img/screenapp.png)

Figure 2. An overview of SSODMD