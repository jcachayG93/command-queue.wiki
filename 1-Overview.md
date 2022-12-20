## Required Services & Types

This library requires you to provide implementations for the following types:
- CommandQueueDataService
- CommandQueueUpdateViewModelFunctionFactory
- CommandQueueViewModelReader

You will also need to create the following classes:
- Commands for each action that mutates the data.
- a ViewModel that represents the data.

For examples of these implementations, see [The example project](https://github.com/jcachayG93/command-queue-example-v2) and the following sections.

## Optimistic Concurrency and the Command Queue, a class that extends this:
```
export abstract class ConcurrencyToken
{

}
```
Whichever data the token contains is not a concern of this library. All it does is store the token from one response and pass it to the next request. 

For example, you could have a data version value as a property of this token, and so, the token represents this value.

When the library reads the data from the server, it receives and stores the token. Each time a command is sent to the server, the token received as a response from the previous request is also sent, and so on.

## Synchronized local view model
With each command, the library will apply an update function to the local copy of the View-model, so it does not have to reload one from the server each time. This way the user can be the result of the action immediately despite server latency.

## Command Cancellation & rollback
If the server response contains an error, the library will:
- Cancel pending commands.
- Reload the View model, effectively rolling back all pending commands.
- Notify the user, via a subject (the client app can handle this notification, for example, showing a dialog)

## API
The [CommandQueueDataManager](https://github.com/jcachayG93/command-queue/blob/main/src/workspace/projects/jcg-command-queue/src/lib/api/CommandQueueDataManager.ts) is the main api to interact with the library. You can use this class or extend it.

It constructor has the following signature:
```
 constructor(
    private reader : CommandQueueViewModelReader,
    private queueFactory : QueueFactory,
    private updateViewModelFunctionFactory : CommandQueueUpdateViewModelFunctionFactory) {
    this.initializeQueue();
  }
```

### Read the ViewModel
The first thing to do is to read the ViewModel

```
readViewModel():Observable<void>;
```
This observable resolves once the ViewModel is read, which means, this property is not null
```
get viewModel() : CommandQueueViewModel | null;
```
The view-Model property type is the **CommandQueueViewModel** interface, but you can cast it to the View-Model used by your implementations.

### Execute commands
> Adds a command to the queue to be processed at the server pace while updating the local view-Model immediately.
```
executeCommand(cmd : CommandQueueCommand):void;
```

### Execute batch commands with view-model assertion
This is a variant that allows to pass a batch of commands. The view-model is updated and then asserted before the commands are added to the queue
```
 executeCommands(cmds:CommandQueueCommand[],
                  assertFunction : IAssertViewModelFunction):void;
```

### Get the commands in the queue
The commands in the queue are commands that have not been processed by the server but those changes are reflected in the view-model (because the view-model is updated instantly.

This method is used to get the pending commands

```
get pendingCommands():CommandQueueCommand[];
```

### Notifications
Notifications are available as properties, the client app can subscribe to this subjects as needed.

#### onViewModelUpdated notification
```
abstract get onViewModelUpdated():Subject<void>;
```
> Emits when the view model changes: data is read, a command is executed or an error occurs and the data is reloaded.

For example, I use this notification for a large application that has components with their own models. So, each time the view model changes, those models are remapped.

#### onViewModelReadFromServer
```
get onViewModelReadFromServer():Subject<void>;
```
> Emits when the view model is read from the server. 

This happens when you subscribe to this method:
```
readViewModel():Observable<void>;
``` 

Or when a write error occurs and the data is reloaded.


#### onWriteErrorOcurred

```
get onWriteErrorOccurred():Subject<Error>;
```

> Emits when a command is rejected by the server.

Subject argument is the error.

You should notify the user when this happens, because the pending commands will be cancelled and the view-model rolled back to the latest server version. From the user perspective, some changes will be lost and the UI data will change unexpectedly. The notification must explain what is happening.

### cancelCommands
The following method cancels all pending commands:

```
cancelCommands():void;
```
### get the current local concurrency token.
This is the last concurrency token received after executing the previous command.
```
get currentToken():ConcurrencyToken | null;
```

