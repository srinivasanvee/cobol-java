# Mainframe to Java Modernization

Modernization of legacy COBOL/mainframe systems to cloud-native Java, operating at the **Optimized ("Continuous Intelligence")** maturity level as defined by the [Anthropic Code Modernization Playbook](https://resources.anthropic.com/hubfs/Code%20Modernization%20Playbook.pdf).

## Maturity Level: Optimized

At this level, AI agents proactively scan systems, generate modernization proposals with ROI analysis, and automatically produce cloud-native Java microservices with full test coverage. Humans own strategy and review; AI owns routine transformation.

| Pillar | From | To |
|---|---|---|
| Architecture | Monolithic COBOL on mainframe | Cloud-native Java microservices |
| Stack | COBOL + JCL + VSAM | Java 21 + Spring Boot + Spring Batch + PostgreSQL |
| Dev practice | Manual batch releases | CI/CD with automated test gates |

## Documentation

| Doc | What it covers |
|---|---|
| [docs/01-discovery.md](docs/01-discovery.md) | AI-driven COBOL analysis workflow and outputs |
| [docs/02-conversion-patterns.md](docs/02-conversion-patterns.md) | Reusable COBOL → Java pattern catalog |
| [docs/03-target-architecture.md](docs/03-target-architecture.md) | Cloud-native Java target state |
| [docs/04-claude-code-implementation.md](docs/04-claude-code-implementation.md) | Claude Code setup, sample prompts, and CI/CD pipeline configuration |

## Quick Start

### Run discovery on a COBOL program

```bash
claude "Analyze this COBOL program. Produce: (1) dependency map, (2) business rules list, \
(3) data flow diagram in Mermaid, (4) technical debt report, \
(5) initial Java translation skeleton." \
--add-files src/cobol/PROGRAM.cbl src/cobol/PROGRAM.cpy
```

### Generate a modernization proposal

```bash
claude "Review all COBOL programs under src/cobol/. \
For each, generate a modernization proposal with estimated effort, \
risk score, and business value. Rank by ROI." \
--add-dir src/cobol/
```

### Convert a single COBOL module to Java

```bash
claude "Convert this COBOL module to a Spring Boot service following \
the patterns in docs/02-conversion-patterns.md. \
Generate JUnit tests that validate equivalence with the original output." \
--add-files src/cobol/MODULE.cbl docs/02-conversion-patterns.md
```

## Repository Layout

```
cobol-java/
├── src/
│   ├── cobol/          # Source COBOL programs (.cbl, .cpy, .jcl)
│   └── main/java/      # Generated Java services
├── src/test/java/      # Auto-generated JUnit tests
├── docs/               # Technical documentation (this set)
└── README.md
```
