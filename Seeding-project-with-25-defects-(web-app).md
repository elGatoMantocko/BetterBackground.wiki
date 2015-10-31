# Defect Log

Defect # | Defect | Output before seeding | Output after seeding | Suggested correction | Black / White box testing | Severity
--- | ------- | ---------- | ---------- | ---------- | ---- | ---
1 | Channel title field can be submitted while empty | Error message stating "The title field is required" after submitting | Redirect to the channel's page with an empty title field | Restore validation checks to the Channel's title field before saving | Black | 2
2 | Channel query field can be submitted while empty | Error message stating "The query field is required" after submitting | Redirect to the channel's page with an empty query field | Restore validation checks to the Channel's query field before saving | Black | 1
3 | User's profile is completely writable, opening a security vulnerability from the client | "Unauthorized" exception thrown upon any writing attempts to the profile | No output. The write succeeds and the profile is (possibly maliciously) updated | Disable all writes to the user's profile field | White | 1
4 | The Astronomy package contains a bug that causes unsubscribing from Channels to break | Upon clicking the "unsubscribe" button, the button toggles back to a "subscribe" button | Upon clicking the "unsubscribe" button, nothing happens | Update the Astro package that contains the bug fix | Black | 1
5 | The preview isn't showing urls | Upon going to the channel page, the preview shows images | Upon going to the channel page it shows no images | Change the display policy for the browser | Black | 3
6 | cant call getUrls | Returns 4 image urls that are related to the channel query | No output the desktop client cant gain access to the astronomy class | Take channel ID | Black | 2
7 | clicking subscribe/unsubscribe doesnt do anything | User.me().getSubscriptions() shows the correct subscriptions | User.me().getSubscriptions() returns the incorrect subbed channels | add template event helpers to call meteor subscribe/unsubscribe methods | White | 2
8 | the channel page displays no info about the channel | A panel with the channel title, query, and preview images | nothing | subscribe to the 'oneChannel' collection | Black | 2
9 | users can subscribe and unsubscribe while logged out | 'unauthorized' error | User.me() is undefined error | check that the user is logged in before subscribing | White | 1
10 | The URLs received from the getURLs call are incorrectly formatted for delivery to the client | The urls should be a JSON list of strings | They're coming back as an Astronomy Channel Class | Change the method to return the channel data instead of the channel itself | White | 1
11 | The front page isn't displaying all the channels | There should be a list of all the created channels on the front page | The list of channels are only the ones the user created | Change the call to the mongo database to include all channels not just the ones the user created | Black | 2
12 | The user isn't automatically subscribed to a channel when they create it | The user should be subscribed to a channel when it's created to allow for usability | The user is shown they aren't subscribed to the channel | Automatically put the channel into the subscribed list of the user | Black | 3

