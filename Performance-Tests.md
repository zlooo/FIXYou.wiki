# General notes
I do not have the hardware required to do extensive and proper performance tests. My 6 or 7 years old PC has to do so please do not treat numbers that you see as absolute max, by themselves they are practically meaningless. Instead, the purpose is to compare FIXYou with other fix engines, like Quickfix, so that you might get a hint on what to expect out of FIXYou. I've tried my best to keep conditions the same for every fix engine that's compared and to keep configuration comparable.
# Results
[[Scenario 1 - newOrderSingleSending no persistence|Performance-tests:-results#newordersinglesending]]<br/>
[[Scenario 1 - newOrderSingleSending no persistence memory profiling|Performance-tests:-Memory-Profiling-results#newordersinglesending]]

[[Scenario 2 - quoteStreaming no persistence|Performance-tests:-results#quotestreaming]]<br/>
[[Scenario 2 - quoteStreaming no persistence memory profiling|Performance-tests:-Memory-Profiling-results#quotestreaming]]
# Methodology
## Setup
I've done those tests using 2 physical machines, connected directly by network cable(no switch or hub). First PC was running fix engine and the other very simple, netty based fix message sending app. Both are actually [performance_tester](https://github.com/zlooo/FIXYou-tools/tree/master/performance_tester) just run with different params:
* fix engine - fixyou/quickfix acceptor -s newOrderSingleReceiving
* message sender - probe initiator -s newOrderSingleSending -t [number of test messages] -w [number of warmup messages]

Code is available [here](https://github.com/zlooo/FIXYou-tools/tree/master/performance_tester), you can check it out or run the test yourself. Scripts that help to automate running mutliple runs of performance tests are also available on referenced repository.

Machine specs:
* fix engine
  * cpu - intel core i5-4690K
  * ram - 8GB
  * network card - 1Gb
  * os - windows 10
* message sender
  * cpu - intel core i5-7200U
  * ram - 8GB
  * network card - 1Gb
  * os - windows 10

I've also done the same test but with both acceptor and initiator on the same machine, fix engine specs. Results are marked with `local` suffix.
## Running the test
Before whole suite a warmup consisting of 100000 messages has been run. Each test run consist of warmup messages as well, which processing time is not measured, followed by normal messages. Time has been measured by means of `System.nanoTime()`, start time after messages have been prepared and are ready to be sent, end time once last expected message has been received.

Each run has been done 10 times, logging out, disconnecting, connecting and logging back in again between iterations. Resulting value is a median of all iterations.

I've tested FIXYou and Quickfix using different combination of number of warmup and normal messages