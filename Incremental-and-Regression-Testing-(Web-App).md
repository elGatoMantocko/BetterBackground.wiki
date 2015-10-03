## Module: Channel
#### Incremental Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | The Channel document should not allow invalid data | 1 | Validate the document before saving
2 | The "creator" field of the Channel should be immutable after saving | 2 | Disable editing of the "creator" field after initial save.
3 | Validation fails on first submit of channel | 2 | Conditionally disable code to call meteor method for insert.

#### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | The Chanel method "getLatest" returns an unbounded amount of Channels, opening an attack vector for DoS attacks | 1 | Force a limit to the amount of Channels that can be returned
2 | The Channel method "getLatest" is unsorted | 3 | Return a *sorted* list in descending order by creation date
3 | There are no checks for uniqueness of a channel | 2 | Before inserting a new channel, check that there are none with the same title and creator

## Module: Methods
#### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | The "creator" field of the Channel is being set to null when the user is not logged in | 2 | Throw an error if the user is not logged in before attempting to save

## Module: User
#### Incremental Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | The "subscribeTo" method is failing to add the Channel ID to the User's subscription list | 1 | Fix the method
2 | The User's profile is undefined on creation | 1 | On User creation, make sure to instantiate the profile too.
3 | The design on the site doesn't allow authentication on mobile devices | 1 | Add navbar-collapse with button to expand the navbar

#### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | The "subscribeTo" method should not allow a User to subscribe to the same Channel more than once | 3 | Throw an error if the User is already subscribed to the passed in Channel
2 | The "unsubscribeFrom" method should not fail if the passed Channel does not exist in the subscriptions list | 3 | First check that the user is actually subscribed to the passed Channel. If not, return.

## Module: ImageFetcher
#### Incremental Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | The "getUrls" method is failing to return urls | 1 | Fix the method

#### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | The "getUrls" method throws an error due to connectivity | 3 | Display a connectivity error to the client
