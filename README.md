# ISTQB CTFL v4.0.1 — Exam Revision Notes

> Short notes from syllabus. **K1** = recall · **K2** = understand · **K3** = apply

---

## Syllabus map (6 chapters)

```mermaid
pie title Study weight (minutes)
    "Ch4 Techniques" : 390
    "Ch5 Management" : 335
    "Ch1 Fundamentals" : 180
    "Ch2 SDLC" : 130
    "Ch3 Static" : 80
    "Ch6 Tools" : 20
```

| Ch | Topic | Min |
|----|-------|-----|
| 1 | Fundamentals | 180 |
| 2 | SDLC & levels | 130 |
| 3 | Static testing | 80 |
| 4 | Test techniques | 390 |
| 5 | Test management | 335 |
| 6 | Tools | 20 |

---

## Ch 1 — Fundamentals

### Core definitions

| Term | One-liner | Example |
|------|-----------|---------|
| **Testing** | Activities to find defects & evaluate quality of work products | Review requirements + run login tests |
| **Test object** | Work product under test | API module, user story |
| **Verification** | Meets specified requirements | Spec says max 2s → measure response |
| **Validation** | Meets stakeholder needs in real use | Users can complete checkout easily |
| **Dynamic testing** | Executes software | Run automated UI test |
| **Static testing** | No execution (reviews, static analysis) | Code review before merge |
| **Debugging** | Find cause & fix defect (not testing) | Reproduce crash → fix null pointer |
| **QA** | Process-oriented, preventive | Improve dev process so fewer bugs |
| **QC (testing)** | Product-oriented, corrective | Execute tests, report defects |

### Error chain

```mermaid
flowchart LR
    E[Error<br/>human mistake] --> D[Defect<br/>bug in WP]
    D --> F[Failure<br/>wrong behavior]
    RC[Root cause] -.-> E
```

- **Error** → mistake (e.g. typo in spec).
- **Defect** → fault in doc/code (e.g. wrong formula).
- **Failure** → observable bad behavior when executed.
- **Root cause** → underlying reason; fix to prevent repeats.

*Ex:* Wrong interest rate in spec (error) → bad code (defect) → wrong balance shown (failure).

### Testing vs debugging

| | Testing | Debugging |
|---|---------|-----------|
| Goal | Find defects / failures | Fix defects |
| Static | Finds defect directly | Remove defect |
| Dynamic | May cause failure | Reproduce → diagnose → fix |

### 7 testing principles

| # | Principle | Example |
|---|-----------|---------|
| 1 | Shows presence, not absence of defects | 100 tests pass ≠ bug-free |
| 2 | Exhaustive testing impossible | Test samples, not all inputs |
| 3 | Early testing saves money | Review requirements before coding |
| 4 | Defects cluster (Pareto) | 20% modules have 80% bugs |
| 5 | Tests wear out | Change tests after many runs |
| 6 | Context dependent | Safety-critical ≠ casual app |
| 7 | Absence-of-defects fallacy | All reqs met but users hate UX |

### Test process flow

```mermaid
flowchart TD
    P[Planning] --> M[Monitoring & Control]
    M --> A[Analysis<br/>WHAT to test]
    A --> D[Design<br/>HOW to test]
    D --> I[Implementation<br/>build testware]
    I --> X[Execution]
    X --> C[Completion]
    M -.-> A
```

| Activity | Question | Output example |
|----------|----------|----------------|
| Planning | Objectives & approach? | Test plan |
| Monitoring/Control | On track? Actions? | Progress report |
| Analysis | What to test? | Test conditions |
| Design | How to test? | Test cases, data needs |
| Implementation | Ready to run? | Scripts, suites, env |
| Execution | Run & compare | Test logs, defect reports |
| Completion | Done? Lessons? | Completion report |

### Testware (by activity)

Planning → test plan, schedule, risk register, entry/exit criteria  
Execution → logs, defect reports  
Completion → completion report, backlog items for unfixed defects

### Traceability

Links **test basis** ↔ test conditions ↔ test cases ↔ results ↔ defects.  
*Ex:* Req R-12 traced to TC-45 → proves requirement covered.

### Roles

| Role | Focus |
|------|-------|
| **Test management** | Plan, monitor, control, complete |
| **Testing (technical)** | Analysis, design, implementation, execution |

### Independence levels

