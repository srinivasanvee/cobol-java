# Claude Code Implementation Guide

Setup and operational reference for running continuous background modernization, automated compliance updates, and the human-strategy / AI-execution workflow using Claude Code.

---

## Setup

### 1. Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
claude --version
```

### 2. Authenticate

```bash
claude config set apiKey $ANTHROPIC_API_KEY
```

For CI/CD pipelines, set `ANTHROPIC_API_KEY` as a repository secret (GitHub) or environment variable (GitLab, Jenkins).

### 3. Project-Level Configuration

Create `.claude/settings.json` at the repo root to define allowed tools, hook triggers, and permissions:

```json
{
  "permissions": {
    "allow": [
      "Bash(git:*)",
      "Bash(mvn:*)",
      "Bash(grep:*)",
      "Bash(find:*)",
      "Read",
      "Edit",
      "Write"
    ]
  }
}
```

### 4. CLAUDE.md (Project Context File)

Create `CLAUDE.md` at the repo root. Claude Code reads this automatically at the start of every session.

```markdown
# Project Context

This is a COBOL-to-Java modernization project at the Optimized maturity level.

## Conventions
- Java 21, Spring Boot 3.x, Spring Batch 5.x, Spring Data JPA
- PostgreSQL for all persistence (no VSAM)
- Maven multi-module; one module per microservice
- JUnit 5 + Testcontainers for all tests
- BigDecimal for all monetary/decimal values — never double or float
- All batch jobs use Spring Batch chunk-oriented processing

## Boundaries
- Do not change public API method signatures without a human review step
- Do not delete any file without creating a git commit message explaining why
- Do not merge to main — open a PR for all changes

## Patterns Reference
See docs/02-conversion-patterns.md for COBOL→Java mapping rules.
```

---

## Continuous Background Modernization

These tasks run on a schedule or as post-commit hooks. They target low-risk improvements: dead code, query inefficiencies, and framework drift. All changes land as PRs, not direct commits.

### Dead Code Removal

**Prompt — scan and remove unreachable code:**

```bash
claude "Scan all Java source files under src/main/java/. \
Identify: (1) private methods never called within their class, \
(2) unused import statements, (3) fields never read or written after initialization, \
(4) classes with no callers outside their own package. \
For each finding, confirm it is truly unreachable (not via reflection or Spring bean wiring). \
Remove confirmed dead code. For any removal that touches a public API surface, \
open a TODO comment instead and list it in a summary report. \
Commit the safe removals with message 'chore: remove confirmed dead code [automated]'."
```

**Prompt — find COBOL-origin dead paragraphs that were translated but never wired up:**

```bash
claude "Find all Java methods with a comment containing 'TODO: originally COBOL paragraph' \
that have zero callers in the codebase. \
List them with their file and line number. \
Do not delete — produce a report at reports/orphaned-translated-paragraphs.md."
```

---

### Query Optimization

**Prompt — detect N+1 query patterns:**

```bash
claude "Review all Spring Data repository usage in src/main/java/. \
Find: (1) @OneToMany or @ManyToMany relations fetched inside a loop (N+1 pattern), \
(2) repository.findAll() calls that load full tables where a filtered query would suffice, \
(3) missing @Transactional on methods that call the repository more than once. \
For each finding, propose a fix: add @EntityGraph, rewrite to a single JPQL query, \
or add @Transactional. Apply fixes where confidence is high. \
Open a PR titled 'perf: resolve N+1 and unnecessary full-table queries [automated]'."
```

**Prompt — replace raw JDBC with Spring Data where COBOL-origin boilerplate remains:**

```bash
claude "Find all JdbcTemplate or ResultSet usage under src/main/java/ \
that is selecting a single entity type. \
Rewrite each to use the corresponding Spring Data JpaRepository method. \
Preserve the exact SQL filter logic in the JPQL equivalent. \
Add a unit test for each rewritten method using @DataJpaTest + Testcontainers."
```

---

### Refactoring to Modern Frameworks

**Prompt — migrate Spring Boot 2.x patterns to Spring Boot 3.x:**

```bash
claude "Scan src/main/java/ for Spring Boot 2.x patterns that have a 3.x replacement: \
(1) javax.* imports → jakarta.*, \
(2) WebSecurityConfigurerAdapter subclasses → SecurityFilterChain beans, \
(3) deprecated @SpringBootTest webEnvironment usage, \
(4) spring.datasource.* properties that should move to spring.datasource.hikari.*. \
Apply all mechanical renamings. For structural changes (SecurityFilterChain), \
produce a diff in reports/spring3-migration-diff.md and open a PR for human review."
```

**Prompt — modernize Java language constructs:**

```bash
claude "Scan src/main/java/ for pre-Java-17 patterns with modern equivalents: \
(1) anonymous inner classes replaceable by lambdas, \
(2) traditional for-each loops over collections replaceable by stream pipelines, \
(3) String concatenation in loops replaceable by StringBuilder or String.join, \
(4) explicit null checks replaceable by Optional. \
Apply low-risk refactors (lambdas, String.join). \
Flag stream pipeline rewrites for human review if the original loop has side effects."
```

---

## Automated Compliance Updates

When a regulatory change is identified, tag the relevant commit and let Claude Code generate the compliance impact analysis and draft changes.

### Git Tag Convention

```bash
# Tag a commit as introducing a regulatory change
git tag regulatory-REG-2024-001 -m "FATF wire transfer threshold change: USD 3000 → USD 1000"
git push origin regulatory-REG-2024-001
```

### Prompt — compliance impact scan:

```bash
REGULATION_REF="REG-2024-001"
REGULATION_DESC="FATF wire transfer reporting threshold reduced from USD 3000 to USD 1000"

