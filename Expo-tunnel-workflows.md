Various complex processes that probably need to be automated, but haven't been

### Reimporting onto new centreline
This makes sure your surveys are in the right position in a consistent coordinate frame
1. Open tunnel and then File | Open Survex/Topo and select loser/all.svx
1. Enable Action | [X] Allow Delete Centrelines
1. Select and delete centrelines that joint the survey you are drawing up to the whole of the rest of the survey
1. Select a centreline on the survey you want to keep, click on "Component" twice, then click Delete
1. You can now use your centreline for drawing and importing onto
1. If you are importing a big survey (eg tunnocksdeep) it can take up to 20 minutes.  Try and batch up a set of "toimports" and then do the merging all at once. 

### Generating GEOTIFF
This gives a file you can drop into QGIS and create finished maps
1. Open tunnel with lots of memory 
1. Open the tunnel file of the cave (it should be based on a centreline that has a position in it)
1. Go to the "img" tab and use the dropdown to select "Subset colours"
1. Click on "Update Node Z", "Update Areas", "Update Symbols", "Detail render"
1. Go to "print" tab and set: dots/inch to "600" and hit return, set ESPGcode to "EPSG:32633", Click [X] Transparent, Dropdown select "Full draw"; then click on PNG button.
1. Find the Geotiff file in same directory as the png file you generated.  (It was made by running gdal_translate on the command line)
1. Check it works by dragging into QGIS with a 10m terrain background to show it's in the right place
1. Upload to rsync -avn geotiffsurveys/ expo@expo.survex.com:expofiles/geotiffsurveys/ (the -n dryruns the upload; rerun again with just -av)

### Adding a new file to loser or tunneldata repositories
1. Open command line into directory for tunneldata or loser, which are Mercurial repositories.  (or you can be in any subdirectory below these top levels at your convenience.)
1. Type "hg pull" then "hg update" to bring in latest stuff from the server.
1. If something did get onto the server in the meantime, you might need to do "hg merge" 
1. Type "hg add <filename>" (if it is brand new) then "hg commit <filename>"
1. Now it open a text editor (most likely VI) where you have to enter a commit message.
1. If in VI then hit "i" to enter insert mode, type your message (eg "fixed up <filename>"), hit Escape, then ":wq" and return.
1. Now do "hg push" to send it back to the server

### Making a QGIS map

To make a pretty map that is also informative you will need to have several geographical layers that you can use:
- terrain data: elevation data in the format of a digital elevation model (DEM) which are available at several different resolutions. Available on the expo server are 90m, 10m and 1m DEMs. Additionally, for map-making purposes, I have generated some hillshade files and some contour geopackages. Directory: http://expo.survex.com/expofiles/terrain
- cave passage maps as geotiffs: these are tunnel sketches but they are geographically referenced in the Austrian UTM coordinate reference system (CRS), which is UTM 33N. In QGIS the code corresponding to this CRS is EPSG:32633. It is important that all of your layers have been projected in the same CRS when you import them into QGIS.
- cave passage centreline data as shapefiles: these data can be generated in QGIS using a plugin created by Patrick Warren (available here, but needs updating for use in QGIS releases after 2.8 (ie releases using python 3): https://github.com/patrickbwarren/qgis-survex-import). Data for passages up until 2018 is available in this directory: _to be created when Katey puts it up_ . These shapefiles have been generated according to year that the passage was found and also according to what cave it is. Useful for more overview maps. Schoenberg cave system also available.
- It can also sometimes be nice to add photos of cave passage if appropriate. These are available here, listed by year taken: http://expo.survex.com/expofiles/photos

1. Download the 10m lidar data from:  http://expo.survex.com/expofiles/geotiffsurveys/  (it's called ALS_DGM_10M_UTM33N_clipped2.tif)
1. Drag and drop into QGIS
1. Right click on the layer name, select Properties, then the Style tab, then Render type: Hillshade, then Resampling: Zoomed in: Bilinear.
1. Download one of the tiff surveys, eg 264pre2018.tiff, then drag-and-drop onto QGIS.  Right-click on the name and choose zoom-to-layer
1. The much better 1m layer (which we cannot publish, [receipt](http://expo.survex.com/expofiles/terrain/1m_lidar_receipt.pdf)) is kept offline and can be copied down with "scp expo@expo.survex.com:expofiles_offline/als_dgm_1m.txt ."  
1. That file gets the CRS wrong, so right click and select "Set Layer CRS" and set to "EPSG:32633".  Now you can hillshade and overlay the tunnel surveys.
1. Download the ents1.csv, and add it in QGIS using the Add Delimited Text Layer ',' button (drag and drop won't do it for this one). Select file format 'CSV' and accept the defaults. CRS should be picked up by default = UTM 33N.
1. On Layers Panel right click > properties on ents1m. Select Labels and Label with 'name'. Click OK. You now have named entrance locations.
1. Select Plugins > Manage and install plugins. Select OpenLayers Plugin > Install plugin. Select Web > OpenLayers plugin and select your basemap (e.g. OSM, Bing etc.). N.B. these are online web map services only - not cache-able - but can be used for printouts.
