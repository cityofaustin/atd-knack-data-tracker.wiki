We have an email notification configured on the `signals` object table. There are 2 tasks configured to send custom email notifications to people on distribution list. 

Example of settings:

#### Task
Task Name: `Send Construction Status Email`
Schedule: `Daily`

#### Action
Action: `Send custom email`
When: 
- `CONSTRUCTION NOTE TRANSMITTED` - is `No`

#### Send
To: custom email to - [INSERT EMAIL HERE]

#### Message
* From Name: Arterial Management Notifications
* From Email: no-reply@ ----
* Subject: `Signal Construction Update: {LOCATION_NAME}`
* Message: 

Construction status of {SIGNAL_NAME} has been updated
Signal Type: {SIGNAL_TYPE}
Status: {SIGNAL_STATUS}
Note: {CONSTRUCTION_NOTE}
Location: {LOCATION_NAME}
[Signal Construction Project Map](https://data.mobility.austin.gov/signal-projects/) 

This message has been generated automatically by the ATD Data Tracker. To unsubscribe, contact diana.martin@austintexas.gov.
