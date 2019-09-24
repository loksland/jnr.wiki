

### Each sweep

### If sweep
Finds lowest level if/else tags, ignoring those containing `each` or other `if` statements.
``` node
const regex = /\{\{if ([^\{\{\}\}]+)\}\}((?:(?!\{\{each)(?!\{\{if).|[
])*?)(?:\{\{else\}\}((?:(?!\{\{each)(?!\{\{if).|[
])*?))*\{\{\/if\}\}/gim;
```
https://regex101.com/r/nKZQN4/3



