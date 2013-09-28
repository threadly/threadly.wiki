We have an entire repo which contains examples of using the Threadly library.  Check out the github page, and download the source for those examples here: [https://github.com/threadly/threadly_examples](https://github.com/threadly/threadly_examples)

You can also download the automatically compiled jar from our CloudBees ci page here: [https://threadly.ci.cloudbees.com/view/Threadly/job/Threadly_Examples](https://threadly.ci.cloudbees.com/view/Threadly/job/Threadly_Examples)

If there are ever any questions or problems with the examples, feel free to submit issues under the Threadly project for them.  The wiki and issues have been disabled for threadly_examples because those should all be done here.  The only reason the repositories are split is to keep the code separate.

## Fractal example
This fractal builds the Mandelbrot, this one was chosen because it's such a good candidate to compute in parallel.  This automatically chooses a thread count based on the number of available processors in the system, trying to take good use of the available hardware.

It uses the Threadly CallableDistributor to submit a job for each line of pixels to produce the image.  Once all callables have been submitted, it then requests the results for each line of pixels and copies that int[] into one which will represent the entire image.  Threadly makes this task simple because the results are provided via a key to indicate which line of pixels were produce.  It also makes it simple in that Threadly handles all the blocking and checking for when a given result line is done.  Thus allowing us to get all the results in order, even if they were not completed in order.

### How to use ThreadlyFractal
Once you have the code checked out, and compiled using gradle (via the [same methods for threadly described here, just different repo](https://github.com/threadly/threadly/wiki/Building-and-Compiling)).  The application can be run by using the command: 
`java -cp build/libs/Threadly_Examples.jar org.threadly.examples.fractals.ThreadlyFractal`

Once the application starts, you can click and hold as you move the mouse to select an area of the fractal to zoom into.  You can right click to reset to the full view of the fractal.

## Prime number tester
This is a simple application which tests if a number (or possibly multiple numbers if supplied from the command line) are prime or not.  Right now the implementation uses an INCREDIBLY simplistic algorithm.  In the future I would like to implement in parallel it with AKS, but right now the best you get is a simple, but still in parallel calculation.

There is little unique about using threadly in this design, it just shows a simple example of submission of runnables and callables, and looking for the first result.

### How to use threadl PrimeTester
Once you have the code checked out, and compiled using gradle (via the [same methods for threadly described here, just different repo](https://github.com/threadly/threadly/wiki/Building-and-Compiling)).  The application can be run by using the command: 
`java -cp build/libs/Threadly_Examples.jar org.threadly.examples.prime.PrimeTester [number] [number] [number]...`

You can provide any where from 1 to thousands of numbers to test.  All numbers will be tested in parallel (so the results of the provided numbers may not be in the order you provided them in the command line).  The fewer the numbers of course, the faster the result will be calculated.

Once the application starts, you can click and hold as you move the mouse to select an area of the fractal to zoom into.  You can right click to reset to the full view of the fractal.