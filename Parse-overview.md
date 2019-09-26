### Overview 

- Sweeps and repeats until no change is made.
- `each`,`if`,`set` logic blocks will not resolve if they contain themselves or others.
- `each`,`if`,`set` logic blocks are only identified and attempted once their containing content has resolved to simple tags.
- Simple tags will not be processed until all logic blocks are detected and resolved because:
  - In the case of an `each` loop they may contain contextual props set by the loop
  - In the case of an `if` they may contain conditional content that is not ever required / rendered.
  - In the case of a `set`, simple tags may refer to a prop that is defined by this call.

### Each sweep
Finds lowest `each as` tags, ignoring those containing other logic blocks.
``` node
const regex = /\{\{each ([^\{\{\}\}]+) as ([^\{\{\}\} ]*)\}\}((?:(?!\{\{each)(?!\{\{if).|[
])*?)\{\{\/each\}\}
```
https://regex101.com/r/nKZQN4/5


### If sweep
Finds lowest level if/else tags, ignoring those containing other logic blocks.
``` node
const regex = /\{\{if ([^\{\{\}\}]+)\}\}((?:(?!\{\{each)(?!\{\{if).|[
])*?)(?:\{\{else\}\}((?:(?!\{\{each)(?!\{\{if).|[
])*?))*\{\{\/if\}\}/gim;
```
https://regex101.com/r/nKZQN4/3


### Set var capture block
Finds lowest level `set=...(filters)` tags, ignoring those containing other logic blocks.
``` node
const regex = /\{\{set ([^\{\{\}\}]+)\=\.\.\.([^\{\{\}\} ]*)\}\}((?:(?!\{\{each)(?!\{\{if)(?!\{\{set).|[
])*?)\{\{\/set\}\}/gim;
```
https://regex101.com/r/Re1pay/7
