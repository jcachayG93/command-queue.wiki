## Command Queue
An **angular** library that implements a way to update the UI inmediatelly while the commands are put in a queue to be processed at the server pace.
## Features
- The user can see the changes inmediatelly after an action is taken.
- A local copy of the ViewModel is updated to reflect changes, so there is no need to reload the ViewModel from the server after each command.
- A roll-back mechanism acts when an Optimistic concurrency error happens, reloading the ViewModel from the server and emitting a notification so the app can show a message to the user.

