## Test Plan Guidelines

1. Its own identification number, descriptive title, and severity level. 
2. Set of instructions telling the tester exactly what to do. 
3. Expected result telling the tester what the system should do in response to the instructions. 

---

ID | Instructions | Expected Result | Severity
--- | --- | --- | ---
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
Pause background cycling 001 (Desktop Client) | Open client from tray and click "Pause" button | Background stops cycling until unpaused | Important
Pause background cycling 002 (Desktop Client) | Open paused client from tray and click "Unpause" button | Background begins cycling | Important
Open current background image web URL 001 (Desktop Client) | Open client from tray and click "Open current image source in browser" button | Default web browser opens with the URL for the current desktop background image |  Workaround
Favorite backgrounds 001 (Desktop Client) | Open client from tray and click "Favorite" button | The background is added to the user's pool of favorites | Important
