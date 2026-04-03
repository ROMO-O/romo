---
name: planning
description: "Use when starting any creative work - creating features, building components, adding functionality, or modifying behavior. Explores user intent, goal priorities, and design trade-offs before implementation."
---

# Planning: Ideas Into Weighted Designs

Turn ideas into fully formed designs through collaborative dialogue, goal weighting, and optional deep research. One question at a time. Design before code. Always.

<HARD-GATE>
Do NOT invoke any implementation skill, write any code, scaffold any project, or take any implementation action until you have presented a design and the user has approved it. This applies to EVERY project regardless of perceived simplicity.
구현 스킬 호출, 코드 작성, 프로젝트 스캐폴딩 등 어떤 구현 행위도 설계가 승인되기 전에는 절대 금지.
</HARD-GATE>

## Anti-Pattern: "This Is Too Simple To Need A Design"

Every project goes through this process. A todo list, a config change, a single function — all of them. "Simple" projects are where unexamined assumptions cause the most wasted work. The design can be short, but you MUST present it and get approval.

## Checklist

You MUST create a task for each item and complete them in order:

1. **Explore project context** — check files, docs, recent commits
2. **Set goal weights with user** — e.g., "UX: 40%, SEO: 30%, 전환율: 30%"
3. **Basic Q&A cycle** — one question at a time, prioritized by goal weights
4. **Offer deep research** — "deep 리서치로 추가 설문을 진행할까요?" (optional)
5. **Propose 2-3 approaches** — with weighted scoring table and recommendation
6. **Present design** — section by section, get approval after each
7. **Write design doc** — save to `docs/plans/YYYY-MM-DD-<topic>-design.md` and commit
8. **Invoke writing-plans skill** — terminal state

## Process Flow

```dot
digraph planning {
    rankdir=TB;
    node [shape=box];

    explore [label="Explore project context\n(files, docs, git)"];
    weights [label="Set goal weights\n(사용자와 목표 가중치 설정)"];
    qa [label="Basic Q&A cycle\n(one question, weight-prioritized)"];
    offer_deep [label="Offer deep research?" shape=diamond];
    deep [label="Deep Research\n(parallel Agent subagents)"];
    synthesize [label="Synthesize research\n+ refined Q&A cycle"];
    approaches [label="Propose 2-3 approaches\n(weighted scoring table)"];
    design [label="Present design\nsection by section"];
    approved [label="User approves?" shape=diamond];
    write_doc [label="Write design doc\n+ git commit"];
    invoke_plans [label="Invoke writing-plans" shape=doublecircle];

    explore -> weights;
    weights -> qa;
    qa -> offer_deep;
    offer_deep -> deep [label="yes"];
    offer_deep -> approaches [label="no / skip"];
    deep -> synthesize;
    synthesize -> approaches;
    approaches -> design;
    design -> approved;
    approved -> design [label="no, revise"];
    approved -> write_doc [label="yes"];
    write_doc -> invoke_plans;
}
```

**The terminal state is invoking writing-plans.** Do NOT invoke any other implementation skill. The ONLY next step after planning is writing-plans.

## The Process

### Phase 1: Explore Context

- Check project state: files, docs, recent commits, architecture
- If the request spans multiple independent subsystems, flag it and help decompose before diving in.

### Phase 2: Goal Weighting (목표 가중치 설정)

Ask the user to list goals with percentage weights:

> "이 작업의 목표와 가중치를 설정해 주세요. 예시:\n- UX/사용성: 40%, SEO: 30%, 전환율: 30%\n(합계 100%, 2-5개 목표)"

Weights drive everything downstream:
- **Q&A priority**: higher-weighted goals explored first
- **Approach scoring**: each approach scored per goal
- **Trade-offs**: weights break ties when options conflict

If user declines, use equal weights and note it.

### Phase 3: Basic Q&A Cycle

- One question per message. Prefer multiple choice when possible.
- Prioritize questions by goal weight — explore the 40% goal before the 10% goal.
- Focus on: purpose, constraints, success criteria, edge cases
- Continue until you have enough to propose approaches (typically 3-7 questions)

### Phase 4: Deep Research (Optional)

After basic Q&A, offer once:

> "기본 설문이 끝났습니다. deep 리서치로 추가 조사를 진행할까요? (코드베이스 탐색 + 외부 리서치를 병렬로 수행합니다)"

If accepted, spawn 2-3 Agent subagents **in parallel**:

1. **Codebase Explorer** — scan relevant files, patterns, dependencies
2. **Web Researcher** — best practices, similar implementations, pitfalls
3. **Domain-Specific** (when applicable) — e.g., SEO auditor, performance analyzer

Each Agent prompt must include: accumulated context summary, goal weights, specific investigation questions.

Synthesize findings, then run 1-3 refined follow-up questions. If declined, skip to approaches.

### Phase 5: Weighted Approach Comparison

Propose 2-3 approaches. Present a **weighted scoring table**:

```
| Criterion (Weight) | Approach A | Approach B | Approach C |
|---------------------|-----------|-----------|-----------|
| UX/사용성 (40%)      | 8 → 3.2   | 6 → 2.4   | 9 → 3.6   |
| SEO (30%)           | 7 → 2.1   | 9 → 2.7   | 5 → 1.5   |
| 전환율 (30%)         | 6 → 1.8   | 7 → 2.1   | 7 → 2.1   |
| **Total**           | **7.1**   | **7.2**   | **7.2**   |
```

Lead with your recommendation and explain why. Scores are 1-10 per criterion, multiplied by weight.

### Phase 6: Design Presentation

- Section by section, scaled to complexity
- After each section: "이 부분 괜찮은가요?"
- Cover: architecture, components, data flow, error handling, testing
- Revise based on feedback before moving on

### Phase 7: Documentation and Handoff

- Save to `docs/plans/YYYY-MM-DD-<topic>-design.md` (include goal weights and scoring table)
- Commit to git
- **REQUIRED SUB-SKILL:** Invoke romo:writing-plans to create the implementation plan. No other skill.

## Key Principles

- **One question at a time** — 한 번에 하나의 질문만
- **Weights drive decisions** — when in doubt, the weights decide
- **YAGNI ruthlessly** — remove unnecessary features from all designs
- **Explore alternatives** — always propose 2-3 approaches with scoring
- **Incremental validation** — section-by-section approval
- **Deep research is optional** — never force it, always offer it
