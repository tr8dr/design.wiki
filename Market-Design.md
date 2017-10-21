# Introduction
This document describes the design of a market interface as first implemented at Lehman Brothers and later extended in sojourn at other firms.  The goals of the design are as follows:

1. **Easily distributable**
   - self-organizing data
2. **Efficient implementation of scenarios and perturbations**
   - no need to copy supporting data
3. **Simplicity**
   - should be easy to implement new market objects
   - should be easy to interact with as an API
4. **Lazy Evaluation**
   - avoid excess work and book keeping
5. **Lazy Definition of Hierarchies**
   - avoid explicit knowledge of computation graphs
6. **Scalable to high-frequency data**
   - want to be able to use for intra-day data with negligible penalty
   - machinery to handle event-based, incoming real-time data
   - on the fly and cached rolling time series and indicators

# High Level Architecture
The "market" is just a cache of uniquely named self-organizing objects.  By self-organizing mean that objects are posited into the cache but are not explicitly linked to other objects, this is much more efficient in terms of both computation and programmatic overhead.  A dependency graph is  
