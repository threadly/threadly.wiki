This page is to help with how to transition between major versions.  It's still recommended to check the linked X.0 release notes to see new features or improvements (which are omitted from this guide).  In addition this guide is designed to cover only popular use cases to maintain brevity, if something seems missing check the linked release notes for the complete details.

Feel free to join us on our [Zulip Chat](https://threadly.zulipchat.com/) or file an issue on GitHub.

## 6.X -> 7.X
[https://github.com/threadly/threadly/releases/tag/release-7.0](https://github.com/threadly/threadly/releases/tag/release-7.0)
* Minimum JDK version was increased to 11

* `ListenableFutureTask` no longer supports a recurring or repeating mode of operation.  Because of that the `boolean` to define the mode is no longer accepted.  If you previously were passing a `false` for this argument it can be simply removed.  If recurring execution is needed this can be hacked in easily, and is available within the compatibility package.

* One of `ConfigurableThreadFactory`'s constructors has been removed, supplying an additional `null` argument at the end will match 6.X's functionality

* The above constructor change was also applied to `ThreadReferencingThreadFactory`.  Supplying an additional `null` argument at the end will match 6.X's functionality

* `new SameThreadSubmitterExecutor()` should be replaced with `SameThreadSubmitterExecutor.instance()`

* In `Profiler` invocations of `dump` where boolean `dumpIndividualThreads` is specified, now an additional argument  must be specified for the minimum number of times a stack had to be witnessed before it was reported.  Specifying an argument of `1` at the end will match 6.X's functionality.

* `UnsafeAccess` was removed without replacement to comply with JDK 17 support

## 5.X -> 6.X
[https://github.com/threadly/threadly/releases/tag/release-6.0](https://github.com/threadly/threadly/releases/tag/release-6.0)

* `org.threadly.test.concurrent` package has been moved to a new artifact at the maven coordinates `org.threadly:threadly-test:1.0`.

* `AbstractFutureCallbackFailureHandler` was removed, instead use `ListenableFuture.failureCallback(Consumer)`

* `AbstractFutureCallbackResultHandler` was removed, instead use `ListenableFuture.resultCallback(Consumer)`

* `FutureCallbackExceptionHandlerAdapter` was removed, instead use `ListenableFuture.failureCallback(Consumer)` (which allows an `ExceptionHandler` to be passed in)

* `FutureCallbackFailureHandler` was removed, instead use `ListenableFuture.failureCallback(Consumer)`

* `FutureCallbackResultHandler` was removed, instead use `ListenableFuture.resultCallback(Consumer)`

* `FutureUtils.scheduleWhileTaskResultNull` was removed, instead just implement a small Predicate with a `null` check and use `FutureUtils.scheduleWhile`

* `ListenableFuture.addCallback` was renamed to `ListenableFuture.callback`

* `ListenableFuture.addListener` was renamed to `ListenableFuture.listener`

* `Watchdog` was renamed and moved to `org.threadly.concurrent.future.watchdog.ConstantTimeWatchdog`

* `WatchdogCache` was renamed and moved to `org.threadly.concurrent.future.watchdog.MixedTimeWatchdog`

* `BlockingQueueConsumer` was replaced with a potentially more performant `Poller.consumeQueue` or a more direct replacement `org.threadly.concurrent.processing.BlockingQueueConsumer`

* `DoNothingRunnable` can not be constructed, instead `DoNothingRunnable.instance()` should be used.

* `RunnableCallableAdapter` can not be constructed, instead the static function `RunnableCallableAdapter.adapt` should be used.

## 4.x -> 5.x
[https://github.com/threadly/threadly/releases/tag/release-5.0](https://github.com/threadly/threadly/releases/tag/release-5.0)

* Executor / Scheduler interface were combined to a smaller set as follows:
  - `SubmitterExecutorInterface` -> `SubmitterExecutor`
  - `SimpleSchedulerInterface` -> `SchedulerService`
  - `SchedulerServiceInterface` -> `SchedulerService`
  - `PrioritySchedulerInterface` -> `PrioritySchedulerService`
  - `RunnableContainerInterface` -> `RunnableContainer`

* `org.threadly.concurrent.PrioritySchedulerStatisticTracker` was replaced with `org.threadly.concurrent.statistics.PrioritySchedulerStatisticTracker`

* `StringUtils.NEW_LINE` was removed since in JDK 1.7 and newer `System.lineSeparator()` can be a direct replacement.

* Wrappers moved into wrapper package `org.threadly.concurrent.wrapper` (with additional sub packages to keep things easier to find)

* ExecutorWrapper renamed into SubmitterExecutorAdapter (longer but more descriptive).

* PrioritySchedulerWrapper was replaced with PrioritySchedulerDefaultPriorityWrapper

* Thread renaming wrapper classes deprecated and renamed to be brief:
  -   `ThreadRenamingExecutorWrapper` -> `ThreadRenamingExecutor`
  -   `ThreadRenamingRunnableWrapper` -> `ThreadRenamingRunnable`
  -   `ThreadRenamingSchedulerServiceWrapper` -> `ThreadRenamingSchedulerService`
  -   `ThreadRenamingSubmitterSchedulerWrapper` -> `ThreadRenamingSubmitterScheduler`

* `StringUtils.randomString` renamed to `makeRandomString`

* `StringUtils.makeNonNull` rename to `nullToEmpty`

## 3.x -> 4.x
[https://github.com/threadly/threadly/releases/tag/release-4.0.0](https://github.com/threadly/threadly/releases/tag/release-4.0.0)

* Changed PriorityScheduler behavior so that thread quantities are no longer automatically scaled.  Instead the pool is constructed with a flat size (which is still lazily grown to).  The pool size can be changed still at any point during runtime, but it no longer will move between the core and max pool size.  This does NOT effect the ability to change the pool size manually during runtime.  If you wanted to make your own logic to intelligently size the pool this is still possible.

* Because the pool size is no longer dynamic, the behavior of high vs low priority tasks is changed as well.  Now low priority tasks will delay execution if high priority tasks are already waiting (unless they reach their max wait time and are delayed for less than existing high priority tasks).  This continues to ensure that tasks will not be starved, but actually provides a better behavior around low priority tasks (less aggressive).

* Removed previously deprecated `NoThreadScheduler.tick()` removed, to gain the same exception handling behavior as 3.x simply pass `null`.

* Removed previously deprecated FutureUtils.addCallback, now callbacks should just be added directly on the future (ie `ListenableFuture.addCallback(FutureCallback)`)

## 2.x -> 3.x
[https://github.com/threadly/threadly/releases/tag/release-3.0.0](https://github.com/threadly/threadly/releases/tag/release-3.0.0)

* `Clock.accurateTime()` has been renamed to `Clock.accurateTimeMillis()`

* `PriorityScheduledExecutor` has been renamed to `PriorityScheduler`

* `PriorityScheduledExecutorServiceWrapper` has been renamed to `PrioritySchedulerServiceWrapper`

* `ThrowableSurpressingRunnable` has been renamed to`ThrowableSuppressingRunnable`

* `TaskExecutorDistributor` has been replaced with `KeyDistributedExecutor`

* `TaskSchedulerDistributor` has been replaced with `KeyDistributedScheduler`

## 1.x -> 2.x

See release notes: [https://github.com/threadly/threadly/releases/tag/release-2.0.0](https://github.com/threadly/threadly/releases/tag/release-2.0.0)