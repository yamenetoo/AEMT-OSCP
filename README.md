# AEMT-OSCP
An Automated Evolutionary Modularization Technique for Optimized Sequential Software Source Code Parallelization
 
## Current repository status

The diagram describes the proposed architecture. The available implementation materials are the [WCET guide](WCET/README.md), [C++ example](WCET/main.cpp) and [LLVM bitcode](WCET/main.bc). The complete parser, optimizer and parallelization pipeline are not included. LLVM toolchain compatibility and timing assumptions must be checked before interpreting results.

## Proposed architecture

```mermaid
graph TD
    A[Source Code Input] --> B[AST Parser]
    B --> C[Code Model Builder]
    C --> D[Dependency Analyzer]
    D --> E[DTMC Model Builder]
    E --> F[Execution Time Estimator]
    F --> G[Genetic Algorithm Optimizer]
    G --> H[Constraint Handler]
    H --> I[Performance Predictor]
    I --> J[Optimized Modularization Output]
    
    K[User Constraints] --> H
    L[Configuration] --> G
    L --> E
    L --> F
    
    style A fill:#e1f5fe
    style J fill:#e8f5e8
    style K fill:#fff3e0
    style L fill:#f3e5f5
```

## Related implementations

- [cppdep](https://github.com/yamenetoo/cppdep) — Dependency graphs, Markov models and modularization experiments.
- [sbmmod](https://github.com/yamenetoo/sbmmod) — Statistical module discovery with stochastic block models.
- [CodeAnalyzer](https://github.com/yamenetoo/CodeAnalyzer) — Source scanning and timing experiments.

If these tools are useful in your work, consider starring the relevant repository and sharing reproducible feedback.
