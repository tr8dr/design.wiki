# Introduction
This document describes the design of a market interface as first implemented at Lehman Brothers and later extended in sojourn at other firms.  The goals of the design are as follows:

1. **Easily distributable**
   - self-organizing data
2. **Efficient implementation of scenarios and perturbations**
   - no need to copy supporting data
3. **KISS: Keep it Simple**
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
An instance of a "market" is just a cache of uniquely named self-organizing objects.  By self-organizing mean that objects are posited into the cache but are not explicitly linked to other objects, this is much more efficient in terms of both computation and programmatic overhead.  A dependency graph is determined on the fly, with lazy evaluation, just partially rendered for market data that is requested.  

## Dependencies
The dependency mechanism and update functionality is implemented in the base class for market objects, such that implementations need only provide:

```Kotlin
class MktSwapCurve: MktObject {
    ...

    // list of immediate dependencies
    override val dependencies : MktIdSet =
        get() = ...

    // refresh object given change in dependencies (called by market infrastructure)
    override fun refresh() { 
        ... 
    }

    // specific curve access and pricing functions
    ...
}
```

A given curve object, for example, has immediate dependencies (for example short term forwards, futures, swaps), where the short-term forwards could be, in turn, implied by forwards in the FX market.  In this case the curve dependency graph would be 3 deep, but only the IDs of the immediate next level in the dependency graph would be indicated.

Each object has a unique ID, rendered as a string and with a corresponding guid. Here are some IDs:

- FX:EUR:USD:SPOT:*
- FX:EUR:USD:SPOT:EBS
- FUT:DEPOSIT:USD:LIBOR:MAR18:*

(note that the last element is the source of the quote, where sometime we want to differentiate a quote from one source versus another.  "*" indicates the most liquid source and is used most often.).  Each type of ID is associated with a class which can both create and parse an ID, providing more information to the consumer. Here is an example of the ID class for FX spot / forwards:

```Kotlin
class MktFXId (id: String) : MktId {
    ...

    // primary currency
    val pccy: String =
        get() = ...
    // quoting currency
    val qccy: String =
        get() = ...
    // tenor of forward (including special case tenor 'SPOT')
    var tenor: Tenor =
        get() = ...
    
    override fun toString(): String = ...
}
```