```mermaid
flowchart BT
    L0[Author tests own work<br/>no independence]
    L1[Peer same team]
    L2[Tester other team]
    L3[External org<br/>very high]
    L0 --> L1 --> L2 --> L3
```

**Benefit:** Different bias finds different bugs. **Drawback:** Isolation, bottlenecks, blame.

**Whole team:** Everyone owns quality; testers pair with dev/BA. *Ex:* Tester helps write acceptance criteria.

---

## Ch 2 — SDLC & test levels

### SDLC models

| Type | Examples | Testing note |
|------|----------|--------------|
| Sequential | Waterfall, V-model | Dynamic test late |
| Iterative | Spiral, prototyping | Test each iteration |
| Incremental | Unified Process | Fast feedback, heavy regression |
| Agile | Scrum, Kanban | Light docs, high automation |

### Test-first approaches

```mermaid
flowchart LR
    subgraph TDD
        T1[Write unit test] --> T2[Code] --> T3[Refactor]
    end
    subgraph ATDD
        A1[Acceptance criteria] --> A2[Tests] --> A3[Dev]
    end
    subgraph BDD
        B1[Given/When/Then] --> B2[Executable specs]
    end
```

| Approach | Driver | Example |
|----------|--------|---------|
| **TDD** | Unit tests guide code | Test `add(2,3)=5` then implement |
| **ATDD** | Acceptance criteria → tests | Workshop writes criteria → tests |
| **BDD** | Natural language behavior | `Given cart has item When checkout Then...` |

### DevOps & shift left

- **DevOps:** Dev + test + ops; CI/CD, fast feedback, stable envs.
- **Shift left:** Test earlier (reviews, tests before code, static analysis, component-level NFR).
- **Retrospective:** What worked / improve / how to apply → test completion input.

### 5 test levels

```mermaid
flowchart TB
    C[Component / Unit<br/>dev, isolation]
    CI[Component Integration<br/>interfaces]
    S[System<br/>whole product behavior]
    SI[System Integration<br/>external systems]
    A[Acceptance<br/>user needs, UAT]
    C --> CI --> S --> SI --> A
```

| Level | Who often | Basis | Example |
|-------|-----------|-------|---------|
| Component | Developer | Code, design | Unit test one class |
| Component integration | Dev | Interfaces | API + DB stub |
| System | Test team | System spec | End-to-end order flow |
| System integration | Test team | Interfaces/arch | Payment gateway hookup |
| Acceptance | Users | User needs | UAT sign-off |

**Acceptance forms:** UAT, operational, contractual, regulatory, alpha, beta.

### 4 test types (apply at any level)

| Type | Tests | Example |
|------|-------|---------|
| **Functional** | What it does | Login accepts valid user |
| **Non-functional** | How well (ISO 25010) | Response &lt; 2s, security |
| **Black-box** | Spec behavior, no internal structure | EP on input field |
| **White-box** | Structure (code paths) | Branch coverage 80% |

**NFR (ISO 25010):** performance, compatibility, usability, reliability, security, maintainability, portability, safety.

### Confirmation vs regression

| | Confirmation | Regression |
|---|--------------|------------|
| **Purpose** | Defect fix works | Change didn't break elsewhere |
| **When** | After fix | After any change |
| **Scope** | Failed tests / repro steps | Impact analysis → affected areas |

*Ex:* Bug in tax calc fixed → rerun failing test (confirmation) + full regression suite.

### Maintenance testing triggers

- **Modifications:** enhancements, fixes, hotfixes  
- **Environment:** migration, platform upgrade  
- **Retirement:** archive data, restore procedures  

Scope ↑ with risk, system size, change size.

---

## Ch 3 — Static testing

### Static vs dynamic

```mermaid
flowchart TB
    subgraph Static
        R[Reviews]
        SA[Static analysis tools]
    end
    subgraph Dynamic
        RUN[Execute software]
    end
    Static -->|finds defect directly| D1[Defect]
    RUN -->|may cause| F[Failure] --> D2[Defect via analysis]
```

| | Static | Dynamic |
|---|--------|---------|
| Execution | No | Yes |
| Finds | Defect directly | Often via failure |
| Work products | Docs, code, models | Executable only |
| Examples | Req ambiguity, dead code | Performance under load |

**Static finds well:** wrong requirements, design flaws, unreachable code, standard violations.

### Review process (ISO 20246)

