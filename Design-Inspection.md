## Design Inspection Defects

ID | Modules Interacting | Design Defect | Solution | Severity
--- | --- | --- | --- | ---
1 | GUI - Background Manager | User selects/toggles channels to quickly stalling the background manager. | After a change in selected channels is done, we will wait set amount of time before registering newly selected channels | 3
2 | GUI - API (Auth. Listener) | Username and password is sent to server for validation, but a message is never received because of infinite loop or faulty connection.  | A timer is placed on a response. If it takes to long tell the user to send it again/double check input. | 2
3 | GUI - Background Manager | User selects new channel, but old channels that are still cached continue to display | The cached images will be removed immediately after the new channel is selected | 3
4 | Background Manager - API | API sends hyperlinks to images for the selected channel, but some images return 404 | Made checks to ensure that images passed in return 200 when retrieved | 2
5 | Background Manager - Meteor Web App | Background manager attempts to retrieve an image that returns a 404, the Web app continues to send the non-working link to the desktop client | Update Meteor links when bad URL is attempted on the Desktop side | 3

---

### Meteor App

ID | Design Defect | Solution | Severity
--- | --- | --- | ---
1 | The webapp should store the urls in the database (takes up space and urls could go stale) | Store the queries in the database rather than the urls. Then send the urls to the client | 2
2 | The index page will resolve to the login page where users can login or register | Navigate the user the channel browsing page to help keep thier attention | 3
