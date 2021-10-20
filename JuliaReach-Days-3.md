## JuliaReach Days 3 -- Virtual (December XXX, 2021)

## Organizers

* Luca Ferranti - University of Vaasa
* Marcelo Forets - Universidad de la República

## Activities

- Introductory talk
- Status of ARCH-COMP 2021
- Internal talks (contribued talks)
- Talks of people from other communities (Invited talks)
  - JuMP?
  - sciml?
- Introduce project ideas for GSOC/JSOC 2022
  - FYI: organisations application deadline generally in February, not sure if all project ideas need to be there by then or if a few ones can be added later

- Hackathon?
- Discussion panels
  - future directions of Juliareach?
  - further JuliaIntervals JuliaReach collaboration?
  - 

## Date 

- December (is it too soon?)

## Format

- online?
- how many days?
- how long per day?

## Talks idea

- Luca Ferranti
  - Option 1: Status and roadmap of IntervalLinearAlgebra.jl
  - Option 2: Solving parametric interval linear systems (PILS 🍺) with IntervalLinearAlgebra.jl

---

## Ideas for Tutorial talks

- Introduction to LazySets (schillic)
   - Basic set representations
   - Working with lazy and concrete sets
   - Application to neural network verification

- Advanced LazySets (schillic)
   -  Creating new set representations
    - The LazySets type hierarchy
    - Commonly used design patterns

- Introduction to ReachabilityAnalysis.jl (mforets)
    - The verification problem
    - User interface: reach-sets, flowpipes, and solutions
    - Examples for linear, nonlinear, hybrid ODEs

- Advanced ReachabilityAnalysis.jl (mforets)
    - Adding new reachability algorithms
    - Exploiting problem structure: decomposition method BFFPSV18
    - Parallel flowpipe construction with LGG09

## Ideas for Research talks

- What set-based integration has to offer for numerical solution of PDEs (mforets/jorgepz/dfcaporale)
    - Traditionally, set-based integration has been addressed to safety-critical systems, where the solutions should
      exhaustively cover all possible behaviors of the continuous system. We relax this assumption and consider
      a class of time-dependent PDEs which can be solved efficiently and accurately using set-based integration.
      We illustrate the power of the method by showing that with a single set-based integration we cover millions
      of corner cases if they were computing using standard methods.

- Formal verification of time-triggered hybrid systems (schillic/dfcaporale)

- Status of ARCH-COMP problem set (mforets/lbenet)

