Figures 5.1 and 5.2 show the transaction-price time series, and the time series of accumulated profit, resulting from a single call to market_session() with 20 Giveaway traders, 20 Shavers, 20 ZICs, and 20 ZIPs, each split equally into 10 buyers and 10 sellers, specified in Snippet 5.1, using the supply and demand schedules that had previously been specified in Snippet 4.2.:


    order_sched = {'sup':sup_sched, 'dem':dem_sched,
                   'interval':30, 'timemode':'drip-poisson'}
    
    buyers_spec = [('GVWY',10),('SHVR',10),('ZIC',10),('ZIP',10)]
    sellers_spec = buyers_spec
    traders_spec = {'sellers':sellers_spec, 'buyers':buyers_spec}


Code Snippet 5.1: setting up for an experiment comparing four types of trader.


The market session was then run for three simulated minutes (180 seconds) starting at t=0, using the sequence of instructions in Snippet 5.2:


    dumpfile=open('test1data.csv','w')
    market_session('test1', 0, 180, traders_spec, order_schedule, dumpfile, True)
    tdump.close()


Code Snippet 5.2: running the experiment.


![FIGURE 5.1](http://lscits.cs.bris.ac.uk/BSE/wiki_images/fig5.1.png)
 

Figure 5.1: transaction-price time-series from three-way comparative test among 20 Giveaway, 20 Shaver, 20 ZIC, and 20 ZIP traders. Horizontal axis is time; vertical axis is price. 

The final parameter to market_session() is the Boolean flag dump_each_trade which determines how much output is written to the data dump-file: if True, then a line of summary data is written after every trade in the market session; if False then all that is written is a line of summary data for the situation at the end of the session. 


![FIGURE 5.2](http://lscits.cs.bris.ac.uk/BSE/wiki_images/fig5.2.png) 

Figure 5.2: Accumulated average profit per trader-type in the four-way comparison experiment whose transaction-price time-series was illustrated in Figure 5.1.

So, at the end of the session, as illustrated in Figure 5.2, the average accumulated profit per trader is best for ZIPs and lowest for Shavers. But this is just a single session, and the random assignment of orders to traders will have had some effect: maybe ZIP just got lucky. 
To run a proper comparative study, we need to do multiple sequences of statistically independent sessions, and then calculate appropriate summary statistics from, and/or perform appropriate tests of statistical significance on, the results. This is easily done, as shown in Snippet 5.3:

    tdump=open('bigtestdata.csv','w')
    trial = 1
    while (trial<1000):
        tid = 'trial%04d' % trial
        market_session(tid, 0.0, 180, traders_spec, order_schedule, tdump, False)
        trial = trial + 1
    tdump.close()


Code Snippet 5.3: running an experiment of 1000 independent trials. 

The file bigtestdata.csv that Snippet 5.3 produces will have 1000 lines in it, each line being the average accumulated profit per trader, for the four types of robot, after a session of 180 simulated seconds of market activity – in each of the 1000 trails, the sequence of order allocations is random, so the same sequence is unlikely to occur twice. The data from the 1000 sessions can then be analyzed to determine which type of robot makes the most profit on average in this particular test, with this specific pair of supply and demand schedules, and this particular 20:20:20:20 ratio of robot types. Altering the supply and demand or the ratio of robot types might change things significantly: establishing which robot trader performs best across a number of different supply and demand schedules, and with differing numbers and ratios of robot types, can require an awful lot of trials and tests. 

Snippet 5.4 shows code for systematically varying the ratios of trader-types in a market, keeping the ratio identical on the supply side and the demand side for each experiment. For four types of trader, and with an equal-balance ratio of 4:4:4:4 giving 16 buyers and 16 sellers, and with 50 trials for any one ratio, the code generates a sequence of 22,750 trials, and takes several hours to complete on a single laptop computer (and on a Raspberry Pi, it take several days).  For more comprehensive evaluations, run-times of days or weeks of continuous CPU time may be required, at which point it is better to split the run across multiple machines, perhaps via Amazon Web Services. 

    n_trader_types = 4
    equal_ratio_n = 4
    n_trials_per_ratio = 50
    n_traders = n_trader_types * equal_ratio_n
    
    fname = 'balances_%03d.csv' % equal_ratio_n
    
    tdump=open(fname,'w')
    
    min_n = 1
    
    trialnumber = 1
    trdr_1_n = min_n
    while trdr_1_n <= n_traders:
          trdr_2_n = min_n 
          while trdr_2_n <= n_traders - trdr_1_n:
                trdr_3_n = min_n
                while trdr_3_n <= n_traders - (trdr_1_n + trdr_2_n):
                      trdr_4_n = n_traders - (trdr_1_n + trdr_2_n + trdr_3_n)
                      if trdr_4_n >= min_n:
                            buyers_spec = [('GVWY', trdr_1_n),
                                            ('SHVR', trdr_2_n),
                                            ('ZIC',  trdr_3_n),
                                            ('ZIP',  trdr_4_n)]
                            sellers_spec = buyers_spec
                            traders_spec = {'sellers':sellers_spec,   
                                            'buyers':buyers_spec}
                            print buyers_spec
                            trial = 1
                            while trial <= n_trials_per_ratio:
                                  trial_id = 'trial%07d' % trialnumber
                                  market_session(trial_id, start_time, end_time,
                                                 traders_spec, order_sched, tdump,     
                                                 False)
                                  tdump.flush()
                                  trial = trial + 1
                                  trialnumber = trialnumber + 1
                   trdr_3_n += 1
              trdr_2_n += 1
         trdr_1_n += 1
    tdump.close()
    
    print trialnumber-1


Code Snippet 5.4: running an experiment with 32 traders (16 buyers and 16 sellers) of types Giveaway, Shaver, ZIC, and ZIP; with the ratio of the four types of traders being systematically varied across all possible nonzero values, and performing 50 independent trials for each specific ratio. This requires a total of 22,750 trials to be performed, and on a single CPU would take several hours of continuous computation.


Designing an appropriately structured set of experiments, and analyzing the potentially very large amounts of data that they generate, is a topic explored in depth by books such as those by Antony (2003), Cohen (1995), Field & Hole (2003), Janert (2010), and Montgomery (2012). 


