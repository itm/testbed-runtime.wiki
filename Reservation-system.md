The **Reservation System (RS)** is the module responsible of managing different reservations of the nodes coming from different users to avoid conflicting reservations.
It is possible to configure the RS to use a shared google calendar, so that reservations are shown on the calendar and the user can thus choose a suitable time interval to run his experiments.
To setup this feature you simply need a google account with access to the google calendar service.
An example configuration file is shown here

```
config.port = 8889

config.rsnames = gcaltestbed
gcaltestbed.type = singleurnprefix
gcaltestbed.snaaendpointurl = http://name_of_your_server:8890/snaa
gcaltestbed.sessionmanagementendpointurl = http://name_of_your_server:8888/sessions
gcaltestbed.persistence = gcal
gcaltestbed.persistence.gcal.username = your_gmail_account@gmail.com
gcaltestbed.persistence.gcal.password = your_gmail_account_password
gcaltestbed.urnprefix = urn:wisebed:testbedname:
gcaltestbed.path = /rs

```