# Use Case Collection & Prioritization Principles

## Document Overview

This document defines the principles and framework for identifying, evaluating, and prioritizing agentic AI use cases for the AI COE program.

**Last Updated:** 2025-11-06
**Owner:** AI COE Program Manager

---

## Table of Contents

1. [What is an Agentic Use Case](#what-is-an-agentic-use-case)
2. [What is NOT an Agentic Use Case](#what-is-not-an-agentic-use-case)
3. [Where Does Traditional Automation Fit](#where-does-traditional-automation-fit)
4. [Manual vs Automation vs Agentic vs Autonomous](#manual-vs-automation-vs-agentic-vs-autonomous)
5. [Characteristics of Strong Agentic Use Cases](#characteristics-of-strong-agentic-use-cases)
6. [Use Case Collection Principles](#use-case-collection-principles)
7. [Prioritization Framework](#prioritization-framework)
8. [Evaluation Criteria & Scoring](#evaluation-criteria--scoring)
9. [Use Case Examples](#use-case-examples)
10. [Decision Tree](#decision-tree)
11. [Common Pitfalls to Avoid](#common-pitfalls-to-avoid)

---

## What is an Agentic Use Case

### Definition

An **agentic use case** leverages AI agents that can autonomously or semi-autonomously perform multi-step tasks, make decisions, interact with external systems, and adapt their behavior based on context and feedback.

### Core Characteristics

#### 1. **Autonomy & Decision-Making**
The agent can make informed decisions without constant human intervention:
- Evaluates multiple options
- Applies business rules and logic
- Determines next steps in a workflow
- Handles exceptions intelligently

**Example:** Agent reviews invoice against purchase order, identifies discrepancies, and routes for appropriate approval level based on variance amount.

---

#### 2. **Multi-Step Workflows**
The agent executes complex, multi-step processes:
- Chains multiple actions together
- Maintains context across steps
- Adapts workflow based on intermediate results
- Handles branching logic

**Example:** Agent handles employee onboarding by checking system access, creating accounts, sending notifications, scheduling training, and tracking completion.

---

#### 3. **External System Integration**
The agent interacts with enterprise systems and data sources:
- Retrieves data from APIs (SAP, Salesforce, Jira, etc.)
- Updates records in external systems
- Orchestrates across multiple systems
- Handles authentication and authorization

**Example:** Agent pulls financial data from SAP, compliance data from governance system, and combines for risk assessment report.

---

#### 4. **Contextual Understanding**
The agent understands business context and adapts accordingly:
- Interprets natural language queries
- Understands domain-specific terminology
- Applies organizational policies and rules
- Considers user role and permissions

**Example:** Agent interprets "Get me ready for the Q4 board meeting" and gathers relevant financials, metrics, and creates presentation based on user's role.

---

#### 5. **Proactive Action**
The agent can initiate actions, not just respond to queries:
- Monitors conditions and triggers workflows
- Sends notifications and alerts
- Schedules follow-ups
- Escalates when needed

**Example:** Agent monitors project deadlines, proactively alerts team when milestones are at risk, and suggests mitigation actions.

---

#### 6. **Learning & Adaptation**
The agent improves over time:
- Learns from user feedback
- Adapts to user preferences
- Refines responses based on outcomes
- Recognizes patterns

**Example:** Agent learns user's preferred report format and automatically applies it to future reports without being asked.

---

### Agentic Capabilities Spectrum

```
Low Agency                                                    High Agency
│──────────────────────────────────────────────────────────────────────│
│                                                                        │
Simple Q&A    →    Guided Workflow    →    Semi-Autonomous    →    Fully Autonomous
│                                                                        │
"What is X?"       "Help me do Y"           "Do Y for me"              "Monitor and do Y when needed"
│                                                                        │
Human drives       Human approves          Human oversees              Human reviews results
every step         each step               exceptions only             periodically
```

**Sweet Spot for Most Use Cases:** Semi-Autonomous (Human-in-the-loop for high-stakes decisions)

---

## What is NOT an Agentic Use Case

### 1. **Simple Information Retrieval**

**Description:** Just looking up and displaying information

**Examples:**
- ❌ "What is the company's vacation policy?"
- ❌ "Show me the org chart"
- ❌ "Look up John's email address"

**Why Not Agentic:** No decision-making, no workflow, no action taken. This is simple Q&A or search.

**Better Alternative:** Use Gemini Enterprise native search capabilities or knowledge base.

---

### 2. **Static Content Generation**

**Description:** Generating content with no integration or workflow

**Examples:**
- ❌ "Write a blog post about AI"
- ❌ "Summarize this document"
- ❌ "Draft an email"

**Why Not Agentic:** No external systems, no multi-step workflow, no business logic. This is generative AI, not agentic AI.

**Better Alternative:** Use Gemini Enterprise native writing assistance.

---

### 3. **Pure Data Transformation**

**Description:** Converting data from one format to another with no logic

**Examples:**
- ❌ "Convert this CSV to JSON"
- ❌ "Translate this document to Spanish"
- ❌ "Resize these images"

**Why Not Agentic:** No decision-making, no contextual understanding. This is data processing.

**Better Alternative:** Use standard data transformation tools or scripts.

---

### 4. **Read-Only Analytics**

**Description:** Generating reports or visualizations with no actions

**Examples:**
- ❌ "Create a chart of sales by region"
- ❌ "Show me a dashboard of metrics"
- ❌ "Calculate average response time"

**Why Not Agentic:** No workflow, no actions taken, no external integrations needed. This is BI/analytics.

**Better Alternative:** Use existing BI tools (Looker, Tableau, etc.) or Gemini's data analysis features.

**Exception:** If the analytics trigger actions (e.g., "Alert me when sales drop below threshold and create action plan"), then it becomes agentic.

---

### 5. **Fully Manual Processes**

**Description:** Tasks that require complete human judgment and cannot be automated

**Examples:**
- ❌ "Decide who to promote"
- ❌ "Determine company strategy"
- ❌ "Resolve interpersonal conflict"

**Why Not Agentic:** Requires human judgment, empathy, strategic thinking that AI cannot replicate. These are human-only decisions.

**Better Alternative:** Use AI to support decision (gather data, provide analysis) but not to make the decision.

---

### 6. **One-Time Tasks**

**Description:** Tasks performed rarely with no repeatable pattern

**Examples:**
- ❌ "Plan the office move" (happens once every 5 years)
- ❌ "Design new company logo"
- ❌ "Organize the annual retreat"

**Why Not Agentic:** Low ROI due to infrequent use. Agent development cost exceeds value.

**Better Alternative:** Use Gemini Enterprise for ad-hoc assistance but don't build custom agent.

**Exception:** If the task is high-value (e.g., M&A due diligence) and complex enough, it might warrant a custom agent.

---

### 7. **Real-Time Streaming**

**Description:** Tasks requiring sub-second response times or streaming data

**Examples:**
- ❌ "Monitor network traffic and block threats in real-time"
- ❌ "Execute high-frequency trading"
- ❌ "Process video streams for anomaly detection"

**Why Not Agentic (yet):** Current LLM-based agents have latency (1-3 seconds). Not suitable for real-time scenarios.

**Better Alternative:** Use traditional rule-based systems, stream processing, or specialized ML models.

---

### 8. **Highly Creative Tasks**

**Description:** Tasks requiring original creative vision

**Examples:**
- ❌ "Design a revolutionary product"
- ❌ "Write an award-winning novel"
- ❌ "Compose a symphony"

**Why Not Agentic:** While AI can assist, true creative vision requires human input and judgment.

**Better Alternative:** Use AI as a co-pilot for creative work, not as the primary creator.

---

## Where Does Traditional Automation Fit

Understanding the relationship between traditional automation and agentic AI is critical for choosing the right solution.

### The Automation Spectrum

```
Manual → RPA → Workflow → Rules Engine → Agentic AI → Autonomous AI
Process    Automation  Automation  (BPM)         (LLM-based)    (AGI)
│          │           │           │              │              │
│          │           │           │              │              │
Human      Mimics      Structured  Conditional    Contextual     Fully
does       human       process     logic +        understanding  autonomous
everything clicks      flow        data           + adaptation
│          │           │           │              │              │
└──────────┴───────────┴───────────┴──────────────┴──────────────┘
        Traditional Automation              AI-Powered Automation
```

---

### Traditional Automation

**Types:**

#### 1. **Robotic Process Automation (RPA)**
**What it is:** Software robots that mimic human interactions with applications
**Example:** Bot clicks through screens to copy data from one system to another

**Characteristics:**
- ✅ Deterministic (same input → same output)
- ✅ Fast and reliable for repetitive tasks
- ✅ No AI/ML required
- ❌ Brittle (breaks when UI changes)
- ❌ No understanding or adaptation
- ❌ Cannot handle exceptions or ambiguity

**Best For:**
- High-volume, repetitive tasks
- Structured data entry
- No API available (screen scraping)
- Short-term tactical solutions

**Example Use Case:** Copying 1000 customer records from legacy system to CRM by navigating UI

---

#### 2. **Workflow Automation / BPM**
**What it is:** Orchestrates tasks across systems based on defined workflows
**Example:** When invoice received → route to approver → send to AP → update accounting system

**Characteristics:**
- ✅ Orchestrates multi-step processes
- ✅ Integrates systems via APIs
- ✅ Handles approvals and notifications
- ❌ Requires predefined workflow paths
- ❌ Cannot handle complex decisions
- ❌ No contextual understanding

**Best For:**
- Structured business processes
- Approval workflows
- System orchestration
- Notification and escalation

**Example Use Case:** Invoice approval workflow with fixed routing rules based on amount

---

#### 3. **Rules Engine / Business Logic**
**What it is:** Executes complex if-then-else logic based on rules
**Example:** If amount > $10K AND vendor not preferred → flag for review

**Characteristics:**
- ✅ Handles complex conditional logic
- ✅ Fast and deterministic
- ✅ Transparent decision-making
- ❌ Requires all rules to be coded upfront
- ❌ Cannot handle ambiguity
- ❌ Maintenance burden (rule sprawl)

**Best For:**
- Complex but well-defined business rules
- Compliance and risk scoring
- Pricing engines
- Eligibility determination

**Example Use Case:** Credit approval based on 50+ rules (credit score, income, debt ratio, etc.)

---

### Agentic AI (LLM-Based)

**What it is:** AI agents that understand context, make decisions, and adapt behavior

**Characteristics:**
- ✅ Understands natural language and context
- ✅ Handles ambiguity and exceptions
- ✅ Learns and adapts over time
- ✅ Flexible - can handle variations
- ✅ Integrates via APIs like traditional automation
- ⚠️ Non-deterministic (may vary slightly)
- ⚠️ Requires oversight for high-stakes decisions
- ⚠️ More complex to build and monitor

**Best For:**
- Tasks requiring contextual understanding
- Unstructured or semi-structured data
- Natural language processing
- Complex decision-making with business judgment
- Situations with many exceptions and variations

**Example Use Case:** Analyzing invoice description to determine expense category, considering company policies and past patterns

---

### When to Use What: Decision Framework

Use this framework to choose between traditional automation and agentic AI:

#### Choose Traditional Automation (RPA/Workflow) When:

**✅ Process Characteristics:**
- Highly structured and repetitive
- Identical every time (no variation)
- Clear, binary decisions (yes/no)
- No contextual understanding needed
- No API available (RPA can screen scrape)

**✅ Business Requirements:**
- 100% deterministic behavior required
- No tolerance for variation
- Simple compliance/audit trail
- Short-term tactical need

**✅ Examples:**
- Copying data between systems (RPA)
- Routing based on fixed rules (Workflow)
- Generating reports on schedule (Workflow)
- Data validation against checklist (Rules Engine)

---

#### Choose Agentic AI When:

**✅ Process Characteristics:**
- Requires understanding context or intent
- Involves unstructured data (emails, documents, conversations)
- Needs to handle exceptions intelligently
- Requires judgment or interpretation
- Multiple variations of the same process
- Natural language input/output

**✅ Business Requirements:**
- Flexibility and adaptation valued
- Can tolerate some variation in approach
- Want system to learn and improve
- Long-term strategic investment

**✅ Examples:**
- Classifying expenses based on description and context
- Answering employee questions about policies
- Analyzing contracts for risks
- Triaging support tickets
- Generating personalized communications

---

#### Use Both (Hybrid Approach) When:

Many powerful solutions combine traditional automation with agentic AI:

**Pattern 1: AI for Understanding, Automation for Execution**
- **AI:** Interprets invoice, extracts data, determines routing
- **Automation:** Executes the routing workflow
- **Example:** Agent reads invoice and determines it needs CFO approval → Workflow system routes to CFO and tracks approval

**Pattern 2: Automation Handles Routine, AI Handles Exceptions**
- **Automation:** Processes 80% of routine cases automatically
- **AI:** Handles the 20% exceptions that need judgment
- **Example:** Workflow automatically approves invoices <$1K with PO match → Agent reviews those without PO or over threshold

**Pattern 3: AI Augments Automation**
- **Automation:** Orchestrates workflow
- **AI:** Provides intelligence at decision points
- **Example:** Onboarding workflow → AI suggests which training based on role → Workflow schedules and tracks

**Pattern 4: Automation Feeds AI**
- **Automation:** Gathers and structures data
- **AI:** Analyzes and makes recommendations
- **Example:** RPA pulls data from multiple systems → Agent analyzes for anomalies and generates insights

---

### Comparison Table

| Aspect | Traditional Automation | Agentic AI |
|--------|----------------------|------------|
| **Decision Making** | Binary rules (if-then) | Contextual judgment |
| **Data Handling** | Structured only | Structured + Unstructured |
| **Flexibility** | Rigid, breaks with changes | Adapts to variations |
| **Natural Language** | None | Native capability |
| **Learning** | None | Learns from feedback |
| **Determinism** | 100% deterministic | ~95% consistent |
| **Exception Handling** | Errors out | Attempts resolution |
| **Setup Time** | Days to weeks | Weeks to months |
| **Maintenance** | High (brittle) | Lower (adapts) |
| **Best For** | High-volume repetitive | Contextual judgment |
| **Cost** | Lower upfront | Higher upfront |
| **ROI Timeline** | Immediate | 3-6 months |

---

### Migration Path

Many organizations follow this evolution:

```
Stage 1: Manual Process
    ↓
Stage 2: Traditional Automation (RPA/Workflow)
    ↓ (Add intelligence)
Stage 3: Hybrid (Automation + AI)
    ↓ (Full agentic capabilities)
Stage 4: Agentic AI
    ↓ (Continuous improvement)
Stage 5: Autonomous AI
```

**Don't Skip Steps:** If you haven't automated yet, consider if traditional automation is sufficient before jumping to agentic AI.

---

### Real-World Examples

#### Example 1: Invoice Processing

**Traditional Automation Approach:**
```
RPA:
1. Screen scrapes invoice data from email
2. Enters data into SAP fields one by one
3. Clicks "Submit"

Limitations:
- Breaks if email format changes
- Cannot handle handwritten invoices
- Cannot interpret unclear fields
- No validation against business rules
```

**Agentic AI Approach:**
```
AI Agent:
1. Reads invoice (any format - PDF, image, email)
2. Understands context (extracts vendor, amount, items)
3. Validates against PO and business rules
4. Determines appropriate approver based on policy
5. Routes for approval with explanation
6. Handles exceptions (missing PO, over budget)

Benefits:
- Handles format variations
- Interprets ambiguous data
- Makes contextual decisions
- Explains reasoning
```

**Best Approach: Hybrid**
```
AI Agent: Reads invoice, extracts data, validates, makes routing decision
Workflow System: Executes approval routing, sends notifications, tracks status
SAP API: Creates invoice record automatically
```

---

#### Example 2: Employee Onboarding

**Traditional Automation:**
```
Workflow:
1. HR submits form with new hire info
2. Workflow creates checklist
3. Sends templated emails to IT, Facilities, Manager
4. Tracks completion

Limitations:
- Generic process for everyone
- Cannot answer questions
- Fixed checklist regardless of role
- Manual intervention for exceptions
```

**Agentic AI:**
```
AI Agent:
1. Understands role and creates tailored onboarding plan
2. Answers new hire questions ("When do I get laptop?")
3. Adapts checklist based on location, department, level
4. Proactively follows up on delays
5. Suggests improvements based on patterns

Benefits:
- Personalized experience
- Interactive guidance
- Adaptive to variations
- Continuous improvement
```

**Best Approach: Hybrid**
```
AI Agent: Creates personalized plan, answers questions, adapts to context
Workflow: Executes structured tasks (account creation, equipment ordering)
APIs: Integrates with UKG (HR), Okta (IT), ServiceNow (tickets)
```

---

#### Example 3: When NOT to Use Either

**Scenario:** Strategic decision-making (e.g., "Should we acquire Company X?")

**Why Neither:**
- Requires human judgment, creativity, strategic thinking
- High stakes with ethical implications
- Context extends beyond what can be automated

**Right Approach:**
- AI can **assist**: Gather data, analyze financials, identify risks
- Human **decides**: Weighs factors, considers intangibles, makes final call

---

### Key Takeaways

1. **Not Either/Or:** Traditional automation and agentic AI are complementary, not competing solutions

2. **Start with the Problem:** Don't choose the technology first. Understand the problem, then select the best tool

3. **Hybrid is Powerful:** Most impactful solutions combine both - AI for intelligence, automation for execution

4. **Evolution, Not Revolution:** You can evolve existing automation by adding AI capabilities incrementally

5. **Right Tool for the Job:**
   - **Traditional Automation:** Structured, repetitive, deterministic
   - **Agentic AI:** Unstructured, contextual, adaptive
   - **Hybrid:** Complex processes requiring both

6. **Cost vs. Value:** Traditional automation is cheaper and faster to deploy for simple cases. Agentic AI requires more investment but handles complexity traditional automation cannot.

---

### Assessment Questions

Ask these questions to determine the right approach:

**If YES to most, use Traditional Automation:**
- [ ] Is the process identical every time?
- [ ] Is all data structured?
- [ ] Are all decision rules known and fixed?
- [ ] Is 100% determinism required?
- [ ] Is this a short-term tactical need?

**If YES to most, use Agentic AI:**
- [ ] Does it involve natural language or unstructured data?
- [ ] Does it require contextual understanding?
- [ ] Are there many exceptions and variations?
- [ ] Is business judgment needed?
- [ ] Should the system learn and improve?
- [ ] Is this a long-term strategic capability?

**If YES to both sets, use Hybrid Approach:**
- Leverage strengths of each technology
- AI for understanding and decisions
- Automation for reliable execution

---

## Manual vs Automation vs Agentic vs Autonomous

Understanding the four levels of task execution helps you choose the right approach and investment level for each use case.

### The Four Levels Defined

#### Level 1: Manual
**Human does everything**
- All decisions made by humans
- All actions performed by humans
- No system assistance beyond basic tools
- Maximum flexibility, maximum cost

#### Level 2: Traditional Automation (RPA/Workflow/Rules)
**System executes predefined steps**
- Fixed rules and workflows
- Deterministic behavior
- Humans set up rules, system executes
- Requires all scenarios to be coded

#### Level 3: Agentic AI (Semi-Autonomous)
**AI assists with understanding and decision-making, human oversees**
- AI interprets context and makes recommendations
- AI can execute with human approval/oversight
- Handles ambiguity and exceptions
- Learns and adapts over time

#### Level 4: Autonomous AI (Fully Autonomous)
**AI operates independently**
- AI makes and executes decisions independently
- Humans monitor outcomes, not individual decisions
- Self-correcting and self-improving
- Minimal human intervention

---

### Comprehensive Comparison Table

| Aspect | Manual | Traditional Automation | Agentic AI | Autonomous AI |
|--------|--------|----------------------|------------|---------------|
| **Human Involvement** | 100% hands-on | Set up rules, monitor | Oversight & exceptions | Strategic monitoring |
| **Decision Making** | Every decision by human | Predefined rules only | AI + human approval | AI independent |
| **Flexibility** | Infinite | Zero (breaks if changed) | High (adapts to context) | Very high (self-adapts) |
| **Handle Exceptions** | Human figures it out | Errors out, needs fixing | AI attempts resolution | AI resolves autonomously |
| **Ambiguity Handling** | Human interprets | Cannot handle | AI interprets context | AI interprets + learns |
| **Data Types** | Any | Structured only | Structured + Unstructured | Any |
| **Learning** | Human learns | None | Learns from feedback | Self-learning |
| **Consistency** | Varies by person | 100% consistent | 95%+ consistent | 95%+ consistent |
| **Speed** | Slow | Very fast | Fast | Very fast |
| **Cost Structure** | Per-hour labor | One-time setup + maintenance | Setup + usage | Setup + monitoring |
| **Scalability** | Hire more people | Scales easily | Scales easily | Scales easily |
| **Error Rate** | 1-5% (human error) | 0.1% (if rules correct) | 0.5-2% | 0.5-2% |
| **Setup Time** | None (hire and train) | Days to weeks | Weeks to months | Months to years |
| **Maintenance** | Training | High (brittle) | Medium (retraining) | Low (self-maintains) |
| **Transparency** | Full (ask person) | Full (view rules) | Medium (explainable AI) | Low (black box) |
| **Risk Level** | Low (human judgment) | Low (predictable) | Medium (oversight needed) | High (if no guardrails) |
| **Best Use Case** | Strategic, creative, one-off | Repetitive, structured | Contextual, judgment | Mission-critical, 24/7 |
| **Maturity** | ✅ Proven | ✅ Proven | 🟡 Emerging | 🔴 Future |
| **Current State** | Available now | Available now | Available now | Limited availability |

---

### Level Progression by Use Case

Here are common use cases showing how they evolve across the four levels:

---

### Use Case 1: Invoice Processing

#### **Level 1: Manual**
**Process:**
1. AP specialist receives invoice email
2. Opens invoice PDF
3. Reads and extracts: vendor, amount, items, date
4. Looks up purchase order in SAP
5. Compares invoice to PO line by line
6. Identifies discrepancies
7. Determines if within tolerance
8. Decides approval level needed
9. Emails appropriate approver
10. Follows up if no response
11. Enters invoice data into SAP
12. Files invoice

**Characteristics:**
- ⏱️ Time: 15-30 minutes per invoice
- 👥 Staff: 3 FTE for 100 invoices/day
- 🎯 Accuracy: 95% (5% error rate)
- 💰 Cost: $150K/year in labor
- ✅ Pros: Flexible, handles any scenario
- ❌ Cons: Slow, expensive, error-prone

---

#### **Level 2: Traditional Automation**
**Process:**
```
RPA Bot:
1. Monitors email inbox
2. Extracts structured invoice data (fixed template only)
3. Logs into SAP, searches PO number
4. Compares amounts (exact match only)
5. If match: Auto-approves and creates invoice record
6. If no match: Sends error email to human
7. Generates daily report

Workflow System:
- Routes invoices >$10K to manager
- Sends reminder if no approval in 48 hours
```

**Characteristics:**
- ⏱️ Time: 30 seconds per invoice (if perfect match)
- 👥 Staff: 0.5 FTE for exceptions (20% of invoices)
- 🎯 Accuracy: 99.9% (if template matches)
- 💰 Cost: $50K setup + $20K/year maintenance + $60K exception handling
- ✅ Pros: Fast, cheap for standard cases
- ❌ Cons: Breaks with format changes, cannot handle exceptions (80% → 60% automation rate due to exceptions)

---

#### **Level 3: Agentic AI**
**Process:**
```
AI Agent:
1. Receives invoice (any format - PDF, image, email)
2. Extracts data using OCR + LLM understanding
3. Understands context (vendor name variations, line items)
4. Retrieves PO from SAP via API
5. Intelligent comparison:
   - Handles unit variations (dozen vs 12)
   - Recognizes legitimate variances (freight, tax)
   - Flags suspicious discrepancies
6. Applies business rules with context:
   - "Trusted vendor + <5% variance" → auto-approve
   - "New vendor OR >10% variance" → route to senior approver
7. Generates explanation: "Approved: matches PO #12345, 3% variance within policy"
8. Creates SAP record via API
9. Sends summary to approver
10. Learns: If human overrides, adjusts future decisions

Workflow System:
- Executes approved routing decisions
- Tracks and escalates delays
```

**Characteristics:**
- ⏱️ Time: 2-3 minutes per invoice (including AI processing)
- 👥 Staff: 0.2 FTE for oversight (5% exceptions + monitoring)
- 🎯 Accuracy: 97% (AI + human review)
- 💰 Cost: $150K setup + $40K/year (AI platform + oversight)
- ✅ Pros: Handles variations, learns, explains decisions, 95% automation rate
- ❌ Cons: Requires human approval for high-stakes decisions, some errors

---

#### **Level 4: Autonomous AI**
**Process:**
```
Autonomous System:
1-8. [Same as Agentic, but fully autonomous]
9. Makes final approval decision independently (no human approval)
10. Processes payment automatically
11. Detects patterns: "This vendor always short-ships by 2%, adjust tolerance"
12. Identifies anomalies: "Unusual spike in invoices from this vendor, flag for audit"
13. Self-optimizes: Adjusts decision thresholds based on outcomes
14. Reports to human: Weekly summary of decisions and patterns

Human Role:
- Reviews weekly reports
- Investigates flagged anomalies
- Adjusts strategic parameters (e.g., risk tolerance)
- Does not approve individual invoices
```

**Characteristics:**
- ⏱️ Time: 30 seconds per invoice (fully automated)
- 👥 Staff: 0.1 FTE for strategic oversight (weekly reviews)
- 🎯 Accuracy: 98% (continuous learning)
- 💰 Cost: $300K setup + $60K/year (advanced AI + monitoring)
- ✅ Pros: Fully autonomous, self-improving, 99% automation rate
- ❌ Cons: High setup cost, risk if wrong, requires trust, regulatory concerns

**Current Reality:** Not yet widely deployed due to compliance/audit requirements

---

### Use Case 2: Customer Support Ticket Triage

#### **Level 1: Manual**
**Process:**
1. Support agent reads ticket
2. Understands issue from description
3. Checks customer account and history
4. Determines priority (urgent/normal/low)
5. Assigns to appropriate team (billing/tech/account)
6. Adds tags and notes
7. Sends acknowledgment to customer

**Characteristics:**
- ⏱️ Time: 3-5 minutes per ticket
- 👥 Staff: 2 FTE for 200 tickets/day
- 🎯 Accuracy: 90% (misrouting happens)
- 💰 Cost: $120K/year
- ✅ Pros: Understands nuance, empathy
- ❌ Cons: Slow, inconsistent, burnout

---

#### **Level 2: Traditional Automation**
**Process:**
```
Rules Engine:
IF subject contains "password" → assign to IT
IF subject contains "bill" → assign to Billing
IF customer tier = "Enterprise" → priority = High
ELSE → priority = Normal

Workflow:
- Creates ticket in system
- Applies rules
- Sends canned acknowledgment email
```

**Characteristics:**
- ⏱️ Time: 5 seconds per ticket
- 👥 Staff: 1 FTE for misrouted tickets (40%)
- 🎯 Accuracy: 60% (misses context)
- 💰 Cost: $30K setup + $50K/year corrections
- ✅ Pros: Instant response
- ❌ Cons: Crude routing, many misroutes, no understanding

---

#### **Level 3: Agentic AI**
**Process:**
```
AI Agent:
1. Reads ticket (understands natural language)
2. Analyzes sentiment (urgent, frustrated, confused)
3. Understands intent: "customer can't login AND wants refund"
   → two issues, needs both IT and Billing
4. Checks customer context:
   - Recent tickets (pattern of issues?)
   - Account value ($500K enterprise customer)
   - Contract terms (SLA requires 2-hour response)
5. Intelligent triage:
   - Priority: High (enterprise customer + SLA)
   - Assign: IT (primary) + Billing (secondary)
   - Suggested response: Draft empathetic reply acknowledging both issues
6. Presents recommendation to human agent
7. Human agent reviews, adjusts if needed, approves
8. System executes: assigns, sends response
```

**Characteristics:**
- ⏱️ Time: 30 seconds per ticket (AI) + 30 seconds (human review)
- 👥 Staff: 0.5 FTE for review + edge cases
- 🎯 Accuracy: 95% (understands context)
- 💰 Cost: $80K setup + $30K/year
- ✅ Pros: Understands context, learns patterns, suggests responses, 85% automation with review
- ❌ Cons: Human still reviews each ticket

---

#### **Level 4: Autonomous AI**
**Process:**
```
Autonomous Agent:
1-5. [Same as Agentic]
6. Executes decision autonomously (no human approval)
7. Sends personalized response directly to customer
8. Assigns and routes to appropriate team
9. Monitors for customer reply or escalation
10. Self-learns: If ticket bounces between teams, adjusts future routing
11. Proactive: Identifies patterns ("10 tickets about login issues") → alerts engineering

Human Role:
- Monitors dashboard of decisions
- Handles escalations (customer requests human)
- Reviews AI performance weekly
```

**Characteristics:**
- ⏱️ Time: 15 seconds per ticket (fully automated)
- 👥 Staff: 0.2 FTE for escalations + monitoring
- 🎯 Accuracy: 96% (continuous learning)
- 💰 Cost: $150K setup + $40K/year
- ✅ Pros: Instant response, learns from mistakes, proactive, 98% automation
- ❌ Cons: Customers may prefer human, risk of poor responses going out

**Current Reality:** Some companies (e.g., Intercom, Zendesk AI) approaching this level

---

### Use Case 3: Expense Report Approval

#### **Level 1: Manual**
**Process:**
1. Employee submits expense report
2. Manager receives email notification
3. Manager opens expense system
4. Reviews each expense line:
   - Is this business-related?
   - Is the amount reasonable?
   - Is there a receipt?
   - Does it comply with policy?
5. Questions employee on unclear items
6. Approves or rejects
7. Sends to finance for processing

**Characteristics:**
- ⏱️ Time: 10 minutes per report × 50 reports/month
- 👥 Staff: 10 hours/month per manager × 30 managers = 300 hours
- 🎯 Accuracy: 85% (policy violations slip through)
- 💰 Cost: $15K/month in manager time
- ✅ Pros: Manager uses judgment, knows context
- ❌ Cons: Inconsistent, slow, bottleneck

---

#### **Level 2: Traditional Automation**
**Process:**
```
Workflow + Rules:
1. System auto-approves if ALL true:
   - Total <$500
   - All receipts present
   - No policy violations flagged
   - Employee has no history of violations

2. Routes to manager if:
   - Total >$500
   - Missing receipts
   - Policy violation detected

Policy Rules:
- Meal >$50 → flag
- Hotel >$200 → flag
- Alcohol present → flag
- Mileage rate incorrect → flag
```

**Characteristics:**
- ⏱️ Time: Instant for auto-approved (60%), 5 min per manual review (40%)
- 👥 Staff: 5 hours/month per manager
- 🎯 Accuracy: 95% (catches rule violations)
- 💰 Cost: $20K setup + $8K/month (reduced manager time)
- ✅ Pros: Fast for simple cases, consistent rules
- ❌ Cons: Inflexible (lunch with client = $75 → flagged), no context

---

#### **Level 3: Agentic AI**
**Process:**
```
AI Agent:
1. Receives expense report
2. Analyzes each line item with context:
   - "Dinner $85, San Francisco, with 'Client Meeting' note"
   - Agent understands: SF is expensive, client dinners have higher threshold
   - Checks: Employee calendar shows meeting that evening
   - Decision: Reasonable for client dinner in SF

3. Identifies truly suspicious items:
   - "Movie tickets $50" with no business context
   - Agent asks clarification: "Can you explain business purpose?"

4. Applies policy with intelligence:
   - Employee has 5 years, no violations → trusted
   - New employee, first report → extra scrutiny

5. Makes recommendation with reasoning:
   - "Approve: 8/9 items compliant, $85 dinner justified by client meeting"
   - "Question: Movie tickets need business context"

6. Manager reviews recommendation:
   - Most cases: One-click approval
   - Edge cases: Manager makes call
```

**Characteristics:**
- ⏱️ Time: 30 seconds AI + 1 minute manager review
- 👥 Staff: 2 hours/month per manager (90% automation)
- 🎯 Accuracy: 98% (catches violations + understands context)
- 💰 Cost: $60K setup + $20K/year + $3K/month manager time
- ✅ Pros: Understands context, asks clarifying questions, learns what managers approve
- ❌ Cons: Manager still reviews each report (quickly)

---

#### **Level 4: Autonomous AI**
**Process:**
```
Autonomous Agent:
1-4. [Same as Agentic, but makes final decision]
5. Autonomously approves or requests clarification
6. If suspicious: Directly asks employee for explanation
7. If employee provides valid reason: Approves
8. If no response or invalid: Escalates to manager
9. Only ~5% of reports reach manager (true exceptions)
10. Learns: Over time, understands company norms
    - "Tech team frequently has dinners during releases" → normal
    - "This employee always submits just under approval threshold" → pattern
11. Reports to manager: Monthly summary of approvals and patterns

Manager Role:
- Reviews monthly summary
- Handles escalations (unusual items)
- Adjusts policy parameters
- Does NOT approve routine reports
```

**Characteristics:**
- ⏱️ Time: 20 seconds per report (fully automated)
- 👥 Staff: 30 minutes/month per manager (5% escalations + review)
- 🎯 Accuracy: 98% (learns from patterns)
- 💰 Cost: $120K setup + $30K/year + $500/month manager time
- ✅ Pros: Eliminates bottleneck, immediate processing, 95% fully autonomous
- ❌ Cons: Managers uncomfortable delegating trust decisions, fraud risk

**Current Reality:** Limited adoption due to trust and compliance concerns

---

### Use Case 4: Software Code Review

#### **Level 1: Manual**
**Process:**
1. Developer opens pull request
2. Senior engineer reviews code line by line
3. Checks for:
   - Bugs and logic errors
   - Security vulnerabilities
   - Performance issues
   - Code style compliance
   - Test coverage
4. Leaves comments and requests changes
5. Developer addresses feedback
6. Repeat until approved

**Characteristics:**
- ⏱️ Time: 30-60 minutes per review
- 👥 Staff: 20% of senior engineer time
- 🎯 Accuracy: 95% (catch most issues)
- 💰 Cost: $40K/year (in senior engineer time)
- ✅ Pros: Catches subtle issues, mentoring opportunity
- ❌ Cons: Bottleneck, slow, senior engineers expensive

---

#### **Level 2: Traditional Automation**
**Process:**
```
Automated Tools:
- Linter: Checks code style (formatting, naming)
- Static analyzer: Finds bugs (null pointers, type errors)
- Security scanner: Detects vulnerabilities (SQL injection)
- Coverage tool: Measures test coverage (must be >80%)

Workflow:
- PR triggers automated checks
- If all pass: Ready for human review
- If any fail: Blocks PR, developer must fix
```

**Characteristics:**
- ⏱️ Time: 2 minutes for automated checks
- 👥 Staff: Human still reviews (20 min per PR)
- 🎯 Accuracy: Catches 70% of mechanical issues
- 💰 Cost: $5K/year in tools + $25K human review
- ✅ Pros: Catches mechanical issues instantly
- ❌ Cons: Can't understand business logic, many false positives

---

#### **Level 3: Agentic AI**
**Process:**
```
AI Agent (GitHub Copilot, Amazon CodeWhisperer, etc.):
1. Analyzes code changes with context:
   - Understands purpose from PR description
   - Reviews logic flow
   - Identifies potential bugs: "This loop could cause infinite recursion if X"
   - Checks security: "User input not sanitized before database query"
   - Evaluates performance: "This N+1 query will be slow with large datasets"

2. Understands codebase patterns:
   - "Other API endpoints use rate limiting, this one doesn't - intentional?"
   - "Similar functions in codebase use error handling, this doesn't"

3. Generates detailed feedback:
   - Highlights issues with severity (critical/medium/minor)
   - Suggests fixes with code examples
   - Explains reasoning

4. Senior engineer reviews AI findings:
   - Confirms critical issues
   - Evaluates suggestions
   - Makes final approval decision
```

**Characteristics:**
- ⏱️ Time: 3 minutes AI + 10 minutes human review
- 👥 Staff: 10% of senior engineer time (AI finds issues, human validates)
- 🎯 Accuracy: AI finds 90% of issues, human catches remaining 10%
- 💰 Cost: $15K/year AI tools + $15K human review
- ✅ Pros: Thorough, fast, catches subtle issues, human validates critical decisions
- ❌ Cons: False positives, human still needed for business logic

---

#### **Level 4: Autonomous AI**
**Process:**
```
Autonomous System:
1-3. [Same as Agentic]
4. AI makes approval decision autonomously for most PRs:
   - Low risk changes (docs, tests, refactoring): Auto-approve
   - Medium risk (features with good tests): Auto-approve
   - High risk (security, data models, API contracts): Flag for human

5. AI can request changes and auto-merge after fixes:
   - "Fixed SQL injection vulnerability"
   - "Added missing error handling"
   - Developer pushes fixes → AI validates → Auto-merges

6. Only escalates to human:
   - Complex architectural decisions
   - Failed tests
   - Security vulnerabilities unfixed
   - Major refactoring

7. Continuous learning:
   - Learns from past bugs that reached production
   - Adjusts risk assessment based on outcomes
   - Identifies patterns: "This developer's PRs rarely have issues" → lower scrutiny

Human Role:
- Reviews high-risk changes (~20%)
- Investigates production bugs
- Monitors AI decisions weekly
- Adjusts risk thresholds
```

**Characteristics:**
- ⏱️ Time: 1 minute per PR (AI), human reviews 20%
- 👥 Staff: 5% of senior engineer time (high-risk only)
- 🎯 Accuracy: 98% for routine PRs, human validates critical ones
- 💰 Cost: $30K/year AI + $8K human oversight
- ✅ Pros: No bottleneck, fast merges, senior engineers focus on complex issues, 80% fully autonomous
- ❌ Cons: Risk of bugs reaching production, requires high confidence in AI

**Current Reality:** GitHub Copilot Workspace and similar tools moving toward this

---

### Decision Matrix: Which Level to Choose?

Use this matrix to determine the appropriate level for your use case:

| Criteria | Manual | Automation | Agentic | Autonomous |
|----------|--------|------------|---------|------------|
| **Volume** | <10/day | >100/day | >50/day | >200/day |
| **Variability** | Every case unique | Every case identical | Variations with patterns | Variations with patterns |
| **Stakes** | Any | Low-medium | Medium-high | Medium (with guardrails) |
| **Complexity** | Any | Simple, structured | Complex, requires judgment | Complex, well-defined |
| **Data Type** | Any | Structured | Structured + Unstructured | Any |
| **Need for Judgment** | High | None | Medium | Low |
| **Tolerance for Error** | Low | Very low | Medium | Medium |
| **Speed Required** | Flexible | Immediate | Fast | Immediate |
| **Regulatory Constraints** | None | None | Some | Significant |
| **Budget Available** | Labor cost | $10-50K | $50-200K | $200K+ |
| **Timeline** | Immediate | 1-4 weeks | 2-4 months | 6-12 months |
| **Human Oversight** | 100% hands-on | Set-and-forget + exceptions | Approval on key decisions | Strategic monitoring |

---

### Migration Path Recommendations

**Start Here:**
- **If nothing exists:** Start with Manual, evaluate volume/cost
- **If high-volume, low-complexity:** Jump to Traditional Automation
- **If high-volume, high-complexity:** Start with Agentic (don't skip to Automation)

**Evolution Path:**
```
Manual → Evaluate Need
    ↓
    ├─→ Low Complexity → Traditional Automation → Agentic (add intelligence)
    │
    └─→ High Complexity → Agentic AI → Autonomous (after proven)
```

**When to Skip Levels:**
- Skip Traditional Automation → Agentic: If task requires contextual understanding from day one
- Don't Skip Agentic → Autonomous: Build trust and validate with human oversight first

---

### Key Insights Summary

**1. Manual is Not Always Bad:**
- Best for: Strategic decisions, creative work, relationship-building, rare events
- Don't automate just to automate

**2. Traditional Automation is Still Valuable:**
- Best for: High-volume, zero-variability tasks
- Complement to Agentic AI, not replacement

**3. Agentic AI is the Sweet Spot (for now):**
- Best for: Most business processes requiring judgment
- Human-in-the-loop provides safety + trust
- 2025-2027 will see rapid adoption here

**4. Autonomous AI is Future (mostly):**
- Best for: Mission-critical 24/7 operations with proven safety
- Requires regulatory clarity and organizational trust
- Most organizations not ready yet

**5. Hybrid Approaches Win:**
- Automation for routine, Agentic for exceptions
- Agentic for understanding, Automation for execution
- Start Agentic, move to Autonomous incrementally

---

### Final Recommendation for AI COE

**For 2025-2026:**

✅ **Focus on Agentic AI** (Level 3)
- This is where most business value is today
- Human oversight provides safety and trust
- Proven technology (Gemini, GPT-4, Claude)
- Regulatory-friendly (human in the loop)

⚠️ **Use Traditional Automation** where appropriate
- Don't force AI where simple automation works
- Complement Agentic with workflow automation

🔴 **Avoid Autonomous AI** for now
- Except for low-stakes use cases
- Build toward it incrementally
- Wait for regulatory clarity

**Evolution Timeline:**
- **2025:** Deploy Agentic AI agents with human oversight
- **2026:** Expand to more use cases, reduce oversight where proven
- **2027+:** Gradually move proven agents to autonomous operation

---

## Characteristics of Strong Agentic Use Cases

### ✅ The "IMPACT" Framework

Use this framework to identify strong agentic use cases:

#### **I - Integration Opportunity**
- Connects 2+ enterprise systems
- Breaks down data silos
- Orchestrates across systems
- Example: Links HR system + payroll + benefits platform

#### **M - Manual & Repetitive**
- Currently done manually
- Performed frequently (daily/weekly)
- Follows predictable patterns
- Consumes significant time
- Example: Processing 50 invoices per day

#### **P - Predictable Logic**
- Clear decision criteria
- Documented business rules
- Can be expressed as if-then logic
- Exceptions are identifiable
- Example: Approval routing based on amount thresholds

#### **A - Actionable Output**
- Results in concrete action
- Updates systems or creates artifacts
- Triggers workflows
- Not just information display
- Example: Creates purchase order, not just shows data

#### **C - Contextual Complexity**
- Requires understanding context
- Involves business judgment
- Needs domain knowledge
- Too complex for simple automation
- Example: Determining appropriate expense category based on description

#### **T - Tangible Value**
- Clear time savings (>2 hours/week)
- Measurable cost reduction
- Quality improvement
- Risk reduction
- Example: Saves 10 hours/week across team

---

### Strong Use Case Checklist

A strong agentic use case should have:

**Required (Must have 4/5):**
- [ ] Involves 2+ systems or data sources
- [ ] Requires decision-making or business logic
- [ ] Performed at least weekly
- [ ] Takes >30 minutes currently
- [ ] Clear success criteria and metrics

**Highly Desirable (Should have 3/5):**
- [ ] Affects 10+ users
- [ ] High pain point (user frustration)
- [ ] Bottleneck in larger process
- [ ] Compliance or risk implications
- [ ] Strategic priority for organization

**Feasibility (Must have all):**
- [ ] APIs available for required systems
- [ ] Data is accessible and structured
- [ ] Acceptable for AI to make decisions (with oversight)
- [ ] Can define clear success metrics
- [ ] Stakeholder buy-in

---

## Use Case Collection Principles

### 1. Start with Pain, Not Technology

**Do:**
- Ask: "What tasks are most frustrating or time-consuming?"
- Identify bottlenecks in existing workflows
- Listen to user complaints and support tickets
- Review process documentation for inefficiencies

**Don't:**
- Start with "We need an AI agent for X"
- Look for places to apply AI just because you can
- Focus on cool technology without business problem

**Example:**
- ✅ "Our team spends 15 hours/week manually processing expense reports and errors are common"
- ❌ "Let's build an AI agent to process expense reports because AI is cool"

---

### 2. Talk to Doers, Not Just Managers

**Do:**
- Interview individual contributors who do the work daily
- Shadow users to observe actual workflows
- Ask about workarounds and shortcuts
- Document edge cases and exceptions

**Don't:**
- Only talk to managers about what they think users need
- Assume process documentation reflects reality
- Ignore the "boring" details

**Example:**
- ✅ Interview 5-10 AP specialists to understand invoice processing
- ❌ Ask CFO what they think AP specialists need

---

### 3. Look for Cross-System Workflows

**Do:**
- Map workflows that span multiple systems
- Identify manual data transfer between systems
- Find places where users "swivel chair" between apps
- Look for integration gaps

**Don't:**
- Focus on tasks within a single system
- Ignore integration complexity
- Assume all needed APIs exist

**Example:**
- ✅ "Users pull data from Jira, analyze in Excel, update in Confluence, notify in Slack"
- ❌ "Users run a report in Salesforce"

---

### 4. Seek Repeatable Patterns

**Do:**
- Look for tasks done 10+ times per month
- Find tasks with predictable steps
- Identify rule-based decisions
- Focus on high-frequency, low-variability tasks

**Don't:**
- Focus on one-off projects
- Target highly variable creative work
- Pursue tasks with no pattern

**Example:**
- ✅ Processing 100 similar invoices per week
- ❌ Planning the annual company retreat (once per year)

---

### 5. Validate with Data

**Do:**
- Quantify time spent on task
- Count how many users affected
- Measure error rates or quality issues
- Document frequency

**Don't:**
- Rely on anecdotal evidence
- Accept vague time estimates
- Ignore hidden costs (errors, delays)

**Example:**
- ✅ "20 users spend avg 2 hours/week, error rate 15%"
- ❌ "This task takes a long time and has errors"

---

### 6. Start Simple, Scale Complex

**Do:**
- Begin with narrowly scoped use case
- Prove value with MVP
- Add complexity iteratively
- Plan for expansion

**Don't:**
- Try to solve everything at once
- Build enterprise-wide solution from day one
- Add features without validating core value

**Example:**
- ✅ Start with domestic invoices <$10K, expand to international later
- ❌ Build agent to handle all invoice types, all countries, all scenarios on day one

---

## Prioritization Framework

### Step 1: Initial Screening

Use this quick filter to eliminate non-agentic use cases:

**Pass/Fail Questions:**
1. Does it involve 2+ systems OR multi-step workflow? (If no → Not agentic)
2. Does it require decision-making or business logic? (If no → Not agentic)
3. Is it performed at least monthly? (If no → Low ROI)
4. Are APIs available for needed systems? (If no → Not feasible yet)
5. Is there stakeholder support? (If no → Will fail)

**Result:** Only use cases passing all 5 questions proceed to scoring.

---

### Step 2: Scoring Framework

Score each use case on these dimensions (1-5 scale, where 5 is best):

#### **Business Value (40% weight)**

**Time Savings (15%)**
- 1 = <1 hour saved per week
- 2 = 1-5 hours per week
- 3 = 5-10 hours per week
- 4 = 10-20 hours per week
- 5 = >20 hours per week

**Number of Users (10%)**
- 1 = 1-5 users
- 2 = 5-10 users
- 3 = 10-20 users
- 4 = 20-50 users
- 5 = >50 users

**Frequency (10%)**
- 1 = Monthly
- 2 = Weekly
- 3 = Several times per week
- 4 = Daily
- 5 = Multiple times per day

**Strategic Alignment (5%)**
- 1 = Not aligned with strategy
- 2 = Loosely aligned
- 3 = Moderately aligned
- 4 = Well aligned
- 5 = Critical strategic priority

---

#### **Technical Feasibility (30% weight)**

**API Availability (15%)**
- 1 = No APIs, manual only
- 2 = Limited APIs, significant gaps
- 3 = APIs exist but documentation poor
- 4 = Good APIs, well documented
- 5 = Excellent APIs, examples available

**Data Quality (10%)**
- 1 = Data not available or highly unstructured
- 2 = Data exists but inconsistent
- 3 = Data available, needs cleaning
- 4 = Good data quality
- 5 = Excellent, clean, structured data

**Complexity (5%)**
- 1 = Extremely complex, many edge cases
- 2 = Complex with significant exceptions
- 3 = Moderate complexity
- 4 = Straightforward with few exceptions
- 5 = Simple, clear logic

---

#### **User Impact (20% weight)**

**Pain Level (10%)**
- 1 = Minor annoyance
- 2 = Moderate frustration
- 3 = Significant pain point
- 4 = Major bottleneck
- 5 = Critical pain, high impact

**Quality Issue (10%)**
- 1 = No quality issues
- 2 = Occasional minor errors
- 3 = Regular errors, low impact
- 4 = Frequent errors, significant impact
- 5 = Critical quality issues, high risk

---

#### **Risk & Compliance (10% weight)**

**Risk Reduction (5%)**
- 1 = No risk impact
- 2 = Minor risk reduction
- 3 = Moderate risk reduction
- 4 = Significant risk reduction
- 5 = Critical risk mitigation

**Compliance Requirement (5%)**
- 1 = No compliance aspect
- 2 = Indirectly supports compliance
- 3 = Supports compliance requirement
- 4 = Directly addresses compliance
- 5 = Critical for compliance

---

### Step 3: Calculate Priority Score

**Formula:**
```
Priority Score =
  (Business Value Score × 0.40) +
  (Technical Feasibility Score × 0.30) +
  (User Impact Score × 0.20) +
  (Risk & Compliance Score × 0.10)

Max Score = 5.0
```

**Priority Tiers:**
- **Tier 1 (High Priority): 4.0 - 5.0** → Immediate development
- **Tier 2 (Medium Priority): 3.0 - 3.9** → Next wave
- **Tier 3 (Low Priority): 2.0 - 2.9** → Backlog
- **Tier 4 (Deprioritize): <2.0** → Do not pursue

---

### Step 4: Apply Constraints

Even high-scoring use cases may need adjustment based on:

**Resource Constraints:**
- Development capacity (how many agents can we build?)
- Budget limitations
- Timeline pressure

**Dependencies:**
- Prerequisite infrastructure
- API access negotiations
- Security approvals

**Risk Tolerance:**
- Comfort with AI decision-making in this domain
- Regulatory constraints
- Change management capacity

**Strategic Fit:**
- Executive priorities
- Organizational readiness
- Political considerations

---

### Step 5: Create Prioritized Backlog

**Format:**

| Rank | Use Case | Priority Score | Tier | Target Quarter | Status |
|------|----------|---------------|------|----------------|--------|
| 1 | Invoice Processing (Finance) | 4.5 | High | Q1 2026 | In Development |
| 2 | Employee Onboarding (HR) | 4.3 | High | Q1 2026 | In Development |
| 3 | Sprint Planning Assistant (Tech) | 4.1 | High | Q1 2026 | In Development |
| 4 | Contract Review | 3.8 | Medium | Q2 2026 | Backlog |
| 5 | Vendor Risk Assessment | 3.6 | Medium | Q2 2026 | Backlog |
| ... | ... | ... | ... | ... | ... |

---

## Evaluation Criteria & Scoring

### Scoring Template

Use this template to score use cases consistently:

```markdown
## Use Case: [Name]

### Business Value (40%)
- Time Savings: [1-5] × 15% = [score]
  - Current time: [X hours/week]
  - Expected savings: [Y hours/week]

- Number of Users: [1-5] × 10% = [score]
  - Total users: [N]

- Frequency: [1-5] × 10% = [score]
  - Current frequency: [daily/weekly/monthly]

- Strategic Alignment: [1-5] × 5% = [score]
  - Rationale: [explanation]

**Business Value Subtotal: [score]**

### Technical Feasibility (30%)
- API Availability: [1-5] × 15% = [score]
  - Systems: [SAP, Jira, etc.]
  - API Status: [available/partial/unavailable]

- Data Quality: [1-5] × 10% = [score]
  - Data sources: [list]
  - Quality issues: [none/minor/major]

- Complexity: [1-5] × 5% = [score]
  - Logic complexity: [simple/moderate/complex]
  - Edge cases: [few/many]

**Technical Feasibility Subtotal: [score]**

### User Impact (20%)
- Pain Level: [1-5] × 10% = [score]
  - Description: [what's painful]

- Quality Issue: [1-5] × 10% = [score]
  - Error rate: [%]
  - Impact: [description]

**User Impact Subtotal: [score]**

### Risk & Compliance (10%)
- Risk Reduction: [1-5] × 5% = [score]
  - Risks addressed: [list]

- Compliance: [1-5] × 5% = [score]
  - Requirements: [list]

**Risk & Compliance Subtotal: [score]**

### TOTAL PRIORITY SCORE: [X.XX]
### TIER: [High/Medium/Low]
### RECOMMENDATION: [Immediate/Next Wave/Backlog/Do Not Pursue]
```

---

## Use Case Examples

### Example 1: Invoice Processing (Finance) ✅ Strong Use Case

**Description:** Automate invoice data extraction, validation against PO, routing for approval

**IMPACT Assessment:**
- ✅ **Integration:** SAP (invoices, POs), email (receive), workflow system (approvals)
- ✅ **Manual & Repetitive:** 50 invoices/day, 30 min each = 25 hours/day
- ✅ **Predictable Logic:** Match to PO, check thresholds, route based on amount
- ✅ **Actionable Output:** Creates invoice record, routes for approval
- ✅ **Contextual Complexity:** Handles various invoice formats, vendor types
- ✅ **Tangible Value:** Saves 100 hours/week, reduces errors by 40%

**Priority Score: 4.5 (High)**
- Business Value: 4.7 (20 users, daily, 100 hours/week saved)
- Technical Feasibility: 4.3 (Good SAP APIs, structured data)
- User Impact: 4.5 (High pain, frequent errors)
- Risk & Compliance: 4.0 (Audit trail, compliance requirement)

**Recommendation:** Immediate development (Wave 1)

---

### Example 2: Employee Onboarding (HR) ✅ Strong Use Case

**Description:** Automate onboarding checklist, system access, training scheduling

**IMPACT Assessment:**
- ✅ **Integration:** UKG (HR system), email, IT ticketing, training platform
- ✅ **Manual & Repetitive:** 20 new hires/month, 15 hours per onboarding
- ✅ **Predictable Logic:** Checklist based on role, timing based on start date
- ✅ **Actionable Output:** Creates access requests, schedules sessions
- ✅ **Contextual Complexity:** Varies by role, location, department
- ✅ **Tangible Value:** Saves 250 hours/month, better new hire experience

**Priority Score: 4.3 (High)**
- Business Value: 4.5 (50 users, 20 events/month, 250 hours saved)
- Technical Feasibility: 4.0 (UKG APIs available, some manual steps remain)
- User Impact: 4.5 (Hiring managers frustrated, inconsistent process)
- Risk & Compliance: 4.0 (Ensures compliance, better security)

**Recommendation:** Immediate development (Wave 1)

---

### Example 3: Email Summarization ❌ Weak Use Case

**Description:** Summarize long email threads

**Why Not Strong:**
- ❌ **Integration:** No external systems, just email
- ❌ **Manual & Repetitive:** Reading emails, but subjective value
- ❌ **Predictable Logic:** No logic, just summarization
- ❌ **Actionable Output:** No action, just summary text
- ✅ **Contextual Complexity:** Needs context understanding
- ⚠️ **Tangible Value:** Time savings unclear, hard to measure

**Priority Score: 2.1 (Low)**
- Business Value: 2.5 (All users, but small time savings)
- Technical Feasibility: 5.0 (Easy to build)
- User Impact: 2.0 (Nice to have, not painful)
- Risk & Compliance: 1.0 (No impact)

**Recommendation:** Use Gemini Enterprise native capabilities, don't build custom agent

---

### Example 4: Contract Risk Analysis ✅ Strong Use Case

**Description:** Analyze contracts for risky clauses, compare to standards, flag issues

**IMPACT Assessment:**
- ✅ **Integration:** Contract repository, legal knowledge base, notification system
- ✅ **Manual & Repetitive:** 30 contracts/month, 2 hours each = 60 hours/month
- ✅ **Predictable Logic:** Check against playbook, identify risky terms
- ✅ **Actionable Output:** Risk report, flagged clauses, escalation
- ✅ **Contextual Complexity:** Legal domain knowledge, various contract types
- ✅ **Tangible Value:** Saves 60 hours/month, reduces legal risk

**Priority Score: 3.8 (Medium)**
- Business Value: 4.0 (10 legal team members, weekly use)
- Technical Feasibility: 3.2 (No good contract APIs, unstructured PDFs)
- User Impact: 4.5 (High value, reduces risk)
- Risk & Compliance: 4.5 (Critical for risk management)

**Recommendation:** Next wave (Q2), after resolving document parsing challenges

---

### Example 5: Sprint Planning Assistant ✅ Strong Use Case

**Description:** Analyze historical velocity, suggest estimates, identify dependencies

**IMPACT Assessment:**
- ✅ **Integration:** Jira (stories, velocity), Confluence (docs), Slack (notifications)
- ✅ **Manual & Repetitive:** Bi-weekly, 4 hours per session × 10 teams
- ✅ **Predictable Logic:** Velocity trends, story point patterns
- ✅ **Actionable Output:** Pre-filled estimates, dependency map
- ✅ **Contextual Complexity:** Team dynamics, project context
- ✅ **Tangible Value:** Saves 15 hours per sprint × 10 teams = 150 hours

**Priority Score: 4.1 (High)**
- Business Value: 4.3 (100 engineers, bi-weekly, 150 hours saved)
- Technical Feasibility: 4.5 (Excellent Jira APIs, structured data)
- User Impact: 3.8 (Moderate pain, accuracy improvement)
- Risk & Compliance: 2.5 (No compliance impact)

**Recommendation:** Immediate development (Wave 1)

---

### Example 6: Office Space Planning ❌ Weak Use Case

**Description:** Plan office seating arrangements

**Why Not Strong:**
- ⚠️ **Integration:** Might integrate with HR system, floor plans
- ❌ **Manual & Repetitive:** Done quarterly or less
- ⚠️ **Predictable Logic:** Some rules (teams together) but subjective
- ✅ **Actionable Output:** Seating chart
- ⚠️ **Contextual Complexity:** Politics, preferences, accessibility
- ❌ **Tangible Value:** Infrequent, limited ROI

**Priority Score: 2.3 (Low)**
- Business Value: 1.5 (1-2 users, quarterly, minimal time savings)
- Technical Feasibility: 2.5 (Limited APIs, subjective criteria)
- User Impact: 2.0 (Not particularly painful)
- Risk & Compliance: 2.0 (Minor accessibility compliance)

**Recommendation:** Do not pursue (low frequency, low ROI)

---

## Decision Tree

Use this decision tree to quickly assess if a use case is suitable for agentic AI:

```
START: New Use Case Idea
│
├─ Does it involve 2+ systems OR multi-step workflow?
│  ├─ NO → ❌ Not agentic → Use Gemini Enterprise or existing tools
│  └─ YES → Continue
│
├─ Does it require decision-making or business logic?
│  ├─ NO → ❌ Not agentic → Use simple automation or RPA
│  └─ YES → Continue
│
├─ Is it performed at least monthly?
│  ├─ NO → ❌ Low ROI → Do not pursue
│  └─ YES → Continue
│
├─ Does it take >30 minutes currently?
│  ├─ NO → ❌ Low ROI → Do not pursue
│  └─ YES → Continue
│
├─ Are APIs available or can be developed?
│  ├─ NO → ❌ Not feasible yet → Backlog until APIs available
│  └─ YES → Continue
│
├─ Is the data accessible and structured?
│  ├─ NO → ⚠️ Feasibility risk → Assess data remediation effort
│  └─ YES → Continue
│
├─ Is it acceptable for AI to make decisions (with oversight)?
│  ├─ NO → ❌ Too risky → Keep human-only
│  └─ YES → Continue
│
├─ Are there 10+ users OR >10 hours/week saved?
│  ├─ NO → ⚠️ Low priority → Consider for later waves
│  └─ YES → Continue
│
└─ ✅ STRONG CANDIDATE → Proceed to detailed scoring
```

---

## Common Pitfalls to Avoid

### 1. Technology in Search of a Problem

**Pitfall:** "We should build an AI agent for X because AI is cool"

**Problem:** No clear business value, solution looking for a problem

**Solution:** Always start with pain point, not technology

**Example:**
- ❌ "Let's use AI to reimagine how we do expense reports"
- ✅ "Our expense report process takes 15 hours/week and has 20% error rate. Can AI help?"

---

### 2. Boiling the Ocean

**Pitfall:** Trying to solve every variation and edge case upfront

**Problem:** Complexity explodes, timeline extends, never launches

**Solution:** Start with 80% use case, iterate to 100%

**Example:**
- ❌ Build agent handling all invoice types, all countries, all scenarios
- ✅ Start with domestic invoices <$10K, add complexity after validation

---

### 3. Ignoring Integration Reality

**Pitfall:** Assuming APIs exist or are easy to use

**Problem:** Development blocked by API limitations or negotiations

**Solution:** Validate API availability and quality before committing

**Example:**
- ❌ "We'll integrate with the legacy mainframe" (no APIs exist)
- ✅ "We'll integrate with SAP via documented REST APIs"

---

### 4. Underestimating Change Management

**Pitfall:** "If we build it, they will use it"

**Problem:** Low adoption, user resistance, failed implementation

**Solution:** Involve users from day one, plan for change management

**Example:**
- ❌ Build agent without user input, surprise launch
- ✅ Co-design with 5-10 users, pilot with 20, then scale

---

### 5. Focusing Only on Time Savings

**Pitfall:** "This will save 2 hours per week, let's build it"

**Problem:** Ignores quality, risk reduction, strategic value

**Solution:** Consider holistic value (time + quality + risk + strategy)

**Example:**
- ❌ "Saves 2 hours/week processing forms"
- ✅ "Saves 2 hours/week, reduces errors 30%, ensures compliance, enables audit trail"

---

### 6. Building for 1 Person

**Pitfall:** "Bob asked for this agent to help him"

**Problem:** Low ROI, not scalable, unsustainable

**Solution:** Require 10+ users or very high individual value

**Example:**
- ❌ Custom agent for CEO's specific workflow
- ✅ Agent for invoice processing used by 20-person AP team

---

### 7. Pursuing Highly Creative Tasks

**Pitfall:** "AI will design our new product line"

**Problem:** AI not capable of original creative vision

**Solution:** Use AI to assist creativity, not replace it

**Example:**
- ❌ "AI agent designs new products"
- ✅ "AI agent generates product concept variations for designer review"

---

### 8. No Clear Success Metrics

**Pitfall:** "We'll know success when we see it"

**Problem:** Can't measure impact, can't prove ROI, can't improve

**Solution:** Define success metrics before building

**Example:**
- ❌ "Make onboarding better"
- ✅ "Reduce onboarding time from 2 weeks to 1 week, 100% checklist completion, NPS >8"

---

## Appendix: Use Case Collection Template

Use this template to capture use cases during discovery:

```markdown
# Use Case: [Name]

## Submitted By
- Name: [Name]
- Role: [Role]
- Department: [Department]
- Date: [Date]

## Problem Statement
[Describe the current pain point or inefficiency in 2-3 sentences]

## Current Process
1. [Step 1]
2. [Step 2]
3. [Step 3]
...

## Proposed Solution
[Describe how an AI agent would address this]

## Expected Benefits
- Time Savings: [X hours per week]
- Quality Improvement: [Description]
- Cost Reduction: [Amount]
- Other: [Description]

## Users
- Primary Users: [Roles, count]
- Frequency: [Daily/Weekly/Monthly]
- Current Time: [Hours per occurrence]

## Systems Involved
- [System 1]
- [System 2]
- [System 3]

## Decision Logic
[Describe the rules or logic the agent would need to apply]

## Success Metrics
- [Metric 1]
- [Metric 2]
- [Metric 3]

## Additional Notes
[Any other relevant information]

---

## For Review Team Use Only

**IMPACT Assessment:**
- Integration: [Y/N]
- Manual & Repetitive: [Y/N]
- Predictable Logic: [Y/N]
- Actionable Output: [Y/N]
- Contextual Complexity: [Y/N]
- Tangible Value: [Y/N]

**Priority Score:** [X.XX]
**Recommendation:** [Immediate/Next Wave/Backlog/Do Not Pursue]
**Assigned To:** [Name]
**Status:** [Submitted/Under Review/Approved/In Development/Deployed/Rejected]
```

---

**Document Owner:** AI COE Use Case Review Team
**Review Cycle:** Monthly
**Next Review:** 2025-12-06

