# General notes
I do not have the hardware required to do extensive and proper performance tests. My private 6 or 7 years old PC has to do so please do not treat numbers that you see as absolute max, by themselves they are practically meaningless. Instead, the purpose is to compare FIXYou with other fix engines, like Quickfix, so that you might get a hint on what to expect out of FIXYou.
# Results
[[Scenario 1 - newOrderSingleSending|Performance-Tests#newordersinglesending]]
# Methodology
## Setup
I've done those tests using 2 physical machines, connected directly by network cable(no switch or hub). First PC was running measured fix engine and the other very simple, netty based fix message sending app. Both are actually [performance_tester](https://github.com/zlooo/FIXYou-tools/tree/master/performance_tester) just run with different params:
* fix engine - fixyou/quickfix acceprot -s newOrderSingleReceiving
* message sender - probe initiator -s newOrderSingleSending -t [number of test messages] -w [number of warmup messages]
Code is available [here](https://github.com/zlooo/FIXYou-tools/tree/master/performance_tester), you can check it out or run the test yourself.

Machine specs:
* fix engine
  * cpu - intel [will give you precise model just need to check]
  * ram - 8GB
  * network card - 1Gb
  * os - windows 10
* message sender
  * cpu - intel core i5-7200U
  * ram - 8GB
  * network card - 1Gb
  * os - windows 10
# Scenarios
## newOrderSingleSending
This scenario consists of following steps
1.Send login message with no credentials
2.Wait for login response from FIXYou/Quickfix
3.Send burst of NewOrderSingle messages, burst size is configured by -t option
4.For every NewOrderSingle message 3 ExecutionReport messages are expected, clordId field is used to match ExecutionReport to NewOrderSinge
5.Once all NewOrderSingle are sent, wait for all ExecutionReports to arrive