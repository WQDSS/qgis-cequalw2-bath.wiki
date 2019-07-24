# Creating a bathimetry file for CE-QUAL-W2 in QGIS using the CE-QUAL-W2_Bathimetry plugin

## Prerequisites:
1. A raster DEM layer (preferably with no more then two numbers after the decimal point)
2. A vector line layer of all the segments in the water body. The following attributes need to be in each feature in the layer: “SEGMENT”, “ELWS”, and “FRIC”. SEGMENT must have values. The other two attributes have to be there but can remain with no value if you prefer to update the CSV file manually after it was created.
The geometry type must be “multilinestrings”. 
3. A vector polygon layer of all the segments in the water body. It must have a “SEGMENT” attribute which have to be populated. 

All layers and project need to be in the same CRS that supports metric calculation.

This plugin uses a function that was only introduced in QGIS 3.2. An earlier version will not work. 

See appendix for a suggested way to generate the two last layers

## Executing the plugin: 

You can download the plugin zip file [here](http://plugins.qgis.org/plugins/create_bathymetry/)

After installing the plugin, you can find it under plugins in CE-QUAL-W2 Bathymetry. 
* Delta Z  is the vertical layer thickness for the model. 
* Polygon layer name is the name of the layer described in “3”.
* Line layer name is the name of the layer described in “2”.
* DEM layer name is the name of the layer described in “1”
* Output CSV file is the full path and name for the generated bathymetry CSV file. For example "C:/some folder/some folder/file.csv"

Then press OK. 

## Limitations:

Missing information - In case you are missing data in the output csv file, double check the DEM no more the two numbers pass the decimal point as this is a limitation of the QGIS "zonal histogram" processing the plugin uses

Long run - On large data sets the processing time is long, leaving the QGIS program unresponsive. You can either wait for the processing to finish or divide the data to smaller parts (less segments in each run). The second option will force you to manually merge the different created files. 


## Appendix: Creating the vector layers:
Prerequisites: GRASS GIS tools are installed as well with QGIS.  Digitizing tools plugin is also installed. 

You can download a [video](wiki/images/plugin_instructions.mp4) that show how to do it. 

You should have a layer of a single line for each branch of the water body. 
This can be retrieved in many ways, either manually or by using an automatic GIS tool to extract the line or by using an existing layer and cleaning up the part that are not needed. 

![text](wiki/images/1.png)
_Example of two branches, with a DEM layer in the background_

As a first step you should split it up according to the desired segment length. For this the easiest is to use GRASS “v.split” tool from the processing toolbox (Processing → Toolbox). 

The above example was split every 50 meters: 

![text](wiki/images/2.png)

_Parameters to enter_

The created layer will be called “Split by length”. Now wen need to transform it’s geometry. From the Processing Toolbox we need to run “Convert geometry type”. Convert “Split by length” to “Multilinestrings”. A layer called “Converted” will appear. 

In order to see the different segments change the Symbology in the layer properties. 

![text](wiki/images/3.png)
_Setup to show segments (unchecked repeat arrow)_

You delete the last split as it will probably be in a different length. This means the digitization of side branches need to be from main branch and up. Or use the “Flip line tool” from the “Digitizing tools” plugin

In the properties source fields add “SEGMENT”, “ELWS”, and “FRIC” in the types shown below.

![text](wiki/images/4.png) 
_Needed fields_

For each segment add the appropriate values (ELWS and FRIC can stay empty, but the field must exist) 

In the layer properties, you can show the labels and check your work.

![text](wiki/images/5.png)

Now we finished creating the line layer and you have something like this:

![text](wiki/images/6.png)

Next we will work on creating the polygon layer. 

Create a new polygon layer with a single field called “SEGMENT”.

![text](wiki/images/7.png)

Draw a polygon around the water body and in the layer properties → Symbology → change the Opacity to a low number so you can still see the DEM below. 

![text](wiki/images/8.png)

Create another line layer and and cross the polygon in each segment border such that the line is crossing the segments in your desired angle. You can have more then one line but it is more work later on.

![text](wiki/images/9.png)

Use the “Digitizing tools” plugin to cut the polygon by the line  ![text](wiki/images/10.png)

Update the correct segment number in the SEGMENT field of the polygon layer for each of the segments.

![text](wiki/images/11.png)

Now you are ready to run the plugin.