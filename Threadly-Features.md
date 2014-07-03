## Overview
Threadly is a collection of utilities to help in concurrent development.  Those tools range from utilities used in the actual code, to utilities in helping to make the code produced more testable.  This library is particularly useful for getting legacy concurrent code under unit test.

Threadly has so many features that we have additional features listed on this page: [https://github.com/threadly/threadly/wiki/Threadly-Features-%28continued%29](https://github.com/threadly/threadly/wiki/Threadly-Features-%28continued%29)

***

## General Concurrency Tools
* PriorityScheduledExecutor - Another thread pool, but often times could be a better fit than using java.util.concurrent.ScheduledThreadPoolExecutor.  It offers a few advantages and disadvantages.  Often times it can be better performing, or at least equally performing.

PriorityScheduledExecutor provides calls that do, and do not return a future, so if a future is not necessary the performance hit can be avoided.

If you need a thread pool that implements java.util.concurrent.ScheduledExecutorService you can wrap it in "PriorityScheduledExecutorServiceWrapper".

PriorityScheduledExecutor removes tasks much easier than java.util.concurrent.ScheduledThreadPoolExecutor, by allowing you to just provide the original runnable, instead of requiring you to cast the future that was originally provided.

It offers the ability to submit tasks with a given priority.  Low priority tasks will be less aggressive about making new threads, thus taking better advantage of it being a thread pool if the execution time does not have to be very precise.  Using multiple priorities also reduces lock contention for higher priority tasks.

The other large difference compared to ScheduledThreadPoolExecutor is that the pool size is dynamic.  In ScheduledThreadPoolExecutor you can only provide one size, and that pool can not grow or shrink.  In this implementation you have a core size, max size, and workers can be expired if they are no longer used.

* ExecutorLimiter, SimpleSchedulerLimiter, SchedulerServiceLimiter and PrioritySchedulerLimiter - These are designed so you can control the amount of concurrency in different parts of code, while still taking maximum benefit of having one large thread pool.

The design is such so that you create one large pool, and then wrap it in one of these two wrappers.  You then pass the wrapper to your different parts of code.  It relies on the large pool in order to actually get a thread, but this prevents any one section of code from completely dominating the thread pool.

* TaskExecutorDistributor and TaskSchedulerDistributor provide you the ability to execute (or schedule) tasks with a given key such that tasks with the same key hash code will NEVER run concurrently.  This is designed as an ability to help the developer from having to deal with concurrent issues when ever possible.  It allows you to have multiple runnables or tasks that share memory, but don't force the developer to deal with synchronization and memory barriers (assuming they all share the same key).  These now also allow you to continue to use Future's with the key based execution.

*    NoThreadScheduler, sometimes even one thread is too many.  This provides you the ability to schedule tasks, or execute tasks on the scheduler, but they wont be run till you call .tick() on the scheduler.  This allows you to control which thread these tasks run on (since you have to explicitly call the .tick()).  A great example of where this could be useful is if you want to schedule tasks which can only run on a GUI thread.  Another example would be in NIO programming, where you want to modify the selector, you can just call .tick() before you call .select() on the selector to apply any modifications you need in a thread safe way (without worrying about blocking).

* ConcurrentArrayList is a thread safe array list that also implements a Dequeue.  It may be better performing than a CopyOnWriteArrayList depending on what the use case is.  It is able to avoid copies for some operations, primarily adding and removing from the ends of a list (and can be tuned for the specific application to possibly make copies very rare).

* FutureUtils provides some nice utilities for working with futures.  A couple of the nice operations are the ability to combine several futures, and either block till all have finished, or get a future which combines all the results for once they have completed.

* ListenerHelper and RunnableListenerHelper, listeners are a very common design pattern for asynchronous designs. ListenerHelper helps in building these designs (no matter what the interface for the listeners is), RunnableListenerHelper is a very efficent implementation designed around the common "Runnable" interface.  I am sure we have all done similar implementations a million times, this is one robust implementation that will hopefully reduce duplicated code in the future.  In addition there are varriants of these, "AsyncCallListenerHelper", and "DefaultExecutorListenerHelper" (the same exists for the Runnable version as well) which allow different threading designs around how listeners are called.

***

## Concurrent Unit Test Tools
* AsyncVerifier - used to verify operations which occurred asynchronously.  The AsyncVerifier allows you to assert failures/successes in other threads, and allow the main test thread to throw exceptions if any failures occur.  Thus blocking the main test thread until the sub-threads have completed.

* TestCondition - often times in doing unit test for asynchronous operations you have to wait for a condition to be come true.  This class gives a way to easily wait for those conditions to be true, or throw an exception if they do not happen after a given timeout.  The implementation of TestRunnable gives a good example of how this can be used.

* TestRunnable - a runnable structure that has common operations already implemented.  It gives two functions handleRunStart and handleRunFinish to allow people to optionally override to provide any test specific operation which is necessary.  You can see many examples in our own unit test code of how we are using this.