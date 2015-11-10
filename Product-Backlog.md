## Problem Statement

My wallpaper on my desktop is boring and I am too lazy to go find a new one.

---

## Background Information

We have noticed that existing desktop backgrounds get boring after extended use, and existing solutions are not sufficient. At the moment, Windows has a desktop feature that allows the user to make a folder of images that will be cycled as the desktop background, but it requires users to manually find quality images themselves, and also will eventually repeat images. Mac/Linux have similar solutions. We'd like to automate the process of image discovery, to free the user from having to manually search for high quality images. Furthermore, we'd like to allow the user to subscribe to specific genres of images, so that the background always reflects their personal interests (eg. ponies and/or galaxies)

---

## Environment

#### Web app

The code will be written in JavaScript (ES2015) with the Meteor web framework. There will also be HTML templates using Meteor's Blaze engine and CSS/Less with Twitter Bootstrap. This will be hosted on Heroku for accessibility and ease of deployment. 

#### Client app

Will be written in Java to allow portability (Windows, Mac OS, Linux/Unix) and will connect to the web app using a web socket library (with research to follow). This will be running in the system tray to stay out of the way of the user.

---

## Functional Requirements

ID | Functional Requirements | Approximate Hours
--- | --- | ---
1 | As a guest, I should be able to make an account | 1
2 | As a user, I should be able to download the desktop client | 4
3 | A user should be able to create a BetterBackground channel using google image query | 8
4 | As a user, I should be able to browse user created channels | 16
5 | As a user, I should be able to browse my own channels | 8
6 | As a user, I should be able to subscribe to a user created channel | 8
7 | As a user, I should be able to find an image in that has been cycled and save it to another directory | 4
8 | As a user, I should be able to choose a channel to set as my background | 16
10 | Users background should change according to what channel they select | 16
11 | The client should skip URLs which take too long to respond. | 4
12 | Wallpapers should be displayed in a timely manner that doesn't fluctuate | 8
13 | Users should be able to authenticate to their account from the client | 8
14 | Images from the active channel should be synced to the client | 8
15 | The client should catch file types that cause the background to change to black except in cases where that background is actually the right file type. | 8
16 | Users should be able to pause cycling of backgrounds | 8
17 | Users should be able to unpause cycling of backgrounds | 2
18 | Users should be able to open the web url of the image | 2
19 | As a user, I can select multiple channels | 8

---

## Non-functional Requirements

ID | Non-functional Requirements
--- | ---
1 | The desktop client should "cache" a series of images to allow for limited cycling even when offline
2 | Network activity should be virtually unnoticeable, as in it shouldn't slow down the network
3 | When a user picks a channel, it should change the background within a reasonable amount of time. (5 seconds)
4 | *tentative* Simplify the form so users don't have to write google queries

---

## Roadmap

ID | Functional Requirements | Approximate Hours
--- | --- | ---
1 | As a user, I should be able to sign in to social accounts | 1
2 | The background should respond to the users weather at their location | 16
3 | Users should be able to rate channels | 4
4 | Users should be able to filter channels based on rating | 16
5 | Users should be able to filter channels based on search keywords | 16
6 | As a user, I can favorite a background | 32
7 | As a user, I can select a channel for all favorite backgrounds | 4
8 | As a user, I can subscribe to other users favorites | 16

---

## Use cases

**Case: Make an account with username and password (webapp)** | **System Responses**
--- | ---
1. User clicks on the "Login" button | 2. A dialog of login options appears
3. User clicks "Create account" | 4. A form with username, password, and password confirmation appears in the dialog
5. User fills in the fields and submits form | 6. The account is created and the user is logged in

---

**Case: Make an account/sign in with social account (webapp)** | **System Responses**
--- | ---
1. User clicks on the "Login" button | 2. A dialog of login options appears
3. User clicks "Login with Facebook/Google" button | 4. User is redirected to input social account credentials
5. User inputs social account credentials | 6. Redirects back to homepage with account created/user logged in

---

**Case: Download desktop client (webapp)** | **System Responses**
--- | ---
1. User clicks the "Downloads" link | 2. Web app displays list of downloads available (just one)
3. User clicks "Download client" button | 4. Client is downloaded to user's machine

---

**Case: Create a channel (webapp)** | **System Responses**
--- | ---
1. User clicks the "Create channel" button from the homepage | 2. Display a text field for a Google image regex query
3. User fills in the Google image query field and keywords for the channel and presses submit | 4. Redirect to channel detail page to display the newly created channel

---

**Case: Browse channels (webapp)** | **System Responses**
--- | ---
1. User navigates to the homepage | 2. Display the interface, including a grid of user-created channels to browse

---

**Case: Browse my channels (webapp)** | **System Responses**
--- | ---
1. User clicks on the "My Channels" button | 2. Display a grid of all channels the user has created and subscribed to

---

