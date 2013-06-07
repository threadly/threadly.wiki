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