This section explains how users can install, configure and deploy the SSODMD. Before follow this guide, please make sure you meet requirements listed in table 1. We will not describe the installation and configuration processes of each them.  However, we provide links for explaining how install and configure them just in case if you are not familiar with those technologies.

![](http://demos.gsi.dit.upm.es/smartopendata/img/table1.png)


After requirements have been accomplished, please download or clone the SSODMD package from our github repository (https://github.com/gsi-upm/demo-smartopendata/). Uncompress and move it into a folder of the www directory of your apache server.

In order to support semantic capabilities on the geospatial data, it is necessary to use a SPARQL server supporting GEO-SPARQL standard . We will consider to use the fuseki tool.  We have a provided a customized SSODMD  version for the SmartOpenData project. This version includes a standalone, light-weight, bundle to publish information as geospatial data. It is meant as a tool for rapid prototyping and deployment of a linked geo spatial data for the SmartOpenData project. 


