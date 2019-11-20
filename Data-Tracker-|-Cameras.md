For VIP visits, we are asked to disable CCTV publishing on specified dates and times.
This process has two steps - one to disable all cameras before the VIP visit, and then to turn on all cameras (with some exceptions) after the VIP visit. 

**1. Disable cameras.**
***

* In Knack, open Data Tracker and then the cameras object.

* Click on Records. 
* Export the records out as a CSV to maintain a record of which specific cameras were turned off at that point in time.
* Open CSV and cross check with Knack object to ensure entries match up. 
* Yes on DISABLE_IMAGE_PUBLISH means the camera is turned off
* Click on Update,  click next, without filtering for records, and get to the ‘Update Camera Records’ page. 
https://images.zenhubusercontent.com/5d5aebe557f95b00011f8e57/a8396d13-5707-46a4-9d47-301ca4242220 
* Set ‘DISABLE_IMAGE_PUBLISH’ to Yes by clicking on ‘Check this Box to Disable Image Publication to Public Sites’. 
* Set ‘MODIFIED_BY’ to your name.
* Set ‘MODIFIED_DATE’ to Current Date and Time (default). 
* Click Next
* Click Update Records. The update will take a couple of minutes. 
***
* Open  https://data.mobility.austin.gov/publisher/ and search for cameras_socrata to look for the last time the script ran. The script runs every hour. Set a reminder to check if the script runs successfully the next time.

* If the cameras_socrata script ran successfully, check on the kits_cctv_push script next. The script runs every hour, staggered half an hour from the cameras_socrata script.Set a reminder to check if the script runs successfully the next time. 

*  If the script runs successfully, open https://data.mobility.austin.gov/device-status/ and check on the cameras.

***

**2. Enable Cameras**

* In Knack, open Data Tracker and then the cameras object.

* Click on Records. 

*  Navigate to the DISABLE_IMAGE_PUBLISH field. The default is set to No.  Selecting Yes means the camera image publication process is disabled. 

* Click on Update  and then  Next. 

* Under Update cameras records , 
* Set the field DISABLE_IMAGE_PUBLISH to (unchecked) Check This Box to Disable Image Publication to Public Sites
* Set the field MODIFIED_BY to your name
* Set the field MODIFIED_DATE to current time

