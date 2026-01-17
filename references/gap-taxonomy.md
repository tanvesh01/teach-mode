# Gap Taxonomy

This reference file helps identify which code concepts are **learning opportunities** (leave as gaps) versus **ceremony** (implement fully).

## Universal Learning Opportunities

These concepts are worth leaving as gaps across any programming language.

### Control Flow & Logic

| Concept | Description | Example Gap |
|---------|-------------|-------------|
| Pattern matching | Match expressions, switch with destructuring | "Match on the enum variants here" |
| Guard clauses | Early returns, validation checks | "Add the validation check" |
| Conditional logic | if/else chains with business meaning | "Determine which branch applies" |
| Loop selection | Choosing for/while/iterator | "Iterate through items appropriately" |
| Recursion | Base case and recursive step | "Implement the recursive case" |

### Data Transformation

| Concept | Description | Example Gap |
|---------|-------------|-------------|
| Iterator chains | map, filter, reduce, fold | "Chain the iterator methods" |
| Comprehensions | List/dict/set comprehensions | "Build the list with a comprehension" |
| Functional pipelines | Composing transformations | "Pipe through the transformations" |
| Data reshaping | Converting between structures | "Transform the input format to output" |
| Aggregations | Reducing collections to values | "Aggregate the values" |

### Error Handling

| Concept | Description | Example Gap |
|---------|-------------|-------------|
| Result/Option unwrapping | Safe access to fallible values | "Handle the None/Err case" |
| Error propagation | Bubbling errors up (?, try, throw) | "Propagate the error appropriately" |
| Custom error types | Defining domain errors | "Create the error variant" |
| Recovery strategies | Fallbacks, defaults, retries | "Implement the fallback logic" |
| Validation | Input checking with meaningful errors | "Validate the input" |

### Async & Concurrency

| Concept | Description | Example Gap |
|---------|-------------|-------------|
| async/await | Async function bodies | "Await the async operation" |
| Future/Promise combinators | .then, .map, .and_then | "Chain the futures" |
| Concurrent execution | gather, join, spawn | "Run these concurrently" |
| Channel communication | mpsc, broadcast, oneshot | "Send/receive on the channel" |
| Synchronization | Mutex, RwLock, Semaphore | "Synchronize access" |
| Cancellation | Timeouts, cancellation tokens | "Handle cancellation" |

### State & Mutability

| Concept | Description | Example Gap |
|---------|-------------|-------------|
| Immutable updates | Creating new state from old | "Return updated state immutably" |
| State machines | Transitions between states | "Handle the state transition" |
| Reactive patterns | Observables, signals, effects | "React to the change" |
| Caching logic | Memoization, cache invalidation | "Implement caching" |

### Type System

| Concept | Description | Example Gap |
|---------|-------------|-------------|
| Generic implementations | Writing generic functions/types | "Make this generic over T" |
| Trait/interface implementations | Implementing required methods | "Implement the trait method" |
| Type guards | Runtime type narrowing | "Narrow the type" |
| Type conversions | From, Into, as, type coercion | "Convert to the target type" |

### Memory & Resources (Systems Languages)

| Concept | Description | Example Gap |
|---------|-------------|-------------|
| Ownership transfer | Moving values | "Transfer ownership here" |
| Borrowing decisions | &T vs &mut T vs T | "Choose the right borrow" |
| Lifetime annotations | Explicit lifetime bounds | "Add the lifetime annotation" |
| RAII/Cleanup | Resource acquisition/release | "Ensure cleanup happens" |
| Smart pointer selection | Box, Rc, Arc, RefCell | "Choose the right smart pointer" |

### Testing

| Concept | Description | Example Gap |
|---------|-------------|-------------|
| Assertion logic | What to assert and how | "Assert the expected behavior" |
| Edge case identification | Boundary conditions | "Test the edge case" |
| Mock/stub creation | Test doubles | "Create the mock" |
| Property-based tests | Invariants to check | "Define the property" |