```mermaid
flowchart LR
    P1[Planning] --> P2[Initiation]
    P2 --> P3[Individual review]
    P3 --> P4[Communication & analysis]
    P4 --> P5[Fixing & reporting]
```

### Review types (formality ↑)

| Type | Lead | Formality | Main goal |
|------|------|-----------|-----------|
| **Informal** | — | Low | Find anomalies |
| **Walkthrough** | Author | Medium | Learn, consensus, anomalies |
| **Technical review** | Moderator | Higher | Technical decisions + anomalies |
| **Inspection** | Moderator | Highest | Max defects + metrics |

**Roles:** Manager, Author, Moderator, Scribe, Reviewer, Review leader.  
*Inspection rule:* Author ≠ leader or scribe.

**Success:** Clear objectives, right type, small chunks, management support, training — **never** evaluate people in reviews.

---

## Ch 4 — Test techniques

### Technique families

```mermaid
mindmap
  root((Test techniques))
    Black-box
      EP
      BVA
      Decision table
      State transition
    White-box
      Statement
      Branch
    Experience
      Error guessing
      Exploratory
      Checklist
    Collaboration
      User stories INVEST
      Acceptance criteria
      ATDD
```

### Black-box (spec-based)

| Technique | Idea | Coverage | Example |
|-----------|------|----------|---------|
| **EP** | Partitions; one test/partition | All partitions | Age 0–17, 18–65, 66+ → pick one each |
| **BVA** | Boundaries of ordered partitions | 2-value or 3-value boundaries | Max length 10 → test 9,10,11 |
| **Decision table** | Conditions → actions/rules | All feasible columns | Discount if member AND order&gt;100 |
| **State transition** | States + events + guards | All states / valid transitions / all transitions | Login→Locked after 3 fails |

**EP:** Valid & invalid partitions; no overlap; **Each Choice** = one per partition set (not combinations).

**BVA:** 3-value stricter than 2-value (*if x≤10* coded as *if x=10* → test 9 catches it).

**State coverage strength:** all states &lt; valid transitions &lt; all transitions (safety-critical min).

### White-box (structure-based)

| Technique | Coverage item | Note |
|-----------|---------------|------|
| **Statement** | Executable statements | 100% ≠ all branches tested |
| **Branch** | Control flow branches | **Subsumes** statement coverage |

*Ex:* `if (a) x=1; else x=2` — branch coverage needs both true and false.

**Value:** Works with weak specs; **weakness:** won't find missing requirements.

### Experience-based

| Technique | One-liner | Example |
|-----------|-----------|---------|
| **Error guessing** | Anticipate errors from experience / fault attacks | Test divide-by-zero, empty cart |
| **Exploratory** | Design + execute + learn together; charters, time-box | 90-min session on checkout |
| **Checklist-based** | Tests from checklist questions | "Is error message clear?" |

### Collaboration (defect avoidance)

**User story 3 C's:** Card, Conversation, Confirmation (acceptance criteria).  
**INVEST:** Independent, Negotiable, Valuable, Estimable, Small, Testable.

**Acceptance criteria formats:** Scenario (Given/When/Then) or Rule (bullet I/O).

**ATDD:** Workshop → tests from criteria → positive → negative → NFR → automate as executable requirements.

---

## Ch 5 — Managing test activities

### Test plan (essentials)

Context, risks, test approach (levels, types, techniques, entry/exit), schedule, budget, communication.

### Entry vs exit criteria

| | Entry | Exit |
|---|-------|------|
| **Meaning** | Preconditions to start | Done when met |
| **Agile names** | Definition of Ready | Definition of Done |
| **Entry ex** | Test env ready, smoke pass | |
| **Exit ex** | Coverage met, defects reported | |

Running out of time/budget can be accepted exit if stakeholders accept risk.

### Estimation (4 techniques)

| Technique | Type | Example |
|-----------|------|---------|
| **Ratios** | Metrics | Dev 600d → test 400d (3:2 ratio) |
| **Extrapolation** | Metrics | Avg last 3 sprints for next |
| **Wideband Delphi** | Expert iterative | Planning Poker |
| **Three-point** | Expert a,m,b | E=(a+4m+b)/6; SD=(b-a)/6 |

### Prioritization strategies

Risk-based → highest risk first  
Coverage-based → most (additional) coverage first  
Requirements-based → highest priority reqs first  