claude "A regulatory change is in effect: $REGULATION_DESC (ref: $REGULATION_REF). \
Scan all Java source files for: \
(1) hardcoded monetary threshold values (3000, 3_000, new BigDecimal(\"3000\")), \
(2) validation logic that references wire transfer limits, \
(3) business rules in services and batch processors that apply threshold checks. \
For each affected location: show the file, line, current value, and required change. \
Apply the changes. Generate or update JUnit tests to assert the new threshold. \
Write a compliance impact report to reports/compliance-$REGULATION_REF.md listing \
every changed file, class, and method. \
Open a PR titled 'compliance: apply $REGULATION_REF — $REGULATION_DESC'."
```

### Prompt — validate no remaining references after a compliance update:

```bash
claude "Verify that no source file under src/ still references the old wire transfer \
threshold of 3000 or 3_000 in any monetary comparison context. \
Report any remaining occurrences; these require manual review before the PR can merge."
```

---

## Human Strategy / AI Execution Split

### Decision Table

| Task | Owner | Action |
|---|---|---|
| Dead code removal (private, unreachable) | AI | Auto-commit |
| Import cleanup, formatting | AI | Auto-commit |
| N+1 query fix (JPQL rewrite) | AI | Opens PR |
| Spring Boot 2→3 mechanical renames | AI | Auto-commit |
| Spring Security structural refactor | Human approves / AI drafts | Opens PR |
| Compliance threshold update | AI drafts + Human approves | Opens PR |
| New service boundary identification | Human decides | AI implements after approval |
| API contract change | Human decides | AI implements after approval |
| VSAM → DB schema change | Human approves | AI generates DDL + migration script |

### Hook: Block direct main commits from AI

Add to `.claude/settings.json` — prevents Claude Code from pushing to `main` directly:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "if echo \"$CLAUDE_TOOL_INPUT\" | grep -q 'push.*main\\|push.*master'; then echo 'BLOCKED: Claude Code cannot push directly to main. Open a PR instead.' >&2; exit 1; fi"
          }
        ]
      }
    ]
  }
}
```

---

## Pipeline Setup

### GitHub Actions — Nightly Modernization Scan

`.github/workflows/nightly-modernization.yml`