### Algorithms & Data Structures

| Concept | Description | Example Gap |
|---------|-------------|-------------|
| Search logic | Finding elements | "Implement the search" |
| Sort comparators | Custom ordering | "Define the comparison" |
| Graph traversal | BFS, DFS, path finding | "Traverse the graph" |
| Tree operations | Insert, delete, balance | "Implement the operation" |

---

## Always Implement Fully

These are NOT learning opportunities—they're ceremony that adds friction without insight.

### Project Structure

- **Import/use statements** — Just boilerplate
- **Module declarations** — File organization ceremony
- **Package manifests** — Cargo.toml, package.json, pyproject.toml
- **Build configuration** — Makefiles, tsconfig.json, etc.

### Type Definitions (Structure Only)

- **Struct/class field declarations** — The shape is fine to provide
- **Enum variant definitions** — Names and associated data
- **Interface/trait declarations** — Method signatures (implementations can be gaps)
- **Type aliases** — Just naming

### Framework Boilerplate

- **Framework initialization** — App setup, dependency injection wiring
- **Route registration** — URL-to-handler mapping (handler logic can be gaps)
- **Middleware registration** — Adding middleware to pipeline
- **Database connection setup** — Connection string, pool config

### Conventional Code

- **Main function structure** — Entry point scaffolding
- **Constructor boilerplate** — Field initialization in constructors
- **Getter/setter methods** — Trivial accessors
- **ToString/Debug implementations** — Formatting for display

---

## Language-Specific Notes

### Rust

**High-value gaps:**
- Ownership and borrowing decisions
- Lifetime annotations
- Pattern matching with `match` and `if let`
- `?` operator chains
- Iterator adapter chains
- Trait implementations

**Implement fully:**
- `use` statements
- `mod` declarations
- `#[derive(...)]` attributes
- Struct field definitions
- Cargo.toml contents

### Python

**High-value gaps:**
- List/dict/set comprehensions
- Generator expressions
- Context managers (`with` block logic)
- async/await bodies
- Exception handling
- Decorator logic

**Implement fully:**
- Import statements
- Class definitions (structure)
- Type hints (annotations)
- `if __name__ == "__main__":` boilerplate

### TypeScript/JavaScript

**High-value gaps:**
- Array method chains (map/filter/reduce)
- Promise chains or async/await
- Type guards and narrowing
- Generic function implementations
- Error handling patterns

**Implement fully:**
- Import/export statements
- Interface/type definitions
- tsconfig.json
- Package.json
- React component structure (logic inside can be gaps)

### Go

**High-value gaps:**
- Error handling (`if err != nil` patterns)
- Goroutine and channel logic
- Interface implementations
- Select statements

**Implement fully:**
- Package declarations
- Import statements
- Struct definitions
- go.mod contents

---

## Gap Difficulty Levels

Use these to calibrate gap complexity based on user skill level.

### Beginner Gaps

- Basic control flow (if/else)
- Simple loops
- Variable assignments
- Function calls with obvious arguments

### Intermediate Gaps

- Iterator/stream chains
- Basic error handling
- Pattern matching
- Closure implementations
- Basic async/await

### Advanced Gaps

- Complex lifetime annotations
- Lock-free concurrency
- Generic trait bounds
- Advanced type system features
- Performance-critical algorithms
- Macro implementations

---

## Adaptive Gap Selection

### Signals User Is Ready for Harder Gaps

- Fills gaps quickly without hints
- Code is idiomatic, not just correct
- Asks for more challenge
- Handles edge cases without prompting

### Signals to Reduce Gap Difficulty

- Frequently asks for answers
- Takes multiple attempts
- Code works but isn't idiomatic
- Expresses frustration

### Checking In

After several gaps, ask:

> "You've been [crushing it / working hard on] the [concept] gaps. Want me to [increase the challenge / dial back a bit / focus on something else]?"
