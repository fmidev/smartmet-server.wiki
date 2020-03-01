# SmartMet Server
SmartMet Server is a data and product server for MetOcean data. It provides a high capacity and high availability server for processing and visualisation. The server is written in C++. Since 2008 it has been in heavy duty operational use by the Finnish Meteorological Institute FMI. 

The server can read input data from various sources:
* GRIB (1 and 2) 
* NetCDF
* SQL database
* FMI querydata format

The server provides several output interfaces:
* WMS 1.3.0
* WFS 2.0
* Several custom interface
and several output formats:
* JSON
* XML
* ASCII
* HTML
* SERIAL
* GRIB1
* GRIB2 
* NetCDF
* Raster images

The server is INSPIRE compliant. It is used for FMI data services and product generation. It's been operative since 2008 and used for FMI Open Data Portal since 2013.

The server is especially good for extracting weather data and generating products based on gridded data (GRIB and NetCDF). The data is extracted and products generating always on-demand. 

## Server Structure

![](https://github.com/fmidev/smartmet-server/blob/master/SmartMet_Structure.png "Server structure")

SmartMet Server consists of the following components:

<table>
<tr>
<th>Component</th><th>Description</th><th>Source Code</th>
</tr>
<tr valign="top">
<td>qdtools         </td><td>Helper programs to handle underlying data          </td><td> <a href="https://github.com/fmidev/smartmet-qdtools/wiki">https://github.com/fmidev/smartmet-qdtools</a> </td></tr>
<tr valign="top">
<td> Libraries       </td><td>Libraries required to run programs and the server </td><td> https://github.com/fmidev/smartmet-library-spine<br>
     		     				    		     	 		  https://github.com/fmidev/smartmet-library-newbase<br>
											  https://github.com/fmidev/smartmet-library-macgyver<br>
											  https://github.com/fmidev/smartmet-library-gis<br>
											  https://github.com/fmidev/smartmet-library-giza<br>
											  https://github.com/fmidev/smartmet-library-locus<br>
											  https://github.com/fmidev/smartmet-library-regression<br>
											  https://github.com/fmidev/smartmet-library-imagine</td>
</tr
<tr valign="top">
<td>Server          </td><td>The server daemon itself                          </td><td> <a href="https://github.com/fmidev/smartmet-server/wiki">https://github.com/fmidev/smartmet-server</a>  </td>
</tr>
<tr valign="top">
<td>Engines         </td><td>Common modules with a state                       </td><td> <a href="https://github.com/fmidev/smartmet-engine-geonames/wiki">https://github.com/fmidev/smartmet-engine-geonames</a><br>
											 <a href="https://github.com/fmidev/smartmet-engine-sputnik/wiki">https://github.com/fmidev/smartmet-engine-sputnik</a><br>
											 <a href="https://github.com/fmidev/smartmet-engine-querydata/wiki">https://github.com/fmidev/smartmet-engine-querydata</a><br>
											 <a href="https://github.com/fmidev/smartmet-engine-observation/wiki">https://github.com/fmidev/smartmet-engine-observation</a><br>
											 https://github.com/fmidev/smartmet-engine-contour<br>
											 https://github.com/fmidev/smartmet-engine-gis </td>
</tr>
<tr valign="top">
<td>Plugins         </td><td>Plugins providing interfaces to clients           </td><td> <a href="https://github.com/fmidev/smartmet-plugin-timeseries/wiki/Smartmet-plugin-timeseries">https://github.com/fmidev/smartmet-plugin-timeseries</a><br>
											  <a href="https://github.com/fmidev/smartmet-plugin-meta/wiki/Smartmet-plugin-meta">https://github.com/fmidev/smartmet-plugin-meta</a><br>
											  <a href="https://github.com/fmidev/smartmet-plugin-frontend/wiki/Smartmet-plugin-frontend">https://github.com/fmidev/smartmet-plugin-frontend</a><br>
											  <a href="https://github.com/fmidev/smartmet-plugin-wfs/wiki/Smartmet-plugin-wfs">https://github.com/fmidev/smartmet-plugin-wfs</a><br>
											  <a href="https://github.com/fmidev/smartmet-plugin-wms/wiki/Smartmet-plugin-wms">https://github.com/fmidev/smartmet-plugin-wms</a><br>
											  <a href="https://github.com/fmidev/smartmet-plugin-autocomplete/wiki/Smartmet-plugin-autocomplete">https://github.com/fmidev/smartmet-plugin-autocomplete</a><br>
											  <a href="https://github.com/fmidev/smartmet-plugin-backend/wiki/Smartmet-plugin-backend">https://github.com/fmidev/smartmet-plugin-backend</a><br>
											  <a href="https://github.com/fmidev/smartmet-plugin-download/wiki/Smartmet-plugin-download">https://github.com/fmidev/smartmet-plugin-download</a><br>
											  <a href="https://github.com/fmidev/smartmet-plugin-admin/wiki/Smartmet-plugin-admin">https://github.com/fmidev/smartmet-plugin-admin</a> </td>
</tr>
</table>

## Licence
The server is published with MIT-license.

## How to contribute
Found a bug? Want to implement a new feature? Your contribution is very welcome!

Small changes and bug fixes can be submitted via pull request. In larger contributions, premilinary plan is recommended (in GitHub wiki). 

Contributor License Agreement CLA is required in order to contribute. Please contact us for more information!

## Documentation
Each module is documented in module [module wiki](../wiki). 

## Communication and Resources
You may contact us thru the following channels:
* Email: beta@fmi.fi
* Facebook: https://www.facebook.com/fmibeta/
* GitHub: [issues](../issues)

Other resources which may be useful:
* Presentation about the server: http://www.slideshare.net/tervo/smartmet-server-providing-metocean-data
* Our public web pages (in Finnish):  http://ilmatieteenlaitos.fi/avoin-lahdekoodi
