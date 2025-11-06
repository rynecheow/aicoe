# AI COE Success Metrics & Measurements

## Document Overview

This document defines the comprehensive success metrics framework for the AI COE program, including what to measure, how to measure it, and target benchmarks.

**Last Updated:** 2025-11-06
**Owner:** AI COE Program Manager

---

## Table of Contents

1. [Metrics Framework Overview](#metrics-framework-overview)
2. [Adoption Metrics](#adoption-metrics)
3. [Engagement Metrics](#engagement-metrics)
4. [Business Impact Metrics](#business-impact-metrics)
5. [Technical Performance Metrics](#technical-performance-metrics)
6. [User Experience Metrics](#user-experience-metrics)
7. [Financial Metrics & ROI](#financial-metrics--roi)
8. [Organizational Maturity Metrics](#organizational-maturity-metrics)
9. [Measurement Methods](#measurement-methods)
10. [Reporting Framework](#reporting-framework)

---

## Metrics Framework Overview

### Success Metrics Hierarchy

```
Program Success
    │
    ├─── Adoption & Engagement (Are people using it?)
    │
    ├─── Business Impact (Is it creating value?)
    │
    ├─── Technical Performance (Is it working well?)
    │
    ├─── User Experience (Do people like it?)
    │
    ├─── Financial ROI (Is it worth the investment?)
    │
    └─── Organizational Maturity (Are we building capability?)
```

### Metrics by Audience

| Audience | Primary Metrics | Reporting Frequency |
|----------|----------------|---------------------|
| Executive Leadership | ROI, Adoption Rate, Business Impact | Monthly |
| Steering Committee | All Categories | Bi-weekly |
| Program Manager | All Categories | Weekly |
| Stream Leads | Stream-specific metrics | Daily/Weekly |
| End Users | Personal productivity gains | On-demand |

---

## Adoption Metrics

**Definition:** Measures how widely AI capabilities are being adopted across the organization.

### 1. Active User Rate

**Metric:** Number and percentage of users actively using AI tools

**Calculation:**
```
Active Users (Daily) = Users with ≥1 interaction in last 24 hours
Active Users (Weekly) = Users with ≥1 interaction in last 7 days
Active Users (Monthly) = Users with ≥1 interaction in last 30 days

Adoption Rate = (Active Users / Total Eligible Users) × 100
```

**Targets:**
- Week 4 (Beta): 80% of beta users active weekly
- Week 8 (Wave 1): 60% of Wave 1 users active weekly
- Week 16 (Full Rollout): 60% of all users active weekly
- Month 6: 70% of all users active monthly

**Data Source:**
- Google Workspace admin console
- Gemini usage analytics
- Custom agent usage logs

**Measurement Frequency:** Daily tracking, weekly reporting

---

### 2. Feature Adoption Rate

**Metric:** Percentage of available features being used

**Calculation:**
```
Feature Adoption = (Number of features used by ≥10% of users / Total features) × 100
```

**Targets:**
- 70% of features used by Week 16
- 85% of features used by Month 6

**Data Source:** Feature usage analytics, user logs

**Measurement Frequency:** Weekly

---

### 3. Time to First Value

**Metric:** Time from account activation to first meaningful use

**Calculation:**
```
Time to First Value = Date of first meaningful interaction - Account activation date
```

**Target:** <48 hours for 80% of users

**Data Source:** User onboarding tracking, usage logs

**Measurement Frequency:** Weekly cohort analysis

---

### 4. User Retention Rate

**Metric:** Percentage of users who remain active over time

**Calculation:**
```
Week 1 Retention = (Active in Week 1 / Onboarded) × 100
Week 4 Retention = (Active in Week 4 / Onboarded) × 100
Month 3 Retention = (Active in Month 3 / Onboarded) × 100
```

**Targets:**
- Week 1: 90%
- Week 4: 80%
- Month 3: 75%

**Data Source:** User activity logs

**Measurement Frequency:** Weekly cohort analysis

---

### 5. Cross-Functional Adoption

**Metric:** Distribution of AI adoption across departments

**Calculation:**
```
Department Adoption = (Active users in dept / Total users in dept) × 100
```

**Target:** ≥50% adoption in all major functions by Week 16

**Data Source:** User directory + usage analytics

**Measurement Frequency:** Weekly

---

## Engagement Metrics

**Definition:** Measures depth and quality of user engagement with AI tools.

### 1. Interactions Per User

**Metric:** Average number of AI interactions per user

**Calculation:**
```
Daily Interactions = Total interactions / Daily active users
Weekly Interactions = Total interactions / Weekly active users
```

**Targets:**
- Power Users (top 20%): 20+ interactions per day
- Active Users: 5-10 interactions per day
- Occasional Users: 3-5 interactions per week

**Data Source:** Usage analytics

**Measurement Frequency:** Daily

---

### 2. Session Duration

**Metric:** Average time users spend in AI-assisted workflows

**Calculation:**
```
Avg Session Duration = Total session time / Number of sessions
```

**Target:** 5-15 minutes per session (indicates substantive use)

**Data Source:** Session analytics

**Measurement Frequency:** Weekly

---

### 3. Query Complexity

**Metric:** Sophistication of user queries (simple vs. complex tasks)

**Classification:**
- Basic: Single-step queries (e.g., "Summarize this email")
- Intermediate: Multi-step queries (e.g., "Analyze data and create report")
- Advanced: Complex workflows (e.g., Custom agent orchestration)

**Target:** 40% of queries at intermediate or advanced level by Month 3

**Data Source:** Query classification (manual sampling + NLP analysis)

**Measurement Frequency:** Monthly

---

### 4. Return User Rate

**Metric:** Percentage of users who return after first use

**Calculation:**
```
Day 2 Return = (Users active on Day 2 / Users active on Day 1) × 100
Week 2 Return = (Users active in Week 2 / Users active in Week 1) × 100
```

**Targets:**
- Day 2: 70%
- Week 2: 65%

**Data Source:** Usage logs

**Measurement Frequency:** Daily cohort analysis

---

### 5. Feature Depth

**Metric:** Average number of different features used per user

**Calculation:**
```
Feature Depth = Total unique features used / Number of active users
```

**Target:** 3-5 features per active user by Week 16

**Data Source:** Feature usage analytics

**Measurement Frequency:** Weekly

---

## Business Impact Metrics

**Definition:** Measures tangible business value created by AI capabilities.

### 1. Time Savings

**Metric:** Hours saved through AI automation and assistance

**Calculation:**
```
Time Saved per Task = (Manual time - AI-assisted time)
Total Time Saved = Σ(Time saved per task × Task frequency × Users)

Monthly Time Savings = Total hours saved per month
Annual Value = Monthly savings × 12 × Avg hourly rate
```

**Target:**
- Individual: 3-5 hours per week per user
- Organization: 10,000+ hours per year
- Value: $500K+ annually (at $50/hour blended rate)

**Data Source:**
- User surveys (self-reported)
- Before/after time studies
- Task completion analytics

**Measurement Frequency:**
- Surveys: Monthly
- Time studies: Quarterly
- Analytics: Weekly

---

### 2. Productivity Improvement

**Metric:** Percentage increase in output or efficiency

**Calculation:**
```
Productivity Gain = ((Output after - Output before) / Output before) × 100
```

**Examples:**
- Documents created per week
- Code commits per sprint
- Support tickets resolved per day
- Proposals generated per month

**Target:** 15-25% improvement in key productivity metrics

**Data Source:** System metrics, departmental KPIs

**Measurement Frequency:** Monthly

---

### 3. Quality Improvement

**Metric:** Reduction in errors, rework, or quality issues

**Calculation:**
```
Error Reduction = ((Errors before - Errors after) / Errors before) × 100
Rework Reduction = ((Rework hours before - After) / Before) × 100
```

**Examples:**
- Code bugs reduced
- Document revision cycles reduced
- Invoice processing errors reduced
- Compliance issues reduced

**Target:** 20-30% reduction in errors/rework

**Data Source:** Quality tracking systems, defect logs

**Measurement Frequency:** Monthly

---

### 4. Cycle Time Reduction

**Metric:** Time to complete business processes

**Calculation:**
```
Cycle Time Reduction = ((Time before - Time after) / Time before) × 100
```

**Examples:**
- Invoice processing: 3 days → 1 day (67% reduction)
- Onboarding: 2 weeks → 1 week (50% reduction)
- Sprint planning: 4 hours → 2.5 hours (38% reduction)

**Target:** 30-50% cycle time reduction for automated processes

**Data Source:** Process tracking systems, workflow analytics

**Measurement Frequency:** Monthly

---

### 5. Innovation & Ideation

**Metric:** New ideas, solutions, or approaches enabled by AI

**Metrics:**
- Number of new use cases identified
- Novel solutions implemented
- Process improvements suggested
- Cross-functional collaborations initiated

**Target:**
- 20+ new use cases identified by Month 6
- 10+ process improvements implemented by Month 6

**Data Source:** Innovation tracking, user feedback

**Measurement Frequency:** Monthly

---

### 6. Function-Specific KPIs

**Finance:**
- Invoice processing time: -60%
- Budget variance analysis: +50% faster
- Financial close cycle: -2 days

**HR:**
- Onboarding completion rate: +20%
- Benefits inquiry resolution: -50% time
- Employee satisfaction: +10 NPS points

**Tech:**
- Sprint planning efficiency: +30%
- Documentation coverage: +40%
- Incident response time: -25%

**Measurement Frequency:** Monthly

---

## Technical Performance Metrics

**Definition:** Measures the technical health and reliability of AI systems.

### 1. System Availability

**Metric:** Uptime and availability of AI services

**Calculation:**
```
Availability % = (Total time - Downtime) / Total time × 100
```

**Target:** 99.9% uptime (≤43 minutes downtime per month)

**Data Source:** Infrastructure monitoring

**Measurement Frequency:** Real-time, daily reporting

---

### 2. Response Time

**Metric:** Time to respond to user queries

**Targets:**
- P50 (median): <2 seconds
- P95: <5 seconds
- P99: <10 seconds

**Data Source:** Application performance monitoring

**Measurement Frequency:** Real-time, daily reporting

---

### 3. Error Rate

**Metric:** Percentage of failed requests or errors

**Calculation:**
```
Error Rate = (Failed requests / Total requests) × 100
```

**Target:** <2% error rate

**Data Source:** Application logs, error tracking

**Measurement Frequency:** Real-time, daily reporting

---

### 4. API Performance

**Metric:** Performance of integrations (SAP, Atlassian, UKG)

**Metrics:**
- API response time (target: <1 second)
- API error rate (target: <1%)
- Rate limit utilization (target: <70%)

**Data Source:** API monitoring

**Measurement Frequency:** Real-time, daily reporting

---

### 5. Model Accuracy

**Metric:** Accuracy of AI responses (for custom agents)

**Calculation:**
```
Accuracy = (Correct responses / Total responses evaluated) × 100
```

**Target:** >95% accuracy on evaluation set

**Data Source:** Manual evaluation, user feedback

**Measurement Frequency:** Weekly sampling

---

### 6. Infrastructure Costs

**Metric:** Cost per user, cost per query

**Calculation:**
```
Cost per User = Total infrastructure costs / Number of active users
Cost per Query = Total infrastructure costs / Number of queries
```

**Target:**
- <$10 per user per month
- <$0.02 per query

**Data Source:** Cloud billing

**Measurement Frequency:** Monthly

---

## User Experience Metrics

**Definition:** Measures user satisfaction and experience quality.

### 1. User Satisfaction Score (CSAT)

**Metric:** Overall satisfaction with AI tools

**Survey Question:** "How satisfied are you with [AI tool]?"
- Scale: 1-5 (Very Dissatisfied to Very Satisfied)

**Calculation:**
```
CSAT = (Number of satisfied responses (4-5) / Total responses) × 100
```

**Target:** >85% satisfaction

**Data Source:** In-app surveys, periodic surveys

**Measurement Frequency:**
- Continuous in-app: Weekly aggregation
- Formal surveys: Monthly

---

### 2. Net Promoter Score (NPS)

**Metric:** Likelihood to recommend AI tools to colleagues

**Survey Question:** "How likely are you to recommend [AI tool] to a colleague?"
- Scale: 0-10

**Calculation:**
```
NPS = % Promoters (9-10) - % Detractors (0-6)
```

**Target:** NPS >50 (Excellent)

**Data Source:** Quarterly NPS surveys

**Measurement Frequency:** Quarterly

---

### 3. Task Success Rate

**Metric:** Percentage of tasks successfully completed with AI

**Calculation:**
```
Task Success Rate = (Successfully completed tasks / Total tasks attempted) × 100
```

**Target:** >90%

**Data Source:** User feedback, session analytics

**Measurement Frequency:** Weekly

---

### 4. Support Ticket Volume

**Metric:** Number of support requests

**Targets:**
- Decreasing trend after Week 4
- <5% of active users filing tickets per week
- Average resolution time: <24 hours

**Data Source:** Support ticket system

**Measurement Frequency:** Daily

---

### 5. Training Completion Rate

**Metric:** Percentage of users completing onboarding training

**Calculation:**
```
Training Completion = (Users completing training / Total users) × 100
```

**Target:** >90% completion within 1 week of onboarding

**Data Source:** Learning management system

**Measurement Frequency:** Weekly

---

### 6. Ease of Use Score

**Metric:** Perceived ease of using AI tools

**Survey Question:** "How easy is [AI tool] to use?"
- Scale: 1-5 (Very Difficult to Very Easy)

**Target:** Average score >4.0

**Data Source:** User surveys

**Measurement Frequency:** Monthly

---

## Financial Metrics & ROI

**Definition:** Measures financial impact and return on investment.

### 1. Total Cost of Ownership (TCO)

**Components:**
```
TCO = Licensing + Infrastructure + Development + Support + Training + Management
```

**Example Breakdown:**
- Licensing: $50/user/month (Gemini Enterprise)
- Infrastructure: $10K/month (GCP)
- Development: $300K (one-time, custom agents)
- Support: $15K/month (2 FTE)
- Training: $50K (one-time)
- Management: $20K/month (program management)

**16-Week Program TCO:** ~$600K

**Data Source:** Budget tracking, invoices

**Measurement Frequency:** Monthly

---

### 2. Total Value Created

**Components:**
```
Value = Time Savings + Quality Improvements + Cost Avoidance + Revenue Impact
```

**Example Calculation:**
- Time Savings: 10,000 hours/year × $50/hour = $500K
- Error Reduction: 30% × $100K error costs = $30K
- Cost Avoidance: Delayed hiring needs = $200K
- Revenue Impact: Faster sales cycles = $300K

**Annual Value:** ~$1M+

**Data Source:** Multiple sources (see individual metrics)

**Measurement Frequency:** Monthly

---

### 3. Return on Investment (ROI)

**Calculation:**
```
ROI = ((Total Value - Total Cost) / Total Cost) × 100

First Year ROI = ((Annual Value - Year 1 Costs) / Year 1 Costs) × 100
```

**Example:**
```
Year 1 Costs: $800K (including implementation)
Annual Value: $1M
ROI = (($1M - $800K) / $800K) × 100 = 25%

3-Year Value: $3M
3-Year Costs: $1.5M
3-Year ROI = (($3M - $1.5M) / $1.5M) × 100 = 100%
```

**Target:**
- Year 1: 20-30% ROI
- Year 3: 100%+ ROI

**Data Source:** Comprehensive financial model

**Measurement Frequency:** Quarterly

---

### 4. Payback Period

**Metric:** Time to recover initial investment

**Calculation:**
```
Payback Period = Initial Investment / Monthly Net Value
```

**Example:**
```
Initial Investment: $600K
Monthly Net Value: $60K
Payback Period = 10 months
```

**Target:** <12 months

**Data Source:** Financial model

**Measurement Frequency:** Quarterly

---

### 5. Cost Savings by Category

**Breakdown:**
- Labor cost savings (automation)
- Error/rework cost reduction
- Process efficiency gains
- Hiring/staffing cost avoidance

**Data Source:** Departmental budgets, financial analysis

**Measurement Frequency:** Quarterly

---

### 6. Value Per User

**Metric:** Average value created per active user

**Calculation:**
```
Value Per User = Total Value / Number of Active Users
```

**Target:** >$500 per user per year

**Data Source:** Financial model + adoption metrics

**Measurement Frequency:** Quarterly

---

## Organizational Maturity Metrics

**Definition:** Measures growth in AI capability and organizational readiness.

### 1. AI Literacy Score

**Metric:** Organization's understanding and capability with AI

**Assessment Areas:**
- Basic AI concepts understanding
- Prompt engineering skills
- Use case identification ability
- Best practices adoption

**Measurement:** Skills assessment survey (scale 1-5)

**Target:** Average score >3.5 by Month 6

**Data Source:** Skills surveys

**Measurement Frequency:** Quarterly

---

### 2. Champion Network Growth

**Metrics:**
- Number of active champions
- Champion-to-user ratio
- Champion engagement level

**Targets:**
- 50+ active champions by Week 16
- 1 champion per 30-40 users
- 80%+ champion engagement rate

**Data Source:** Champion program tracking

**Measurement Frequency:** Monthly

---

### 3. Use Case Pipeline

**Metric:** Number and quality of new use cases identified

**Stages:**
- Ideas submitted
- Ideas evaluated
- Ideas approved
- Ideas in development
- Ideas deployed

**Target:**
- 50+ ideas by Month 6
- 20+ approved use cases
- 10+ deployed use cases

**Data Source:** Use case management system

**Measurement Frequency:** Monthly

---

### 4. Community Engagement

**Metrics:**
- Google Chat space participation
- Office hours attendance
- Feedback submissions
- Success stories shared

**Targets:**
- 30%+ of users in Google Chat spaces
- 20+ attendees per office hours
- 50+ feedback submissions per month

**Data Source:** Community platform analytics

**Measurement Frequency:** Weekly

---

### 5. Documentation Quality

**Metrics:**
- Documentation coverage (% of features documented)
- Documentation freshness (days since last update)
- User satisfaction with docs

**Targets:**
- 100% feature coverage
- Updated within 7 days of changes
- >4.0/5 satisfaction score

**Data Source:** Documentation system, user surveys

**Measurement Frequency:** Monthly

---

### 6. Innovation Culture

**Qualitative Assessment:**
- Willingness to experiment
- Cross-functional collaboration
- Knowledge sharing
- Leadership support

**Measurement:** Quarterly culture surveys + focus groups

**Target:** Positive trends in all dimensions

**Data Source:** Surveys, focus groups

**Measurement Frequency:** Quarterly

---

## Measurement Methods

### 1. Instrumentation & Analytics

**Implementation:**
- Google Workspace Admin Console for Gemini usage
- Google Cloud Monitoring for infrastructure
- Custom event tracking in agents
- BigQuery for data warehousing and analysis

**Setup:**
```
Events to Track:
- User login/session start
- Feature usage (which feature, duration)
- Query submitted (type, complexity)
- Result satisfaction (thumbs up/down)
- Error occurrences
- Session end
```

---

### 2. User Surveys

**Types:**

**A. Onboarding Survey (Week 1)**
- Demographics and role
- AI experience level
- Expected use cases
- Learning preferences

**B. Satisfaction Survey (Monthly)**
- Overall satisfaction (CSAT)
- Feature-specific satisfaction
- Pain points and issues
- Feature requests

**C. Impact Survey (Quarterly)**
- Time savings (specific tasks)
- Productivity impact
- Quality improvements
- Would you recommend? (NPS)

**D. Skills Assessment (Quarterly)**
- AI literacy level
- Prompt engineering proficiency
- Use case identification

**Tool:** Google Forms
**Distribution:** Email, in-app prompts
**Incentives:** Gift cards for completion (optional)

---

### 3. Time Studies

**Methodology:**
1. Identify key tasks to measure
2. Baseline measurement (before AI)
3. Post-implementation measurement (with AI)
4. Calculate time savings

**Example Tasks:**
- Write status report: 30 min → 10 min
- Analyze data in spreadsheet: 2 hours → 45 min
- Draft email response: 10 min → 3 min
- Search for documentation: 15 min → 2 min

**Frequency:** Quarterly
**Sample Size:** 20-30 users per task

---

### 4. A/B Testing

**Use Cases:**
- Feature rollout effectiveness
- Training approach comparison
- UI/UX variations
- Prompt templates

**Methodology:**
1. Define hypothesis
2. Split users into control/test groups
3. Measure key metrics
4. Analyze statistical significance
5. Roll out winner

---

### 5. Focus Groups

**Purpose:** Deep qualitative insights

**Topics:**
- User experience feedback
- Feature prioritization
- Pain points and barriers
- Success stories

**Frequency:** Monthly
**Participants:** 8-12 users per session
**Duration:** 60 minutes

---

### 6. Usage Log Analysis

**Data Sources:**
- Application logs
- API logs
- Error logs
- Performance logs

**Analysis:**
- Query patterns and trends
- Error rate analysis
- Performance bottlenecks
- User journey mapping

**Frequency:** Weekly automated reports, monthly deep dives

---

### 7. Financial Analysis

**Methods:**
- Cost tracking (invoices, time sheets)
- Value estimation (time savings × rates)
- Benefit realization tracking
- ROI modeling

**Tools:**
- Financial planning software
- Spreadsheet models
- Department budget data

**Frequency:** Monthly

---

## Reporting Framework

### Dashboard Hierarchy

**Level 1: Executive Dashboard (Monthly)**
- Key metrics only
- Traffic light status (red/yellow/green)
- Trend arrows (up/down/flat)
- ROI summary

**Metrics:**
- Adoption Rate
- User Satisfaction
- Time Savings
- ROI

---

**Level 2: Program Dashboard (Weekly)**
- All metric categories
- Week-over-week trends
- Target vs. actual
- Risk indicators

**Metrics:**
- All adoption metrics
- All engagement metrics
- Key business impact metrics
- Technical health metrics
- User satisfaction

---

**Level 3: Operational Dashboard (Daily)**
- Real-time metrics
- Technical performance
- Support volume
- Active users

**Metrics:**
- System availability
- Response time
- Error rate
- Active users (24h)
- Open support tickets

---

### Report Templates

**Weekly Status Report**
See: `/templates/status-report-template.md`

**Monthly Business Review**

**Structure:**
1. Executive Summary
2. Adoption & Engagement
3. Business Impact
4. User Satisfaction
5. Financial Performance
6. Risks & Issues
7. Next Month Focus

---

**Quarterly Business Review**

**Structure:**
1. Quarter Recap
2. Metrics Deep Dive (all categories)
3. ROI Analysis
4. User Stories & Case Studies
5. Lessons Learned
6. Next Quarter Roadmap

---

### Metric Visualization Best Practices

**Adoption Metrics:**
- Line charts for trends over time
- Funnel charts for user journey
- Heat maps for cross-functional adoption

**Business Impact:**
- Bar charts for time savings by task
- Before/after comparisons
- Waterfall charts for value breakdown

**Technical Performance:**
- Time series for response time
- Gauges for availability
- Histograms for distribution

**User Satisfaction:**
- NPS charts (promoters/passives/detractors)
- Sentiment trend lines
- Word clouds for feedback

---

## Benchmarks & Targets Summary

### By Timeline

**Week 4 (Beta Complete):**
- 80% beta user activation
- 75% satisfaction score
- 5+ interactions per user per day
- <5 critical issues

**Week 8 (Wave 1 Complete):**
- 60% Wave 1 adoption
- 80% satisfaction
- 10+ hours saved per user per month
- 99%+ uptime

**Week 16 (Program Complete):**
- 60% organization adoption
- 85% satisfaction
- 3-5 hours saved per user per week
- 50+ new use cases identified
- Positive ROI trajectory

**Month 6:**
- 70% organization adoption
- >50 NPS
- 20% productivity improvement
- 25%+ first-year ROI

**Year 1:**
- 75%+ organization adoption
- 10,000+ hours saved
- $1M+ value created
- 100%+ three-year ROI

---

## Continuous Improvement

### Metric Review Cycle

**Weekly:**
- Review operational metrics
- Identify anomalies
- Triage issues
- Update dashboards

**Monthly:**
- Comprehensive metric review
- Survey analysis
- Trend identification
- Adjust targets if needed

**Quarterly:**
- Strategic metric review
- ROI recalculation
- Benchmark comparison
- Annual projection update

---

### Metric Evolution

**Phase 1 (Weeks 1-4): Focus on Adoption**
- Primary: Active users, adoption rate
- Secondary: Satisfaction, support volume

**Phase 2 (Weeks 5-16): Focus on Engagement & Impact**
- Primary: Engagement metrics, time savings
- Secondary: All categories

**Phase 3 (Month 6+): Focus on Value & Maturity**
- Primary: ROI, business impact, maturity
- Secondary: Sustained adoption and satisfaction

---

## Appendix: Metric Definitions Glossary

**Active User:** User with ≥1 meaningful interaction in the measurement period

**Meaningful Interaction:** Query or task that takes >10 seconds and produces output

**Power User:** User in top 20% by interaction volume

**Feature:** Distinct capability or use case (e.g., email drafting, data analysis)

**Error:** Failed request, timeout, or unhandled exception

**Uptime:** Percentage of time service is available and responsive

**CSAT:** Customer Satisfaction Score (satisfied responses / total responses)

**NPS:** Net Promoter Score (% promoters - % detractors)

**ROI:** Return on Investment ((value - cost) / cost × 100)

**TCO:** Total Cost of Ownership (all costs over period)

---

**Document Owner:** AI COE Metrics Team
**Review Cycle:** Monthly
**Next Review:** 2025-12-06

---

## Quick Reference: Top 10 Metrics to Track

1. **Adoption Rate** - % of users active weekly
2. **User Satisfaction (CSAT)** - % of users satisfied
3. **Time Savings** - Hours saved per user per week
4. **System Availability** - % uptime
5. **Interactions Per User** - Daily queries per active user
6. **Support Ticket Volume** - Tickets per week
7. **ROI** - Return on investment %
8. **Feature Adoption** - % of features used
9. **User Retention** - % of users still active after 30 days
10. **Net Promoter Score (NPS)** - Likelihood to recommend