**Case: Subscribe to a channel (webapp)** | **System Responses**
--- | ---
1. User clicks on a channel from the homepage | 2. Display the channel details page for the clicked channel
3. User clicks the "Subscribe" button | 4. Button changes to a green, "Subscribed" button and the channel is added to user's subscription list

---

**Case: Unsubscribe from a channel (webapp)** | **System Responses**
--- | ---
1. User clicks on a channel they are subscribed to | 2. Display the channel details page for the clicked channel
3. User clicks the green, "Subscribed" button | 4. Button changes back to a grey, "Subscribe" button and the channel is removed from the user's subscription list

---

**Case: Rate a channel (webapp)** | **System Responses**
--- | ---
1. User clicks on a channel | 2. Display the channel details page for the clicked channel
3. User clicks the "Star" button | 4. "Star" button toggles gold/grey and the rating is counted or revoked (this button toggles)

---

**Case: Sort channels by rating (webapp)** | **System Responses**
--- | ---
1. User clicks on the homepage | 2. Display grid of channels
3. User clicks the sort dropdown | 4. Display list of sorting options
5. User clicks the "Rating" option | 6. Channels are sorted by most stars in descending order

---

**Case: Filter channels using search keywords (webapp)** | **System Responses**
--- | ---
1. User clicks on the homepage | 2. Display grid of channels
3. User fills in the "Search" box with keyword and submits query | 4. Only channels with keywords that match the user's search keywords are displayed

---

**Case: Choose a channel to set as background (desktop)** | **System Responses**
--- | ---
1. User clicks on the system tray icon | 2. Display desktop client
3. User selects a channel from the list of subscribed channels | 4. The channel is highlighted
5. User clicks the "Set" button | 6. The desktop background begins cycling the channel

---

**Case: Skip the current background (desktop)** | **System Responses**
--- | ---
1. User clicks on the system tray icon | 2. Display desktop client
3. User clicks the "Skip" button | 4. Background cycles to the next image of the channel immediately

---

**Case: Skip the current background (desktop)** | **System Responses**
--- | ---
1. User clicks on the system tray icon | 2. Display desktop client
3. User clicks on the frequency drop-down | 4. A list of frequencies is displayed (in minutes)
5. User selects a frequency from the list | 6. Frequency is set to selected number and the currently elapsed time is adjusted accordingly

---

**Case: Authenticate account from client (desktop)** | **System Responses**
--- | ---
1. Guest clicks on the system tray icon | 2. Display desktop client login form
3. User fills in username and password fields and submits form | 4. Client is logged in and the interface is displayed with the username in the corner

---

**Case: Pause background cycling (desktop)** | **System Responses**
--- | ---
1. User clicks on the system tray icon | 2. Display desktop client
3. User clicks the "Pause" button | 4. The background cycling stops and the current background is displayed until unpaused

---

**Case: Unpause background cycling (desktop)** | **System Responses**
--- | ---
1. User clicks on the system tray icon | 2. Display desktop client
3. (After user has already paused) User clicks on the "Unpause" button | 4. Background cycling begins again at where it left off before pausing

---

**Case: Open current background image web URL (desktop)** | **System Responses**
--- | ---
1. User clicks on the system tray icon | 2. Display desktop client
3. User clicks the "Open current image source in browser" button | 4. Default web browser opens with the URL for the current desktop backgrounds image source

---

**Case: Favorite backgrounds (desktop)** | **System Responses**
--- | ---
1. User clicks on the system tray icon | 2. Display desktop client
3. User clicks "favorite" button | 4. The background is added to users pool of favorites

---

**Case: Change to favorite background channel (desktop)** | **System Responses**
--- | ---
1. User clicks on system tray icon | 2. Display desktop client
3. Users clicks on the 'favorites channel' | 4. The desktop will start displaying favorited background

---

**Case: Users can subscribe to others favorites (webapp)** | **System Responses**
--- | --- 
1. A user navigates to the homepage | 2. Display grid of channels
3. User searches for a channel | 4. Related channels are displayed
5. User selects channels creator underneath the selection | 6. Other users profile is displayed
7. User subscribes to favorites channel | 8. Other user's favorite channel is added to users channel

---

**Case: Select mulitple channels for queries (desktop)** | **System Responses**
--- | ---
1. User clicks on system tray icon | 2. Display desktop client
3. User selects multiple channels check boxes | 4. The channels will remain selected
5. User clicks set button | 6. The backgrounds will change on a round robin basis

--- 

**Case: Selects weather channel (desktop)** | **System Responses**
--- | ---
1. User clicks on system tray icon | 2. Display desktop client
3. User selects weather checkbox | 4. Client makes channels unselectable and changes background to weather cycle

---

**Case: Deselects weather channel (desktop)** | **System Responses**
--- | ---
1. User clicks on system tray icon | 2. Display desktop client
3. User selects weather checkbox | 4. Client makes channels selectable and returns to previously selected channel(s)
