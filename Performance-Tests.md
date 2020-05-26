# General notes
I do not have the hardware required to do extensive and proper performance tests. My 6 or 7 years old PC has to do so please do not treat numbers that you see as absolute max, by themselves they are practically meaningless. Instead, the purpose is to compare FIXYou with other fix engines, like Quickfix, so that you might get a hint on what to expect out of FIXYou. I've tried my best to keep conditions the same for every fix engine that's compared and to keep configuration comparable.
# Results
[[Scenario 1 - newOrderSingleSending no persistence|Performance-Tests#newordersinglesending]]
# Methodology
## Setup
I've done those tests using 2 physical machines, connected directly by network cable(no switch or hub). First PC was running fix engine and the other very simple, netty based fix message sending app. Both are actually [performance_tester](https://github.com/zlooo/FIXYou-tools/tree/master/performance_tester) just run with different params:
* fix engine - fixyou/quickfix acceptor -s newOrderSingleReceiving
* message sender - probe initiator -s newOrderSingleSending -t [number of test messages] -w [number of warmup messages]

Code is available [here](https://github.com/zlooo/FIXYou-tools/tree/master/performance_tester), you can check it out or run the test yourself.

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
## Dictionary and performance
One more set of tests I've run is using FIXYou as acceptor but with minimal dictionary. It consisted of just couple of messages, logon, new order single, execution report and logout. Additionally every message had only minimal set of fields defined. Here are the results.
## Running the test
Each test run consist of warmup messages, which processing time is not measured, and normal messages. Time has been measured by means of `System.nanoTime()`, start time after messages have been prepared and are ready to be sent, end time once last execution report has been received.

Each run has been done 10 times, logging out, disconnecting, connecting and logging back in again between iterations. Resulting value is a median of all iterations.

As you can see in [[results|Performance-Tests#results]], I've tested FIXYou and Quickfix using different combination of number of warmup and normal messages
* warmup 1000, normal 1000
* warmup 2000, normal 5000
* warmup 3000, normal 10000
* warmup 5000, normal 20000
* warmup 10000, normal 100000
* warmup 20000, normal 200000
* warmup 50000, normal 500000
# Scenarios
## newOrderSingleSending
This scenario consists of following steps
1. Send login message with no credentials
2. Wait for login response from FIXYou/Quickfix
3. Send burst of NewOrderSingle messages, burst size is configured by -t option
4. For every NewOrderSingle message 3 ExecutionReport messages are expected, clordId field is used to match ExecutionReport to NewOrderSinge
5. Once all NewOrderSingle are sent, wait for all ExecutionReports to arrive

Want to see results for more scenarios? Please [let me know](https://github.com/zlooo/FIXYou#contact-info-), I'll try to make that happen