### Asset Management
1. _Home>Signals>Signal Details>_ (Under `Preventative Maintenance` table) 
>form embedded: 
* `Completed Date` Date selector
* `Completed By` choice list
* `Submit` button

### Process Explained
When a new PM record is added to the Data Tracker, there is a script `signals_agol` that runs to update the PM YEAR from the Preventative Maintenance table record on a Signals Details page.

### Current Process
The signal technicians use the Fulcrum application on their tablets to perform the Preventative Maintenance checks. Fulcrum gets updated, we used to have an integration from Fulcrum to Knack, but we turned it off since duplicates kept being created. The technicians update the Signals Details page>Preventative Maintenance table>form. 