# Overview

This page contains a collection of potential candidate open problems in quantum information theory that either have been solved or can be studied with the |toqito⟩ software package.

## The antidistinguishability conjecture

**Description**: The antidistinguishability conjecture is a question about a certain property of a collection of quantum states.

*Conjecture* [[Havlíček-Barret (2020)](https://arxiv.org/abs/1911.01927)]:

Let $S = \{|\psi_1\rangle, \ldots, |\psi_n\rangle\} \subset \mathbb{C}^n$ be a set of $n$ pure quantum states each
of dimension $n$. Then $S$ is antidistinguishable when

$$ |\langle \psi_i | \psi_j \rangle| \leq \frac{n-2}{n-1} $$

for all $i \neq j$.

**Status**: Solved ([arXiv:2206.08313](https://arxiv.org/abs/2206.08313), [blog](https://vprusso.github.io/posts/antidist_conjecture/), [code](https://github.com/vprusso/antidist)).

## The two-copy problem

**Description**:

Let $n$ be an integer, let $\mathcal{X}$ be a complex Euclidean space, let $\rho_i \in \text{D}(\mathcal{X})$ be a
pure quantum state represented as a density operator, and let

$$ \eta = \left(\left(\frac{1}{n}, \rho_1\right), \ldots, \left(\frac{1}{n}, \rho_n\right)\right) \subset \mathcal{X} $$

be an ensemble of pure and mutually orthogonal quantum states. Define $\eta^{\otimes 2}$ as the two-copy ensemble where

$$ \eta^{\otimes 2} = \left(\left(\frac{1}{n}, \rho_1 \otimes \rho_1\right), \ldots, \left(\frac{1}{n}, \rho_n \otimes \rho_n\right)\right) 
\subset \mathcal{X} \otimes \mathcal{X}. $$

*Question*: Does there exist an ensemble $\eta^{\otimes 2}$ such that the optimal LOCC, PPT, or SEP values is strictly less than $1$? 

More information: ([blog](https://vprusso.github.io/posts/two_copy_problem/))

**Approach**: One possible approach would be to randomly generate sets of orthogonal states and compute the PPT-distinguishability of the resulting two-copy set of states:

```py
import pickle
from toqito.rand import random_states
from toqito.state_opt import ppt_distinguishability

num_trials = 100
dim = 2
for trial in range(num_trials):
    states = random_states(dim**2, dim**2)
    two_copy = [np.kron(state, state) for state in states]
    two_copy_opt, _ = ppt_distinguishability(two_copy, dims=[dim, dim, dim, dim], sys=[0, 2])

    if not np.isclose(two_copy_opt, 1):
        print(f"Two-copy optimization value is not close to 1. Saving states...")
        with open("states.pkl", "wb") as f:
            pickle.dump(states, f)
```

**Status**: Unsolved

## Separation between LOCC and separable values

**Description**: Does there exist an ensemble, $\eta$, fully composed of orthogonal maximally entangled states for which the following strict inequality holds:

$$ \text{opt}_{\text{LOCC}}(\eta) < \text{opt}\text{SEP}(\eta)? $$

The mathematical structure of LOCC is challenging to generalize, but it is possible to computationally analyze the separable case via a hierarchy of semidefinite programs.

**Approach**: One can make use of the [`symmetric_extension_hierarchy`](https://github.com/vprusso/toqito/blob/master/toqito/state_opt/symmetric_extension_hierarchy.py) and the [`is_separable`](https://github.com/vprusso/toqito/blob/master/toqito/state_props/is_separable.py) functions for investigating this question numerically. 

**Status**: Unsolved

## Entanglement cost of distinguishing four arbitrary two-qubit ensemble with resource state



## Equivalence of POVMs and projective measurements for perfect state exclusion

Given a set of $n$ quantum states, $\{\rho_1, \ldots, \rho_n\}$, we say that they are antidistinguishable if there
exists a corresponding collection of measurements $\{M_1, \ldots, M_n\}$ such that $\langle \rho_i | M_j \rangle = 0$ for
all $i \neq j$.

There exists a semidefinite program (SDP) whose optimal value determines whether a set of quantum states is
antidistinguishable or not. This SDP is numerically implemented, for instance, in the toqito module in the
[`is_antidistinguishable`](https://github.com/vprusso/toqito/blob/master/toqito/state_props/is_antidistinguishable.py)
file. The variables that this SDP optimizes over are constrained to be POVMs. By definition, a POVM is a set of
measurement operators $\{M_1, \ldots, M_n\}$ that are each positive semidefinite (PSD) and that satisfy the condition
that $\sum_{i=1}^n M_i = \mathbb{I}$. 

Alternatively, we can consider the antidistinguishability problem, but for which we consider optimizing over the set of
projective operators. There isn't a way to frame this as an SDP, but you can use another type of optimization problem
called a quadratically constrained quadratic program (QCQP) that can be used to optimize over. Again, the optimal value
of this QCQP gives you a value between 0 and 1 (just like the SDP). In the event where the optimal value is zero, this
corresponds to information that tells us the states are antidistinguishable.

The QCQP can be defined as:

```py
import numpy as np
from scipy.optimize import minimize
from toqito.matrix_ops import to_density_matrix


def qcqp_state_exclusion(vectors: list[np.ndarray]):
    n, d = len(vectors), len(vectors[0])

    # Convert vectors to density matrices
    S_density = [to_density_matrix(v) for v in vectors]

    # Objective function
    def objective(x):
        V = x[:n*d].reshape(d, n) + 1j * x[n*d:].reshape(d, n)
        return np.real(sum(np.trace(S_density[i] @ V[:, i:i+1] @ V[:, i:i+1].conj().T) for i in range(n)))

    # Orthogonality constraints
    def orthogonality(x):
        V = x[:n*d].reshape(d, n) + 1j * x[n*d:].reshape(d, n)
        return [np.real(np.vdot(V[:, i], V[:, j])) for i in range(n) for j in range(i+1, n)] + \
               [np.imag(np.vdot(V[:, i], V[:, j])) for i in range(n) for j in range(i+1, n)]

    # Normalization constraints
    def normalization(x):
        V = x[:n*d].reshape(d, n) + 1j * x[n*d:].reshape(d, n)
        return [np.real(np.vdot(V[:, i], V[:, i])) - 1 for i in range(n)]

    # Initial guess
    x0 = np.random.rand(2 * n * d)

    # Constraints
    constraints = [
        {"type": "eq", "fun": orthogonality},
        {"type": "eq", "fun": normalization}
    ]

    # Optimize
    result = minimize(objective, x0, method="SLSQP", constraints=constraints)

    # Extract solution
    V_opt = result.x[:n*d].reshape(d, n) + 1j * result.x[n*d:].reshape(d, n)
    opt_value = result.fun

    return opt_value, V_opt
```

Are POVMs equally powerful as projective measurements? That is, if you feed in a set of quantum states to either the SDP
or QCQP above, will you obtain the same value?

We shall restrict our attention to sets of $n$ states where each state is of dimension $d$. When $d=2$, POVMs and
projective measurements are known to be equivalent (this is not trivial, but it's not hard to prove). When $d=3$, it is
known that POVMs and projective measurements are equal as well:
[arXiv:1702.06449v4](https://quantum-journal.org/papers/q-2019-01-25-117/).

For $d > 3$, it is not known. 

**Approach**: 
Generates a random collection of $n$ states, each of dimension $d$. It then runs the randomly generated set of states (using [`random_states`](https://github.com/vprusso/toqito/blob/master/toqito/rand/random_states.py)) through both the SDP and QCQP. If there is any non-negligable difference in the values, we found a counterexample. Otherwise, we keep running the code for a long time. 

**Status**: Unsolved