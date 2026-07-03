# Hi, I'm bagbag16

I design **methodology and governance for AI agents doing long-running work**:
what deserves formal state, how an autonomous loop stays honest, and when a
mechanism deserves to enter a system at all. The agents do the typing; my job
is making sure the work converges and survives.

The pinned projects are one system, not four ideas:

```mermaid
flowchart TD
  CFR["candidate-fit-review<br/>decision method: should this mechanism enter the system?"]
  ACH["agent-continuity-harness<br/>state layer: goal, constraints, attempts, recovery"]
  LB["loop-builder<br/>governance layer: acceptance, supervision, stop conditions"]
  EC["excel-collab<br/>domain application: contract-first workbook collaboration"]

  CFR -->|"gates what gets built"| ACH
  LB -->|"reads trajectory, judges convergence"| ACH
  EC -->|"same discipline, one messy domain"| ACH
```

| Project | Role | One line |
| --- | --- | --- |
| [agent-continuity-harness](https://github.com/bagbag16/agent-continuity-harness) | State layer | Keeps long-running agent work recoverable when one chat is no longer enough — skill + CLI |
| [loop-builder](https://github.com/bagbag16/loop-builder) | Governance layer | Designs autonomous loops that can converge, prove progress, and stop — three-role governance on top of ACH state |
| [candidate-fit-review](https://github.com/bagbag16/candidate-fit-review) | Decision method | Necessity-first review of whether a candidate mechanism should be absorbed into a target system |
| [excel-collab](https://github.com/bagbag16/excel-collab) | Domain application | Contract-first Excel workflows for agents: the same externalize-validate-verify discipline applied where failures are silent |

How they compose: **candidate-fit-review** gates what enters the system in
the first place. **ACH** externalizes the state of whatever runs long.
**loop-builder** adds the semantic layer ACH deliberately refuses to own —
whether the work is actually converging. **excel-collab** is the proof that
the discipline transfers to a concrete, unforgiving domain.

---

## 中文简介

我做的是 **AI Agent 长任务的方法论与治理**：什么值得建正式状态、自治循环如何
保持诚实、一个机制到底该不该进入系统。四个置顶项目是一套体系——
candidate-fit-review 决定"该不该做"，agent-continuity-harness 让长任务可恢复，
loop-builder 在其上治理"是否在收敛"，excel-collab 把这套纪律落到一个失败最
沉默的具体领域里。
