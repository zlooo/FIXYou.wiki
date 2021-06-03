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