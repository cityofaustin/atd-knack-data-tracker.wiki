<img width="1429" alt="Screen Shot 2019-12-10 at 11 59 31 AM" src="https://user-images.githubusercontent.com/1463708/70562946-f6329600-1b52-11ea-98ca-99af4d456938.png">

Every year, AMD ranks [all active ("Under Evaluation") requests for Traffic Signals and Pedestrian Hybrid Beacons](https://data.mobility.austin.gov/data-tracker/#home/signal-requests/?view_39_filters=%7B%22match%22%3A%22and%22%2C%22rules%22%3A%5B%7B%22field%22%3A%22field_2022%22%2C%22operator%22%3A%22is%22%2C%22value%22%3A%22UNDER%20EVALUATION%22%2C%22field_name%22%3A%22REQUEST_STATUS%22%7D%5D%7D&view_39_page=1). 

In Data Tracker, requests are stored in the `signal_requests` object and evaluations are in a connected object. Since criteria are different for PHBs and signals, there are stored separately in `signal_requests_phb_evals` and `signal_requests_traffic_eval`. 

To expedite the process for AMD, we bulk create the evaluation records. This can be done using the following steps:
- Export two CSVs of all requests "Under evaluation", one for signals and one for PHBs
- In Excel, delete all columns besides `REQUEST_ID`
- Add two new columns, `RANK_ROUND_MO` and `RANK_ROUND_YEAR`
- Set `RANK_ROUND_MO` values  to `DEC` and `RANK_ROUND_YEAR` values to `2019` (current year)
![Example CSV](https://github.com/cityofaustin/atd-knack-data-tracker/blob/master/media/signal_request_ranking-csv.png?raw=true)

- Import the CSVs to the `signal_requests_phb_evals` and `signal_requests_traffic_eval` tables. Under _Select a field to match records_ select _Don't match, add all imported records_.
![Screen Shot 2019-12-10 at 4 26 18 PM](https://user-images.githubusercontent.com/1463708/70574528-ef634d80-1b69-11ea-81dc-61f28da9f8ce.png)
- Map `REQUEST_ID` to `SIGNAL_REQUEST>REQUEST_ID`. 
![Screenshot of mapping fields in Knack import](https://github.com/cityofaustin/atd-knack-data-tracker/blob/master/media/signal_request_ranking-import_mapping.png?raw=true)

Et voilà! Now you have nice evaluation records ready to go. These can be edited using the Edit link on the Details page. 
![Page with edit link circled](https://github.com/cityofaustin/atd-knack-data-tracker/blob/master/media/signal_request_ranking-edit_rank.png)