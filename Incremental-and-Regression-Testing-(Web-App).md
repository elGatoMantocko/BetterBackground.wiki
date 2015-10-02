## Module: Channel
### Incremental Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | The Channel document should not allow invalid data | 1 | Validate the document before saving
2 | The "creator" field of the Channel should be immutable after saving | 2 | Disable editing of the "creator" field after initial save.

### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | The Chanel method "getLatest" returns an unbounded amount of Channels, opening an attack vector for DoS attacks | 1 | Force a limit to the amount of Channels that can be returned
2 | The Channel method "getLatest" is unsorted | 3 | Return a *sorted* list in descending order by creation date

## Module: Methods
### Incremental Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 

### Regression Testing
Defect # | Description | Severity | How To Correct
--- | --- | --- | --- 
1 | The "creator" field of the Channel is being set to null when the user is not logged in | 2 | Throw an error if the user is not logged in before attempting to save