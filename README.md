## Why Nop is Different

Nop Platform is built on a mathematical formula:

```
App = Delta x-extends Generator<DSL>
```

This formula comes from **[Reversible Computation](https://nop-platform.github.io/)** — a new software construction theory. It introduces a concept that traditional component technology lacks: **Delta (差量)** — a structured, composable difference that includes inverse elements (negative parts).

**Component reuse says: "Only identical parts can be reused."**
**Reversible Computation says: "Anything related can be reused through Delta."**

This means:
- You can customize a complete software product without touching its source code — customizations live in independent Delta files
- Delta composes and decomposes freely — different customers get different Delta, layered on the same base product
- Cost of change is proportional to the size of the change, not the size of the system
- The entire software stack — from business models to code generation to runtime — follows the same evolution law

In short: **other technologies innovate on "how to write code better"; Nop innovates on "how to make code evolve by itself."**

## Core Projects

- **[nop-entropy](https://github.com/entropy-cloud/nop-entropy)** — Java 21 backend, zero Spring. All engines (GraphQL, ORM, Workflow, Report, Rule, Batch, IoC) built from scratch on reversible computation principles. Includes XLang domain language workbench. GraalVM native.
- **[nop-chaos-flux](https://github.com/entropy-cloud/nop-chaos-flux)** — Schema-driven UI on React 19 + TypeScript + Zustand + Vite. Seven compact primitives cover forms to designer workbenches. Integrated Flow / Report / Spreadsheet / Word designers.
- **[nop-chaos-next](https://github.com/entropy-cloud/nop-chaos-next)** — Frontend app scaffold with Extension + Plugin system, SystemJS remote loading, multi-tenant, multi-theme, i18n.
- **[attractor-guided-engineering-template](https://github.com/entropy-cloud/attractor-guided-engineering-template)** — AI-assisted development methodology. Owner docs as attractor; plans, tests, audits as convergence harnesses.

## Links

- [Documentation](https://nop-platform.github.io/) &middot; [Gitee Mirror](https://gitee.com/canonical-entropy/nop-entropy) &middot; [Zhihu](https://www.zhihu.com/people/canonical-entropy) &middot; [Community](https://gitcode.com/org/nop-platform/discussion)
