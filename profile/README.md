## Vector Optimization Research Group

Open-source Julia software for **multiobjective and vector optimization**, with a focus on
direct methods that work on the vector-valued objective itself, without scalarization.

Mature multiobjective tools exist in Python and MATLAB, but the Julia ecosystem is still
limited, and general frameworks such as NLPModels.jl are designed for scalar problems.
We develop small, composable packages that together cover a full numerical experiment:
benchmark problems, line searches, solvers and performance metrics.

### Packages

| Package | What it provides | Status |
|---|---|---|
| [MultiObjectiveProblems.jl](https://github.com/VectorOptimizationGroup/MultiObjectiveProblems.jl) | Benchmark problems with analytic derivatives and metadata-based catalog queries | Registered in General · [docs](https://vectoroptimizationgroup.github.io/MultiObjectiveProblems.jl/stable/) |
| [MultiObjectiveLineSearches.jl](https://github.com/VectorOptimizationGroup/MultiObjectiveLineSearches.jl) | Reusable, in-place line searches (Armijo-type backtracking) | Public · [docs](https://vectoroptimizationgroup.github.io/MultiObjectiveLineSearches.jl/dev/) |
| [MultiObjectiveMetrics.jl](https://github.com/VectorOptimizationGroup/MultiObjectiveMetrics.jl) | Performance indicators: Purity, Γ-spread, Δ-spread, Covering, exact hypervolume | Public · [docs](https://vectoroptimizationgroup.github.io/MultiObjectiveMetrics.jl/dev/) |
| [MOSolvers.jl](https://github.com/VectorOptimizationGroup/MOSolvers.jl) | Solvers for composite problems: Conditional Gradient, Proximal Gradient, PDFPM | Under development |

```julia
import Pkg
Pkg.add("MultiObjectiveProblems")
# Unregistered packages: Pkg.add(url = "https://github.com/VectorOptimizationGroup/<Package>.jl")
```

### Where the code comes from

The packages grew out of research code. The benchmark problems and the line searches
started from the Fortran 90 codes developed in the PhD thesis of Danilo R. Souza
(*Métodos Quase-Newton com Busca Linear de Wolfe para Otimização Multiobjetivo*,
Universidade Federal de Goiás, 2023), advised by L. F. Prudente. These codes accompany two
papers and are publicly available:

- L. F. Prudente and D. R. Souza, [A quasi-Newton method with Wolfe line searches for multiobjective optimization](https://doi.org/10.1007/s10957-022-02072-5), *J. Optim. Theory Appl.* 194, 1107–1140, 2022 · code: [lfprudente/bfgsMOP](https://github.com/lfprudente/bfgsMOP)
- L. F. Prudente and D. R. Souza, [Global convergence of a BFGS-type algorithm for nonconvex multiobjective optimization problems](https://doi.org/10.1007/s10589-024-00571-x), *Comput. Optim. Appl.* 88, 719–757, 2024 · code: [lfprudente/GlobalBFGS](https://github.com/lfprudente/GlobalBFGS)

The performance metrics follow MATLAB codes written by L. F. Prudente for numerical
comparisons of multiobjective methods (not publicly released).

Rewriting these codes in Julia lets us keep the mathematics and add what research code
usually lacks: reusable interfaces, in-place APIs without unnecessary allocations,
documented formulations with their primary sources, and tests run in CI.

### Roadmap

Interfaces compatible with JuMP/MathOptInterface and with JuliaSmoothOptimizers/NLPModels,
so that the problems and solvers can be used from both ecosystems.

### Contributing

Issues, new benchmark problems, solvers and metrics are welcome. Open an issue in the
relevant package to discuss an idea, and see its `CONTRIBUTING.md` where available.

### People

[Danilo R. Souza](https://github.com/Souza-DR) · [L. F. Prudente](https://github.com/lfprudente) · [Pedro Assunção Filho](https://github.com/pedroassuncaofilho)

More about the group: [souza-dr.github.io/projects/vector-optimization-group](https://souza-dr.github.io/projects/vector-optimization-group/)
