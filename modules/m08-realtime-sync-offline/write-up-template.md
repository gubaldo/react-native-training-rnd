# M08 Write-Up — Real-Time Sync and Offline

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own.

## What I built

Live sync across two devices and offline-safe editing for the to-do list.

## Why it's built this way (key decisions)

- onSnapshot stays in src/services/todoService.ts (subscribeToTodos) to isolate Firebase imports, and updates the TanStack Query cache via queryClient.setQueryData. It runs inside a useEffect in useTodosQuery and returns unsubscribe() on cleanup to prevent leaks, duplicates, and leftover data on sign-out.
- Firestore uses last-write-wins—the last edit to reach the server overwrites the earlier one. That's fine for a single-user to-do app, but not for multi-user collaboration.

## How to build it (teach it to the next trainee)

- Install NetInfo & rebuild
- Add subscribeToTodos in todoService.ts: Use onSnapshot(q, { includeMetadataChanges: true }, ...), reuse mapTodoDoc to convert Firestore Timestamp fields before Zod validation, and return hasPendingWrites and fromCache.
- Wire it into useTodosQuery: Call subscribeToTodos inside useEffect when ownerId exists, push updates into TanStack Query, store syncMeta in local state, and return unsubscribe() in cleanup.
- Show network status: Add a useNetworkStatus hook wrapping NetInfo.addEventListener (with cleanup) and handle null safely (isConnected === false). Show Online/Offline and Synced/Pending sync… on screen.
- Run the airplane-mode test to test the pending write and synced write.

## Concepts worth explaining

- RNFirebase caches loaded data on the device. When offline, reads come from cache and writes are queued locally, then automatically sent to the server once the network returns.
- Pending write (hasPendingWrites: true) is saved on your device and visible in the UI, but hasn't reached the server yet while synced write (hasPendingWrites: false) is confirmed by Firestore and will be visible to other devices.

## What tripped me up

None

## Checkpoint evidence

Go to evidence/m08 to see the screenshots.

## What I'd do differently

None
