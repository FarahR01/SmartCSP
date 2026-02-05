# UML Diagram - SmartCSP

## Classes

### Variable
- name: String
- domain: List<dynamic>
- value: dynamic
+ constructor(name, domain)

### Constraint (abstract)
- variables: List<Variable>
+ isSatisfied(): bool

### NotEqualConstraint
- extends Constraint
+ isSatisfied(): bool

### CSP
- variables: List<Variable>
- constraints: List<Constraint>
+ isConsistent(): bool

### Solver
+ backtrack(csp: CSP): bool
+ selectUnassignedVariable(csp: CSP): Variable
