## Module: Publications
#### Incremental Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | The latest channels should be published to the client | 2 | Publish the channels to the client
2 | The server should publish the channels that I am subscribed to to the client | 3 | Publish my subscribed channels to the client
3 | The publication should cancel gracefully when the user is not logged in | 3 | Throw an error if unauthorized from the server, and correctly catch it on the client

#### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | Publications set on the web app are interfering with the publications in the automated tests | 1 | Create a sandbox environment for the tests to run in

## Module: Methods
#### Incremental Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | There should be a method on the server for subscribing to a channel for the client to call | 1 | Define a server method for subscribing to channels
2 | There should be a method on the server for unsubscribing from a channel for the client to call | 1 | Define a server method for unsubscribing from channels

#### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | ---
1 | The subscribe server method should throw if the user is not logged in | 2 | Check if the user is logged in and possibly throw an error
2 | The subscribe server method should throw if the requested channel does not exist | 3 | Check for the channel's existence and possibly throw an error
3 | The unsubscribe server method should throw if the user is not logged in | 2 | Check if the user is logged in and possibly throw an error
4 | The unsubscribe server method should throw if the requested channel does not exist | 3 | Check for the channel's existence and possibly throw an error
5 | The getUrls method can not be called by the desktop client, because it requires a Channel object that is not available in Java | 1 | Modify the API so that getUrls takes in a channel *ID* as an argument (a string)

## Module: Templates & Routes
#### Incremental Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | Clicking the subscribe button should subscribe me to a channel | 1 | Call '/channels/subscribe' upon clicking subscribe
2 | Clicking the unsubscribe button should unsubscribe me from a channel | 1 | Call '/channels/unsubscribe' upon clicking unsubscribe

#### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 

## Module: ImageFetcher
#### Incremental Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 

#### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
