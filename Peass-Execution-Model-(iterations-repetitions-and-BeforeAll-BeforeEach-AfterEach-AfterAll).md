# Repetitions and Iterations

Since the time function introduces noise and is time-consuming itself, Peass executes the workload inside of a given count of `repetitions`. Before and after all repetitions, a measurement is done; afterwards, only the time of the execution of `repetitions` executions of the workload is saved. This execution is first done `warmup` times for the warmup iterations; their measurement values are discarded. Afterwards, the executions are done `iteration` times for the measurement iterations. The resulting values are saved. 

This is repeated `vms` times for both versions.

# Before/After methods

For the measurement of JUnit 4 tests, the following order is currently applied:
* `@BeforeClass` methods are called
* For each iteration:
 * `@BeforeNoMeasurement` is executed
 * Repetition start time is recorded
 * For each repetition
   * `@Before` is executed
   * Test method itself is executed
   * `@After` is executed
 * Repetition end time is recorded
 * `@AfterNoMeasurement` is executed
* `@AfterClass` is executed

Since Peass automatically transforms your tests, `@BeforeNoMeasurement` and `@AfterNoMeasurement` will most likely not be present in your code.
