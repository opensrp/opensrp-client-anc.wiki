On logging in to the application sync starts immediately after a few seconds. You can also start sync by clicking on refresh icon at the top right section on the android app
The following is data that it synced from [opensrp server web anc database](https://github.com/opensrp/opensrp-server-web) to anc client app.
* List of all clients existing and active.
* Contact data for all completed contacts
* User assigned location
* Site Characteristics
* Population Characteristics
Among other hidden information needed by the client application. See [these](https://github.com/opensrp/opensrp-client-core/tree/master/opensrp-core/src/main/java/org/smartregister/sync) classes to understand more about client syncing.