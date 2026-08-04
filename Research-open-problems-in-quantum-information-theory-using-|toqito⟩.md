# Overview

This page contains a collection of potential candidate open problems in quantum information theory that either have been solved or can be studied (and hopefully eventually solved) with the aid of the [|toqito⟩](https://github.com/vprusso/toqito) software package.

If you are interested in pursuing these questions, I would love to know the solution or be involved in finding the solution, so feel free to contact me ([@vprusso](https://github.com/vprusso)) directly for further discussions.

## The antidistinguishability conjecture

**Description:**
The antidistinguishability conjecture is a question about a certain property of a collection of quantum states.

*Conjecture* [[Havlíček-Barret (2020)](https://arxiv.org/abs/1911.01927)]:

Let $S = \{|\psi_1\rangle, \ldots, |\psi_n\rangle\} \subset \mathbb{C}^n$ be a set of $n$ pure quantum states each
of dimension $n$. Then $S$ is antidistinguishable when

$$ |\langle \psi_i | \psi_j \rangle| \leq \frac{n-2}{n-1} $$

for all $i \neq j$.

### Status: ✅ 
Solved. The conjecture is **false**. ([arXiv:2206.08313](https://arxiv.org/abs/2206.08313), [blog](https://vprusso.github.io/posts/antidist_conjecture/), [code](https://github.com/vprusso/antidist)).

## The two-copy problem

**Description:**
Let $n$ be an integer, let $\mathcal{X}$ be a complex Euclidean space, let $\rho_i \in \text{D}(\mathcal{X})$ be a
pure quantum state represented as a density operator, and let

$$ \eta = \left(\left(\frac{1}{n}, \rho_1\right), \ldots, \left(\frac{1}{n}, \rho_n\right)\right) \subset \mathcal{X} $$

be an ensemble of pure and mutually orthogonal quantum states. Define $\eta^{\otimes 2}$ as the two-copy ensemble where

$$ \eta^{\otimes 2} = \left(\left(\frac{1}{n}, \rho_1 \otimes \rho_1\right), \ldots, \left(\frac{1}{n}, \rho_n \otimes \rho_n\right)\right) 
\subset \mathcal{X} \otimes \mathcal{X}. $$

*Question*: Does there exist an ensemble $\eta^{\otimes 2}$ such that the optimal LOCC, PPT, or SEP values is strictly less than $1$? 

**Approach:** 
One possible approach would be to randomly generate sets of orthogonal states and compute the PPT-distinguishability of the resulting two-copy set of states:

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

### Status: ❓
Unsolved. ([blog](https://vprusso.github.io/posts/two_copy_problem/))

## Separation between LOCC and separable values

**Description:** 
Does there exist an ensemble, $\eta$, fully composed of orthogonal maximally entangled states for which the following strict inequality holds:

$$ \text{opt}_{\text{LOCC}}(\eta) < \text{opt}\text{SEP}(\eta)? $$

The mathematical structure of LOCC is challenging to generalize, but it is possible to computationally analyze the separable case via a hierarchy of semidefinite programs.

**Approach:**
One can make use of the [`symmetric_extension_hierarchy`](https://github.com/vprusso/toqito/blob/master/toqito/state_opt/symmetric_extension_hierarchy.py) and the [`is_separable`](https://github.com/vprusso/toqito/blob/master/toqito/state_props/is_separable.py) functions for investigating this question numerically. 

### Status:❓
Unsolved.

## Entanglement cost of distinguishing four arbitrary two-qubit ensemble with resource state

**Description:**
Let $\mathbb{C}^2 = \mathcal{X}_1 = \mathcal{X}_2 = \mathcal{Y}_1 =
\mathcal{Y}_2$ be complex Euclidean spaces and let $\mathcal{X} =
\mathcal{X}_1 \otimes \mathcal{X}_2$ and $\mathcal{Y} = \mathcal{Y}_1
\otimes \mathcal{Y}_2$. Define the following orthogonal two-qubit basis

$$
    \begin{equation}
        \begin{aligned}
            | \psi_0 \rangle = \alpha | 00 \rangle + \beta | 11 \rangle, \quad
            | \psi_1 \rangle = \beta | 00 \rangle - \alpha | 11 \rangle, \\
            | \psi_2 \rangle = \alpha | 01 \rangle + \beta | 10 \rangle, \quad
            | \psi_3 \rangle = \beta | 01 \rangle - \alpha | 10 \rangle,
        \end{aligned}
    \end{equation}
$$

where $| \psi_i \rangle \in \mathcal{X}_1 \otimes \mathcal{Y}_1$ for all $i \in [0,1,2,3]$ and where

$$
\begin{equation}
    \alpha = \sqrt{\frac{1+n}{2}}
    \quad \text{and} \quad
    \beta = \sqrt{\frac{1-n}{2}}.
\end{equation}
$$

Define the resource state

$$
\begin{equation}
    | \tau_{\epsilon} \rangle = \sqrt{\frac{1+\epsilon}{2}} | 00 \rangle +
                                \sqrt{\frac{1-\epsilon}{2}} | 11 \rangle
    \in \mathcal{X}_2 \otimes \mathcal{Y}_2
\end{equation}
$$

for some choice of $\epsilon \in [0,1]$.

Consider the ensemble

$$
\begin{equation}
    \eta = \left\(
    | \psi_0 \rangle \otimes | \tau_{\epsilon} \rangle,
    | \psi_1 \rangle \otimes | \tau_{\epsilon} \rangle,
    | \psi_2 \rangle \otimes | \tau_{\epsilon} \rangle,
    | \psi_3 \rangle \otimes | \tau_{\epsilon} \rangle
    \right\)
    \subset \mathcal{X} \otimes \mathcal{Y}.
\end{equation}
$$

*Question*: Assuming a uniform distribution $p_1 = p_2 = p_3 = p_4 =
1/4$, with any state from $\eta$ being selected, what is the closed-form
entanglement cost of distinguishing $\eta$ via PPT measurements for any
choice of $\alpha$ and $\beta$?

*Note*: When $\alpha = \beta = \frac{1}{\sqrt{2}}$, the ensemble $\eta$ consists of the Bell states. In this case, it is known that the closed-form entanglement cost is

$$
\begin{equation}
    \frac{1}{2} \left(1 + \sqrt{1-\epsilon^2}\right).
\end{equation}
$$

*Follow-up Question*: Assuming a uniform distribution $p_1 = p_2 = p_3 = p_4 =
1/4$, with any state from $\eta$ being selected, what is the closed-form
entanglement cost of distinguishing $\eta$ via *separable* measurements for any
choice of $\alpha$ and $\beta$?

This question will most likely be *more* difficult than the PPT case, but it's still worth asking.

**Approach**:
Consider the following snippet of code that considers this problem:

```py
import numpy as np
from toqito.states import basis
from toqito.state_opt import ppt_distinguishability

# Define the |0> and |1> basis states:
e_0, e_1 = basis(2, 0), basis(2, 1)

# Define constants "n" and "epsilon":
n, eps = 0.5, 0.0

# Parameters alpha and beta are defined in terms of "n"
alpha, beta = np.sqrt((1 + n) / 2), np.sqrt((1 - n) / 2)

# Define the two-qubit ensemble states:
psi_0 = alpha * np.kron(e_0, e_0) + beta * np.kron(e_1, e_1)
psi_1 = beta * np.kron(e_0, e_0) - alpha * np.kron(e_1, e_1)
psi_2 = alpha * np.kron(e_0, e_1) + beta * np.kron(e_1, e_0)
psi_3 = beta * np.kron(e_0, e_1) - alpha * np.kron(e_1, e_0)

# Define the resource state:
tau = np.sqrt((1 + eps) / 2) * np.kron(e_0, e_0) + np.sqrt((1 - eps) / 2) * np.kron(e_1, e_1)

# Create the ensemble to distinguish:
states = [np.kron(psi_0, tau), np.kron(psi_1, tau), np.kron(psi_2, tau), np.kron(psi_3, tau)]

# Determine the optimal value of distinguishing the ensemble via PPT
# measurements:
ppt_distinguishability(states, subsystems=[0, 2], dimensions=[2, 2, 2, 2])
```

Is it possible to determine a closed form of the optimal value of distinguishing via PPT measurements for any choice of `n` and `eps`? It may be illuminating to alter these values and see if any obvious closed-form expressions emerge.

It is also possible to consider the set of separable measurements as well using either [`symmetric_extension_hierarchy.py`](https://github.com/vprusso/toqito/blob/master/toqito/state_opt/symmetric_extension_hierarchy.py) or [`is_separable`](https://github.com/vprusso/toqito/blob/master/toqito/state_props/is_separable.py) to get a sense on the follow-up question. However, keep in mind that the computational technique used to compute separable values is an upper bound--a hierarchy of SDPs that will eventually converge, but may take substantial computational resources and time to do so.

### Status:❓
Unsolved.

## Entanglement cost of distinguishing three arbitrary two-qubit ensemble with resource state

*Note*: This is similar to the problem above, but consists of three states instead of four.

**Description**: 

Let $\mathbb{C}^2 = \mathcal{X}_1 = \mathcal{X}_2 = \mathcal{Y}_1 =
\mathcal{Y}_2$ be complex Euclidean spaces and let $\mathcal{X} =
\mathcal{X}_1 \otimes \mathcal{X}_2$ and $\mathcal{Y} = \mathcal{Y}_1
\otimes \mathcal{Y}_2$. Define the following orthogonal two-qubit basis

$$
    \begin{equation}
        \begin{aligned}
            | \psi_0 \rangle = \alpha | 00 \rangle + \beta | 11 \rangle, \quad
            | \psi_1 \rangle = \beta | 00 \rangle - \alpha | 11 \rangle, \quad
            | \psi_2 \rangle = \alpha | 01 \rangle + \beta | 10 \rangle, \quad
        \end{aligned}
    \end{equation}
$$

where $| \psi_i \rangle \in \mathcal{X}_1 \otimes \mathcal{Y}_1$ for all
$i \in [0,1,2]$ and where

$$
\begin{equation}
    \alpha = \sqrt{\frac{1+n}{2}}
    \quad \text{and} \quad
    \beta = \sqrt{\frac{1-n}{2}}.
\end{equation}
$$

Define the resource state

$$
\begin{equation}
    | \tau_{\epsilon} \rangle = \sqrt{\frac{1+\epsilon}{2}} | 00 \rangle +
                                \sqrt{\frac{1-\epsilon}{2}} | 11 \rangle
    \in \mathcal{X}_2 \otimes \mathcal{Y}_2
\end{equation}
$$

for some choice of $\epsilon \in [0,1]$.

Consider the ensemble

$$
\begin{equation}
    \eta = \left\(
    | \psi_0 \rangle \otimes | \tau_{\epsilon} \rangle, \quad
    | \psi_1 \rangle \otimes | \tau_{\epsilon} \rangle, \quad
    | \psi_2 \rangle \otimes | \tau_{\epsilon} \rangle,
    \right\)
    \subset \mathcal{X} \otimes \mathcal{Y}.
\end{equation}
$$

**Question**: Assuming a uniform distribution $p_1 = p_2 = p_3 =
1/3$, with any state from $\eta$ being selected, what is the closed-form
entanglement cost of distinguishing $\eta$ via separable measurements for any
choice of $\alpha$ and $\beta$?

*Note*: When $\alpha = \beta = \frac{1}{\sqrt{2}}$, the ensemble $\eta$ consists of three out of the four the Bell states. 
In this case, it is known that the closed-form entanglement cost for separable measurements is

$$
\begin{equation}
    \frac{1}{3} \left(2 + \sqrt{1-\epsilon^2}\right).
\end{equation}
$$


A simpler version of this question is to determine
$\text{opt}_{\text{PPT}}(\eta)$ for $n=0$ for any $\epsilon$.

Since $opt_{\text{SEP}}(\eta) < opt_{\text{PPT}}(\eta)$, we
have a lower bound on $opt_{PPT}(\eta)$ when $n=0$. It
also holds that $opt_{POS}(\eta) = 1$ for all $n$ and
$\epsilon$, so we have an obvious upper bound.

**Approach**:

Consider the following snippet of code that considers this problem:

```py
import numpy as np
from toqito.states import basis

# Define the |0> and |1> basis states:
e_0, e_1 = basis(2, 0), basis(2, 1)

# Define constants "n" and "epsilon":
n, eps = 0.0, 0.75

# Parameters alpha and beta are defined in terms of "n"
alpha, beta = np.sqrt((1 + n) / 2), np.sqrt((1 - n) / 2)

# Define the two-qubit ensemble states:
psi_0 = alpha * np.kron(e_0, e_0) + beta * np.kron(e_1, e_1)
psi_1 = beta * np.kron(e_0, e_0) - alpha * np.kron(e_1, e_1)
psi_2 = alpha * np.kron(e_0, e_1) + beta * np.kron(e_1, e_0)

# Define the resource state:
tau_state = np.sqrt((1 + eps) / 2) * np.kron(e_0, e_0) + np.sqrt((1 - eps) / 2) * np.kron(e_1, e_1)

# Determine the optimal value of distinguishing the ensemble via PPT
# measurements:
ppt_distinguishability(states, subsystems=[0, 2], dimensions=[2, 2, 2, 2])
```

### Status: ❓ 
Unsolved.

## Equivalence of POVMs and projective measurements for perfect state exclusion

**Description**:

Given a set of $n$ quantum states, $\{\rho_1, \ldots, \rho_n\}$, we say that they are antidistinguishable if there
exists a POVM $\{M_1, \ldots, M_n\}$ such that $\langle \rho_i, M_i \rangle = 0$ for every $i$. That is, whenever the
measurement reports outcome $i$, the preparation $\rho_i$ is ruled out with certainty.

**Scope.** Throughout this problem the states are **pure** and there are **no more states than the dimension**, i.e.
$n \leq d$. This restriction is part of the problem as posed in the literature, and it matters: for $n > d$ a
projective measurement on $\mathbb{C}^d$ has at most $d$ nonzero projectors, and separations are easy to produce (the
three trine states in $d = 2$ are antidistinguishable by a POVM but by no projective measurement). Those $n > d$ cases
say nothing about the question below.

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

With $n \leq d$ pure states: for $d = 2$ POVMs and projective measurements are known to be equivalent (not trivial,
but not hard to prove). For three pure states in three dimensions the same equivalence was proved analytically by
Molina, [*POVMs are equivalent to projections for perfect state exclusion of three pure states in three dimensions*](https://quantum-journal.org/papers/q-2019-01-25-117/)
([arXiv:1702.06449](https://arxiv.org/abs/1702.06449)). That paper also suggests QCQP as a route to generalizations,
which is where the formulation below comes from.

For $d > 3$, it is open. 

**Approach:**

Generate a random collection of $n$ states of dimension $d$ (using
[`random_states`](https://github.com/vprusso/toqito/blob/master/toqito/rand/random_states.py)), run them through both
the SDP and the QCQP, and look for a difference in the optimal values.

Three cautions, each of which has already cost time:

1. **Keep $n \leq d$.** The QCQP above constrains $V$ to have $n$ orthonormal columns in $\mathbb{C}^d$, which is
   infeasible when $n > d$. `SLSQP` does not report this usefully: for $n=5, d=4$ it returns a value of about $2.46$
   with `success=False` and $\sum_i M_i$ having trace $10.3$ instead of $4$. Next to an SDP value of $0$ that looks
   like an enormous counterexample and is only a failed solve. Always assert `res.success` and check
   $\sum_i M_i = \mathbb{I}$ before believing a gap.

2. **Random states are all easy.** For $n = d$ with Haar-random pure states, both the SDP and the projective problem
   return $0$ at $d = 4$ and $d = 5$: the states are antidistinguishable both ways, so uniform random sampling
   explores only the uninteresting region. A counterexample, if one exists, is a measure-zero or near-degenerate
   configuration. Searching adversarially (maximize the projective value subject to the SDP value being $0$) is far
   more likely to find something than uniform sampling.

3. **A numerical gap is not a separation.** The SDP is convex, so its optimum is global. The projective problem is
   not, so a local solver only ever gives an *upper* bound on the projective optimum. A run showing
   `projective > SDP` is equally consistent with the optimizer having found a poor local minimum. Establishing a real
   separation needs a *lower* bound on the projective optimum, via a moment/SoS (Lasserre) or noncommutative-SoS
   relaxation, of the sort used in [arXiv:2608.01317](https://arxiv.org/abs/2608.01317) for the analogous Bell-scenario
   separation. That certificate, not the numerical search, is the hard part.

An equivalent and more convenient form of the projective problem: a projective measurement with $n$ outcomes on
$\mathbb{C}^d$ is an orthogonal decomposition of $\mathbb{I}$ into $n$ projectors (some possibly zero). Writing an
orthonormal basis $\{u_k\}$ and letting each $u_k$ be assigned to whichever outcome it is cheapest for, the optimum is

$$\min_{U \ \text{unitary}} \ \sum_{k=1}^{d} \ \min_{j} \ u_k^* \rho_j u_k .$$

In particular, perfect projective exclusion is possible exactly when there is an orthonormal basis in which **every**
basis vector is orthogonal to **at least one** of the states. This avoids the infeasible-constraint trap in 1, since it
is well posed for every $n$ and $d$.

### Status: ❓ 
Unsolved.


## Other examples of monogamy-of-entanglement games with quantum advantage

**Description**:

The complete landscape of how the quantum and classical values compare for different instances of monogamy-of-entanglement games is something to be explored. We only know of a small number of isolated examples. For instance, refer to [this example](https://toqito.readthedocs.io/en/latest/tutorials.extended_nonlocal_games.html#example-an-extended-nonlocal-game-with-quantum-advantage) in the documentation for one such game consisting |Σ| = 4 questions and |Γ| = 3 answers.

This is the smallest example of a monogamy-of-entanglement game found having this property. Is there an example having fewer questions or fewer answers? This example would have to have at least three questions, since we know that for |Σ| = 2, the unentangled and standard quantum values agree for any number of outputs. Numerical results indicate that the monogamy-of-entanglement game consisting of |Σ| = 3, where the referee’s measurements are defined in terms of mutually unbiased bases, gives no such separation. Is it possible that another
monogamy-of-entanglement game with |Σ| = 3 questions exists where such a separation between unentangled and standard quantum values exists?

**Approach**:

One brute-force method to check if there exists a monogamy-of-entanglement game for |Σ| = 3 where a standard quantum strategy will outperform an unentangled strategy is to run a computer search over randomly generated instances of such monogamy-of-entanglement games. 

For instance, one could randomly generate monogamy-of-entanglement games where |Σ| = 3 and |Γ| ≥ 2, and see if any example of such games yield a quantum advantage. 


```py
"""Monogamy-of-entanglement game with random POVMs (3 questions, ≥2 answers)."""

import numpy as np
from toqito.rand import random_povm
from toqito.nonlocal_games.extended_nonlocal_game import ExtendedNonlocalGame


def moe_random_povm_game(num_outputs: int = 2, dim: int = 3):
    """Generate a MoE game using random POVMs.

    Args:
        num_outputs: Number of outputs per input (must be ≥ 2).
        dim: Hilbert space dimension for each measurement.

    Returns:
        A tuple (prob_mat, pred_mat) defining the game.
    """
    num_inputs = 3
    if num_outputs < 2:
        raise ValueError("Number of outputs must be at least 2.")

    prob_mat = (1 / num_inputs) * np.identity(num_inputs)
    povms = random_povm(dim, num_inputs, num_outputs)

    # Initialize prediction tensor
    pred_mat = np.zeros((dim, dim, num_outputs, num_outputs, num_inputs, num_inputs), dtype=complex)

    # Populate pred_mat with diagonal (a == b, x == y) values
    for x in range(num_inputs):
        for a in range(num_outputs):
            pred_mat[:, :, a, a, x, x] = povms[:, :, x, a]

    return prob_mat, pred_mat


if __name__ == "__main__":
    prob_mat, pred_mat = moe_random_povm_game(num_outputs=3, dim=3)
    enlg = ExtendedNonlocalGame(prob_mat, pred_mat, reps=1)

    unent = enlg.unentangled_value()
    ent_ub = enlg.commuting_measurement_value_upper_bound()
    ns = enlg.nonsignaling_value()

    print("Unentangled value:", unent)
    print("Entangled value (upper bound):", ent_ub)
    print("Non-signaling value:", ns)
```

This approach does not seem particularly promising, however, as if such a game were to exist with this property, it most likely has a specific structure that would be difficult to capture by random generation.

### Status: ❓ 
Unsolved.
