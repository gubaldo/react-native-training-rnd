# M03 Write-Up — iOS and Android Project Basics

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own.

## What I built

Three EAS build profiles (Dev, Staging, Prod) for the profile app, each with its own identity.

## Why it's built this way (key decisions)

- app.config.js maps APP_VARIANT through VARIANTS while eas.json defines development, preview and production profiles.

- native folder
  - iOS: Bundle ID (PRODUCT_BUNDLE_IDENTIFIER) and version/build numbers (MARKETING_VERSION, CURRENT_PROJECT_VERSION) are in ios/PersonalProfileApp.xcodeproj/project.pbxproj.
  - android: Package name (applicationId / namespace) plus versionName and versionCode are in android/app/build.gradle.

## How to build it (teach it to the next trainee)

Set up VARIANTS in app.config.js: Read process.env.APP_VARIANT || "production" and return distinct name (PersonalProfileApp (Dev), PersonalProfileApp (Staging), PersonalProfileApp), bundleId (org.name.PersonalProfileApp.dev, .staging, and base ID), icon, and scheme per variant.

Configure eas.json: Set "env": { "APP_VARIANT": ... } on development, preview, and production, add "developmentClient": true and "distribution": "internal" on development, "distribution": "internal" on preview, and "android": { "buildType": "apk" } across all three.

Sync native files: Run npx expo prebuild whenever native identifiers, schemes, or icons change so ios/ and android/ stay in sync, then commit the changes.

Build and install all three: Run EAS builds for development, preview, and production and install all three APKs/builds on one device, simulator, or emulator.

## Concepts worth explaining

Committing ios/ and android/ keeps native project settings, custom native code, and builds consistent and inspectable across runs instead of drifting or silently regenerating.

## What tripped me up

Encountered same packege when building so i encountered an error. Need to run APP_VARIANT=SELECTED_ENVIRONMENT npx expo prebuild --clean first to set the environment.

## Checkpoint evidence

Go to evidence/m03 to see the screenshot and md files.

## What I'd do differently

Check APP_VARIANT to be familiarized on what apps are you building.
