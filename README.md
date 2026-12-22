# Substack AI Growth Engine
![Substack AI Growth Engine](./assets/case-study-overview.webp)

### Organic Growth · Marketing Engineering · AI Automation

A real-world marketing engineering case study combining
personal branding, organic audience acquisition and
AI-powered editorial automation for a real estate
publication focused on the UAE property market.

**Designed and implemented by Uliana — Growth Marketing Engineer**

---

## Technical Documentation

For a detailed breakdown of the three AI agents, workflow architecture, data processing, research qualification, testing and deployment, see:

[View Technical Documentation](./TECHNICAL_DOCUMENTATION.md)

---
## Project Results

| Metric | Result |
|---|---:|
| Initial subscribers | 3 |
| Subscribers achieved | 249 |
| Subscriber growth | +8,200% |
| Project duration | 30 days |
| Advertising spend | $0 |
| External cross-promotion | None |
| AI agents | 3 |
| Articles processed in initial research test | 49 |

The subscriber growth was achieved through organic
marketing and in-platform engagement. AI automation
was introduced during the final phase to support
ongoing content operations.

---

## 1. Business Challenge

The objective was to establish and grow a personal
brand within the real estate and property investment
sector through Substack.

The project addressed several challenges:

- Limited initial audience
- Brand positioning and differentiation
- Consistent editorial direction
- Organic subscriber acquisition
- Time-consuming market research
- Manual content preparation
- Sustainable content production

The goal was to build both an audience and a repeatable
marketing infrastructure without relying on paid
advertising.

---

## 2. Growth Strategy

### Week 1 — Branding and Positioning

- Personal brand development
- Audience positioning
- Visual identity
- Tone of voice
- Editorial direction
- Substack publication launch

### Weeks 2–3 — Organic Growth

- Targeted engagement within Substack
- Participation in relevant real estate and
  investment discussions
- Strategic commenting
- Community relationship building
- Audience development
- Content performance monitoring

Growth was achieved through Substack itself, without
paid acquisition or external cross-promotion.

### Week 4 — Marketing Automation

The final phase focused on building an AI-powered
editorial system to support sustainable content
production and reduce manual research.

---

## 3. Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Google Gemini | AI research and content generation |
| Google Sheets | Research database and duplicate detection |
| Google News | Market research and news discovery |
| Slack | Automated content delivery and human review |
| Substack | Content distribution and audience development |

---

## 4. System Architecture

The system consists of three specialised AI agents.

```mermaid
flowchart TD
    A[Scheduled Trigger] --> B[Market Research Agent]
    C[News Sources] --> B
    D[Brand Settings] --> B
    B --> E[Relevance and Freshness Filtering]
    E --> F[Duplicate Detection]
    F --> G[Google Sheets Research Database]
    G --> H[Article Generation Agent]
    G --> I[Notes Generation Agent]
    D --> H
    D --> I
    H --> J[Slack Delivery]
    I --> J
    J --> K[Human Editorial Review]
    K --> L[Substack Publishing]
```

This diagram represents the logical system architecture
rather than an exact export of the n8n workflows.

---

## 5. AI Agents

### Agent 01 — Market Research

Responsible for discovering relevant and timely
information about the UAE property market.

Core functions:

- Automated news discovery
- Market relevance assessment
- Seven-day content freshness filtering
- Source identification
- Research deduplication
- Structured research storage

The initial editorial research test processed
49 articles.

### Agent 02 — Article Generation

Transforms relevant market research into
brand-aligned editorial content.

Core functions:

- Research-based article generation
- Brand tone and positioning alignment
- Source reference inclusion
- Visual content suggestions
- Structured editorial drafts
- Slack delivery for human review

### Agent 03 — Notes Generation

Supports ongoing organic visibility through
short-form Substack content.

Core functions:

- Short-form content generation
- Industry-relevant insights
- Brand-aligned messaging
- Community engagement support
- Automated Slack delivery

---

## 6. Editorial Delivery Schedule

| Content | Planned frequency |
|---|---|
| Market research digest | Weekly |
| Research links | 3 per weekly digest |
| Long-form article | 1 per week |
| Substack Notes | 3 per week |
| Monthly article output | Approximately 4 |
| Monthly Notes output | Approximately 12 |

The system is designed to support consistent editorial
activity while keeping final publishing decisions
under human control.

---

## 7. Data Quality and Editorial Control

The research workflow incorporates:

- Content freshness filtering
- Market relevance assessment
- Research identifier-based duplicate detection
- Structured data storage
- Source references
- Human editorial review

Research deduplication was tested against existing
Google Sheets records to prevent previously processed
articles from entering the research database again.

Notes-level duplicate detection remains a potential
future improvement.

AI-generated content is delivered for review rather
than automatically published to Substack.

---

## 8. Marketing Engineering Approach

This project combines three disciplines:

### Marketing Strategy

Brand positioning, audience development, organic
acquisition and editorial planning.

### Marketing Engineering

Workflow orchestration, structured research pipelines,
AI agents and automated content delivery.

### Business Analytics

Audience growth measurement, content performance
monitoring and data-informed marketing decisions.

The objective was not simply to generate content,
but to establish a repeatable marketing system that
supports long-term audience development.

---

## 9. Project Status

- [x] Brand positioning and editorial strategy
- [x] Organic audience development
- [x] Market research automation
- [x] Research duplicate detection testing
- [x] AI article generation workflow
- [x] AI Notes generation workflow
- [x] Slack delivery configuration
- [ ] Long-term scheduled execution monitoring
- [ ] Additional workflow documentation
- [ ] Sanitised workflow exports

---

## 10. Future Improvements

- Advanced source validation
- Notes-level duplicate detection
- Automated content performance reporting
- Editorial feedback loops
- Long-term workflow monitoring
- Content optimisation based on audience behaviour

---
## Brand and Newsletter Transformation

### Personal Branding — Before and After

![Personal Branding Transformation](./assets/personal-branding.webp)

### Newsletter Design — Before and After

![Newsletter Transformation](./assets/newsletter-transformation.webp)

---
## About the Author

**Uliana | Growth Marketing Engineer**

Marketing professional with 10+ years of experience
across technology, fintech, Web3 and e-commerce.

Working at the intersection of marketing strategy,
artificial intelligence, automation and business
analytics.

MSc Business Analytics & Artificial Intelligence.

- Website: https://ulianabuilds.online/
- GitHub: https://github.com/uliana-builds

---

*This repository documents a real-world marketing
engineering case study. Private credentials, client
data and sensitive workflow configurations are
excluded from public documentation.*
