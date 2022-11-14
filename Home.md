## Command Queue
An **angular** library to update the UI immediately while the commands are put in a queue to be processed at the server pace.

## Advantages
- Makes an app very responsive.
- Reduces server cost because we can afford longer latencies.
- Reduces bandwidth usage because we don't need to reload the model constantly.

## Features
- The user can see the changes immediately after an action is taken.
- A local copy of the View-Model is kept up to date, so there is no need to reload it after each command.
- A roll-back mechanism acts when an error happens, reloading the ViewModel from the server and emitting a notification so the app can show a message to the user.
- Designed to use **Optimistic Concurrency.**

## Understanding how it works
Please take a look at the example in the following sections.

***I appreciate you taking the time to read this documentation. Understanding a library can be taunting. If this documentation is not clear, please send me an email to [Julio Cachay](mailto:jcachay@mktg33.com)***

