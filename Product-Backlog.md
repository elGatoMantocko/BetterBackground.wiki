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

ID | Functional Requirements | Hours
--- | --- | ---
1 | As a guest, I should be able to make an account | 1
2 | As a user, I should be able to sign in to social accounts | 1
3 | As a user, I should be able to download the desktop client | 4
4 | A user should be able to create a BetterBackground channel using google image regex query | 8
5 | As a user, I should be able to browse user created channels | 16
6 | As a user, I should be able to browse my own channels | 8
7 | As a user, I should be able to subscribe to a user created channel | 8
8 | As a user, I should be able to unsubscribe from a channel | 4
9 | As a user, I should be able to choose a channel to set as my background | 16
10 | Users background should change according to what channel they select | 16
11 | A user should be able to skip the current background displayed | 4
12 | Users should be able to adjust frequency of background changing on the client app | 8
13 | Users should be able to authenticate to their account from the client | 8
14 | Images from the active channel should be synced to the client | 8
15 | The background should respond to the users weather at their location | 16
16 | Backgrounds are biased towards darker images at knight | 8
17 | Simplify the form so users don't have to write google queries | 16
18 | Users should be able to pause cycling of backgrounds | 8
19 | Users should be able to open the web url of the image | 2
20 | Users should be able to rate channels | 4
21 | Users should be able to filter channels based on rating | 16

---

## Non-functional Requirements

ID | Non-functional Requirements
--- | ---
1 | Users should be able to create a buffer of images to load
2 | Network activity should be virtually unnoticeable, as in it shouldn't slow down the network
3 | When a user picks a channel, it should change the background within a reasonable amount of time. (5 seconds)

---

## Use cases



---
