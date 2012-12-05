This is page for reporting on bugs/problems/issues, and dealing with FAQs.

### Negative profits?

The way BSE is currently written, even if a trader is hard-coded to never enter a loss-making quote, it can end up recording a negative profit in its `bookkeep()` call. 

At first sight this may look like a bug, but it is actually a consequence of the persistence of quotes on the LOB and the fact that traders in BSE can be issued with new customer-orders, with new limit prices: when `bookkeep()` is called, it calculates the trader's profit as the difference between the transaction price and the limit price of its _current_ order. But the transaction price is governed by whatever that trader's most recent order is on the LOB: if the trader received a new order after its most recent price was posted to the LOB, and the new order has a different price, then the profit calculation can be affected by the fact that the transaction went through at the old price: that is, the transaction price was a _stale price_.   

As currently configured, BSE doesn't allow traders to cancel previous quotes, and it coarsely simulates parallelism by on each iteration randomly picking a trader to poll for a new quote. So, even if BSE did allow for cancellation of previous quote there would still be the issue that it may be some time before a trader was selected to be polled for its latest quote, at which point that trader could then issue a cancellation. Of course, in practice the trader when polled would most likely issue a new quote, with a price determined by its new limit from its new customer-order.

For example, say a seller is working a sale order with a limit price of $10 and that seller's price of $11 happens to be the best on the ask LOB. Then the seller's customer order is replaced by a new one at $15 and, before the seller can issue a new order to the exchange (i.e., before it is polled to do so), its existing ask is lifted by a buyer, so the transaction executes at a price of $11. When the seller does its bookkeeping, it calculates its profit as $11 - $15, which is negative (i.e. -$4).

BSE could be altered so that rather than randomly choosing a trader on each iteration (which means that in principle there is a nonzero probability of there being an arbitrarily long time before a specific trader is next polled), instead the set of N traders is shuffled randomly and then the shuffled sequence is iterated through, with a reshuffle after every N iterations: this would randomize the order in which the traders are polled but guarantee that no trader waits longer than 2N iterations before it is next polled. While such a shuffling approach might reduce the frequency with which traders find themselves on the end of loss-making deals, it does not actually prevent it from happening.

If BSE was properly multi-threaded, with each trader running in parallel, traders could just fire cancellations or new quotes at the exchange the moment that they get their new orders. But in the current version they simply can't.

So, for that reason, these occasional losses are just part of the "cost of doing business" in BSE. :-)

As is discussed in the [footnote](https://github.com/davecliff/BristolStockExchange/wiki/Footnote:-How-realistic-is-all-this%3F), similar issues occur in real-world exchanges, where people worry about _slippage_ and _implementation shortfall_. 

So, think of it not so much as a bug, more of a feature.