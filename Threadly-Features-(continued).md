We list the major/popular features here: [https://github.com/threadly/threadly/wiki/Threadly-Features](https://github.com/threadly/threadly/wiki/Threadly-Features)

This page is to describe other features which exist, but are either not as popular, as impressive, or as interesting.  Still it may be useful for some people to be aware of these.

***

## General Concurrency Tools
* RunnableChain, if you have many runnables that are ready to run, why not chain them together?  This way there is no synchronization, thread releasing and re-acquiring between runnables.  Thus allowing possible optimizations.

* SameThreadSubmitterExecutor, an implementation of threadly's "SubmitterExecutorInterface" (which extends java.util.concurrent.Executor), where everything that is executed is run on the same thread that submitted the task.  This handles possible exceptions by preventing them from escaping the executor (as often expected when you provide a task to an executor).

* ThrowableSurpressingRunnable, did you know that in java.util.concurrent.ScheduledExecutorService if you throw an exception from a recurring (scheduledAtFixedRate or scheduledWithFixedDelay) runnable the runnable will never run again?  This case, and others may make it useful to easily wrap a runnable so that it is incapable of throwing an exception.  If an exception does get thrown it will be provided to ExceptionUtils.handleException(t) (which will provide it to the UncaughtExceptionHandler if one is set, or print to std err otherwise).

***

## Debugging utilities
* DebugLogger, often times logging gives a bad conception of what order of operations things are happening in concurrent designs.  Or often times just adding logging can cause race conditions to disappear.  DebugLogger attempts to solve those problems (or at least help).  It does this by collecting log messages, storing the time which they came in (in nano seconds), and then order them.  Then in batches it prints the log messages out.  Since we are logging out asynchronously, and we try to have the storage of the log message very cheap, it hopefully will not impact the race condition your attempting to investigate.

* Profiler and ControlledThreadProfiler, These are utilities for helping to understand where the bottlenecks of your application are.  These break down what each thread is doing, as well as the system as a whole.  So you can understand where your CPU heavy operations are, where your lock contention exists, and other resources as well.

***

## Concurrent Unit Test Tools
* TestableScheduler, this is very similar to "NoThreadScheduler", except it allows you to supply the time, thus allowing things to happen faster than real time.  If you have an implementation with a recurring task and you want to unit test what happens when it runs the 5th time, while keeping the unit test fast, you can supply a time faster than real time to cause these executions.