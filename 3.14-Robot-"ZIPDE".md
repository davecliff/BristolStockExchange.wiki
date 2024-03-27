ZIPDE stands for Zero Intelligence Plus with Differential Evolution, and is pronounced "zip-deee" (i.e., not "zee eye pee dee eee").

Rather than use a fixed set of hyperparameters for the ZIP trading algorithm, ZIPDE maintains a "population" of different _strategies_ where any one strategy is a vector of hyperparameter values to be used in the ZIP trading algorithm. A ZIPDE trader evaluates infinitely loops through a cycle of evaluating each of its strategies by trading with that strategy (i.e., with ZIP using that set of hyperparameter values) for some period of time; once all strategies in its population have been evaluated, ZIPDE uses a minimal version of the _differential evolution_ (DE) genetic algorithm variant first introduced by Storn & Price (1997). ZIPDE was introduced to explore long-term co-evolutionary dynamics in markets with adaptive trading entities, as a more sophisticated optimizer than the one used in ZIPSH. 

ZIPDE was introduced in this paper: D. Cliff (2023) Co-Evolution Causes Instability: Differential Evolution of ZIP Automated Traders in a Simulated Financial Market. In _Proceedings of the 2023 European Modeling and Simulation Symposium (EMSS23)_; Athens, Greece, Sep 18-20, 2023. A copy of the paper is available at SSRN here: [https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4480814](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4480814)

## References

Storn, R. and Price, K. (1997). Differential Evolution: A simple and efficient heuristic for global optimization
over continuous spaces. _Journal of Global Optimization,_ 11:341–359.



