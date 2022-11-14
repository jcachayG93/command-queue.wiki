## Command Queue
An **angular** library that implements a way to update the UI inmediatelly while the commands are put in a queue to be processed at the server pace.

## Features
- The user can see the changes inmediatelly after an action is taken.
- No need to reload the ViewModel from the server after each command, as the local copy is kept in sync.
- A roll-back mechanism acts when an error happens, reloading the ViewModel from the server and emitting a notification so the app can show a message to the user.
- Designed to use **Optimistic Concurrency.**

## Understanding how it works
See the example in the next sections.

