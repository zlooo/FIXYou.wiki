# General notes
Using YourKit Java Profiler I've done memory profiling. I haven't measured allocation rate but pretty much everything else is clearly visible on screenshots below

# Results
## newOrderSingleSending
Scenario is described [[here|Performance-tests:-results#newordersinglesending]]. Measurements taken for 500K messages
### FixYOU
There is definietly room for improvement but I'm pretty satisfied with the results so far. 24 collections all minor
![](http://strony.toya.net.pl/~smokwawelski/fixyou/memory/memoryFIXYouNewOrderSingle.JPG)
### Quickfix
Not super bad but unfortunately way worse than FixYOU, about **172 times** worse, ~2415 ms vs ~14 ms of gc pauses. In total 55 collections all minor
![](http://strony.toya.net.pl/~smokwawelski/fixyou/memory/memoryQuickfixNewOrderSingle.JPG)
## quoteStreaming
Scenario is described [[here|Performance-tests:-results#quotestreaming]]. Measurements taken for 15M messages.
### FixYOU
A sharp wavy pattern in eden space usage is visible but it's stable and consistent. Neither memory usage nor gc frequency increases, 33 collections all minor
![](http://strony.toya.net.pl/~smokwawelski/fixyou/memory/memoryFIXYouQuoteStreaming_1.JPG)
![](http://strony.toya.net.pl/~smokwawelski/fixyou/memory/memoryFIXYouQuoteStreaming_2.JPG)
### Quickfix
I'm super disappointed with quickfix result. As mentioned [[here|Performance-tests:-results#quotestreaming]] result was `OutOfMemoryError: GC Overhead Limit Exceeded`. I've double checked, I've used `NoopStoreFactory`, visible [here](https://github.com/zlooo/FIXYou-tools/blob/master/performance_tester/src/main/java/io/github/zlooo/performance/tester/QuickfixClient.java#L31)
![](http://strony.toya.net.pl/~smokwawelski/fixyou/memory/memoryQuickfixQuoteStreaming_1.JPG)
![](http://strony.toya.net.pl/~smokwawelski/fixyou/memory/memoryQuickfixQuoteStreaming_2.JPG)
![](http://strony.toya.net.pl/~smokwawelski/fixyou/memory/memoryQuickfixQuoteStreaming_3.JPG)
![](http://strony.toya.net.pl/~smokwawelski/fixyou/memory/memoryQuickfixQuoteStreaming_4.JPG)