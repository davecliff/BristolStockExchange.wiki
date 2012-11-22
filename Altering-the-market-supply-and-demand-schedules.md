The flow of customer orders into the market is determined by the markets’ supply schedule (for sell orders) and demand schedule (for bid orders). These are specified in the order_schedule argument to the main `market_session()` method. Within BSE, the `customer_orders()` method reads the supply and demand schedules, and any additional parameters, and assigns customer orders to the schedules.

In his seminal market-trading experiments, Vernon Smith (1962) used the approach of simultaneously assigning orders to all the (human) traders in the experiment, and then allowing them to trade for a period that ended either when a time-limit (typically of around 10 minutes) was reached, or when no more orders could be executed, and then that session (or “trading day” as Smith called them) would be ended and a new batch of orders could be distributed to all traders, to initiate the next session. Smith’s early experiments typically involved five or six rounds of such simultaneous replenishment. In later experiments, Smith and his colleagues explored the effects of switching to continuous replenishment where the orders are trickle-fed into the market, with different traders receiving new orders at different times, rather than everyone getting new orders at the same time (see Cliff & Preist, 2001, for further discussion). 

Here we’ll look first at how to configure `order_schedule()` so that `customer_orders()` generates periodic simultaneous replenishment, as that’s the style of replenishment that was first used by Vernon Smith in his early experiments, and has since been used by many other experimenters. Say, for example, that we want to run an experiment lasting for 180 seconds (i.e., 3 minutes), where we replenish fresh orders to all traders once every 30 seconds, and that all orders, sell or buy, should be priced in the range $0.90-$1.10 with fixed spacing of orders between the minimum and the maximum (we’ll see exactly what that means, further below); we’d express that as follows:


    start = 0.0
    end = 180.0 
    range = (10, 190)
    supply_sched = [{'from':start, 'to':end, 'ranges':[range], 'stepmode':'fixed'}]
    demand_sched = [{'from':start, 'to':end, 'ranges':[range], 'stepmode':'fixed'}]
    order_schedule = {'sup':supply_sched, 'dem':demand_sched, 
                  'interval':30, ‘timemode’=’periodic’}

Code Snippet 4.1: setting up supply and demand to be symmetric (use the same schedule range and step-size), and with periodic replenishment of orders, once every 30 seconds. 


The value of `stepmode` in the schedules tells BSE how to generate the prices of orders across the specified range: the possible values for `stepmode` are as follows:

•	'fixed': prices are generated to give a constant difference between successive prices when sorted into order. This gives a regular stepped appearance to the supply and demand curves in the market, as shown in Figure 4.3. The supply and demand curves are explained in more detail in the text immediately below. 

•	'random': each order price is generated at random from a uniform distribution specified by the schedule’s ranges values. The supply and demand curves that result from using random mode can vary quite widely, from one call to the next, as illustrated in Figure 4.4. 

•	'jittered': order prices are generated with regular intervals, as in 'fixed' mode, but with some small random noise added in to break up the regularity, as illustrated in Figure 4.5.  The distribution of the noise is uniform over a range equal to the size of a single step if stepmode was'fixed'.

To understand how the schedules determine the supply and demand curves for the market, let’s take a very simple example where there are six traders, named T1 to T6, working buy orders for units priced at $1.50, $1.65, $1.80, $1.95, $2.10 and $2.25 respectively. If all the sellers in the market were offering at $2.30, only buyer T6 would be able to bid (because T6’s limit price is $2.25) and so the quantity demanded at $2.30 is 1. In fact, the quantity demanded is 1 for any price sufficiently high that only T6 can bid: so any price p where 2.10 < p ≤ 2.25. At prices above $2.25, none of the traders can bid, and so the quantity demanded is zero. But if all the sellers were offering at $2.00, then two buyers (T5 and T6) would be able to bid, and so the quantity demanded at $2.00 is 2. We can carry this on down to the situation where all the sellers are offering at $1.50, and the quantity demanded at $1.50 will be 6 because all the buyers are able to transact at that price. For any price lower than $1.50, the quantity demanded will still be 6, because there are only six buyers in the market. We can draw this relationship between price and quantity demanded as a line on a graph, the demand curve, as illustrated in Figure 4.1.

