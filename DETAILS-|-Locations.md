### Creating a New Location
Navigate to _Home>Locations_ `+ Create a New Location`

1. Check to see if a location already exists [here](https://atd.knack.com/amd#home/locations/)
- _If not, proceed to Step 2_
2. Click [`+ Create a New Location`](https://atd.knack.com/amd#home/locations/new-location/) button
3. Navigate and zoom into to the new location area you would like to create
4. Click "cross hair" icon at the bottom left of the page
- _This will enable a function for you to "click on map to get coordinates"_
5. Once map location has been clicked, a `Latitude` and `Longitude` will appear in the coordinate bar
6. Copy and paste into `Latitude` and `Longitude` fields
7. Fill out street information in `Primary Street Segment ID` and `Cross St Segment ID`
- _If street doesn't appear, click the `+` and add the street segment_ 
8. Fill out `Location Type` 
9. Fill out other pertinent Location fields 'COA Intersection ID`, `Landmark` and Mobility Project Information
10. Click `Submit`

### How locations are used
It is best when we can reference an asset or request to a location. The location is the underlying X,Y location. We associate various assets to these locations (ex. signals, cameras, hazard flashers, school zone beacons and signal/phb requests). 

- Location> Asset
- No Location> Asset

### Automated Processes explained
When you add new street segments as a location the script `street_seg_updater.py` updates (hourly) the Knack street segments with data from COA ArcGIS Online Street Segment feature service.
