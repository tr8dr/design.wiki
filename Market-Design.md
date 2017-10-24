# Introduction
This document describes the design of a market architecture that won out above a number of competing designs at Lehman Brothers and has evolved since then to encompass a wide variety of purposes.  The goals of the design are as follows:

1. **Easily distributable**
   - self-organizing data
2. **Efficient implementation of scenarios and perturbations**
   - no need to copy supporting data
3. **KISS: Keep it Simple**
   - should be easy to implement new market objects
   - should be easy to interact with as an API
   - no complex middleware or 3rd party libraries that may obscure behavior or introduce sources of complexity or failure later
4. **Lazy Evaluation**
   - avoid unnecessary work and book keeping
5. **Lazy Definition of Hierarchies**
   - avoid explicit knowledge of computation graphs in implementation
6. **Scalable to high-frequency data**
   - want to be able to use for intra-day data with negligible penalty
   - machinery to handle event-based, incoming real-time data
   - on the fly and cached rolling time series and indicators

# Architectural Overview
An instance of a "market" is just a cache of uniquely named
self-organizing objects.  By self-organizing mean that objects are
posited into the cache but are not explicitly linked to other objects,
this is much more efficient **[1]** in terms of both computation, coding
overhead **[2]**, and easier to prove correct.  A dependency graph is
determined on the fly, with lazy evaluation, where the dependency tree
is just partially rendered for market data that is requested.

[[/images/mkt/mkt-arch.png]]

**[1]** As the individual market quotes that make up a curve or vol surface are updated with fairly high frequency, whereas a total portfolio revaluation would tend to be done at lower frequency, lazy upstream evaluation of derivative structures (curves, surfaces, etc) given a change in underlying dependencies is a much more efficient approach.  The market architecture only refreshes derivative objects on demand, where a client of the API asks for a derivative object.   This reduces the computation load by perhaps 100x.

**[2]** Many alternative market architectures require explicit management of dependency calculation.  For example, if one changed a quote in calypso, would then explicitly need to recalculate a curve depending on the given quote.  This obligation might go up to several levels of upstream dependencies.  This reactive approach is also problematic as since market data streams serially, one needs to capture multiple quotes and decide on a consistent market snapshot before recomputing upstream dependencies. 

## Scenarios
Scenarios are expressed as derived markets, with virtual market data
(objects) linking back to a parent or chain of parent markets, with
the exception of data that needs to be perturbed in the scenario.  A
scenario has just the objects it needs to differentiate from the base
locally.  Access to all other market data (objects) creates linkage
back to the parent market on-the-fly in a lazy manner.  The smallest
possible scenario then involves just the creation of a virtual market
with 1 distinct object, but with the virtual linkage back to the
parent for thousands of other objects.

[[/images/mkt/scenario-arch.png]]

## Real-time & Timeseries 
The market has highly efficient data structures related to realtime collection and sampling of timeseries.  Some strategies or indicators may require some number of samples of historical data, whether by second, minute, day, etc, all of which may originate from a non-uniform event source (i.e. market ticks occur on non-uniform intervals). 

In addition components of a trading system may wish to subscribe to uniform events (as opposed to non-uniform market ticks), hence the market interface allows a variety of ways to subscribe or access events or time series data.


# Architecture, More Granularly
Below will walk through elements of how this comes together in linear fashion, so bear with me.

## Dependencies
The dependency mechanism and update functionality is implemented in the base class for market objects, such that implementations need only provide:

```Kotlin
class MktSwapCurve: MktObject {
    ...

    // list of immediate dependencies
    override val dependencies : MktIdList =
        get() = ...

    // refresh object given change in dependencies (called by market infrastructure lazily)
    override fun refresh() { 
        ... 
    }

    // data specific update / write
    fun write (...) {
        ...
    }

    // specific curve access and pricing functions
    ...
}
```

A given curve object, for example, has immediate dependencie: short term forwards (OIS or otherwise), futures, swaps, and configuration.  The short-term forwards could, in turn, be implied by FX forwards in the FX market.  In this case the curve dependency graph would be 4 deep, but only the IDs of the immediate next level in the dependency graph would be indicated:

- IR curve -> implied forward rate -> { forward fx, foreign ccy IR curve } -> foreign ccy IR curve dependencies 

Each object has a unique ID, rendered as a string and with a corresponding guid. Here are some IDs:

- FX:EUR:USD:SPOT:*
- FX:EUR:USD:SPOT:EBS
- FUT:DEPOSIT:USD:LIBOR:MAR18:*