In exactly the same way, the array of limit-prices on sellers’ orders determines a supply curve for the market. Let’s add in five more traders, T7 to T11, who are working sell orders with limit prices $1.25, $1.35, $1.45, $1.55, and $1.65. The point where the supply and demand curves intersect determines the market’s equilibrium point, with its corresponding equilibrium price and equilibrium quantity, as illustrated in Figure 4.2. The equilibrium point is important because it is where supply and demand are balanced by competition among the buyers and sellers: that is, it is a competitive equilibrium. 

 
![example demand curve](http://lscits.cs.bris.ac.uk/BSE/wiki_images/fig4.1.png)


Figure 4.1: demand curve for six buyers. Horizontal axis is quantity; vertical axis is price. See text for discussion.


 
![example supply and demand curve](http://lscits.cs.bris.ac.uk/BSE/wiki_images/fig4.2.png)

Figure 4.2: adding the supply curve for five traders (in blue). The equilibrium point is given by the intersection of the supply and demand curves: the equilibrium price is $1.655 (indicated by the horizontal dashed line) and the equilibrium quantity is 4 (vertical dashed line).


In BSE, the parameters in order_schedule determine the minimum and maximum prices on the supply and demand curves, and the nature of how the values between the minimum and maximum are created (i.e., via steps that are either fixed, random, or jittered), but the number of steps on each curve is determined by how many traders there are working sell orders, and how many there are working buy orders – that is, by the number of sellers and the number of buyers in the market. These two numbers are specified separately, in the traders_spec parameter that is discussed in more detail in Section 5, below. 


![example supply and demand curve](http://lscits.cs.bris.ac.uk/BSE/wiki_images/fig4.3.png)
 

Figure 4.3: supply and demand curves when both supply_schedule and demand_schedule are set by 'ranges':[(10,190)] and 'stepmode':'fixed'.


![example supply and demand curve](http://lscits.cs.bris.ac.uk/BSE/wiki_images/fig4.4.png)
 

Figure 4.4: three example supply and demand curves generated when both schedules are set by 'ranges':[(10,190)] and 'stepmode':'random'.


![example supply and demand curve](http://lscits.cs.bris.ac.uk/BSE/wiki_images/fig4.5.png)


Figure 4.5: three example supply and demand curves generated when both schedules are set by 'ranges':[(10,190)] and 'stepmode':'jitter'.


If stepmode is set to 'random', then more than one range tuple can be specified in ranges, in which case customer_orders() then generates each order price by first choosing one of the range tuples at random (with each tuple being given equal probability) and then generating a number at random within that tuple. An example of the kind of supply and demand curve that this can be used to create is shown in Figure 4.6. Note that it is only when stepmode is 'random' that any additional range tuples in ranges are used: if stepmode is set to 'fixed' or 'jittered' and ranges contains more than one tuple, only the first tuple is used. 


 
![example supply and demand curve](http://lscits.cs.bris.ac.uk/BSE/wiki_images/fig4.6.png)

Figure 4.6: example supply and demand curves generated when both the supply and the demand schedules are set by 'ranges':[(25,50),(150,175)] and 'stepmode':'random'.


So far, we’ve looked at how customer_orders()  allows you to specify a single pair of supply and demand curves which are used for the duration of an experiment. However, in real markets the supply and demand curves change over time, meaning that the equilibrium price in the market is also very likely to dynamically alter. In the current version of customer_orders(), it is possible to switch between different supply and demand schedules over the duration of a market session. So, each individual supply or demand curve is specified as a Python dictionary data-structure, as we have seen previously, and the set of schedules is then a list of such dictionaries, as illustrated in the following code snippet:


    range1 = (10,190)
    range2 = (200,300)

    sup_sched = [ {'from':0, 'to':60, 'ranges':[range1], 'stepmode':'fixed'},
                  {'from':60, 'to':120, 'ranges':[range2], 'stepmode':'fixed'},
                  {'from':120, 'to':180, 'ranges':[range1], 'stepmode':'fixed'}
                ]
    dem_sched = sup_sched


Code Snippet 4.2: setting up demand and supply schedules that each hold constant for one minute, switching from Range1 to Range2 and then back to Range1 over three minutes. The equilibrium price of the market when supply and demand are both set by range1 is $1.00; the equilibrium price of the market when supply and demand are both set by range2 is $2.50.  


Snippet 4.2 defines a schedule that runs for three minutes, where for the first minute the supply and demand are as illustrated in Figure 4.3, with an equilibrium price of $1.00; then for the second minute the supply and demand curves are both shifted up to the range [$2.00, $3.00] with an equilibrium price of $2.50; and then in the final third of the experiment the supply and demand curves are re-set to those that were used in the first minute, so the equilibrium price reverts to $1.00.  Having the equilibrium price vary over the course of the market session is one way of increasing the realism of the experiment: in the snippet above, we’ve introduced a couple of “shock changes” where the equilibrium jumps suddenly to a new value. It’s important to ensure that automated traders can react appropriately to such shocks, and also to continuous smooth changes in the equilibrium price. 
  
Another way in which realism can be increased is to have the customer orders arrive in a continuous random stream, rather than periodically having every single trader being given a new customer order, all at the same instant. Such full periodic replenishment of customer orders is something that was introduced in Vernon Smith’s first ever experiments (reported in Smith, 1962) and which very many experimenters have used since, but there are good reasons for wanting to explore simulation experiments where instead the replenishment is continuous: in very many real-world markets, for much of the time, the flow of orders is much more like a continuous random drip-feed of orders into the market, rather than long periods of zero new orders punctuated by regular brief intense bursts when large numbers of new orders arrive. For more discussion of this, see Cliff & Preist (2001), De Luca et al. (2011), and Cartlidge & Cliff (2012). 

In customer_orders(), the time-distribution of new customer orders is specified via the timemode of the schedule. In the example output shown in Section 3 we had set timemode to 'periodic'.  We can alter this to a continuous drip-feed by instead setting timemode to one of the following three values:

•	'drip-fixed': for a schedule in which n traders are each to be re-supplied with orders over a period of p seconds, individual orders arrive regularly at a fixed interval of p/n seconds between each order, so the arrival time of the ith order is t=i*(p/(n-1)) for n>1. 

•	'drip-jitter': similar to 'drip-fixed', but the arrival time of the ith order is  given by t=i*(p/n)+U(0, p/n) where U(x, y) generates a random value from a uniform continuous distribution in the range [x, y]. Thus the longest possible inter-arrival time is 2p/n.

•	'drip-poisson': here the arrival of new orders is modelled as a poisson process, and hence the inter-arrival times of orders follows an exponential distribution. 

The random nature of the inter-arrival times when timemode is 'drip-jitter'or 'drip-poisson' means that generating a sequence of n new orders may result in the final order arrival time being at a time other than p; if this happens, it is detected by customer_orders() and the arrival times are then scaled up or down so that the nth order arrives at time p: this means that all three of the continuous-replenishment timemodes can be thought of as pseudo-periodic: the supply or demand schedule will fully replenish every p seconds. This pseudo-periodicity is useful for maintaining appropriate control over supply and demand when running comparative experiments, but it can be disabled if required (by setting the internal Boolean flag fittointerval to False). 

So, if we use the schedules shown in Snippet 4.2, resupplying every 30 seconds and with timemode set to 'drip-fixed', the kind of transaction-price time-series that we see are shown in Figure 4.7.


![example time series](http://lscits.cs.bris.ac.uk/BSE/wiki_images/fig4.7.png)
  


Figure 4.7: example transaction-price time-series from markets whose supply and demand curves are set by the code in Snippet 4.2, with continuous replenishment of orders. The equilibrium price P0 is indicated by the horizontal dashed line: in the first minute P0=$1.00, then at t=60 there is a “shock change” to P0=$2.50, and then after a further minute the equilibrium price undergoes another shock change at t=120 back to P0=$1.00. In each time-series, the response to the step-change in the equilibrium price as the schedule moves from range1 to range2 at t=60 and back from range2 to range1 at t=120 is clear.  In each market there are 40 buyers and 40 sellers: graph at top left shows results from market populated by Giveaway traders; top right shows results from ZIC traders; bottom left shows results from Shaver traders; and bottom right shows results from ZIC traders. 


Switching between different supply and demand schedules, to introduce “shock changes” in the market, is common practice in experimental economics and studies of automated trading systems. Although a market with shock changes is manifestly more challenging than one in which the supply and demand curves remain unchanged throughout the experiment, it could still be argued that such experimental markets differ from many real-world markets in one important regard: apart from the occasional step-change when the “shocks” occur, the supply and demand (and hence the equilibrium point) remain constant for long periods. In many real markets of major significance, transaction prices do not settle to some fixed value and hold at that equilibrium in a flat line; instead, the transaction prices are constantly varying, and those variations in transaction prices probably reflect constant dynamic changes in the underlying equilibrium point of the market, as the supply curve and demand curve dynamically vary.

In the current version of BSE, it is possible to introduce dynamic variation of the supply and demand curves by providing additional parameters in the schedule’s range. As before, the first two parameters in the range are the minimum and the maximum value son the schedule; but if a third parameter is supplied,  that is interpreted as an offset function offset(t), which specifies an offset value, that is added to the schedule’s minimum and maximum values at time t. If the supply schedule and the demand schedule have the same offset function, then the supply curve and demand curve are shifted up or down equally by the offset function at each time t and hence the equilibrium price is altered. This is best illustrated by an example: code snippet 4.3 shows an offset function that is a sine wave that grows in amplitude, and reduces its wavelength,  as time progresses. The baseline supply and demand curves in this example are each flat, a constant value of $0.95 for all sellers and a constant $1.05 for all buyers (experimental economists refer to this as a “box” schedule), but the variations in the offset function will move the curves off the baseline as time progresses.

    # schedule_offsetfn returns time-dependent offset on schedule prices
    def schedule_offsetfn(t):
        pi2 = math.pi * 2
        c = math.pi*3000
        wavelength = t/c
        gradient = 100*t/(c/pi2)
        amplitude = 100*t/(c/pi2)
        offset = gradient + amplitude * math.sin(wavelength*t)
        return int(round(offset,0))
    
    rangeS = (95, 95, schedule_offsetfn)
    rangeD = (105, 105, schedule_offsetfn)
    
    sup_sched = [ {'from':0, 'to':600, 'ranges':[rangeS], 'stepmode':'fixed'} ]
         
    dem_sched = [ {'from':0, 'to':600, 'ranges':[rangeD], 'stepmode':'fixed'} ]


Code Snippet 4.3: setting up demand and supply schedules that are each a single constant value for all buyers and all sellers, but which are then shifted up and down over the 10 minutes of the experiment by a sine wave that grows in amplitude over time, and decreases in wavelength over time, as specified in the offset function.


Figure 4.8 shows a transaction-price time series from one experiment run using the schedules set up in Snippet 4.3.



![Transactions for sinusoid](http://lscits.cs.bris.ac.uk/BSE/wiki_images/fig4.8.png)
 
 
Figure 4.8: transaction price time-series from a market where the supply and demand schedules in Snippet 4.3 are used, with 40 buyers and 40 sellers, each group divided into 10 Giveaway traders, 10 Shavers, 10 ZIC and 10 ZIP. The sinusoidal solid blue line indicates the market’s equilibrium price, the midpoint of supply and demand schedules at each time t; the crosses show individual transaction prices. 


If only one offset function is specified in a schedule range, that offset function is applied equally to all prices in the schedule. For more sophisticated dynamic variation of supply and demand, it is possible to specify two offset functions in the schedule range, in which case the first function (third value in the tuple) is the time-varying function applied to the range minimum, and the second function (fourth value in the tuple) is the time-varying function applied to the range maximum. So, if we were to define four separate offset functions, the code in Snippet 4.3 could be altered to read as follows:


    rangeS = (95, 95, S_sched_min_offsetfn, S_sched_max_offsetfn)
    rangeD = (105, 105, D_sched_min_offsetfn, D_sched_max_offsetfn)


Note that, in real financial markets, the dynamic variations in prices are often modelled mathematically as a “drunkard’s walk”, the kind of time series that you’d get if, at each time-step, you add a small random value to whatever the price was on the previous time-step. Approximations to this kind of time-series can be made in BSE by generating random values in the offset function: for example, in Snippet 4.3, random values from specific distributions could be added to gradient, amplitude and wavelength on each call. 

