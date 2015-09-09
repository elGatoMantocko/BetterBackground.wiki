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
4 | A user should be able to create a BetterBackground channel | 6

---

## Non-functional Requirements

---

## Use cases

---
