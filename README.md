# How I build with coding agents

**Jiawei Chen · Software Engineer**

I have more than 15 years of software engineering experience. My current approach to AI-assisted development is to use coding agents as specialized collaborators, while keeping the engineering decisions and acceptance criteria under my control. I use this workflow on personal projects as well as drawing on my experience building enterprise software.

This write-up describes two personal projects and the way I organize agent-driven development. The examples below are sanitized summaries, not a release of either project's source code. The test results are from project acceptance records; illustrative instructions and fixtures are labeled as such.

## 1. My development workflow

I use Codex with project-specific instructions, reusable skills and separate agent roles. I select models according to the task rather than using the most expensive model for every step. For complex or risky work, I separate design, implementation and review.

```mermaid
flowchart TD
    H["Engineer: define problem and acceptance criteria"] --> A["Architect agent: inspect code, design, write failing cases"]
    A --> F["Freeze baseline, tests and allowed scope"]
    F --> I["Implementation agent: make the smallest useful change"]
    I --> T["Run automated tests and collect evidence"]
    T --> R["Independent reviewer: inspect diff, assumptions and evidence"]
    R -->|Findings| I
    R -->|Acceptable evidence| P["Engineer: product acceptance and release decision"]
    P -->|New problem or feedback| H
```

| Role | Responsibilities | Boundary |
| --- | --- | --- |
| Engineer / product owner | Define the user problem, prioritize, decide trade-offs and approve releases | Owns the final decision; does not treat an agent's claim as proof |
| Architecture agent | Inspect the existing system, identify risks, define failing cases and freeze the acceptance contract | Defines what must be preserved and what can change |
| Implementation agent | Make scoped changes, run tests, diagnose failures and provide reproducible evidence | Cannot weaken the frozen criteria simply to pass |
| Independent reviewer | Inspect actual behavior, compare against the baseline, check invariants and report remaining risks | Does not quietly fix the candidate or move the goalposts |

I call the test-first variation **Frozen TDD**. For product behavior that needs more than unit tests, I also use evaluation-driven development: define a measurable problem, run the real implementation against reproducible inputs, review the results and iterate.

Independent work can be delegated to separate sessions. Tasks that change the same contract are kept sequential: design first, implementation second, review third. This reduces conflicting edits and makes it easier to understand which change produced a result.

### Example agent instructions

These are simplified, reusable examples derived from my workflow, not verbatim copies of private configuration files.

```text
ARCHITECT
Inspect the current implementation and existing tests first.
Define the smallest scope that solves the reported problem.
Write or identify failing cases; record why they fail.
Freeze the acceptance cases, baseline and allowed changes.

IMPLEMENTER
Read the frozen contract before editing.
Change only the authorized candidate files.
Run fast tests first, then the full relevant regression suite.
Do not change acceptance thresholds to make tests pass.
Report failures with reproducible inputs and evidence.

REVIEWER
Review the candidate against the frozen contract.
Check the actual change and reproduce representative cases.
Separate confirmed results, remaining risks and unknowns.
Do not modify the candidate or approve publication automatically.
```

I improve this process when agents fail. A weak handoff, a misleading test, or missing context is a reason to improve the instructions and evidence, not simply to ask the same model to try harder.

## 2. Case study: Yunfan, a job-discovery and application-tracking application

**Stack:** Python, FastAPI, SQLAlchemy, SQLite/MySQL, Playwright and a web frontend.

Yunfan is my personal project for finding and evaluating job openings and tracking application outcomes. In December 2026, I worked on a feature to track applications across search, recommendations and history.

### The engineering problem

The same job may be discovered repeatedly or through different pages. A page saying "success" or "already applied" is not necessarily evidence that the current user submitted an application. A recruiter viewing a message also does not mean an interview is progressing. Treating those weak signals as facts produces incorrect statistics, duplicate submissions and potential cross-account problems.

I defined separate concepts for discovery source, application channel, user-confirmed progress and verified platform receipts. The system must preserve distinct native job IDs, bind a receipt to the correct user and job, and distinguish a verified submission from an uncertain result.

### How I used agents

1. Research existing product patterns and identify where a source can be read reliably. Keep an unverified source disabled rather than assuming every successful sample proves stability.
2. Break delivery into small increments: source adapter, application writeback, deduplicated statistics and later enhancements. Deliver application tracking independently of enabling another source.
3. Define regression cases for identity, evidence, duplicate processing, privacy and old-data migration. Have agents implement the feature and review whether the behavior satisfies the contract.
4. Test the migration and failure paths with isolated databases. Keep production changes separate from the validation environment.

### Example acceptance contract

The following synthetic fixture illustrates the real invariants; it contains no personal job-search data or live platform payload.

| Scenario | Expected result |
| --- | --- |
| Job A appears in both discovery and recommendations; the user marks it applied | One application; both views agree |
| Another job has the same company and title but a different native ID | Job B retains independent progress |
| A receipt matches the user and Job A and is processed twice | Job A is counted once |
| A late receipt arrives after an application has advanced | Preserve the later progress |
| An ambiguous success response or contradictory receipt is received | No new verified application; no blind resubmission |
| A receipt cannot be assigned unambiguously to a historical listing | Preserve the original data and exclude ambiguous progress from statistics |
| A different account opens similar job results | No access to another account's private progress |

