Return to the top level features page here: [https://github.com/threadly/threadly/wiki/Threadly-Features](https://github.com/threadly/threadly/wiki/Threadly-Features)

## General Concurrency Tools
* **PriorityScheduler** - A thread pool which makes different trade offs from java.util.concurrent.ScheduledThreadPoolExecutor.  It offers a few advantages and disadvantages.  Often times it can be better performing, or at least equally performing.

Advantages compared to ScheduledThreadPoolExecutor:

Better .execute task performance.  Because it uses different structures for scheduled/recurring tasks from execute task we are able to use a structure which fits the job better.  This provides a DRAMATIC improvement in the performance of executed jobs.

The ability to provide a priority with a task means that things which are more critical are impacted less by things which are recurring or a delay wont matter as long as those low priority tasks are not starved.  Low priority tasks will delay longer if there is high usage on the pool, until they reach their maximum wait time (assuming that high priority tasks are not further delayed).  Using multiple priorities also reduces lock contention between the different priorities.

PriorityScheduler is only focused on the Runnable provided into it.  So for example removing a task you can provide the original runnable (not a returned future).  The runnables returned in .shutdownNow() are the original runnables, not wrapped in future tasks, etc, etc.

PriorityScheduler provides calls that do, and do not return a future, so if a future is not necessary the performance hit can be avoided.

If you need a thread pool that implements java.util.concurrent.ScheduledExecutorService you can wrap it in "PrioritySchedulerServiceWrapper".

The other large difference compared to ScheduledThreadPoolExecutor is that the pool size is adjustable at runtime.  In ScheduledThreadPoolExecutor you can only provide one size, and that pool can grow, but never shrink once started.  In this implementation you construct with a start size, and if you ever want to adjust the size it can be done at any point with calls to "setPoolSize".  This will NEVER interrupt or stop running tasks, but as they finish the threads will be destroyed.

A code example of using the PriorityScheduler can be seen here: [https://github.com/threadly/threadly_examples/blob/master/src/main/java/org/threadly/examples/features/PrioritySchedulerExample.java](https://github.com/threadly/threadly_examples/blob/master/src/main/java/org/threadly/examples/features/PrioritySchedulerExample.java)

* **UnfairExecutor** - A specialty executor, sacrificing fairness for speed.

This executor is primarily designed for work loads where there is lots of small, EQUALLY SIZED tasks, where execution order is not important, but instead speed is desired.  Because of it's internal design this executor will gain the most from systems with > 4 cores, as cores increase the gains also increase.  This can achieve anywhere from 2x to 15x (or more) from java.util.concurrent.ThreadPoolExecutor.  Because of it's nature if you want to use this Executor, you should read the javadocs carefully.

* **ExecutorQueueLimitRejector, SubmitterSchedulerQueueLimitRejector and SchedulerServiceQueueLimitRejector** - Wraps an executor/scheduler to limit how many queued tasks can exist until RejectedExecutionExceptions are thrown.  This can be independent of the pools limit, allowing differently tracked limits to different parts of the system, while using the same backing pool.

* **ExecutorLimiter, SubmitterSchedulerLimiter, and SchedulerServiceLimiter** - These are designed so you can control the amount of concurrency in different parts of code, while still taking maximum benefit of having one large thread pool.

The design is such so that you create one large pool, and then wrap it in one of these two wrappers.  You then pass the wrapper to your different parts of code.  It relies on the large pool in order to actually get a thread, but this prevents any one section of code from completely dominating the thread pool.

* **KeyedExecutorLimiter, KeyedSubmitterSchedulerLimiter, and KeyedSchedulerServiceLimiter** - Add the ability to limit concurrency for a specific key.  If single threaded concurrency per key is desired then KeyDistributedExecutor or KeyDistributedScheduler are a better option, but if you want to limit concurrent resource usage > 1, this can be a great option.

* **KeyDistributedExecutor and KeyDistributedScheduler** provide you the ability to execute (or schedule) tasks with a given key such that tasks with the same key hash code will NEVER run concurrently.  This is designed as an ability to help the developer from having to deal with concurrent issues when ever possible.  It allows you to have multiple runnables or tasks that share memory, but don't force the developer to deal with synchronization and memory barriers (assuming they all share the same key).  These now also allow you to continue to use Future's with the key based execution. (these were previously called "TaskExecutorDistributor" and "TaskSchedulerDistributor" respectively, but were renamed in 2.5.0)

* **NoThreadScheduler**, sometimes even one thread is too many.  This provides you the ability to schedule tasks, or execute tasks on the scheduler, but they wont be run till you call .tick() on the scheduler.  This allows you to control which thread these tasks run on (since you have to explicitly call the .tick()).  A great example of where this could be useful is if you want to schedule tasks which can only run on a GUI thread.  Another example would be in NIO programming, where you want to modify the selector, you can just call .tick() before you call .select() on the selector to apply any modifications you need in a thread safe way (without worrying about blocking).

* **ThreadRenamingRunnableWrapper, ThreadRenamingExecutorWrapper, ThreadRenamingSubmitterSchedulerWrapper, and ThreadRenamingSubmitterSchedulerWrapper** - Wrappers for runnables, executors, or other scheduling based thread pools so that the thread is renamed on execution.  This is to facilitate allowing different parts of code to use different sub-pools, or other wrapped executor types, and to have the thread named in a way so that we can understand the origin of execution.

* **FutureUtils** provides some nice utilities for working with futures.  It provides many things when dealing with collections of futures, for example canceling any which have not finished in a collection.  A couple of other the nice operations are the ability to combine several futures, and either block till all have finished, or get a future which combines all the results for once they have completed.  As well as being able to get different formats (for example give me a future which provides a list of all futures in the collection which had an error).

* **SchedulingUtils** Provides some utilities to handle the math around scheduling tasks around absolute times.  For example say you wanted a recurring task to run on the hour every hour.  Well the every hour part is easy (TimeUnit.HOURS.toMillis(1)), but this class helps you figure out what the initial delay in milliseconds needs to be.

* **ListenerHelper and RunnableListenerHelper**, listeners are a very common design pattern for asynchronous designs. ListenerHelper helps in building these designs (no matter what the interface for the listeners is), RunnableListenerHelper is a very efficent implementation designed around the common "Runnable" interface.  I am sure we have all done similar implementations a million times, this is one robust implementation that will hopefully reduce duplicated code in the future.  In addition there are varriants of these, "AsyncCallListenerHelper", and "DefaultExecutorListenerHelper" (the same exists for the Runnable version as well) which allow different threading designs around how listeners are called.

* **InvocationTee** Though useful in many ways besides concurrent design, this class uses ListenerHelper to make it easy to multiple invocations to multiple instances of a given interface.

* **ConcurrentArrayList** is a thread safe array list that also implements a Dequeue.  It may be better performing than a CopyOnWriteArrayList depending on what the use case is.  It is able to avoid copies for some operations, primarily adding and removing from the ends of a list (and can be tuned for the specific application to possibly make copies very rare).

* **RunnableChain**, if you have many runnables that are ready to run, why not chain them together?  This way there is no synchronization, thread releasing and re-acquiring between runnables.  Thus allowing possible optimizations.

* **SameThreadSubmitterExecutor**, an implementation of threadly's "SubmitterExecutorInterface" (which extends java.util.concurrent.Executor), where everything that is executed is run on the same thread that submitted the task.  This handles possible exceptions by preventing them from escaping the executor (as often expected when you provide a task to an executor).

* **ConfigurableThreadFactory**, A ThreadFactory implementation that allows easy configuration for the commonly needed changes for constructed threads.

* **ThrowableSuppressingRunnable**, did you know that in java.util.concurrent.ScheduledExecutorService if you throw an exception from a recurring (scheduledAtFixedRate or scheduledWithFixedDelay) runnable the runnable will never run again?  This case, and others may make it useful to easily wrap a runnable so that it is incapable of throwing an exception.  If an exception does get thrown it will be provided to ExceptionUtils.handleException(t) (which will provide it to the UncaughtExceptionHandler if one is set, or print to std err otherwise).

* **ExecuteOnGetFutureTask**, A RunnableFuture (aka FutureTask) implementation which starts execution on the .get() call if it has not already started executing in the thread pool.  This way if the result is needed ASAP, and the thread pool has not started execution, we can use the thread which otherwise would have been blocking on the .get() call to perform the execution.

* **ChainedRunnableListenableFuture**, This Future/Runnable implementation allows you to chain work to other ListenableFuture's which already were submitted to the thread pool.  For large quantities, of semi-long running tasks this can dramatically improve performance because the thread can continue to do more and more execution without having to release the thread back to the pool and getting another task.  There are of course concerns with stack overflows, and heap usage (which can possibly be helped with additionally using the "ClearOnGetSettableListenableFuture").  So you should read the javadocs and make sure you understand what is going on before doing this.

* **Watchdog** and **WatchdogCache**, this class allows you to provide a Future to them and ensure that they complete in time.  If they do not complete then a .cancel(boolean) will be invoked to cancel (and interrupt if constructed to do so).  This can be used for all sorts of timeout situations which may need to be handled.

* **AbstractService**, A small abstract implementation to help with building "Services" (either with their own thread, or running on a thread pool) which have a of being constructed, started, then stopped.  It is expected that after stopped, they are never restarted.