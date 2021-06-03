# General notes
I do not have the hardware required to do extensive and proper performance tests. My 6 or 7 years old PC has to do so please do not treat numbers that you see as absolute max, by themselves they are practically meaningless. Instead, the purpose is to compare FIXYou with other fix engines, like Quickfix, so that you might get a hint on what to expect out of FIXYou. I've tried my best to keep conditions the same for every fix engine that's compared and to keep configuration comparable.
# Results
[[Scenario 1 - newOrderSingleSending no persistence|Performance-Tests#newordersinglesending]]
[[Scenario 2 - quoteStreaming no persistence|Performance-Tests#quotestreaming]]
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

# Scenarios
## newOrderSingleSending
This scenario consists of following steps
1. Send login message with no credentials
2. Wait for login response from FIXYou/Quickfix
3. Send burst of NewOrderSingle messages, burst size is configured by -t option
4. For every NewOrderSingle message 3 ExecutionReport messages are expected, clordId field is used to match ExecutionReport to NewOrderSinge
5. Once all NewOrderSingle are sent, wait for all ExecutionReports to arrive

Combinations of warmup and normal messages tested
* warmup 1000, normal 1000
* warmup 2000, normal 5000
* warmup 3000, normal 10000
* warmup 5000, normal 20000
* warmup 10000, normal 100000
* warmup 20000, normal 200000
* warmup 50000, normal 500000
### local
![](http://strony.toya.net.pl/~smokwawelski/fixyou/performance/localNewOrderSingle.JPG)
### 2 machines
![](http://strony.toya.net.pl/~smokwawelski/fixyou/performance/2MachinesNewOrderSingle.JPG)

In this scenarion FIXYou is not spectacularly better but all in all it is on top.
## quoteStreaming
This scenario cosists of following steps
1. Send login message with no credentials
2. Wait for login response
3. Send Quote Request message, type `R`
4. Wait for specified number of Quote, type `S`, messages
5. Send Quote Cancel message, type `Z`

Combinations of warmup and normal messages tested
* warmup 30000, normal 30000
* warmup 60000, normal 150000
* warmup 90000, normal 300000
* warmup 150000, normal 600000
* warmup 300000, normal 3000000
* warmup 600000, normal 6000000
* warmup 1500000, normal 15000000

Unfortunately neither Quickfix nor Fixio could handle higher amounts of messages. Despite `-Xmx5g` setting both errored out with `OutOfMemoryError: GC Overhead Limit Exceeded`
### local
![](http://strony.toya.net.pl/~smokwawelski/fixyou/performance/localQuoteStreaming.JPG)
### 2 machines
![](http://strony.toya.net.pl/~smokwawelski/fixyou/performance/2MachinesQuoteStreaming.JPG)


***
Want to see results for more scenarios? Please [let me know](https://github.com/zlooo/FIXYou#contact-info-), I'll try to make that happen