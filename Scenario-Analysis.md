# Introduction
We want to provide a simple scenario analysis interface for clients.  At the same time want to avoid "hard-coding" a number of scenarios and locking both ourselves and our clients into a software release cycle with respect to new scenario requirements.

Here is an outline of goals:

1. Ability to express arbitrarily complex / sophisticated scenarios, but with simple presentation
   - most clients will want a few variables / settings, regardless of how complex the "under the covers" implementation is
2. **Ability to add new scenarios from within UI**
   - this implies the ability to script new scenarios
   - can start with a number of JVM language options, but also will want to be able to use commonly used statistical software to describe scenarios, such as R
3. **Generation of scenario configuration UI**: Automatically generate configuration UI based on scenario variables (sufficient for many scenarios)
     * scalar variables (with known range)
     * vector variables (of some given size and min/max)
     * matrix variables
     * "enum" selectors

## The UI
The scenario analysis component of the UI could potentially open as a dashboard, listing scenarios, and potentially with the most recent batch-calculated view on each scenario.  Have not thought in depth about this yet, looking for ideas.

Each scenario listed can be opened to:

- examine results in more detail
- adjust parameters and run
- view or edit script-based implementation

From the menu or link it will also be possible to create new scenarios from scratch.  See the next section for more detail on how this is done.


## Creating Scenarios
In order to provide flexibility we allow our clients to use a scripting language to define new scenarios where one of the existing parameterized scenarios would be insufficient.  Alternatively, we can provide them with new scenario code as per support or consulting. 

Defining a new scenario involves:

1. Create empty template
   - scenario name
   - scenario category
2. Create list of variables used to configure the scenario
   - variable name
   - variable type: enum, scalar, vector, matrix
   - variable bounds or other constraints
   - variable default value
2. Code expressing how a the "market" will be modified, based on visible variables
   - we'll start with either a JVM supported scripting language
   - many in finance use R, so will eventually want to support this

## Language Implementation
This is actually not all that hard given that there are many JVM languages that allow on the fly compilation or interpretation.  The main considerations in implementation are:

- insertion of variables into the computing environment
- exposed API and functions for scenario generation
- handling of coding and syntax errors in a useful way for developers
- debugging (at a later stage), probably best to allow testing and coding in an IDE

The later two can be left for a more advanced stage in design.

### Example 1 (Curve Steepener / Flattener)
There are many ways to define a curve modifications, one approach might be to parameterize with 2 vectors:

- **tenors**: the tenor in years / year fractions
- **adjustment**: the adjustment in bps for each corresponding tenor
- **index**: which curve should be modified (USD:LIBOR, ...)

The vectors defining the curve transform can be sparse, with just a few points, with the intermediate points interpolated.

Prior to running the scenario script, the runtime environment for the scenario code has done the following:

- the above variables are visible to the code
- created a derived market for this scenario
- the scenario **IMarket** instance is made available as variable **market**

A low level version of the code that just modifies the specific curve (ignoring related curves) might look like:
```Kotlin
// get curve object associated with the curve ID
val mktid = new MktIRCurveId (index)
val curve = market.get (mktid, localize = true) as MktIRCurve

// adjust transform knot points to include t = 0 and duplicate end point to flatten extrapolation
val xknot = (if (tenors[0] > 0) 
        append (prepend(0.0, tenors), 1000.0)
    else
        append (tenors, 1000.0))
val yknot = (if (tenors[0] > 0) 
        append (prepend(0.0, adjustments), adjustments.last)
    else
        append (tenors, adjustments.last))

// create function to be added to zero rates across curve (could decide to do this in forward space instead)
val offsetcurve = new CubicInterp1D (xknot, yknot.map { y -> y * 1e-4 })

// create new curve with adjustments
val newcurve = curve.transform (
    { tenor, zero -> zero + offsetcurve.f (tenor) },
    inplace = false)

// swap out original curve in scenario market with new
market.set (newcurve) // or can use: market.set (mktid, newcurve)
```
The code above can be simplified by making use of other API functions, and re-expressed as follows:
```Kotlin
var mktid = new MktIRCurve (index)
val curve = market.get (mktid, localize = true) as MktIRCurve

val newcurve = curve.transformWithOffset (
    tenors, adjustments, style = ReturnStyle.BPs, interp = Interpolate.Cubic)

market.set (newcurve)
```
We might want to take this further and apply some variant of the transform on treasuries.  However, given that the treasury curve is often expressed as spreads to the swap curve, the above transformation of the USD:LIBOR curve, for example, would propagate automatically to the treasury yield curve.

# Discussion
More advanced scenarios might take a perturbation of a security or curve (an impulse) and adjust other securities that have a covariant relationship with the source of the impulse.   This gets rather tricky as the correlations in the derivatives market are normally measured on daily returns, however many of these scenarios would represent significant moves that played out over a period.  The other concern is that daily correlations on, say returns, may be rather small between two securities, but for longer time horizons, there is a stronger covariance.

It is possible that we may need to independently measure long-run correlations or alternatively a error-correction model (more or less an impulse-response model with lags).  An error correction model (like VECM) may be attractive, though presents stability issues for series that are not stationary at the I(1) level.