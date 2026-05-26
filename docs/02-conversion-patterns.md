# Conversion Patterns: COBOL to Java

This catalog is the shared library for the modernization factory. Claude Code references these patterns when generating Java translations, and parallel conversion teams use them to ensure consistency across modules.

## Core Language Patterns

| COBOL Construct | Java Equivalent | Key Notes |
|---|---|---|
| `PERFORM UNTIL` / `PERFORM n TIMES` | `while` / `for` loop | Preserve exit-condition semantics exactly; COBOL evaluates condition at top of loop |
| `EVALUATE WHEN` | `switch` expression (Java 14+) | `WHEN OTHER` → `default`; check for fall-through absence |
| `IF / ELSE` | `if / else` | Map `88-level` condition names to named `boolean` constants |
| Paragraph (`SECTION`) | `private` method | One paragraph = one method; preserve paragraph call order |
| `CALL 'PROGRAM' USING` | Spring `@Service` method call or Feign client | Decide: in-process service or separate microservice boundary |
| `COPY` copybook | Shared Maven module (`-common` artifact) | One Maven module per logical copybook group |
| `GO TO` / `ALTER` | Refactor to structured control flow | Never translate directly; requires human review |

## Data Type Patterns

| COBOL Type | Java Type | Notes |
|---|---|---|
| `PIC 9(n)` (unsigned integer) | `int` / `long` | Use `long` for `n > 9` |
| `PIC S9(n)` (signed integer) | `int` / `long` | |
| `PIC 9(n)V9(m)` (decimal) | `BigDecimal` | Never use `double`; preserves currency precision |
| `COMP-3` (packed decimal) | `BigDecimal` | Parsing utility required at read boundary |
| `PIC X(n)` (alphanumeric) | `String` | Trim trailing spaces at read; right-pad at write |
| `PIC A(n)` (alphabetic) | `String` with validation | |
| `OCCURS n TIMES` (table) | `List<T>` or `T[]` | Prefer `List` for variable-length; array for fixed-size performance |
| `REDEFINES` | Java sealed class / union type | Model as a sealed interface with implementing records |
| `88-level` condition | `static final boolean` constant or `enum` | |

## I/O and Persistence Patterns

| COBOL I/O | Java Equivalent | Notes |
|---|---|---|
| Sequential flat file (`ORGANIZATION IS SEQUENTIAL`) | Spring Batch `FlatFileItemReader` / `FlatFileItemWriter` | Map record layout to a `@FieldDefaults` DTO |
| VSAM KSDS (keyed) | JPA `@Entity` + Spring Data `JpaRepository` | VSAM key → JPA `@Id`; migrate data to PostgreSQL |
| VSAM ESDS (entry-sequenced) | Spring Batch reader over DB table ordered by insert sequence | |
| VSAM RRDS (relative record) | `List` indexed by relative record number | |
| `READ NEXT` sequential scan | `Pageable` query or `Stream<T>` from repository | |
| `REWRITE` in place | `repository.save(entity)` | JPA dirty-checking handles update |
| `DELETE` record | `repository.delete(entity)` | |

## Batch Job Patterns

| JCL / COBOL Batch Concept | Spring Batch Equivalent | Notes |
|---|---|---|
| JCL `JOB` | Spring Batch `Job` bean | |
| JCL `STEP` | Spring Batch `Step` bean | |
| `PERFORM UNTIL EOF` read loop | `ItemReader` + `ItemProcessor` + `ItemWriter` | Chunk-oriented processing; set chunk size to match original batch commit frequency |
| Multi-step job with conditional execution (`IF RC =`) | Spring Batch `JobExecutionDecider` | |
| Batch-to-streaming migration | Spring Batch → Apache Kafka producer/consumer | Apply when latency requirement drops below original batch window |
| Checkpoint / restart | Spring Batch `JobRepository` with `@EnableBatchProcessing` | Automatic restart from last committed chunk |

## Monolith Decomposition

Claude Code identifies service boundaries by analyzing:
1. **Data ownership** — which VSAM files / tables are written exclusively by which program group
2. **Call graph clusters** — tightly coupled program clusters become a single service; loosely coupled groups become separate services
3. **Business capability alignment** — named after the domain (e.g., `accounts-payable-service`, `payroll-service`)

Each identified boundary is documented in `reports/service-boundaries.md` with the rationale.

## Automated Compliance Update Pattern

When a regulatory change is tagged in git (`tag: regulatory-<ref>`), Claude Code:
1. Scans all modules for constructs referencing the affected rule codes or data fields
2. Generates a diff showing required changes to business logic and data validation
3. Produces a compliance impact report (`reports/compliance-<ref>.md`) listing each affected class and method
4. Opens a draft PR with proposed code changes for human approval before merge