(note that the last element is the source of the quote, where sometime we want to differentiate a quote from one source versus another.  "*" indicates the most liquid source and is used most often.).  

Each type of ID is associated with a class which can both create and parse an ID, providing more information to the consumer. Here is an example of the ID class for FX spot / forwards:

```Kotlin
class MktFXId (pccy: String, qccy: String, tenor: Tenor = Tenor.SPOT, exch: String = "*") : MktId {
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

    override fun toGUID(): int64 = ...
}
```

The market ID class is just a constructor / informational class that resolves to a 64 bit guid.  It is convenient to construct dependencies or queries with these classes, though internally will just utilize guids.  A curve needs to indicate its structural dependencies, whereas guids will be meaningless at the point of definition.

## Market & Trades
Below is an outline as to how this design interacts with trades:

1. Each Trade indicates a list of dependencies (MktIdList)
   - this allows one to determine both what market data is required for a trade or portfolio as well as what risks / scenarios are relevant
   - also can be used to determine which trades to recompute based on view that certain data has changed
2. Each trade type implements ```Price (mkt: IMarket)```, reaching out to an ```IMarket``` to retrieve either raw data, derivative data, or calling fundamental pricing functions for curves, surfaces, etc.

The market interface, in addition to providing fundamental read, write, and manipulation function, also provides a wealth of pricing functions.  

A very low level approach to getting a forward rate would be:
```Kotlin
val curveId = new MktIRCurveId("USD:LIBOR")
val curve = market.get (curveId) as MktIRCurve

val start = new FDate("2018-1-10")
var end = asof.addTenor (Tenor.M1, DateRoll.ModifiedFollowing)

val fwd = curve.forward (start, end, DayCount.ACT_360)
```
However, avoiding direct knowledge of the market objects can just call pricing functions on the API:
```Kotlin
market.IRForward ("USD:LIBOR", start, end, DayCount.ACT_360)
```

## Market & Instruments
The market IDs should also be a means to identify instrument definitions.  For example, will want to be able lookup how the SWAP:USD:LIBOR:1Y:6M:* is defined for curve building.  An instrument map should provide the attributes.  In this case, perhaps (ignore the XML, could just as well be json):

```XML
<irswap ref='USD:LIBOR:*:6M:*:*'>
    <spotdays>2</spotdays>

    <fixedleg>
        <freq>6M</freq>
        <daycount>30U/360</daycount>
        <calendar>LON:NYC</calendar>
        <roll>MF</roll>
        <endend>true</endend>
    </fixedleg>

    <floatleg>
        <freq>3M</freq>
        <daycount>ACT/360</daycount>
        <calendar>LON:NYC</calendar>
        <roll>MF</roll>
        <endend>true</endend>
        <reset>
            <dateoffset>
                <calendar>LON</calendar>
                <offset>-2</offset>
                <type>BIZ</type>
            </dateoffset>
        </reset>
        <asset>USD:LIBOR:3M:*:CME</asset>
    </floatleg>

    <tradingday range='[08:00,21:00]' cal='LNY' zone='UTC'/>
    <pricefmt>0.000000</pricefmt>
    <tick>0.0001</tick>
    <commission>0.0</commission>
</irswap>
```
## Market & Data
Market IDs should have a 1:1 with a unique 64bit guid that can be used to more compactly store historical data.  Even with a denormalized form, probably still useful to have a table (likely the instrument definitions table) containing a mapping between market ID in string form and GUID.

Massive time series tables would then just use the GUID as the identifying key in each row.

## MktObject
The super-class for each market object (MktObject) handles the dependency mechanism and keep track of:

1. object version
   - each time the market object is updated, the version # increments, causing upstream objects to become dirty
   - one can make the upstream invalidation either eager (which is cheaper on reads) or lazy which optimizes for writes or a hybrid where an overall market version is kept, avoiding dependency checks if market untouched
2. linkage to resolved dependencies
   - can either go through the market interface, allowing a central place for aliasing, with one level of indirection or direct linkage, but then requires invalidation at the object level if the graph changes
   - indirection through the market interface offers more flexibility, though at a bit of access cost
3. graph traversal and evaluation

## IMarket and implementation(s)
IMarket provides:

1. fundamental manipulation functions
2. aliasing for generic lookup (for example aliasing FX:EUR:USD:* to FX:EUR:USD:EBS)
3. fundamental read / write functions for market data
4. pricing functions relevant to market data
5. pub/sub for live markets
6. ad-hoc streaming timeseries management