*Dependency rule:* Lower-priority test may need to run first if higher depends on it.

### Test pyramid

```mermaid
flowchart BT
    UI[Few — slow, high-level E2E]
    INT[Some — integration]
    UNIT[Many — fast, isolated unit/component]
    UI --- INT --- UNIT
```

Bottom = many fast small tests; top = few slow broad tests.

### Testing quadrants (Agile)

```mermaid
flowchart TB
    subgraph Support["Support the team"]
        Q2["Q2 Business — stories, API"]
        Q1["Q1 Technology — component, CI"]
    end
    subgraph Critique["Critique the product"]
        Q3["Q3 Business — exploratory, UAT"]
        Q4["Q4 Technology — smoke, NFR"]
    end
```

| Q | Face | Role | Examples |
|---|------|------|----------|
| **Q1** | Tech | Support team | Component tests, CI automation |
| **Q2** | Business | Support team | Story tests, API, examples |
| **Q3** | Business | Critique | Exploratory, UAT, usability |
| **Q4** | Tech | Critique | Smoke, performance, security |

### Risk management

```mermaid
flowchart TD
    RA[Risk analysis] --> ID[Identification]
    RA --> AS[Assessment<br/>likelihood × impact]
    AS --> RC[Risk control]
    RC --> MIT[Mitigation]
    RC --> MON[Monitoring]
```

- **Risk level** = likelihood × impact (quantitative) or risk matrix (qualitative).
- **Project risk:** schedule, people, tools, suppliers → affects project goals.
- **Product risk:** quality characteristics → user harm, revenue, safety.

**Risk-based testing:** Select/prioritize tests by risk.  
**Mitigation by testing:** right skills, independence, reviews, techniques, types, regression.

**Responses:** mitigate (test), accept, transfer, contingency plan.

### Monitoring, control, completion

| | Purpose |
|---|---------|
| **Monitoring** | Gather data vs plan |
| **Control** | Corrective actions (reprioritize, add resources) |
| **Completion** | Consolidate at milestone; lessons learned |

**Metrics:** progress, coverage, defects, risk, cost, quality (MTTF, response time).

**Reports:** Progress (ongoing) vs Completion (end of level/iteration).

### Configuration management

Unique ID, version control, baselines, traceability between CIs.  
*Ex:* Revert test env baseline to reproduce old failure.

### Defect report (must know fields)

ID, title, date/author, test object/env, context/steps, expected vs actual, **severity** (impact), **priority** (fix order), status, references.

---

## Ch 6 — Test tools

### Tool categories

| Category | Use |
|----------|-----|
| Test management | Plans, reqs, tests, defects |
| Static | Reviews, static analysis |
| Design/implementation | Generate cases, data |
| Execution/coverage | Run tests, measure coverage |
| NFR tools | Load, security scanners |
| DevOps | CI/CD pipeline |
| Collaboration | Comms; spreadsheets count too |

### Automation benefits vs risks

| Benefits | Risks |
|----------|-------|
| Less repetitive work | Unrealistic expectations |
| Consistency | Underestimated maintenance cost |
| Objective coverage | Manual better for some cases |
| Faster feedback | Over-reliance on tool |
| More time for new tests | Vendor lock-in / abandoned OSS |

---

## Quick exam anchors

### Verification vs validation

```mermaid
flowchart LR
    V1[Verification<br/>built right?] --> Spec[Requirements]
    V2[Validation<br/>right product?] --> User[Stakeholder needs]
```

### Cognitive levels

- **K1** Remember keywords/concepts  
- **K2** Understand, explain, compare  
- **K3** Apply (EP, BVA, tables, ATDD, estimation, prioritization, defect report)

### Formulas to remember

- **Three-point estimate:** `E = (a + 4m + b) / 6`, `SD = (b - a) / 6`  
- **Risk level (quant):** likelihood × impact  
- **Branch coverage ⊃ statement coverage**

### Common traps

- Testing ≠ debugging; QA ≠ testing  
- Static finds defects; dynamic may need failure analysis  
- 100% statement ≠ 100% branch  
- Absence of defects ≠ success  
- Confirmation ≠ regression  
- Inspection: author not leader/scribe  

---

*Source: ISTQB CTFL Syllabus v4.0.1 (Ch 1–6). Exam: 40 questions, 60 min, pass ~65%.*