### Evidence and outcome

My project records include an isolated MySQL 8.0.46 / InnoDB acceptance run on December 14, 2026 using synthetic old-database samples, with the following results:

- Older seven- and eight-table schemas upgraded to the nine-table schema with history retained. Re-running initialization did not change the data.
- A receipt was recorded once; repeating the recovery did not create another record, and the other account's count stayed at zero.
- Two ambiguous identity groups remained isolated on successive checks rather than being assigned to the wrong job.
- Injected write failures during identity repair rolled back the transaction. Interrupted schema creation could be resumed without rewriting the existing historical tables.

The application-tracking increment was implemented and documented. The project includes automated tests for receipt replay, concurrent duplicate writes, identity conflicts and preservation of progress. These checks use synthetic or simulated input. They are not proof of reliable access to every external recruitment site, nor of a production database migration. The production upgrade remained subject to a separate backup, restore and review process.

**What I learned:** reliable agent-assisted development depends on specifying the business invariant before generating the implementation. "An API returned success" is not an invariant. "A confirmed event belongs to this user and this exact record and must affect the counter only once" is.

## 3. Case study: Qin's Journey, a portrait game prototype

**Stack:** Cocos Creator, TypeScript/JavaScript, Node.js and Chromium.

This is a personal, playable game project where I work with coding agents to iterate on product design, mechanics, visual clarity and quality. It provides a different test of the workflow: passing unit tests is not enough if a player can win without making decisions.

### From product feedback to a frozen evaluation

An earlier defense candidate allowed stationary players to win. A later candidate removed that shortcut, but introduced a different problem: multiple losses could occur in a short burst. I wanted the game to reward useful decisions, not punish the player simply for failing to move at a memorized time.

I asked the agents to turn this into a repeatable design-and-validation process:

- Freeze the old candidates, regression cases, allowed tuning parameters and the evaluation policy before changing the implementation.
- Use the actual game logic for deterministic replays; do not build an unrelated simplified simulation.
- Compare stationary and active routes, vary scenarios and input timing, and retain failures.
- Keep a separate holdout set for independent review. Do not tune against the revealed holdout.
- Check normal-speed browser behavior and narrow-screen readability separately from headless results.
- Keep product acceptance and publication manual.

The project now has a local validation skill, project instructions, frozen contract files, regression and calibration commands, separate holdout execution, and a compact report.

### Example result from the recorded level-five experiment

| Evaluation round | Total replay cases | Stationary wins | Cases with all leaks within two seconds | Expert-route wins |
| --- | ---: | ---: | ---: | ---: |
| Round 1, calibration | 208 | 0 | 4 | 14/16 |
| Round 2, calibration | 208 | 0 | 0 | 14/16 |
| Round 2, holdout | 208 | 0 | 0 | 16/16 |

The totals include different scenarios and scripted input profiles; the stationary and expert rows are subsets of those cases. The second iteration removed the reproduced rapid-loss pattern in this sample while retaining the stationary-loss regression. It also introduced a regression on another route, which remained visible in the report rather than being hidden to present a clean result.

Normal-speed browser checks covered one advanced scenario in each of two modes, with a 320 × 568 viewport. They confirmed selected cues and outcomes, but experienced pauses during the runs. These findings did not constitute full real-device or human product acceptance. The candidate remained separate from the formal campaign.

I also record pressure, event timing and relative upgrade benefits as diagnostic signals. I do not equate scripted route win rates with actual human difficulty or assume that a passing evaluation proves the game is fun.

### Why this example matters

The important part is not the game genre. It is the engineering process: a subjective product complaint became a set of reproducible observations, implementation constraints, controlled comparisons and an explicit review gate.

## 4. How I apply this approach to agent-enabled products

In my professional work, I also contributed to a digital employee platform where natural-language business procedures are converted into structured workflows and steps are linked to people, agents and tools. I worked on retaining important execution results and confirmed information across context compression, reducing unnecessary repeated tool queries. In a separate OpenClaw-based project, I worked on messaging-to-OA leave and compensatory-time workflows using the existing approval process. These were enterprise implementations and internal validation work, not claims of operating a large-scale public LLM platform.

There is a common lesson across these projects: agent-generated output must be tied to explicit state, appropriate authority and observable results. This applies to both coding agents and the agents that a product exposes to customers.

For a business messaging product, I would apply the same principles to channel setup, template workflows and MCP tools: validate inputs and permissions, preserve the authoritative operation result, distinguish uncertainty from success, and review recovery behavior before release.

## 5. What I would improve next

- Make project-specific skills and evaluation cases easier for other engineers to reuse.
- Improve evidence collection around retries, context recovery and conflicting state.
- Measure engineering outcomes over time: regression escapes, review findings, repeat work and delivery cycle time, rather than inventing productivity multipliers.
- Keep human judgment in the loop for product quality, privacy, production changes and decisions that cannot be reduced to a deterministic test.

I use agents to extend my engineering capacity, not to outsource accountability. I want to build systems where both the software and the development process become more dependable as we learn from mistakes.

