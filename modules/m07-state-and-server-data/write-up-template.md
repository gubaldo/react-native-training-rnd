# M07 Write-Up — State and Server Data

> Fill this in as you go. Write it so a trainee starting this stage next cohort could follow your
> path on their own.

## What I built

- Todo service + zod to validate all inputs and outputs
- Server state + updates using TanStack Query to fetch, cache and update todos
- Zustand for local UI state

## Why it's built this way (key decisions)

- In useUpdateTodoMutation, onMutate cancels outgoing queries, saves the old cache, and updates the UI right away. If the save fails, onError restores the saved cache. onSettled invalidates the query so it stays in sync with Firestore.
- The service exposes listTodos, createTodo, updateTodo, and deleteTodo. Zod handles validation inputs before saving to Firestore and parsing Firestore results before returning them to the app.
- Added no-restricted-imports in ESLint to block react-native-firebase and firebase, then disabled it only for src/services

## How to build it (teach it to the next trainee)

- Wrap the app in QueryClientProvider (set retry: 0 for mutations so failures roll back right away).
- Create a shared query key like ['todos', ownerId].
- In onMutate: call cancelQueries, save previousTodos with getQueryData, update the cache with setQueryData, and return { previousTodos }.
- In onError: restore context.previousTodos using setQueryData.
- In onSettled: call invalidateQueries to refetch the real data from Firestore.
- Catch the error in the screen and display a clear message to the user.
- Test it with a dev toggle (setSimulateTodoWriteFailure(true)) that forces the save to fail.

## Concepts worth explaining

- TanStack Query: Server data from Firestore (todos).
- Zustand: Client-only UI state (filters, drafts).
- React Context: App-wide settings (theme, auth session).

## What tripped me up

None

## Checkpoint evidence

Go to evidence/m07 to see the screenshots, video and txt files.

## What I'd do differently

If you started this module over, what would you do differently?

None
