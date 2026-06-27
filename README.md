# 🧮 Equation Reasoning Engine

> **A step-by-step algorithmic framework for symbolic equation solving via state-space search and rewrite rules.**

[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)
[![Status: Alpha](https://img.shields.io/badge/status-alpha-orange.svg)]()

## 📖 Overview

Equation reasoning is fundamentally a **state-space search problem** where an algorithm navigates from an initial equation to a solved form through a sequence of valid algebraic transformations.

This repository documents the algorithmic design, mathematical foundations, and implementation patterns for building interpretable, verifiable equation solvers that produce human-readable reasoning chains.

---

## 🎯 Problem Formulation

We formalize equation reasoning as a tuple $\mathcal{R} = \langle \mathcal{S}, \mathcal{O}, s_0, \mathcal{S}_g \rangle$:

- $\mathcal{S}$ — The state space of all valid equations over a variable set $X$
- $\mathcal{O}$ — The operator set of valid algebraic transformations $o_i : \mathcal{S} \to \mathcal{S}$
- $s_0$ — The initial equation (e.g., $2x + 5 = 13$)
- $\mathcal{S}_g$ — The goal set of solved-form equations (e.g., $x = c$)

The algorithm must find a sequence of operators $\langle o_1, o_2, \dots, o_n \rangle$ such that:

$$
o_n(o_{n-1}(\dots o_1(s_0)\dots)) \in \mathcal{S}_g
$$

Each intermediate state $s_i$ becomes a **reasoning step** in the output.

---

## 🏗️ Core Architecture

```mermaid
graph TD
    A[Input Equation] --> B[1. PARSER<br/>String → AST]
    B --> C[2. SIMPLIFIER<br/>Canonical Form]
    C --> D[3. RULE ENGINE<br/>Generate Next States]
    D --> E[4. SEARCH<br/>A* / BFS / Backward]
    E --> F[5. STEP EXTRACTOR<br/>Human-Readable Chain]
    F --> G[Verified Solution]
    style G fill:#d4edda,stroke:#28a745,stroke-width:2px
```

---

## 🧠 Step-by-Step Algorithm Design

### Step 1: Representation — Encoding Equations as Trees

Equations are represented as **Abstract Syntax Trees (ASTs)** where each node is an operator and leaves are variables or constants. This enables structural pattern matching.

**Example:** $2x + 5 = 13$ becomes:

```
        (=)
       /   \
     (+)    13
    /   \
  (*)    5
 /   \
2     x
```

```python
def parse(expression: str) -> ASTNode:
    """Convert string equation to AST using recursive descent parsing."""
    tokens = tokenize(expression)
    ast = parse_expression(tokens, precedence=0)
    return ast
```

---

### Step 2: Rule Definition — The Operator Set $\mathcal{O}$

Each operator is a **rewrite rule** expressed as a pattern match with a substitution. Rules must preserve **semantic equivalence**.

**Core Rule Categories:**

| Rule Type | Pattern | Transformation | Condition |
|-----------|---------|----------------|-----------|
| **Addition Inverse** | $a + b = c$ | $a = c - b$ | — |
| **Multiplication Inverse** | $a \cdot x = c$ | $x = c / a$ | $a \neq 0$ |
| **Distribution** | $a(b + c)$ | $ab + ac$ | — |
| **Combination** | $ax + bx$ | $(a+b)x$ | — |
| **Isolation** | $f(x) = c$ | $x = f^{-1}(c)$ | $f$ invertible |

**Pattern Matching via Unification:**

Unification finds a substitution $\sigma$ such that $\sigma(\text{pattern}) = \text{expression}$:

$$
\text{pattern: } a + b, \quad \text{expression: } 2x + 5 \implies \sigma = \{a \mapsto 2x, \; b \mapsto 5\}
$$

```python
def apply_rule(ast: ASTNode, rule: RewriteRule) -> Optional[ASTNode]:
    """Attempt to apply a rewrite rule to an AST node."""
    match = pattern_match(rule.lhs_pattern, ast)
    if match and check_conditions(rule.conditions, match):
        return substitute(rule.rhs_pattern, match)
    return None
```

---

### Step 3: Search Strategy — Navigating the State Space

Three primary search strategies are supported:

#### A. Breadth-First Search (BFS) — Shortest solution guaranteed

```python
def bfs_solve(s0: ASTNode, rules: List[RewriteRule]) -> List[ASTNode]:
    queue = deque([(s0, [s0])])
    visited = {canonical(s0)}
    
    while queue:
        current, path = queue.popleft()
        if is_solved(current):
            return path
        for rule in rules:
            next_state = apply_rule(current, rule)
            if next_state and canonical(next_state) not in visited:
                visited.add(canonical(next_state))
                queue.append((next_state, path + [next_state]))
    return []
```

#### B. A* Search — Heuristic-guided efficiency

We define a heuristic $h(s)$ estimating distance to the goal. A common heuristic is **expression complexity**:

$$
h(s) = \text{size}(\text{AST}(s)) - \text{size}(\text{AST}(s_{\text{goal}}))
$$

More sophisticated heuristics measure how "isolated" the target variable is:

$$
h(s) = \text{depth}(x \text{ in AST}) + \text{count}(\text{non-}x \text{ terms})
$$

```python
def astar_solve(s0, rules, heuristic):
    open_set = PriorityQueue()
    open_set.put((heuristic(s0), 0, s0, [s0]))
    g_score = {canonical(s0): 0}
    
    while not open_set.empty():
        _, cost, current, path = open_set.get()
        if is_solved(current):
            return path
        for rule in rules:
            next_state = apply_rule(current, rule)
            if next_state:
                tentative_g = cost + 1
                if tentative_g < g_score.get(canonical(next_state), float('inf')):
                    g_score[canonical(next_state)] = tentative_g
                    f = tentative_g + heuristic(next_state)
                    open_set.put((f, tentative_g, next_state, path + [next_state]))
```

#### C. Goal-Directed (Backward) Search

Starts from $x = ?$ and applies **inverse rules** backward to reach $s_0$. Often more efficient because the goal space is small.

---

### Step 4: Canonicalization — Avoiding Redundant States

Without canonicalization, $2x + 3$ and $3 + 2x$ are treated as distinct states, causing search explosion.

```python
def canonical(ast: ASTNode) -> ASTNode:
    """Reduce AST to a unique canonical form."""
    ast = flatten_associative(ast)      # (a+b)+c → +(a,b,c)
    ast = sort_commutative(ast)         # b+a → a+b (lexicographic)
    ast = combine_like_terms(ast)       # 2x+3x → 5x
    ast = evaluate_constants(ast)       # 2+3 → 5
    return ast
```

Two equations are equivalent **iff** their canonical forms are structurally identical.

---

### Step 5: Step Extraction — Human-Readable Output

Each transition $s_i \to s_{i+1}$ is annotated with the **rule applied** and **justification**.

```python
@dataclass
class ReasoningStep:
    equation_before: str
    equation_after: str
    rule_applied: str
    justification: str

def extract_steps(path: List[ASTNode], rules_applied: List[RewriteRule]) -> List[ReasoningStep]:
    steps = []
    for i in range(len(path) - 1):
        steps.append(ReasoningStep(
            equation_before = render(path[i]),
            equation_after = render(path[i+1]),
            rule_applied = rules_applied[i].name,
            justification = rules_applied[i].explanation
        ))
    return steps
```

**Example Output:**

```
Step 1: 2x + 5 = 13
Rule: Subtraction Property of Equality
Action: Subtract 5 from both sides
Result: 2x = 8

Step 2: 2x = 8
Rule: Division Property of Equality
Action: Divide both sides by 2
Result: x = 4
```

---

### Step 6: Verification — Ensuring Correctness

Every reasoning step is verified to ensure equivalence preservation.

**A. Symbolic Verification:** Simplify $s_i - s_{i+1}$ to $0$.

**B. Numerical Sanity Check:** Substitute random values and verify equality.

```python
def verify_step(step: ReasoningStep, n_samples=100) -> bool:
    for _ in range(n_samples):
        assignment = {var: random.uniform(-10, 10) for var in step.variables}
        val_before = evaluate(step.equation_before, assignment)
        val_after = evaluate(step.equation_after, assignment)
        if not math.isclose(val_before, val_after, rel_tol=1e-9):
            return False
    return True
```

---

## 📝 Worked Example

Solving $3(x + 2) - 4 = 2x + 9$:

| Step | Equation | Rule Applied | Heuristic Score |
|------|----------|--------------|-----------------|
| $s_0$ | $3(x+2) - 4 = 2x + 9$ | — | 12 |
| $s_1$ | $3x + 6 - 4 = 2x + 9$ | Distribution | 11 |
| $s_2$ | $3x + 2 = 2x + 9$ | Constant combination | 9 |
| $s_3$ | $3x = 2x + 7$ | Subtraction (−2) | 7 |
| $s_4$ | $x = 7$ | Subtraction (−2x) | 2 ✓ |

The A* search selected this path because each step monotonically decreased the heuristic score.

---

## 🚀 Advanced Techniques

### Handling Non-Linear Equations

For equations like $x^2 - 5x + 6 = 0$, the rule set extends to include:

- **Factoring rules:** $x^2 + (a+b)x + ab \to (x+a)(x+b)$
- **Quadratic formula:** $ax^2 + bx + c = 0 \to x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$
- **Zero-product property:** $ab = 0 \to a = 0 \lor b = 0$

### Inequality Reasoning

Inequalities require tracking **sign conditions**. The rule $a \cdot x < b \to x < b/a$ holds only if $a > 0$; if $a < 0$, the inequality flips. The algorithm maintains a **side condition set** $C$ propagated through each step.

### Neuro-Symbolic Approaches

Modern systems combine:

- **Neural networks** to predict promising rules (replacing hand-crafted heuristics)
- **Symbolic engines** to guarantee correctness of each step

The neural component learns a policy $\pi(a \mid s)$ predicting the probability of rule $a$ being useful in state $s$, trained via reinforcement learning on millions of equation-solving trajectories.

---

## 🎯 Design Principles

| Principle | Implementation |
|-----------|----------------|
| **Correctness** | Every rule must be proven equivalence-preserving |
| **Completeness** | Rule set must be sufficient for the target equation class |
| **Efficiency** | Use A* with domain-specific heuristics; canonicalize states |
| **Interpretability** | Each step must be annotated with a human-readable rule |
| **Verifiability** | Independent symbolic or numerical validation of each step |

The elegance of this design lies in its **separation of concerns**: the parser handles syntax, the rule engine encodes mathematical knowledge, the search algorithm handles strategy, and the step extractor handles pedagogy. Each module can be improved independently, making the system extensible to new equation classes (calculus, linear algebra, differential equations) simply by adding new rules to $\mathcal{O}$.

---

## 📂 Project Structure

```text
equation-reasoning-engine/
├── engine/
│   ├── __init__.py
│   ├── parser.py         # String → AST conversion
│   ├── rules.py          # Rewrite rule definitions
│   ├── canonical.py      # Canonicalization logic
│   ├── search.py         # BFS / A* / Backward search
│   ├── extractor.py      # Step extraction & rendering
│   └── verifier.py       # Symbolic & numerical verification
├── rulesets/
│   ├── linear.yaml       # Linear equation rules
│   ├── polynomial.yaml   # Polynomial rules
│   └── inequality.yaml   # Inequality rules with sign tracking
├── tests/
├── notebooks/            # Worked examples & proofs
├── requirements.txt
└── README.md
```

---

## 🤝 Contributing

Contributions are welcome! Areas of particular interest:

- New rule sets (trigonometric, logarithmic, differential)
- Improved heuristic functions
- Neuro-symbolic integration
- Performance benchmarks

1. Fork it (`gh repo fork yourusername/equation-reasoning-engine`)
2. Create your feature branch (`git checkout -b feature/NewRuleSet`)
3. Commit your changes (`git commit -m 'Add polynomial rule set'`)
4. Push to the branch (`git push origin feature/NewRuleSet`)
5. Open a Pull Request

---

## 📜 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.

---

## 📚 Citation

```bibtex
@software{equation_reasoning_engine_2026,
  title  = {Equation Reasoning Engine: A Step-by-Step Algorithmic Framework},
  author = {Your Name/Organization},
  year   = {2026},
  url    = {https://github.com/yourusername/equation-reasoning-engine}
}
```
