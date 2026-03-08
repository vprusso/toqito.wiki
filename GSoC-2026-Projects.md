:warning: toqito is no longer participating in GSoC 2026. 

***


Welcome to the **toqito** Google Summer of Code 2026 project ideas page!

  [toqito](https://github.com/vprusso/toqito) is an open-source Python library for studying quantum information theory.
  It provides numerical tools for working with quantum states, channels, measurements, and nonlocal games, with a focus
  on semidefinite programming approaches.

  ## About toqito

  toqito makes it easy to:
  - Compute properties of quantum states (separability, entanglement measures, distinguishability)
  - Analyze quantum channels and their properties
  - Study nonlocal games and Bell inequalities
  - Solve optimization problems via semidefinite programming (SDP)

  **Documentation:** [https://toqito.readthedocs.io](https://toqito.readthedocs.io)
  **Repository:** [https://github.com/vprusso/toqito](https://github.com/vprusso/toqito)

  ---

  ## AI Usage Policy

  Contributors are expected to **disclose and cite any AI tools** (e.g., LLMs, code generation assistants) used in their
   proposals and contributions. This includes AI-assisted code, documentation, or research. Final discretion on
  acceptable AI usage is left to the project mentors. Undisclosed use of AI-generated content may result in
  disqualification. 

  ## GSoC 2026 Applications
  
  toqito will participate in GSoC 2026 via [NumFOCUS](https://numfocus.org/programs/google-summer-code). We use the contributor's guide as described on [this page](https://github.com/numfocus/gsoc/blob/master/CONTRIBUTING-contributors.md) to review the submitted GSoC proposals. 


  ---

  ## Project Ideas

  ### 1. Extensible Separability Testing Framework with New Criteria

  | | |
  |---|---|
  | **Difficulty** | Medium |
  | **Project Length** | 175 hours |
  | **Skills** | Python, linear algebra, convex optimization, quantum information theory |
  | **Mentors** | Vincent Russo, Purva Thakre |

  #### Description

  Separability testing—determining whether a quantum state is entangled or separable—is a fundamental problem in quantum
   information theory. toqito's current `is_separable` function implements 13+ mathematical criteria from the
  literature, but several known criteria remain unimplemented (tracked in issues
  [#1245](https://github.com/vprusso/toqito/issues/1245), [#1246](https://github.com/vprusso/toqito/issues/1246),
  [#1247](https://github.com/vprusso/toqito/issues/1247), [#1251](https://github.com/vprusso/toqito/issues/1251)).

  This project will implement missing separability criteria while creating an extensible framework that allows
  researchers to easily add custom criteria.

  #### Goals

  **New criteria to implement:**
  - Filter CMC criterion (Gittsovich et al. 2008)
  - Breuer's conditions for rank-4 3×3 PPT states
  - Operator Schmidt Rank checks for weak irreducible states (Cariello 2013)
  - Rank vs marginal sufficient conditions

  **Framework improvements:**
  - Create a `SeparabilityCriterion` base class enabling users to define and register custom criteria (involves major refactor of existing functionality)
  - Add configurable criterion selection (run specific tests, skip expensive ones)
  - Provide detailed result reporting indicating which criterion determined the outcome
  - Implement progress callbacks for long-running hierarchy tests

  #### Expected Outcomes

  - 4-5 new separability criteria implementations with comprehensive tests
  - Extensible plugin architecture for custom criteria
  - Improved diagnostic output and progress tracking
  - Documentation with mathematical background and usage examples

  #### References

  - Gittsovich et al., "Unifying several separability conditions using the covariance matrix criterion" (2008)
  - Breuer, "Optimal Entanglement Criterion for Mixed Quantum States" (2006)
  - Cariello, "Separability for weak irreducible matrices" (2013)
  - Horodecki et al., "Separability of mixed states: necessary and sufficient conditions" (1996)

  ---

  ### 2. Entanglement Measures and Witnesses Toolkit

  | | |
  |---|---|
  | **Difficulty** | Medium |
  | **Project Length** | 175 hours |
  | **Skills** | Linear algebra, convex optimization (CVXPY), quantum information theory |
  | **Mentors** | Vincent Russo, Purva Thakre |

  #### Description

  Quantifying entanglement is essential for understanding quantum correlations and their applications in quantum
  computing and cryptography. While toqito provides some entanglement measures (concurrence, negativity, entanglement of
   formation), many important measures used in current research are not yet implemented.

  This project will significantly expand toqito's entanglement quantification toolkit with measures and witnesses
  commonly used in quantum information research.

  #### Goals

  **New entanglement measures:**
  - Squashed entanglement (SDP approximation)
  - Relative entropy of entanglement (upper/lower bounds)
  - Geometric entanglement measure
  - Robustness of entanglement (standard and generalized)
  - Entanglement cost and distillable entanglement bounds

  **Entanglement witnesses:**
  - SDP-based optimal witness construction for a given state
  - Common witness families (reduction, realignment-based)

  #### Expected Outcomes

  - 6-8 new entanglement measures and witnesses with comprehensive tests
  - Research-quality documentation with mathematical definitions and citations
  - Example Jupyter notebooks demonstrating practical use cases
  - Performance benchmarks for computationally intensive measures

  #### References

  - Christandl & Winter, "Squashed entanglement: An additive entanglement measure" (2004)
  - Vedral et al., "Quantifying Entanglement" (1997)
  - Wei & Goldbart, "Geometric measure of entanglement and applications" (2003)
  - Vidal & Tarrach, "Robustness of entanglement" (1999)

  ---

  ### 3. Unified Quantum State Distinguishability and Exclusion Framework

  | | |
  |---|---|
  | **Difficulty** | Medium |
  | **Project Length** | 175 hours |
  | **Skills** | Python, convex optimization (CVXPY/SDP), quantum information theory |
  | **Mentors** | Vincent Russo, Purva Thakre |

  #### Description

  Quantum state distinguishability and exclusion are fundamental problems with direct applications to quantum
  cryptography, state tomography, and foundations of quantum mechanics. toqito has existing functionality for these
  problems, but the interface is fragmented across multiple modules and lacks support for several important scenarios.

  This project will create a unified, comprehensive framework for studying discrimination and exclusion problems under
  various measurement constraints.

  #### Goals

  **Core improvements:**
  - Consolidate the `state_distinguishability` interface to support global (positive), PPT, and separable measurement
  operators in a unified API
  - Optimize `symmetric_extension_hierarchy.py` for computational efficiency and memory usage
  - Support non-bipartite scenarios through dynamic system determination

  **New functionality:**
  - Implement "quantum sequences" for discriminating collections of quantum states
  - Extend distinguishability and exclusion tools to quantum channels
  - Generalize framework to support "m-out-of-n" state discrimination/exclusion scenarios
  - Support unambiguous state discrimination alongside the minimum-error paradigm

  #### Expected Outcomes

  - Unified discrimination/exclusion API with consistent interface
  - Channel distinguishability and exclusion tools
  - m-out-of-n framework implementation
  - Research examples demonstrating applications to quantum cryptography
  - Comprehensive documentation and tutorials

  #### References

  - Barnett & Croke, "Quantum state discrimination" (2009)
  - Bandyopadhyay et al., "Conclusive exclusion of quantum states" (2014)
  - Russo & Sikora, "Inner products of pure states and their antidistinguishability" (2023)
  - Pusey, Barrett & Rudolph, "On the reality of the quantum state" (2012)

  ---

  ### 4. Nonlocal Games and Self-Testing Tools

  | | |
  |---|---|
  | **Difficulty** | Hard |
  | **Project Length** | 350 hours |
  | **Skills** | Quantum information theory, strong linear algebra, familiarity with Bell inequalities |
  | **Mentors** | Vincent Russo, Purva Thakre |

  #### Description

  Nonlocal games provide a framework for studying quantum correlations and their advantages over classical strategies.
  Self-testing uses optimal game strategies to certify quantum states and measurements in a device-independent manner—a
  crucial primitive for quantum cryptography.

  This project will extend toqito's nonlocal games module with self-testing capabilities and device-independent
  certification tools.

  #### Goals

  **Self-testing tools:**
  - Implement self-testing verification: certify that strategies achieving optimal values must use specific
  states/measurements
  - Tilted CHSH and other robust self-tests
  - Extraction maps for self-testing proofs

  **Device-independent tools:**
  - Device-independent randomness certification bounds
  - Min-entropy calculations from Bell violations

  **New game types and analysis:**
  - Unique games, free games, synchronous games
  - Parallel repetition analysis tools
  - Improved NPA hierarchy interface

  #### Expected Outcomes

  - Self-testing verification tools for common games (CHSH, Magic Square, etc.)
  - 3-4 new game type implementations
  - Randomness certification utilities
  - Research examples and tutorials
  - Documentation with theoretical background

  #### References

  - Šupić & Bowles, "Self-testing of quantum systems: a review" (2020)
  - Acín et al., "Device-independent security of quantum cryptography" (2007)
  - Navascués, Pironio & Acín, "A convergent hierarchy of semidefinite programs" (2008)
  - Cleve et al., "Perfect parallel repetition theorem for quantum XOR proof systems" (2007)

  ---

  ## Getting Started

  Interested in contributing to toqito for GSoC 2026? Here's how to get started:

  1. **Explore the codebase:** Clone [toqito](https://github.com/vprusso/toqito) and run the tests to familiarize
  yourself with the project structure.

  2. **Read the documentation:** Visit [toqito.readthedocs.io](https://toqito.readthedocs.io) to understand the
  library's capabilities.

  3. **Try the tutorials:** Work through the [examples](https://toqito.readthedocs.io/en/latest/tutorials.html) to see
  toqito in action.

  4. **Join the community:**
     - Open issues or discussions on [GitHub](https://github.com/vprusso/toqito/issues)
     - Check out existing issues labeled `good first issue`

  5. **Make a contribution:** Submit a small PR to demonstrate your understanding of the codebase and development
  workflow.

  ## Contact

  - **Vincent Russo** - [@vprusso](https://github.com/vprusso)
  - **Purva Thakre** - [@purva-thakre](https://github.com/purva-thakre)

  ---

  *toqito participates in GSoC under the [NumFOCUS](https://numfocus.org/) umbrella organization.*