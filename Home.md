# JuliaReach Days 1 - IST Austria (July 29-Aug 2, 2019)

## Location:

[Institute of Science and Technology, Austria](https://ist.ac.at/en/home/). The time zone is GMT+2.

## Themes:

- zonotopes
- polyhedral approximations
- compositional methods for reachability computations and beyond

## Participants:

- [Aadesh Deshmukh (Indian Institute of Information and Technology Trichy)](https://gitter.im/Aadesh) (remote).
- [Marcelo Forets (Universidad de la República, Uruguay)](https://github.com/mforets).
- [Christian Schilling (IST Austria)](https://github.com/schillic).

## Proceedings:

### Saturday 27th

Reviewed and merged a series of internal improvements in LazySets: revision and cleanup of the concrete polyhedra test suite ([LazySets#1518](https://github.com/JuliaReach/LazySets.jl/pull/1518)); ...

### Sunday 28th

Continue with PR reviews in LazySets: more efficient support vector of VPolytope ([LazySets#1530](https://github.com/JuliaReach/LazySets.jl/pull/1530)); ...

We released LazySets v1.15.0. ...

### Monday 29th

- decomposition of mRPI

DONE (REVIEWED AND MERGED):

- https://github.com/JuliaReach/LazySets.jl/pull/1521

### Tuesday 30th

TODO:

~~- (mforets) finish and upload notebook with decomposed mRPI~~
- (schillic) custom template directions: https://github.com/JuliaReach/LazySets.jl/pull/1293
- (mforets) concrete minkowski sum: https://github.com/JuliaReach/LazySets.jl/pull/1508/
- (mforets) https://github.com/JuliaReach/LazySets.jl/issues/1509
- (mforets) https://github.com/JuliaReach/LazySets.jl/issues/1014
- (discussion) Boundedness check for polyhedra using Stiemke's Theorem of alternatives https://github.com/JuliaReach/LazySets.jl/issues/1136
- https://github.com/JuliaReach/LazySets.jl/issues/1328
- https://github.com/JuliaReach/LazySets.jl/issues/969
- Hausdorff distance https://github.com/JuliaReach/LazySets.jl/issues/1536, https://github.com/JuliaReach/LazySets.jl/issues/1537
- epsilon-close approximation in high dimensions

PENDING REVIEWS:

- https://github.com/JuliaReach/LazySets.jl/pull/1467
- https://github.com/JuliaReach/LazySets.jl/pull/1466
- https://github.com/JuliaReach/LazySets.jl/pull/1458
- new algorithm for zonotope convex hull: https://github.com/JuliaReach/LazySets.jl/pull/1397 
- disambiguation of intersection: https://github.com/JuliaReach/LazySets.jl/pull/1354

DONE (REVIEWED AND MERGED):

- https://github.com/JuliaReach/LazySets.jl/pull/1534
- https://github.com/JuliaReach/LazySets.jl/pull/1519
- optional tolerance setting: https://github.com/JuliaReach/LazySets.jl/pull/1510
- decomposed mRPI
    - https://nbviewer.jupyter.org/github/mforets/escritoire/blob/master/reachability/mRPI.ipynb
    - https://nbviewer.jupyter.org/github/mforets/escritoire/blob/master/reachability/mRPI_Decomposed.ipynb

## Any time

- update and improve with examples Reachability docs (!!!) https://juliareach.github.io/Reachability.jl/latest/
