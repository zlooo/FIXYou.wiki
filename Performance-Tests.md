# General notes
I do not have the hardware required to do extensive and proper performance tests. My private 6 or 7 years old PC has to do so please do not treat numbers that you see as absolute max, by themselves they are practically meaningless. Instead, the purpose is to compare FIXYou with other fix engines, like Quickfix, so that you might get a hint on what to expect out of FIXYou.
# Results
[[Scenario 1 - newOrderSingleSending|Performance-Tests#newordersinglesending]]
# Scenarios
## newOrderSingleSending
This scenario consists of following steps
1.Send login message with no credentials
2.Wait for login response from FIXYou/Quickfix
3.Send burst of NewOrderSingle messages, burst size is configured by -t option
4.For every NewOrderSingle message 3 ExecutionReport messages are expected, clordId field is used to match ExecutionReport to NewOrderSinge
5.Once all NewOrderSingle are sent, wait for all ExecutionReports to arrive