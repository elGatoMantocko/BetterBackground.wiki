# Defect Log, Sprint 2

### Meteor App

ID | Defect | Solution | Severity
--- | --- | --- | ---
1 | The exceeding of the Google Images API call limit is crashing the server | Wrap the call to Google's server in a try/catch block | 1
2 | We are wasting computational cycles by hitting Google's server on every single request | Cache the results of a channel's query in the database to avoid hitting the Google Images API | 3
3 | The getUrls method cannot be run on the client because it requires an NPM package | Only run the getUrls function on the server | 2
4 | The user's profile is completely writable by the client with no verification | Deny writes to the user profile from the client, and only allow editing through server methods | 3
5 | Publishing the user's subscribed channels to the client throws an error because the Meteor namespace is not defined within publications | Use the publication's context method to get the user's ID instead of the Meteor global method | 1
6 | The Jasmine unit tests are failing unexpectedly | Be sure to call the unit tests *with callbacks* so that every unit test is completely predictable | 1
7 | Templates are using the global `subscribe` function, and so are not being cleaned up properly on template destruction | Templates should subscribe at the *template* level | 3
8 | Subscription calls on the home page are interfering with publication unit tests | Create a blank debug-only route that publication tests can navigate to as a sandbox to test in | 2
9 | The ImageFetcher module is not being correctly run as a synchronous function | Use the Meteor.wrapAsync function to force the Google search call to run synchronously on the server | 1
10 | The Travis continuous integration server is failing unexpectedly | Switch to using CircleCI as our continuous integration solution | 2