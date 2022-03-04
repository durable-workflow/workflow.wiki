# How does it work?
The library uses Laravel queued jobs and event sourced persistence to create durable coroutines.

## Queues
A queued job is a background process that is scheduled to run at a later time. Laravel supports running queues via Amazon SQS, Redis, or even a relational database.

## Event Sourcing
Event sourcing is way to build up the current state from a sequence of saved events rather than saving the state directly. It has several benefits such as providing a complete history of the execution events which can be used to resume a workflow if the server it is running on crashes.

## Coroutines
A coroutine is a function that allows execution to be suspended and resumed by returning control to the calling function. In PHP this is done
using the `yield` keyword inside a [generator](https://www.php.net/manual/en/language.generators.syntax.php). A generator is typically invoked by calling the [`Generator::current()`](https://www.php.net/manual/en/generator.current.php) method. This will execute the generator up to the first `yield` and then control will be returned to the caller.

## Putting It All Together
A workflow's `execute()` method is a generator. It works by `yield`'ing each activity. This allows the workflow to first check if the activity has already successfully completed. If so, the cached result is pulled from the event store and returned instead of running the activity a second time. If the activity hasn't been successfully completed before it will queue the activity to run. The workflow is then able to suspend execution until the activity completes or fails.

By calling multiple activities, a workflow can orchestrate the results between each of the activities.