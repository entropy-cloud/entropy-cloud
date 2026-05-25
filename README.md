<h1 align="center">
  <img src="https://avatars.githubusercontent.com/u/68765828?v=4" width="80" alt="entropy-cloud" /><br/>
  Nop Platform 2.0
</h1>

<p align="center">
  <em>Cloud computing makes computation cloud-native.<br/>
  Reversible computation makes computation reversible.</em>
</p>

<p align="center">
  <a href="https://github.com/entropy-cloud/nop-entropy">
    <img src="https://img.shields.io/github/stars/entropy-cloud/nop-entropy?style=social" alt="nop-entropy stars" />
  </a>
  <a href="https://github.com/entropy-cloud/nop-chaos-flux">
    <img src="https://img.shields.io/github/stars/entropy-cloud/nop-chaos-flux?style=social" alt="nop-chaos-flux stars" />
  </a>
  <img src="https://img.shields.io/github/followers/entropy-cloud?style=social" alt="followers" />
</p>

---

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
- Delta composes and decomposes freely — different customers get different Delta, all叠加 on the same base product
- Cost of change is proportional to the size of the change, not the size of the system
- The entire software stack — from business models to code generation to runtime — follows the same evolution law

In short: **other technologies innovate on "how to write code better"; Nop innovates on "how to make code evolve by itself."**

---

## Core Projects

### [nop-entropy](https://github.com/entropy-cloud/nop-entropy) — Backend

Java 21 backend with **zero Spring dependency**. Every engine (GraphQL, ORM, Workflow, Report, Rule, Batch, IoC) is built from scratch on new principles. Auto-generate GraphQL/REST/gRPC services from Excel data models. [XLang](https://github.com/entropy-cloud/nop-entropy) is a domain language workbench — define a DSL, get parser, validator, IDE plugin, and debugger automatically. GraalVM native compilation supported.

### [nop-chaos-flux](https://github.com/entropy-cloud/nop-chaos-flux) — Low-Code Runtime

Schema-driven rendering framework on **React 19 + TypeScript + Zustand + Vite**. Built around seven compact primitives (Template, ScopeRef, Value, Resource, Reaction, Capability, Host Projection) — one coherent execution model from simple forms to complex designer workbenches. Includes integrated Flow / Report / Spreadsheet / Word designers.

### [nop-chaos-next](https://github.com/entropy-cloud/nop-chaos-next) — Application Framework

Frontend application scaffold with **Extension + Plugin** system and SystemJS remote plugin loading. Multi-tenant, multi-theme, i18n. For business teams building enterprise apps.

### [attractor-guided-engineering-template](https://github.com/entropy-cloud/attractor-guided-engineering-template) — AI Engineering (AGE)

A methodology template for AI-assisted development at scale. Instead of asking "how to constrain AI", AGE asks: **what stable structure should the project keep converging toward?** Owner documentation is the attractor; plans, tests, audits, and logs are harnesses that measure convergence.

---

## Links

- **Documentation**: https://nop-platform.github.io/
- **Gitee Mirror**: https://gitee.com/canonical-entropy/nop-entropy
- **Zhihu**: https://www.zhihu.com/people/canonical-entropy
- **Community**: https://gitcode.com/org/nop-platform/discussion

---

<p align="center">
  <sub>Built with ❤️ by <a href="https://github.com/entropy-cloud">canonical entropy</a> and contributors</sub>
</p>
