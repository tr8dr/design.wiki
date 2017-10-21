# Introduction
We want to provide a simple scenario analysis interface for clients.  At the same time want to avoid "hard-coding" a number of scenarios and locking both ourselves and our clients into a software release cycle with respect to new scenario requirements.

Here is an outline of goals:

1. Ability to express arbitrarily complex / sophisticated scenarios, but with simple presentation
   - most clients will want a few variables / settings, regardless of how complex the "under the covers" implementation is
2. Flexibility to add new scenarios outside of the software code base
   - this implies the use of a scripting language with access to our APIs
3. Automatically Generated Scenario Configuration Panes
   - automatically generated configuration UI based on scenario variables (sufficient for many scenarios)
     * scalar variables (with known range)
     * vector variables (of some given size and min/max)
     * matrix variables
     * "enum" selectors

# Achieving Flexibility
In order to achieve flexibility we need to allow both our users and internal developers to define scenarios as:

1. Scenario basics
   - name
   - category where it fits into the ontology
2. list of variables used to configure the scenario
   - variable name
   - variable type: enum, scalar, vector, matrix
   - variable bounds
   - variable default value
2. code expressing how a the "market" will be modified
   - we'll start with either a JVM supported scripting language
   - many in finance use R, so will eventually want to support this

## Language Implementation
This is actually not all that hard given that there are many JVM languages that allow on the fly compilation or interpretation.  The main considerations in implementation are:

- insertion of variables into the computing environment
- exposed API and functions for scenario generation
- handling of coding and syntax errors in a useful way for developers
- debugging (at a later stage), probably best to allow testing and coding in an IDE

The later two can be left for a more advanced stage in design.

### Example 1 (Curve Steepener)
