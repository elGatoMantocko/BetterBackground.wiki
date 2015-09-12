## Test Plan Guidelines

1. Its own identification number, descriptive title, and severity level. 
2. Set of instructions telling the tester exactly what to do. 
3. Expected result telling the tester what the system should do in response to the instructions. 

---

ID | Instructions | Expected Result | Severity
--- | --- | --- | ---
Account Creation 001 (Webapp) | Navigate to the web address and select Register | A new form is displayed with registration information | Critical
Account Creation 002 (Webapp) | Guest fills out wrong info in the Registration Form including empty field(s) | Guest is given error message of wrong/incomplete field(s) | Important
Account Creation 003 (Webapp) | Guest fills out info exceeding the character limit | Guest is given error message of wrong/incomplete field(s) | Important
Signing into Account 001 (Webapp) | Guest signs into application using social accounts | Guest is met with permission page for the social account chosen | Trivial
Downloading Desktop Client 001 (Webapp) | User presses the download button | The download is started and the user receives the file | Critical
Creating a Channel 001 (Webapp) | User enters a regex search string for google to process images | The user sees his channel created on his homepage | Critical
Creating a Channel 002 (Webapp) | User exceeds character limit in the regex search string | User is given character limit error | Important
Creating a Channel 003 (Webapp) | User enters an invalid regex search string | User is met with an invalid string error | Important
Browse channels 001 (Webapp) | Navigate to the homepage | A grid of channels is displayed | Important
Browse MY channels 001 (Webapp) | Create a new account. Create 3 channels. Click on "My Channels" button. | The 3 created channels are listed on the page | Important
Browse MY channels 002 (Webapp) | Create a new account. Click on the "My Channels" button. | There should be no channels listed on the page | Important
Channel subscription 001 (Webapp) | Navigate to homepage. Click on the first channel listed in the grid. Click on the "Subscribe" button. Open the desktop client. Login to client. | The newly subscribed channel should appear in the list of available channels on the desktop client | Critical
Channel subscription 002 (Webapp) | Create a new account. Open the desktop client. Login to client. | There should be no channels listed in the available channels list | Critical
Channel unsubscribe 001 (Webapp) | Subscribe to a channel as in test "Channel subscription 001". Open desktop client. Observe channel in available channels list. Return to webapp. Click "Unsubscribe" button. Open desktop client. | The previously subscribed channel should NOT be in the available channels list | Workaround
Opening the client 001 (Desktop Client) | Click on client icon in system tray | Client opens on desktop | Critical
Choosing a channel 001 (Desktop Client) | Open client from tray and click on selected channel from list | Channel is activated and added to background cycling | Important
Skip current background 001 (Desktop Client) | Open client from tray and click "Skip" button | Background cycles to next image of the channel immediately | Important
Skip current background 002 (Desktop Client) | Open client from tray and select frequency from frequency drop-down | Background changes only after selected frequency has elapsed | Important
Authenticate account 001 (Desktop Client) | Guest opens client from tray, fills out username and password fields, and submits the form | User is logged in and the interface is displayed | Critical
Authenticate account 002 (Desktop Client) | Guest opens client from tray, fills out WRONG username and/or password fields, and submits the form. (This including empty submissions) | User is given error message of wrong/incomplete field | Important
Authenticate account 003 (Desktop Client) | Guest opens client from tray, fills fields out past character limit.  | User is given error message of fields past character limit | Workaround
Authenticate account 004 (Desktop Client) | Guest opens client from tray, unique or unidentifiable characters. I.E. Chinese characters, or unsupported characters such as ^,&,*, etc. | User is given error message of unsupported characters (We must test behavior of application as well for unanticipated data) | Workaround
Pause background cycling 001 (Desktop Client) | Open client from tray and click "Pause" button | Background stops Cycling until unpaused | Important
Pause background cycling 002 (Desktop Client) | Open paused client from tray and click "Unpause" button | Background begins cycling | Important
Open current background image web URL 001 (Desktop Client) | Open client from tray and click "Open current image source in browser" button | Default web browser opens with the URL for the current desktop background image |  Workaround
Favorite backgrounds 001 (Desktop Client) | Open client from tray and click "Favorite" button | The background is added to the user's pool of favorites | Important
Favorite backgrounds channel 002 (Desktop Client) | Open client from tray and click "Favorites channel", but there are currently no favorite backgrounds | Background remains the same, on the same channel, and displays dialog error warning user of no favorite backgrounds  | Important
Change Channel to multiple desktop channels 001 (Desktop Client) | User selects multiple channels test 1, 2, 3 ... n selections | Background switches on a round robin basis of the selected channels | Important
Selects weather channel 001 (Desktop Client) | User selects weather channel | Client changes to weather cycling the backgrounds | Important
Selects weather channel 002 (Desktop Client) | User selects weather channel, but there is no connection to the internet | Client displays dialog that the user needs the internet, remains on the same channel | Workaround
User deselects weather channel | User selects weather check box, deselecting the channel | Client switches to last channel used before weather channel | Important
Selects channel 001 (Desktop Client) | User selects a channel | Client changes to cycling desired backgrounds from selected channel | Critical
Authenticates account 001 (Desktop Client) | User inputs their correct log in information to connect to their account | The authentication is correct and they are able to connect | Important
Authenticates account 002 (Desktop Client) | User inputs wrong log in information to connect to their account | The authentication is not correct and they are not able to connect | Important
Rate Channels 001 (Desktop Client) | The user gives a channel their desired rating | The channel receives a rating from the client which affects its overall rating for all clients | Important
Filter Channels by Rating 001 (Desktop Client) | The user selects the option from a drop down box to channels filter by rating descending | The channels are then properly displayed in the highest rating to lowest |Important
Filter Channels by Rating 002 (Desktop Client) | The user selects the option from a drop down box to channels filter by rating ascending | The channels are then properly displayed in the lowest to highest | Important
Filter Channels by keywords 001 | Enter a keyword pattern that matches a current channel in the top search bar | Related channels with names that contain a match will appear | Critical
Filter Channels by keywords 002 | Enter a keyword pattern that does not match a current channel in the top search bar | No channel appears, the user is prompted to search uaing other keywords | Critical
Filter Channels by keywords 003 | Attempt to search for channels without any entered keywords in the top search bar | The page is displayed as if it is the homepage grid | Critical
Change to favorites 001 | Make sure to be logged in and have at least two or three favorited backgrounds. Click on the favorites checkbox in the desktop client and clicks set | The desktop background should start cycling through images that the user has favorited | Critical
Change to favorites 002 | Make sure to be logged in and have at least two or three favorited backgrounds. Verify that the favorite channels has already been set. Click on the favorites checkbox in the desktop client and clicks set | The desktop background should no longer cycle through images that the user has favorited | Critical
Multiple channel selection 001 | User checks mulitple channels in the desktop client | The desktop backgrounds will cycle through each channel on a round robin basis | Critical
Subscribe to other's favorites 001 | While logged in. Click on the username underneath a channel premade by another user. When the page is done navigating to the user's profile, click the subscribe button underneath the user's 'favorites' channel | The users favorites channel should now appear as [username]/favorites in your subscriptions on the desktop client | Important
