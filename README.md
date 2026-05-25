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
  <a href="https://github.com/entropy-cloud/nop-chaos">
    <img src="https://img.shields.io/github/stars/entropy-cloud/nop-chaos?style=social" alt="nop-chaos stars" />
  </a>
  <a href="https://github.com/entropy-cloud/nop-chaos-flux">
    <img src="https://img.shields.io/github/stars/entropy-cloud/nop-chaos-flux?style=social" alt="nop-chaos-flux stars" />
  </a>
  <img src="https://img.shields.io/github/followers/entropy-cloud?style=social" alt="followers" />
</p>

<p align="center">
  <strong>Nop is nOt Programming</strong> — a next-generation low-code platform built from scratch<br/>
  based on the principles of <strong>Reversible Computation</strong> and <strong>Language-Oriented Programming</strong>.
</p>

---

## Philosophy

> Reversible Computation: the next-generation software construction theory.

Traditional low-code platforms inevitably hit the limits of enumeration-based approaches. Nop Platform transcends component technology at the theoretical level through [Reversible Computation](https://nop-platform.github.io/) and [XLang](https://github.com/entropy-cloud/nop-entropy), effectively solving the problem of coarse-grained software reuse.

---

## Core Projects

### Backend — [nop-entropy](https://github.com/entropy-cloud/nop-entropy)

The backend of Nop Platform, implemented in Java with **zero dependency on Spring or other third-party frameworks**.

- **GraphQL Engine** — auto-generate GraphQL/REST/gRPC services from Excel data models
- **ORM Engine** — next-generation ORM built from scratch
- **Workflow Engine** — human-task approval workflows & DAG task orchestration
- **Report Engine** — Chinese-style reports from Word/Excel templates
- **Rule Engine** — decision tables and matrices via Excel
- **Batch Engine** — distributed batch processing (SpringBatch + XXLJob alternative)
- **IoC Container** — declarative dependency injection, no Spring required
- **XLang** — domain language workbench with DSL support, IDE plugins, and debugger
- **AutoTest** — model-driven record/replay testing framework
- **GraalVM Native** — compile to native executables for ultra-fast startup

Supports integration with **Quarkus**, **Spring Boot**, and **Solon**.

### Frontend (Legacy) — [nop-chaos](https://github.com/entropy-cloud/nop-chaos)

The original frontend of Nop Platform, built on **Vue 3 + AMIS + Ant Design Vue**.

- Schema-driven page rendering via Baidu AMIS
- Visual page editor (AMIS Editor)
- LogicFlow workflow designer
- xSpreadsheet spreadsheet integration

### Frontend (Next Generation) — [nop-chaos-flux](https://github.com/entropy-cloud/nop-chaos-flux) & [nop-chaos-next](https://github.com/entropy-cloud/nop-chaos-next)

Two complementary frontend projects built on the modern stack (**React 19 + TypeScript 5.9 + Zustand + Vite 8**):

| | [nop-chaos-flux](https://github.com/entropy-cloud/nop-chaos-flux) | [nop-chaos-next](https://github.com/entropy-cloud/nop-chaos-next) |
|---|---|---|
| **Positioning** | Low-code runtime & rendering framework | Frontend application framework & scaffold |
| **Core** | Seven primitives runtime | Extension + Plugin system |
| **Rendering** | Custom renderer (independent from AMIS) | Based on AMIS (React 19 migrated) |
| **Use Case** | Platform teams building low-code infrastructure | Business teams building enterprise apps |
| **Designers** | Built-in Flow / Report / Spreadsheet / Word designers | Integrates third-party designers |

**Flux** = "How to generate UI from JSON" (foundational runtime)
**Next** = "How to build extensible business applications" (application framework)

---

## AI Engineering

### [attractor-guided-engineering-template](https://github.com/entropy-cloud/attractor-guided-engineering-template)

A best-practices template for **AI-assisted development at scale** — **Attractor-Guided Engineering (AGE)**.

AGE asks: *What should this repository keep converging toward as humans and AI change it over time?*

- Turns your repository into institutional infrastructure where AI agents can work sustainably
- Converges around **owner documentation** as a stable attractor across sessions
- Lean default path: raw input → requirements → design → route → plan → implement → verify → closure
- Plan audit and closure audit built into the control loop
- Ready-to-use directory structure: `docs/context/`, `docs/backlog/`, `docs/requirements/`, `docs/design/`, `docs/architecture/`, `docs/plans/`, `docs/audits/`, `docs/logs/`, `docs/bugs/`, `docs/skills/`, `docs/lessons/`

---

## Ecosystem

| Project | Description |
|---------|-------------|
| [nop-extensions](https://github.com/entropy-cloud/nop-extensions) | Integration with Solon framework and other extensions |
| [nop-kernel](https://github.com/entropy-cloud/nop-kernel) | Core reversible computation implementation |
| [nop-app-mall](https://github.com/entropy-cloud/nop-app-mall) | Demo app — mall system built with Nop Platform |
| [nop-for-ruoyi](https://github.com/entropy-cloud/nop-for-ruoyi) | Integration with Ruoyi framework |
| [nop-for-ruoyi-vue3](https://github.com/entropy-cloud/nop-for-ruoyi-vue3) | Integration with Ruoyi Vue3 |
| [awesome-nop](https://github.com/entropy-cloud/awesome-nop) | Curated list of Nop Platform resources |
| [entropy-cloud.github.io](https://github.com/entropy-cloud/entropy-cloud.github.io) | Official documentation site |

---

## Architecture at a Glance

```
                    ┌─────────────────────────────────────┐
                    │          Nop Platform 2.0            │
                    ├──────────────────┬──────────────────┤
                    │    Backend       │     Frontend      │
                    │  (nop-entropy)   │  (nop-chaos-*)    │
                    ├──────────────────┼──────────────────┤
                    │  GraphQL Engine  │  Flux Runtime     │
                    │  ORM Engine      │  Flow Designer    │
                    │  Workflow Engine │  Report Designer  │
                    │  Report Engine   │  AMIS Integration │
                    │  Rule Engine     │  Plugin System    │
                    │  Batch Engine    │  Extension System │
                    │  IoC Container   │                   │
                    │  XLang / DSL     │                   │
                    ├──────────────────┴──────────────────┤
                    │   Reversible Computation Theory      │
                    │   Language-Oriented Programming      │
                    │   GraalVM Native Compilation         │
                    └─────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Technologies |
|-------|-------------|
| **Backend** | Java 21, Maven, XLang, GraalVM, Quarkus/Spring/Solon |
| **Frontend (Legacy)** | Vue 3, AMIS, Ant Design Vue, Vite |
| **Frontend (Next Gen)** | React 19, TypeScript 5.9, Zustand, Vite 8, TailwindCSS 4 |
| **AI Engineering** | AGE methodology, owner-doc-driven development |

---

## Quick Links

| Resource | Link |
|----------|------|
| Documentation | https://nop-platform.github.io/ |
| Backend Source | https://github.com/entropy-cloud/nop-entropy |
| Frontend Source (Legacy) | https://github.com/entropy-cloud/nop-chaos |
| Frontend Source (Flux) | https://github.com/entropy-cloud/nop-chaos-flux |
| Frontend Source (Next) | https://github.com/entropy-cloud/nop-chaos-next |
| AI Engineering Template | https://github.com/entropy-cloud/attractor-guided-engineering-template |
| Gitee Mirror | https://gitee.com/canonical-entropy/nop-entropy |
| GitCode Mirror | https://gitcode.com/canonical-entropy/nop-entropy |
| Discussion (GitCode) | https://gitcode.com/org/nop-platform/discussion |
| Zhihu | https://www.zhihu.com/people/canonical-entropy |

---

## License

- Frontend: **MIT**
- Backend: **AGPL 3.0** (free commercial use for SMEs under Apache 2.0-like terms — keep copyright notices)
- Core packages (`nop-api-support`, `nop-commons`, `nop-core`): **Apache 2.0**

---

<p align="center">
  <sub>Built with ❤️ by <a href="https://github.com/entropy-cloud">canonical entropy</a> and contributors</sub>
</p>
