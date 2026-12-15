# M06 Write-Up — Firebase on a Bare Project

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own.

## What I built

I built and connected a new react native app to a Firebase auth and database.

## Why it's built this way (key decisions)

- Each todo is saved in a todos collection with an ownerId, title, completed, createdAt, and updatedAt fields.
- Before (Failing test): I started with open rules (allow read, write: if request.auth != null;). When I ran my local emulator test, User B was able to read and edit User A's to-do, so my security test failed as expected.
- After (Passing test): I updated the rules to check that ownerId matches request.auth.uid. When I re-ran the test, User B was blocked and all tests passed.

## How to build it (teach it to the next trainee)

- Create the bare app.
- In the firebase console, create a project, turn on the email/password auth, and create a firestore database.
- Register and android and iOS apps. Then download the json and plist.
- Install and configure the native files.
- Create the auth and service files.
- Update the firestore rules.

## Concepts worth explaining

Aside from installing the Firebase packages, you need to download json and plist files from Firebase and wire them into native Android and iOS files. Without placing these files in the right folders and updating Gradle and Xcode, the native app won't connect to your Firebase project.

## What tripped me up

Firebase version that has an incompatible version with kotlin.

## Checkpoint evidence

Go to evidence/m06 to see the screenshots and txt files.

## What I'd do differently

None
