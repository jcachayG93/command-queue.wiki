## Command Queue
An **angular** library that implements a way to update the UI inmediatelly while the commands are put in a queue to be processed at the server pace.
## Features
- The user can see the changes inmediatelly after an action is taken.
- A roll-back mechanism acts when an Optimistic concurrency error happens, reloading the ViewModel from the server.
## Work-flow
- You create a ViewModel.
- You create a ViewModelReader, whose job is to load the ViewModel from the server.
- You create a DataService, whose job is to execute a command in the server. With each command, this service sends the model version and gets an updated one in response.
- To use the library, you just need to inject the CommandQueueDataManager service and work with it.
