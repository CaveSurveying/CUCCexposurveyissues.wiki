Various complex processes that probably need to be automated, but haven't been

### Reimporting onto new centreline
This makes sure your surveys are in the right position in a consistent coordinate frame
1. Open tunnel and then File | Open Survex/Topo and select loser/all.svx
1. Enable Action | [X] Allow Delete Centrelines
1. Select and delete centrelines that joint the survey you are drawing up to the whole of the rest of the survey
1. Select a centreline on the survey you want to keep, click on "Component" twice, then click Delete
1. You can now use your centreline for drawing and importing onto

### Generating GEOTIFF
This gives a file you can drop into QGIS and create finished maps
1. Open tunnel with lots of memory 
1. Open the tunnel file of the cave (it should be based on a centreline that has a position in it)
1. Go to the "img" tab and use the dropdown to select "Subset colours"
1. Click on "Update Node Z", "Update Areas", "Update Symbols", "Detail render"
1. Go to "print" tab and set: dots/inch to "600" and hit return, set ESPGcode to "EPSG:32633", Click [X] Transparent, Dropdown select "Full draw"; then click on PNG button.
1. Find the Geotiff file in same directory as the png file you generated.  (It was made by running gdal_translate on the command line)
1. Check it works by dragging into QGIS with a 10m terrain background to show it's in the right place
1. Upload to rsync -av geotiffsurveys/ expo@expo.survex.com:expofiles/geotiffsurveys/
