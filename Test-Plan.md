## Test Plan Guidelines

1. Its own identification number, descriptive title, and severity level. 
2. Set of instructions telling the tester exactly what to do. 
3. Expected result telling the tester what the system should do in response to the instructions. 

---

ID | Instructions | Expected Result | Severity
--- | --- | --- | ---
Opening the client 001 (Desktop Client) | Click on client icon in system tray | Client opens on desktop | Critical
Choosing a channel 001 (Desktop Client) | Open client from tray and click on selected channel from list | Channel is activated and added to background cycling | Important
Skip current background 001 (Desktop Client) | Open client from tray and click "Skip" button | Background cycles to next image of the channel immediately | Workaround
Skip current background 002 (Desktop Client) | Open client from tray and select frequency from frequency drop-down | Background changes only after selected frequency has elapsed | Workaround
Authenticate account 001 (Desktop Client) | Guest opens client from tray, fills out username and password fields, and submits the form | User is logged in and the interface is displayed | Critical
Pause background cycling 001 (Desktop Client) | Open client from tray and click "Pause" button | Background stops cycling until unpaused | Workaround
Pause background cycling 002 (Desktop Client) | Open paused client from tray and click "Unpause" button | Background begins cycling | Workaround
