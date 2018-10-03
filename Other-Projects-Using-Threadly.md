[Threadly_Examples](https://github.com/threadly/threadly/wiki/Examples-using-Threadly) is a good place to start to look at some example implementations using threadly.

[auroraArc](https://github.com/threadly/auroraArc) A JDBC driver for Amazon's Aurora databases, providing high reliability during fail over and easy secondary read server usage.

[ambush](https://github.com/threadly/ambush) A load testing library also released under the threadly name.  This tool uses threadly extensively for it's threading design and backing.

[litesockets](https://github.com/threadly/litesockets) is a NIO socket library also under the threadly name.  It uses threadly's KeyDristributedExecutor to control the threading for clients in a unique way.  Each connection appears to be single threaded, but in fact is backed by a thread pool.

Threadly's PriorityScheduler, UnfairExecutor, SingleThreadScheduler, TestableScheduler, Watchdog, FutureUtils (as well as extensive other ListenableFuture use), Clock, limiter pool wrappers, and MANY other features are used within several production components for the [FullContact Organization](https://github.com/FullContact).

Another organization which makes use of our PriorityScheduler, KeyDistributedExecutor, TestableScheduler, and other threadly features quite intensely is the [ReadyTalk Organization](https://github.com/ReadyTalk).

If you have a project that uses threadly, feel free to add it to this page.

Some additional github projects using threadly are:
* [deeplearning4j](https://github.com/deeplearning4j/deeplearning4j) - Machine learning / deep learning library that uses threadly pools
* [HomeRunDVR](https://github.com/jentfoo/HomeRunDVR) - DVR app that you schedule a recording, and then the app records the video stream from a HDHomeRun box.
* [JFileAnalyzer](https://github.com/jentfoo/JFileAnalyzer) - Tool for in parallel crawling directories and analyzing the files (for duplicated files, duplicated directories, and more).
* [XboxMediaProcessor](https://github.com/jentfoo/XboxMediaProcessor) - Tool for converting videos to be playable on the xbox 360.
* [SimpleHttpFileServer](https://github.com/jentfoo/SimpleHttpFileServer) - Simple file server, primarily used for testing and debugging.