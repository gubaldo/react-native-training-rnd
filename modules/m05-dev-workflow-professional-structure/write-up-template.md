# M05 Write-Up — Dev Workflow and Professional Structure

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own.

## What I built

The restructured profile app, with its storage service and tightened TypeScript/lint setup.

## Why it's built this way (key decisions)

- Before this refactor, AsyncStorage was imported directly on the screen components. We created storage.ts to isolate the AsyncStorage and other components will not worry on the actual AsyncStorage implementation.
- Proper folder structure to make the project easier to track and navigate.

## How to build it (teach it to the next trainee)

1. Define the StorageService interface with the methods your app needs.
2. Export a single storage object and import storage in screens instead of AsyncStorage.

## Concepts worth explaining

Fast Refresh vs. Native Rebuild: Fast Refresh updates JS/TS code right away without losing the state. Native rebuild compiles the iOS/Android app binary itself, which is needed when adding or changing native packages.

## What tripped me up

None

## Checkpoint evidence

Go to evidence/m05 to see the txt files.

## What I'd do differently

Implement lint and TS rules from the start
