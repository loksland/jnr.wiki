### 1) Logic parse 

- Sweeps and repeats until no change is made.
- `each`,`if`,`set` etc logic blocks will not resolve if they contain themselves or others.
- Logic blocks are only identified and attempted once their containing content has resolved to simple tags.
- Expressions will not be processed until all logic blocks are detected and resolved because:
  - In the case of an `each` loop they may contain contextual props set by the loop
  - In the case of an `if` they may contain conditional content that is not ever required / rendered.
  - In the case of a `set`, simple expressions may refer to a prop that is defined by this call.

### 2) Expression parse 
- Expressions are parsed in order. Logic blocks are parsed as expressions themselves.