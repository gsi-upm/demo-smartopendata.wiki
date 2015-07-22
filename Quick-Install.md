We provide a preconfigured package for the SmartOpenData project. This version includes a standalone and light-weight bundle package to publish geo-linked data. It is meant as a tool for rapid prototyping and deployment of a linked geo spatial data for the SmartOpenData project. Please follow the steps described below:

1.	Download or clone the SmartOpenData master package from our github repository and uncompress it. A zip file containing all the necessary files is located in [here](https://lab.gsi.dit.upm.es/SmartOpenDataDemoBundle/demo-smartopendata-bundled-package.zip).

2.	Run the install script by typing the commands listed below: 

________________________________________
           %shell%>        cd demo-smartopendata-bundled-package/bin 
           %shell%>       ./allinone.sh --config ../allinonebundle.conf
________________________________________

3.	To check if the SmartOpenData app was successfully deployed, access the URL listed below: 

________________________________________
           http:/localhost/index.html#/sparql/slovakiaPolygonsDemo
________________________________________

Now, you should be on the webpage shown in the following picture.

