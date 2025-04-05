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