```yaml
name: Nightly Modernization

on:
  schedule:
    - cron: '0 2 * * *'   # 2 AM UTC nightly
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write

jobs:
  modernize:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Configure git identity
        run: |
          git config user.name "claude-code[bot]"
          git config user.email "claude-code[bot]@users.noreply.github.com"

      - name: Run dead code removal
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          claude --print "Scan all Java source files under src/main/java/. \
            Remove confirmed dead code (unreachable private methods, unused imports, \
            unread fields). Skip any public API surface — add a TODO comment instead. \
            Commit safe removals as 'chore: remove confirmed dead code [automated]'. \
            Then open a PR against main with gh pr create." \
            --allowedTools Bash,Read,Edit,Write

      - name: Run query optimization
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          claude --print "Review Spring Data repository usage for N+1 patterns \
            and full-table scans. Apply high-confidence fixes. \
            Open a PR titled 'perf: automated query optimizations [nightly]' \
            with gh pr create if any changes were made." \
            --allowedTools Bash,Read,Edit,Write
```

---

### GitHub Actions — Compliance Update on Regulatory Tag

`.github/workflows/compliance-update.yml`

```yaml
name: Compliance Update

on:
  push:
    tags:
      - 'regulatory-*'

permissions:
  contents: write
  pull-requests: write

jobs:
  compliance:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Extract regulation info from tag
        id: tag
        run: |
          TAG="${GITHUB_REF#refs/tags/}"
          REF="${TAG#regulatory-}"
          MESSAGE=$(git tag -l --format='%(contents)' "$TAG")
          echo "ref=$REF" >> $GITHUB_OUTPUT
          echo "message=$MESSAGE" >> $GITHUB_OUTPUT

      - name: Configure git identity
        run: |
          git config user.name "claude-code[bot]"
          git config user.email "claude-code[bot]@users.noreply.github.com"

      - name: Generate compliance update
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          REG_REF: ${{ steps.tag.outputs.ref }}
          REG_DESC: ${{ steps.tag.outputs.message }}
        run: |
          claude --print "A regulatory change is in effect: $REG_DESC (ref: $REG_REF). \
            Scan all Java source files for impacted threshold values, validation logic, \
            and business rules. Apply required changes. Update or generate JUnit tests. \
            Write a compliance impact report to reports/compliance-$REG_REF.md. \
            Open a PR titled 'compliance: apply $REG_REF' with gh pr create. \
            The PR description must list every changed file and assert that no \
            old threshold values remain in the codebase." \
            --allowedTools Bash,Read,Edit,Write
```

---

### GitHub Actions — Post-Merge Framework Modernization

`.github/workflows/framework-modernization.yml`

```yaml
name: Framework Modernization

on:
  push:
    branches: [main]
    paths:
      - 'src/**/*.java'
      - 'pom.xml'
      - '**/pom.xml'

permissions:
  contents: write
  pull-requests: write

jobs:
  refactor:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          java-version: '21'
          distribution: 'temurin'

      - name: Install Claude Code
        run: npm install -g @anthropic-ai/claude-code

      - name: Configure git identity
        run: |
          git config user.name "claude-code[bot]"
          git config user.email "claude-code[bot]@users.noreply.github.com"

      - name: Modernize Java constructs
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          claude --print "Scan recently changed Java files in src/main/java/ \
            (use git diff HEAD~1 --name-only to identify them). \
            Apply mechanical modernizations: anonymous classes → lambdas, \
            javax.* → jakarta.*, pre-Java-17 switch statements → switch expressions. \
            Run mvn test to confirm no regressions. \
            If tests pass, commit and open a PR. If tests fail, revert and report \
            the failure in reports/modernization-failures.md." \
            --allowedTools Bash,Read,Edit,Write
```

---

## Local Developer Workflow

Run any modernization prompt interactively against a specific module:

```bash
# Dead code scan on a single service
claude --add-dir src/main/java/com/example/payroll/ \
  "Remove dead code in this module. Show me what you plan to delete before applying."

# Compliance check before a release
claude --add-dir src/ \
  "Verify no deprecated threshold values from REG-2024-001 remain. Report only — do not change anything."

# Full module conversion review
claude --add-files src/cobol/PAYRLL01.cbl docs/02-conversion-patterns.md \
  "Review the existing Java translation of this module against the conversion patterns. \
   List any deviations. Fix mechanical deviations automatically. \
   Flag semantic deviations for human review."
```
