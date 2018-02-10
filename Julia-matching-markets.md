- via JK's PIM book reference to the stable marriage problem, and from there the stable roommates problem
- R package [`matchingMarkets`][mmRpkg] ([GH][mmRgh]) implements fast (Rcpp) versions of these algorithms
- could be fun to implement in Julia, and give a good chance to work with [linear assignment problems][LAP]
  - I know a Hungarian algorithm implementation exists in Julia
  - would pair well with further reading in combinatorial optimisation

[LAP]: https://en.wikipedia.org/wiki/Assignment_problem
[mmRpkg]: https://cran.r-project.org/web/packages/matchingMarkets/index.html
[mmRgh]: https://github.com/thiloklein/matchingMarkets/blob/master/R/plp.R