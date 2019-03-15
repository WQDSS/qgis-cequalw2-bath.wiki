# Creating a bathimetry file for CE-QUAL-W2 in QGIS using the CE-QUAL-W2_Bathimetry plugin

## Prerequisites:
1. A raster DEM layer
2. A vector line layer of all the segments in the water body. The following attributes need to be in each feature in the layer: “SEGMENT”, “ELWS”, and “FRIC”. SEGMENT must have values. The other two attributes have to be there but can remain with no value if you prefer to update the CSV file manually after it was created.
The geometry type must be “multilinestrings”. 
3. A vector polygon layer of all the segments in the water body. There is only one acceptable attribute  “SEGMENT” which have to be populated. No additional attributes are allowed.

All layers and project need to be in the same CRS that supports metric calculation.

This plugin uses a function that was only introduced in QGIS 3.2. An earlier version will not work. 

See appendix for a suggested way to generate the two last layers

## Executing the plugin: 
After installing the plugin, you can find it under plugins in CE-QUAL-W2 Bathymetry. 
* Delta Z  is the vertical layer thickness for the model. 
* Polygon layer name is the name of the layer described in “3”.
* Line layer name is the name of the layer described in “2”.
* DEM layer name is the name of the layer described in “1”
* Output CSV file is the full path and name for the generated bathymetry CSV file. For example "C:/some folder/some folder/file.csv"

Then press OK. 

## Appendix: Creating the vector layers:
Prerequisites: GRASS GIS tools are installed as well with QGIS.  Digitizing tools plugin is also installed. 

You should have a layer of a single line for each branch of the water body. 
This can be retrieved in many ways, either manually or by using an automatic GIS tool to extract the line or by using an existing layer and cleaning up the part that are not needed. 

![](https://github.com/WQDSS/qgis-cequalw2-bath/blob/master/wiki_images/1.png)
_Example of two branches, with a DEM layer in the background_

As a first step you should split it up according to the desired segment length. For this the easiest is to use GRASS “v.split” tool from the processing toolbox (Processing → Toolbox). 

The above example was split every 50 meters: 

![](https://github.com/WQDSS/qgis-cequalw2-bath/blob/master/wiki_images/2.png)

_Parameters to enter_

The created layer will be called “Split by length”. Now wen need to transform it’s geometry. From the Processing Toolbox we need to run “Convert geometry type”. Convert “Split by length” to “Multilinestrings”. A layer called “Converted” will appear. 

In order to see the different segments change the Symbology in the layer properties. 

![](https://github.com/WQDSS/qgis-cequalw2-bath/blob/master/wiki_images/3.png)
_Setup to show segments (unchecked repeat arrow)_

You delete the last split as it will probably be in a different length. This means the digitization of side branches need to be from main branch and up. Or use the “Flip line tool” from the “Digitizing tools” plugin

In the properties source fields add “SEGMENT”, “ELWS”, and “FRIC” in the types shown below.

![](https://github.com/WQDSS/qgis-cequalw2-bath/blob/master/wiki_images/4.png) 
_Needed fields_

For each segment add the appropriate values (ELWS and FRIC can stay empty, but the field must exist) 

In the layer properties, you can show the labels and check your work.

![](https://github.com/WQDSS/qgis-cequalw2-bath/blob/master/wiki_images/5.png)

Now we finished creating the line layer and you have something like this:

![](https://github.com/WQDSS/qgis-cequalw2-bath/blob/master/wiki_images/6.png)

Next we will work on creating the polygon layer. 

Create a new polygon layer with a single field called “SEGMENT”.

![](https://github.com/WQDSS/qgis-cequalw2-bath/blob/master/wiki_images/7.png)

Draw a polygon around the water body and in the layer properties → Symbology → change the Opacity to a low number so you can still see the DEM below. 

![](https://github.com/WQDSS/qgis-cequalw2-bath/blob/master/wiki_images/8.png)

Create another line layer and and cross the polygon in each segment border such that the line is crossing the segments in your desired angle. You can have more then one line but it is more work later on.

![](https://github.com/WQDSS/qgis-cequalw2-bath/blob/master/wiki_images/9.png)

Use the “Digitizing tools” plugin to cut the polygon by the line  ![](https://github.com/WQDSS/qgis-cequalw2-bath/blob/master/wiki_images/10.png)

Update the correct segment number in the SEGMENT field of the polygon layer for each of the segments.

![](https://github.com/WQDSS/qgis-cequalw2-bath/blob/master/wiki_images/11.png)

Now you are ready to run the plugin.