## Required Services & Types

This library requires you to provide implementations for the following services via the angular Dependency Injection Container:
- CommandQueueDataService
- CommandQueueUpdateViewModelFunctionFactoryService
- CommandQueueViewModelReaderService

You will also need to create the following classes:
- Commands for each action that mutates the data.
- a ViewModel that represents the data.

For examples of these implementations, see [The example app in StackBlitz](https://stackblitz.com/edit/angular-ivy-rbtbbt?file=README.md) and the following sections.

## Optimistic Concurrency and the Command Queue

The data has a version number. When the library reads the data from the server, it receives and store this number. Each time a command is sent to the server, the version is also sent. The server responds with the new, updated, version.

The library adds the commands to a queue, to be executed one after another. So when a command executes it will be sent with the model version returned from the previous request.

## Synchronized local view model
With each command, the library will apply an update function to the local copy of the ViewModel so it does not have to reload one from the server each time. This way the user can be the result of the action immediately despite server latency.

## Command Cancellation & rollback
If the server response contains an error, the library will:
- Cancel pending commands.
- Reload the ViewModel, effectively rolling back any pending command.
- Notify the user (the client app can handle this notification, for example, showing a dialog)

## API
The [CommandQueueDataManagerService](https://github.com/jcachayG93/command-queue/blob/main/src/workspace/projects/jcg-command-queue/src/lib/api/command-queue-data-manager.service.ts) is the main api to interact with the library. 

### Read the ViewModel
The first thing to do is to read the ViewModel

```
abstract readViewModel():Observable<void>;
```
This observable resolves once the ViewModel is read, which means, this property is not null
```
abstract get viewModel() : CommandQueueViewModel | null;
```
The viewModel property type is the **CommandQueueViewModel** interface, but you can cast it to the ViewModel that is been used in the **ViewModelDataReader**, for example:

### Execute commands
> Adds a command to the queue to be processed at the server pace while updating the local viewModel immediately.
```
abstract executeCommand(cmd : CommandQueueCommand):void;
```
### See how many commands are in the queue
It is a good idea to have a UI element that tells the user how many commands are pending to be processed, perhaps a progress bar. To get the value for this use the following property:

```
abstract get commandsInQueue():number;
```

### Notifications
Notifications are available as properties, the client app can subscribe to this subjects as needed.

#### onViewModelChanged notification
```
abstract get onViewModelChanged():Subject<void>;
```
> Emits when the view model changes: data is read, a command is executed or an error occurs and the data is reloaded.

For example, I use this notification for a large application that has components with their own models. So, each time the view model changes, those models are remapped.

#### onViewModelReadFromServer
```
abstract get onViewModelReadFromServer():Subject<void>;
```
> Emits when the view model is read from the server. 

This happens when you subscribe to this method:
```
abstract readViewModel():Observable<void>;
``` 

Or when a write error occurs and the data is reloaded.


#### onWriteErrorOcurred

```
 abstract get onWriteErrorOccurred():Subject<Error>;
```

> Emits when a command is rejected by the server.

Subject argument is the error.

You should notify the user when this happens, because the pending commands will be cancelled and the view-model rolled back to the latest server version. From the user perspective, some changes will be lost and the UI data will change unexpectedly. The notification must explain what is happening.

### cancelCommands
The following method cancels all pending commands:

```
abstract cancelCommands():void;
```
### get the current local model version
```
abstract get modelVersion():number;
```

