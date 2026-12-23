# Agentic Harness Engineering

![Agentic Harness Engineering: plan, build, verify and reset](assets/banner.svg)

> **The model is only one part of the system. How it receives instructions, manages context, delegates work, verifies outcomes, and resumes execution matters just as much.**
>
> A technical case study in engineering structured, controlled AI-assisted software development workflows.

![Agentic Engineering](https://img.shields.io/badge/Agentic_Engineering-6D28D9)
![Context Engineering](https://img.shields.io/badge/Context_Engineering-2563EB)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757)
![MCP](https://img.shields.io/badge/MCP-0F766E)
![Human Oversight](https://img.shields.io/badge/Human_Oversight-475569)

> [!NOTE]
> This repository documents my experience designing workflows around existing coding agents, not a standalone agent runtime or a new language model. Diagrams are generalized. Example artifacts and suggested extensions are labeled accordingly. No private application source code, internal instructions, credentials, or operational data are included.

---

## The problem

An AI coding agent can be effective at writing a function, troubleshooting an error, or implementing an isolated feature. The challenge changes when the work becomes a substantial application refactor.

The agent needs to understand architectural decisions made earlier, preserve behavior across changes, avoid expanding the task unnecessarily, and produce evidence that each change works. Context accumulates as the project progresses. Delegating work can introduce inconsistent decisions. A session that starts with a clear objective can become difficult to resume once its context is crowded with unrelated research and previous implementation details.

I wanted a development workflow that could address these problems without treating the entire application as one continuous conversation.

**Rather than asking the model to manage complexity by itself, I focused on designing the environment and workflow in which it operates.**

---

## What I mean by agentic harness engineering

I use the term *harness* to describe the combination of instructions, context, tools, roles, execution boundaries, and verification practices that surround an AI agent.

The model performs reasoning and generates responses. The harness defines the conditions under which that work should happen.

| Layer | Responsibility |
| --- | --- |
| Operating instructions | Establish expected behavior, coding conventions, scope, and restrictions |
| Planning | Decompose broad objectives into manageable development sessions |
| Context engineering | Decide what information belongs in the current session |
| Delegation | Assign focused research without fragmenting implementation ownership |
| Tools and skills | Provide task-specific workflows and access to relevant capabilities |
| State and handoffs | Preserve information required to continue work across sessions |
| Verification | Evaluate deliverables against the objective before moving on |
| Human oversight | Retain authority over decisions, changes, and acceptance |

A harness does not make a probabilistic model deterministic. It gives the agent a more disciplined operating environment and provides opportunities to detect and correct deviations.

---

## A practical engineering experiment

In June 2026, I used Claude Code to carry out a substantial MVP application refactor. Before beginning implementation, I spent a couple of long days working with the agent to design the execution approach.

Instead of assigning the entire refactor as a single instruction, I broke the work into **30 independently testable development sessions**.

I established a context budget target of **20% per session** and used `/clear` between steps to start subsequent work with fresh context.

The activity was structured around a deliberate division of responsibilities:

- The primary agent owned the architecture, implementation plan, and code changes.
- Subagents performed narrowly scoped research and analysis.
- Subagents returned findings instead of modifying application code.
- Each step generated the prompt for the next step, preserving the relevant context without carrying forward the entire previous conversation.
- Each session had a defined piece of work that could be tested before moving on.

### Observed outcome

| Aspect | Result |
| --- | --- |
| Planned development sessions | 30 |
| Context utilization | No session exceeded 20% of its context capacity during the exercise, based on my observations |
| Context reset strategy | Used `/clear` between steps |
| Application functionality | The refactored application could be served and was functioning |
| Remaining work | Additional conversion and cleanup were still required |

These observations describe one development exercise. They are not a controlled comparison against an alternative workflow or evidence that the approach guarantees a particular outcome on other projects.

The important result was the ability to advance a substantial refactor through a series of bounded, testable sessions rather than one increasingly large conversation.

---

## The harness architecture

The following is a generalized representation of the workflow I practiced, not a diagram of a separate software runtime.

```mermaid
flowchart TD
    USER["Developer and project requirements"] --> PLAN["Primary agent: architecture and plan"]
    PLAN --> SESSION["Bounded development session"]
    RULES["Instructions and scope"] --> SESSION
    STATE["Current task and prior decisions"] --> SESSION
    SESSION --> PRIMARY["Primary agent"]
    PRIMARY -->|Focused questions| RESEARCH["Research subagents"]
    RESEARCH -->|Findings only| PRIMARY
    PRIMARY --> IMPLEMENT["Implement scoped changes"]
    IMPLEMENT --> VERIFY["Verify the session objective"]
    VERIFY --> GATE{"Ready to move forward?"}
    GATE -->|No| PRIMARY
    GATE -->|Yes| NEXT["Prepare next-session prompt"]
    NEXT --> RESET["Clear conversation context"]
    RESET --> SESSION
```

The primary agent is the single owner of application changes. Delegation is used to gather information, not to distribute implementation authority.

---

## Planning before execution

One of the most significant decisions was investing time in the plan before beginning the refactor.

A broad objective like "modernize the application" is difficult to verify. A bounded objective, with a defined result, is much easier to reason about and review.

I used the following principles to organize the work:

1. Establish the architecture and intended direction.
2. Break the work into independently testable stages.
3. Define a clear objective for each stage.
4. Complete and assess that objective before progressing.
5. Carry only the relevant decisions and remaining work into the next session.

This creates a natural development rhythm: plan, implement, verify, and advance.

### Example task decomposition

The following is an illustrative sequence for a generic web application modernization. It is not the original project's task list.

```mermaid
flowchart LR
    A["Inspect current structure"] --> B["Define module boundaries"]
    B --> C["Refactor shared types"]
    C --> D["Refactor one feature"]
    D --> E["Verify behavior"]
    E --> F["Repeat for next feature"]
```

The key is not that every application should follow this exact sequence. It is that each unit of work has a controlled scope and an observable completion condition.

---

## Agent orchestration and ownership

I deliberately prevented research subagents from writing application code during the refactor.

When multiple agents independently modify related features, they can make different assumptions about shared types, architecture, state management, and coding conventions. Integrating their output adds another layer of complexity.

For this exercise, I chose a research-oriented delegation strategy.

```mermaid
sequenceDiagram
    participant U as Developer
    participant P as Primary agent
    participant R as Research subagents
    participant C as Codebase
    U->>P: Define current objective
    P->>R: Assign focused research
    R->>P: Return relevant findings
    P->>P: Evaluate findings against plan
    P->>C: Implement scoped changes
    P->>C: Run relevant checks
    C-->>P: Results
    P-->>U: Summarize changes and remaining issues
```

| Primary agent | Research subagents |
| --- | --- |
| Owns the architecture and plan | Investigate a specific technical question |
| Makes implementation decisions | Analyze relevant options or existing behavior |
| Writes and refactors code | Return concise findings and recommendations |
| Maintains consistency across changes | Do not independently edit application code |
| Prepares the next development step | Finish once the assigned research is complete |

This is a design choice, not a universal rule against parallel coding. For a tightly coupled refactor, a single implementation owner was a deliberate way to manage architectural consistency.

---

## Context engineering

A large context window is useful, but capacity alone does not solve context management. As a conversation grows, it can include obsolete instructions, discarded alternatives, repetitive tool output, and information unrelated to the current task.

My approach was to treat context as an engineering resource.

### Bounded sessions

I targeted no more than 20% context utilization per development session during the refactor. That was a working budget for this exercise, not a universal recommendation or an established threshold for model performance.

The scope of each session was intended to fit comfortably within that budget while still leaving room for reasoning, research, implementation, and verification.

### Context-driven handoffs

At the conclusion of each step, the agent generated the prompt for the following step. I then cleared the conversation using `/clear` and used the next prompt to continue.

```mermaid
flowchart TD
    A["Start fresh session"] --> B["Load current objective and relevant context"]
    B --> C["Research and implement"]
    C --> D["Check the result"]
    D --> E["Generate next-session prompt"]
    E --> F["Preserve essential decisions and outstanding work"]
    F --> G["Clear active context"]
    G --> A
```

The purpose of the transition is to preserve the work that matters while avoiding the need to carry every previous interaction into the next session.

Clearing context is not the same thing as checkpointing project state automatically. Continuity depends on retaining sufficient information in the next prompt and the project artifacts.

### Illustrative session handoff

A reusable handoff could be represented in a standard format like the following. This is a proposed template, not a verbatim prompt from the refactor.

~~~markdown
## Current objective
Complete the next isolated development task.

## Relevant architecture decisions
- Preserve the existing public interfaces.
- Follow the agreed module boundaries.

## Completed work
- Summarize the prior session's changes and verified behavior.

## Scope
- Identify relevant files and responsibilities.
- Do not perform unrelated refactoring.

## Delegation rules
- Research subagents return findings only.
- The primary agent owns code changes.

## Acceptance criteria
- Define the behavior or checks required to complete this session.

## Handoff
- Record unresolved issues and prepare the next-session prompt.
~~~

This makes the execution boundaries visible and provides the next session with actionable context rather than an unstructured transcript.

---

## Instructions, skills, and tools

Beyond the refactor, I have explored how operating instructions and reusable capabilities can shape agent behavior in other development workflows.

### Instruction architecture

Project-level instructions in files such as `CLAUDE.md` and `AGENTS.md` can describe how an agent should work within a project, including architectural conventions, coding expectations, permitted actions, and task boundaries.

A practical instruction design should distinguish mandatory rules from preferences and explain what to do when a requirement cannot be met.

My [AI Code Coach case study](https://github.com/jrletner/ai-code-coach-case-study) is an example of applying this principle to a different problem: an adaptive coding tutor whose operating instructions define teaching behavior, evidence requirements, and restrictions on writing a learner's code.

The instructions are behavioral controls interpreted by the model. They are not a replacement for technically enforced permissions or automated checks.

### Skills engineering

I have worked with reusable agent instructions and skills as a way to organize task-specific expertise. A skill can describe a repeatable procedure, relevant inputs, constraints, and the expected form of an output.

The longer-term opportunity is to build a maintainable library of versioned skills that can be selected when relevant, rather than loading every possible procedure into every session.

A generalized skill structure could look like this:

~~~text
skills/
  architecture-review/
    SKILL.md
  implementation-planning/
    SKILL.md
  verification/
    SKILL.md
~~~

This is an example layout for a future public demonstration, not a representation of an existing public repository.

### Tool integration

I have also experimented with Model Context Protocol (MCP) and purpose-specific tools. My AI Code Coach design, for example, uses Context7 to retrieve library documentation as part of its teaching workflow.

The key engineering consideration is not simply giving an agent more tools. It is deciding which capabilities it needs, what information should be supplied, and which actions require a clear boundary or review.

```mermaid
flowchart LR
    TASK["Current task"] --> AGENT["Coding agent"]
    INSTRUCTIONS["Project instructions"] --> AGENT
    SKILLS["Relevant reusable skills"] --> AGENT
    AGENT --> TOOLS["Approved tool connections"]
    TOOLS --> DOCS["Documentation and project information"]
    DOCS --> AGENT
    AGENT --> OUTPUT["Task-specific result"]
```

*Conceptual extension showing instruction, skill, and tool layers. Not all these layers were used in the June refactor exercise.*

---

## State and continuity

The refactor used next-session prompts to carry information between context resets. In AI Code Coach, I developed a more persistent file-based approach to learner state and session resumption.

Together, these experiences highlight a distinction between conversational context and durable project knowledge.

| Conversational context | Durable state |
| --- | --- |
| Current reasoning and interaction history | Requirements and architectural decisions |
| Temporary tool results | Current task and completed milestones |
| Explored alternatives | Relevant unresolved issues |
| Session-specific questions | Version-controlled code and documentation |

For a reusable development harness, I would extend these practices into explicit versioned checkpoints and a consistent session handoff schema.

This would make progress easier to inspect independently of a particular agent conversation.

---

## Verification and human oversight

The 30-session execution approach was organized around testable work. Verification should answer whether the agreed behavior was achieved, not simply whether the agent says it completed the task.

The following is my proposed standardized verification flow for future reusable harnesses.

```mermaid
flowchart TD
    A["Scoped implementation"] --> B["Run applicable checks"]
    B --> C{"Acceptance criteria satisfied?"}
    C -->|No| D["Investigate and revise within scope"]
    D --> B
    C -->|Yes| E["Review changes and remaining risks"]
    E --> F["Record outcome and prepare handoff"]
```

Depending on the task, appropriate checks might include:

- Compilation and type checking.
- Linting and automated tests.
- Targeted functional or regression testing.
- Reviewing changed files against agreed scope.
- Confirming behavior in a running application.
- Recording known limitations and outstanding work.

A successful check does not establish that every aspect of an application is correct. The scope of verification should be explicit, and higher-impact changes should remain subject to human review.

---

## Notable engineering decisions

| Decision | Rationale |
| --- | --- |
| Plan before generating implementation code | Establish direction and dependencies before committing to individual changes |
| Divide the refactor into testable sessions | Make progress inspectable and reduce the scope of individual failures |
| Set a context budget | Reserve capacity for the reasoning, tools, and checks needed in each session |
| Use research-only subagents | Collect focused information while retaining a single implementation owner |
| Generate the next prompt before clearing | Maintain continuity without carrying the full conversation forward |
| Clear context between stages | Start the next task with relevant instructions instead of accumulated session history |
| Separate instructions from permanent project state | Allow behavior rules and project progress to evolve independently |
| Keep the developer involved | Maintain accountability for architectural decisions and acceptance |

---

## Challenges and lessons learned

### Delegation needs boundaries

Adding more agents does not necessarily simplify a project. Delegating a well-defined research question can be useful, while distributing interdependent implementation tasks may increase coordination work.

**Lesson:** Choose agent roles according to dependencies, ownership, and the nature of the task.

### A context reset is only as useful as its handoff

Fresh context helps remove accumulated information, but it can also remove important decisions.

**Lesson:** Prepare the next objective and preserve the necessary evidence before resetting the conversation.

### Upfront planning is an engineering investment

A complex refactor can require significant planning before implementation begins. That work clarifies sequencing, dependencies, and the expected result of individual stages.

**Lesson:** Treat decomposition and acceptance criteria as real engineering deliverables, not administrative overhead.

### Instructions are not enforcement mechanisms by themselves

An instruction can tell an agent not to modify certain files or to run a test before progressing. The model can still misunderstand or fail to follow it.

**Lesson:** Where correctness, permissions, or security matter, use actual tool restrictions, programmatic validation, and human approval in addition to instructions.

### A functioning application is not the same as a finished migration

At the end of the refactor exercise, the application served and functioned, but further conversion and cleanup were necessary.

**Lesson:** Clearly distinguish successful incremental work from complete delivery.

---

## Implementation status

| Practice or capability | Status |
| --- | --- |
| Structured development plan with 30 testable sessions | Practiced in the June 2026 refactor |
| 20% session context budget and context resets | Practiced in the same exercise |
| Primary-agent implementation ownership | Practiced |
| Research-only subagent delegation | Practiced |
| Agent-generated next-session prompts | Practiced |
| Project-level instruction design | Practiced across agent workflows |
| Reusable agent skills and MCP exploration | Explored across agent workflows |
| Persistent file-based learner state | Developed in AI Code Coach |
| Standardized development checkpoint and handoff schema | Proposed extension |
| Reusable, versioned public harness template | Proposed extension |
| Automated enforcement, regression evaluation, and instrumentation | Future work |
| Standalone custom agent runtime | Not built as part of this case study |

No comparative productivity, token savings, reliability, or defect-reduction claims are made. The context observations and application outcome relate to the specific refactor described above.

---

## Technology and skills demonstrated

**Agentic software engineering** — task decomposition, primary-agent ownership, research delegation, multi-agent workflow design, and human oversight.

**Context engineering** — session scoping, context budgets, context resets, next-session prompts, and state continuity.

**Instruction and skill engineering** — project-level operating instructions, reusable procedures, workflow constraints, and behavioral guardrails.

**Tool integration** — Claude Code, MCP, and documentation-aware development workflows.

**Software engineering** — architecture planning, incremental refactoring, modularization, acceptance criteria, and verification.

**Technical leadership** — defining responsibilities, maintaining architectural consistency, evaluating trade-offs, and coordinating work around measurable objectives.

---

## What's next

I would like to build on this experience by developing a public, reproducible harness example around a small application built specifically for demonstration.

Potential enhancements include:

- Versioned instruction and skill templates.
- A standardized session-plan and checkpoint format.
- A research-delegation contract with clearly defined tool permissions.
- Automated acceptance checks and scope validation.
- Instrumentation for context utilization, retries, and task completion.
- Comparative evaluation of long-running sessions versus bounded execution.
- Documented examples of failed handoffs, recovery, and lessons learned.

These are development directions, not completed components of a custom harness.

---

## Related work

- [AI Code Coach](https://github.com/jrletner/ai-code-coach-case-study) — instruction-driven agent behavior, persistent learner state, and evidence-based progression.
- Intelligent Data Classification Engine — a separate case study in applied AI, deterministic matching, and human validation.

---

## The takeaway

The value of an AI agent is not determined solely by the capabilities of the underlying model.

In complex software development, the surrounding system influences what the agent knows, what it is allowed to do, how it works with other agents, and how the developer verifies its results.

**I am not just using AI to write software. I am engineering the way AI participates in the software development process.**

## About the author

**Joe Letner**  
Software Developer · Technology Consultant · AI Solutions Builder · Educator

[GitHub](https://github.com/jrletner) · [LinkedIn](https://www.linkedin.com/in/joe-letner-4a37ba99/)
