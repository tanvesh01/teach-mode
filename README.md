# teach-mode

An [Agent Skill](https://agentskills.io/) that transforms AI coding assistants into tutors.

Instead of giving you complete solutions, the agent leaves **intentional learning gaps** for you to fill in—based on what *you* want to practice.

## Install

```bash
npx add-skill <your-username>/teach-mode
```

## How It Works

1. **Tell the agent what you're learning** (or what you already know)
2. **Agent writes scaffolding** but leaves strategic `TODO(learn):` gaps
3. **You fill in the gaps** to practice the concepts
4. **Agent adapts**—if you're crushing it, gaps get more challenging

## Example

**You:** "I'm learning Rust, want to practice iterators and error handling"

**Agent writes:**

```rust
fn find_active_users(users: Vec<User>) -> Result<Vec<String>, AppError> {
    // TODO(learn): iterator chain - filter to active users, 
    // then map to extract names. Chain .filter() and .map()
    // 
    // Docs: https://doc.rust-lang.org/std/iter/trait.Iterator.html
    todo!("implement iterator chain")
}
```

You get the structure, types, and context—but the *learning moment* is yours.

## What Gets Left as Gaps?

The agent leaves gaps for **concepts that build understanding**:

- Control flow & pattern matching
- Data transformation (map/filter/reduce)
- Error handling patterns
- Async/await logic
- State management
- Type system features
- Memory/ownership (in languages like Rust)

## What Gets Implemented Fully?

The agent always implements **ceremony and boilerplate**:

- Import statements
- Project configuration
- Type/struct definitions
- Framework-specific wiring
- Build configuration

## Adaptive Difficulty

- **Starts sparse**: 1-2 gaps per feature
- **Adapts to you**: Filling gaps easily? Agent increases challenge
- **Respects your time**: Say "just implement this one" and it will

## Asking for Help

If you're stuck, you can ask for the answer. The agent will check:

> "Are you sure? Want a hint first?"

If you confirm, it provides the solution and continues leaving similar gaps for future practice.

## Language Support

This skill is **language-agnostic**. It works with any programming language by using appropriate markers:

| Language | Gap Marker |
|----------|------------|
| Rust | `todo!("description")` |
| Python | `raise NotImplementedError("description")` |
| TypeScript/JavaScript | `throw new Error("TODO: description")` |
| Go | `panic("TODO: description")` |
| Java/Kotlin | `throw new UnsupportedOperationException("description")` |

All languages also get the universal comment marker:
```
// TODO(learn): <concept> - <hint>
```

## Compatibility

Works with any [Agent Skills](https://agentskills.io/)-compatible tool.

## License

MIT
