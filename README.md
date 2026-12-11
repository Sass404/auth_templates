# Authentication Templates

A curated monorepo of custom authentication templates implemented across multiple programming languages and frameworks.

---

## Repository Structure

Each authentication pattern has its own top-level directory, split into `front-ends/` and `back-ends/`. Frontend templates are compatible with backend templates, and each implementation includes its own stack-specific code and dedicated `README.md` guide:

```Plain-text
 .
 ├── <auth-pattern-1>/
 │   │
 │   ├── front-ends/
 │   │   ├── <stack-1>/
 │   │   │   ├── src/
 │   │   │   ├── README.md
 │   │   │   └── ...
 │   │   └── <stack-2>
 │   │       └── ...
 │   │
 │   ├── back-ends/
 │   |   └── ...
 │   │ 
 │   └── README.md
 │
 ├── <auth-pattern-2>/
 │   └── ...
 │
 └── README.md
```