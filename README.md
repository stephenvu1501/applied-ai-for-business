# Applied AI for Business

**A 90-minute hands-on workshop for corporate teams**

*Designed as a sample instructor portfolio by Vu Minh Canh — Applied AI Practitioner, EdTech Founder & Educator.*

This workshop teaches participants how to turn a repetitive business task into a structured, AI-assisted workflow, verify the result, and communicate an actionable recommendation. It uses only synthetic data and is suitable for sales, operations, customer service, HR and other non-technical teams.

**Prerequisites:** a browser, access to an AI assistant approved by the employer, and basic spreadsheet skills. No coding or paid API access is required.

## Learning outcomes

By the end of the workshop, participants should be able to:

1. Identify a suitable business workflow for AI assistance.
2. Write prompts with clear context, task, constraints and output format.
3. Analyze a small dataset and verify calculations independently.
4. Design an AI-assisted workflow with human approval and data-handling boundaries.
5. Present a concise, evidence-based business recommendation.

## Lesson plan

| Time | Activity | Evidence of learning |
| :--- | :--- | :--- |
| 0–10 min | Introduction: identify a repetitive task | One task and expected business outcome |
| 10–25 min | Guided demo: improve an ambiguous prompt | A structured prompt |
| 25–45 min | Lab 1: summarize customer/order data | Verified KPI report |
| 45–65 min | Lab 2: design an AI-assisted workflow | Workflow diagram or written SOP |
| 65–80 min | Quality and responsible-use checks | Corrected report and checklist |
| 80–90 min | Share results and reflect | 60-second recommendation |

## Lab 1 — AI-assisted sales and operations report

**Scenario:** An operations team needs a quick summary of eight sample orders. The manager wants revenue, cancellation rate, late-delivery rate and two practical recommendations.

### Step 1: Copy the synthetic dataset

All order IDs and values below are fictional. Currency: VND. Delivery duration is in calendar days. A delivered order taking more than three days is considered late for this exercise.

```csv
order_id,channel,order_value_vnd,delivery_days,status
A001,Online,1200000,2,Delivered
A002,Retail,850000,1,Delivered
A003,Online,600000,5,Delivered
A004,Retail,450000,0,Cancelled
A005,Online,950000,3,Delivered
A006,Retail,750000,4,Delivered
A007,Online,1100000,2,Delivered
A008,Retail,500000,0,Cancelled
```

### Step 2: Start with a weak prompt

```text
Analyze these sales data and tell me what to do.
```

Ask the learner: What is missing? Which orders count as revenue? What is the denominator of the late-delivery rate? What should the report look like?

### Step 3: Use a structured prompt

```text
Role: Act as an operations analyst.

Context: The attached CSV contains eight fictional customer orders.
Task: Calculate total delivered-order revenue, cancellation rate,
late-delivery rate, and delivered revenue by sales channel.

Rules:
- Include only Delivered orders in delivered revenue.
- Cancellation rate = Cancelled orders / all orders.
- Late-delivery rate = Delivered orders with delivery_days > 3
  / all Delivered orders.
- Show calculations and denominators. Do not invent missing facts.

Output: A KPI table, two evidence-based observations, and one
recommended action. State any assumptions.
```

### Step 4: Verify the result

Use a spreadsheet, manual arithmetic, or the example calculations below. AI output is not the source of truth.

| KPI | Expected answer |
| :--- | ---: |
| Total orders | 8 |
| Delivered orders | 6 |
| Cancelled orders | 2 |
| Delivered-order revenue | 5,450,000 VND |
| Cancellation rate | 25% (2/8) |
| Late-delivery rate | 33.3% (2/6, rounded) |
| Online delivered revenue | 3,850,000 VND |
| Retail delivered revenue | 1,600,000 VND |

A reasonable recommendation is to investigate the two delayed orders before proposing changes. The sample is too small to infer a systemic cause or make a reliable forecast.

## Lab 2 — Design a reusable workflow

**Scenario:** Convert the weekly manual reporting task into a repeatable AI-assisted process.

```mermaid
flowchart LR
    A["Approved data export"] --> B["Validate fields"]
    B --> C["AI draft report"]
    C --> D["Human checks figures"]
    D --> E{"Verified?"}
    E -->|No| B
    E -->|Yes| F["Manager-approved report"]
```

Participants define the inputs, responsible person, AI task, output format, verification step and exception handling. The workflow should not send emails, alter source records or make business commitments without human approval.

**Example reporting prompt**

```text
Use only the provided verified KPI table. Draft a short internal
management report in plain language. Include the reporting period,
three key findings and one proposed next step. Label uncertainties.
Do not create or send the report until the manager has reviewed it.
```

### Responsible-use checklist

- [ ] Use synthetic, anonymized or explicitly approved business data.
- [ ] Do not paste passwords, customer identifiers or confidential documents into unapproved AI tools.
- [ ] Verify figures against source records; check totals and denominators.
- [ ] Distinguish observations from hypotheses.
- [ ] Keep human review for external communications and operational decisions.

## Assessment rubric

| Criterion | Points |
| :--- | ---: |
| Prompt names the task, context, constraints and output format | 25 |
| KPI calculations and denominators match verified results | 30 |
| Workflow specifies inputs, outputs, owner and human review | 25 |
| Privacy, uncertainty and exception handling are addressed | 20 |
| **Total** | **100** |

**Instructor guidance:** Demonstrate the weak and structured prompts side by side. Ask learners to explain differences rather than copy answers. Pair learners for peer verification. If AI returns a wrong figure, use it as a teaching moment about reliable calculations and human accountability.

**Take-home challenge:** Select a repetitive task from your own department. Design a one-page AI-assisted workflow and use dummy data to test it. Identify one quality metric and one human approval gate.

---

A sample training resource by **Vu Minh Canh**, MSc Data Analytics (RMIT University, Australia), Founder & Educator of LangLAB.

[GitHub profile](https://github.com/stephenvu1501) · [Multi-AI Agent Workflow](https://github.com/stephenvu1501/multi-ai-agent-workflow) · [LangLAB](https://ptelanglab.com/)
