# Technical Documentation

## Substack AI Growth Engine

**Author:** Uliana — Growth Marketing Engineer  
**Development period:** December 2026  
**Project type:** AI-powered editorial automation  
**Industry:** Real Estate and Property Investment  
**Market:** United Arab Emirates  

---

## 1. Project Overview

The Substack AI Growth Engine was developed to support
the editorial operations of a property-focused personal
brand.

The system combines automated market research,
AI-assisted content generation, structured data
management and Slack-based editorial delivery.

The objective was to reduce manual research and content
preparation while maintaining human editorial control.

Three specialised workflows were developed using n8n:

1. Real Estate Research Agent
2. Article Generation Agent
3. Notes Generation Agent

All three workflows were published during the original
development period.

---

## 2. Technology Stack

| Technology | Application |
|---|---|
| n8n Cloud | Workflow orchestration |
| Google Gemini | AI analysis and content generation |
| Google Sheets | Configuration and research storage |
| Google News RSS | Automated news discovery |
| Bayut | Property market research |
| The National | UAE market research |
| JavaScript | Data transformation and configuration |
| Slack | Editorial content delivery |
| Substack | Human-controlled content publication |

---

## 3. System Architecture

```mermaid
flowchart TD
    A[Google Sheets Configuration] --> B[Research Agent]
    C[Google News RSS] --> B
    D[Bayut] --> B
    E[The National] --> B
    B --> F[Data Normalisation]
    F --> G[Gemini Research Analysis]
    G --> H[Relevance Filtering]
    H --> I[Trusted Source Validation]
    I --> J[Duplicate Detection]
    J --> K[Research Database]
    K --> L[Article Generation Agent]
    K --> M[Notes Generation Agent]
    A --> L
    A --> M
    L --> N[Slack Article Channel]
    M --> O[Slack Notes Channel]
    N --> P[Human Editorial Review]
    O --> P
    P --> Q[Substack]
```

This diagram represents the logical architecture
reconstructed from historical development records.
It is not an exact export of the original n8n canvas.

---

## 4. Data Architecture

Google Sheets was used as the central configuration
and research management layer.

The spreadsheet was organised into six sections.

| Sheet | Purpose |
|---|---|
| Overview | Project information |
| Settings | Brand and editorial configuration |
| Sources | Research source configuration |
| Research | Processed market research |
| Content Queue | Content management structure |
| Analytics | Performance tracking structure |

The spreadsheet structure supported separation
between configuration, research and content operations.

Not every spreadsheet section was necessarily connected
to the final automated workflows.

### 4.1 Brand Configuration

Brand settings were maintained outside the workflow
to support easier editorial adjustments.

During development, 15 configuration rows were
consolidated into a structured settings object.

This allowed the workflow to reference centralised
brand configuration rather than hardcoding every
editorial instruction inside individual nodes.

### 4.2 Research Sources

Ten active research source configurations were
recorded during the initial implementation.

The source configuration supported dynamic research
queries and market-specific content discovery.

---

## 5. Agent 01 — Real Estate Research Agent

### Objective

Automatically discover, analyse, qualify and store
relevant UAE property market research.

### Historical Workflow Name

Substack — Real Estate Research Agent

### Processing Stages

The following stages were recovered from the
original development records.

| Stage | Function |
|---|---|
| Schedule Trigger | Initiate research execution |
| Read Brand Settings | Retrieve editorial configuration |
| Consolidate Brand Settings | Convert settings into a structured object |
| Read Research Sources | Retrieve active source configurations |
| Prepare Research Configuration | Prepare dynamic research inputs |
| Fetch Real Estate News | Retrieve Google News RSS results |
| Fetch Publisher Articles | Retrieve Bayut and The National content |
| Merge and Clean | Combine and normalise research records |
| Gemini Research Analysis | Analyse relevance and editorial value |
| Filter High Relevance Articles | Retain qualified research |
| Validate Trusted Sources | Apply source quality requirements |
| Remove Duplicates | Eliminate repeated research records |
| Remove Existing Research | Compare against stored research |
| Save Research Results | Store qualified records in Google Sheets |

The table documents processing stages rather than
guaranteed exact node names or canvas connections.

### 5.1 Research Discovery

The research workflow used multiple discovery methods:

- Dynamic Google News RSS queries
- Direct publisher research
- Configurable research sources
- UAE property market targeting
- Recent market developments

The use of multiple sources was intended to improve
research coverage and reduce dependence on a single
news provider.

### 5.2 Freshness Filtering

Research was restricted to recent market developments.

A seven-day freshness window was applied within
the publisher research filtering logic.

The objective was to avoid outdated material entering
the editorial pipeline.

### 5.3 AI Research Analysis

Google Gemini was used to evaluate research relevance
and potential editorial value.

A minimum relevance score of 70 out of 100 was
used during development.

The analysis focused on:

- UAE property market relevance
- Real estate investment relevance
- Editorial usefulness
- Source quality
- Potential value to the target audience

### 5.4 Duplicate Detection

The research pipeline incorporated duplicate detection
using research identifiers and existing Google Sheets
records.

The intended processing logic was:

```mermaid
flowchart TD
    A[Incoming Research] --> B[Normalise Record]
    B --> C[Identify Research Record]
    C --> D[Check Existing Research]
    D --> E{Already Exists?}
    E -->|Yes| F[Exclude Record]
    E -->|No| G[Save Research]
```

This reduced the risk of repeatedly storing and
processing the same research material.

### 5.5 Research Testing

The following results were recorded across separate
development and testing stages.

| Test | Result |
|---|---:|
| Brand settings consolidated | 15 |
| Active research sources | 10 |
| Initial RSS discovery test | 43 articles |
| Editorial research test | 49 articles |
| Additional discovery test | 54 articles |
| Relevant articles in discovery test | 22 |
| Trusted-source results | 4 |
| Unique results | 2 |
| Direct publisher discovery test | 200 articles |
| Publisher articles after filtering | 16 |
| Articles selected for AI analysis | 5 |
| Minimum relevance threshold | 70/100 |

These figures represent different historical test
executions and should not be interpreted as one
continuous conversion funnel.

### 5.6 Research Schedule

- Frequency: Daily
- Configured target time: 07:00 Dubai time
- Destination: Google Sheets research database

---

## 6. Agent 02 — Article Generation Agent

### Objective

Transform relevant market research into structured,
brand-aligned long-form editorial content.

### Logical Workflow

```mermaid
flowchart TD
    A[Weekly Schedule] --> B[Read Brand Configuration]
    B --> C[Retrieve Qualified Research]
    C --> D[Gemini Article Generation]
    D --> E[Format Editorial Output]
    E --> F[Slack Article Delivery]
    F --> G[Human Review]
    G --> H[Manual Substack Publication]
```

### 6.1 Content Requirements

The article delivery was designed to include:

- Three relevant research links
- One generated long-form article
- Brand-aligned editorial messaging
- Research references
- Article banner generation prompt
- Human editorial review

### 6.2 Editorial Prompt Specification

The following specification reconstructs the
functional requirements of the article agent.

It is not a verbatim copy of the original prompt.

The AI agent should:

- Act as an editorial assistant specialising in
  the UAE property market.
- Use supplied research as the factual foundation.
- Follow the configured brand positioning and tone.
- Generate informative long-form editorial content.
- Include relevant source references.
- Avoid unsupported market claims.
- Provide a visual-generation prompt for the
  article banner.
- Prepare content for human review before publication.

### 6.3 Research Usage Management

The original implementation included a research
usage update stage intended to mark selected
research as used in Google Sheets.

This supported editorial tracking and reduced
unnecessary reuse of research material.

### 6.4 Slack Integration

Historical notification node:

Notify Veronika — Article Ready

The notification configuration included:

- Article title
- Topic
- Content type
- Editorial status
- Research source information
- Human approval reminder

### 6.5 Article Schedule

- Frequency: Weekly
- Day: Monday
- Delivery time: 08:00 Dubai time
- Destination: Dedicated Slack article channel

The workflow timezone was configured using the
equivalent Moscow time during development.

---

## 7. Agent 03 — Notes Generation Agent

### Objective

Support consistent short-form editorial activity
and organic visibility within Substack.

### Logical Workflow

```mermaid
flowchart TD
    A[Scheduled Trigger] --> B[Read Brand Settings]
    B --> C[Retrieve Research Context]
    C --> D[Gemini Notes Generation]
    D --> E[Format Short-Form Content]
    E --> F[Slack Notes Delivery]
    F --> G[Human Review]
    G --> H[Manual Substack Publication]
```

### 7.1 Content Requirements

- Short-form property market insights
- Brand-aligned messaging
- Relevant editorial topics
- Community engagement support
- Visual-generation prompts
- Human-controlled publication

### 7.2 Editorial Prompt Specification

The following is a reconstructed functional
specification, not the original prompt text.

The AI agent should:

- Generate concise Substack Notes.
- Focus on relevant property market topics.
- Maintain the configured brand voice.
- Use available research context.
- Encourage meaningful audience engagement.
- Avoid unsupported factual claims.
- Include a relevant visual-generation prompt.

### 7.3 Final Notes Schedule

| Day | Delivery Time |
|---|---|
| Tuesday | 08:00 Dubai |
| Thursday | 08:00 Dubai |
| Saturday | 08:00 Dubai |

The final configuration differed from the earlier
proposed Monday, Wednesday and Friday schedule.

### 7.4 Known Limitation

Notes-level duplicate detection was not implemented
during the original development phase.

It remains a potential future improvement.

---

## 8. JavaScript Processing

JavaScript code nodes were used to support structured
data processing within n8n.

Documented responsibilities included:

- Consolidating brand settings
- Preparing research configuration
- Normalising research records
- Supporting relevance filtering
- Preparing structured data for storage

The original executable JavaScript files are not
available in this repository.

The following pseudocode illustrates the configuration
consolidation concept:

```javascript
// Illustrative reconstruction, not original source code.

const settings = {};

for (const row of configurationRows) {
    settings[row.key] = row.value;
}

return settings;
```

Actual spreadsheet column names and n8n return
structures would need to be verified before reuse.

---

## 9. Slack Delivery Architecture

Slack was selected as the editorial delivery layer
to avoid requiring the publication owner to interact
directly with n8n.

The system used a Slack bot named:

Substack Content Agent

Separate delivery channels supported:

- Long-form articles
- Short-form Notes

The editorial delivery approach maintained a
human-in-the-loop model.

AI-generated content was delivered for review,
rather than automatically published to Substack.

---

## 10. Expected Editorial Output

| Content Type | Frequency |
|---|---|
| Market research | Daily |
| Research links for editorial review | 3 per week |
| Long-form article | 1 per week |
| Substack Notes | 3 per week |
| Article visual prompt | Per article |
| Notes visual prompt | Per note |

These figures represent the configured or intended
delivery cadence, not independently verified
long-term production output.

---

## 11. Development Timeline

### December 1 — Infrastructure

- Google Sheets structure
- Brand settings configuration
- Research source configuration
- Initial Google News RSS integration
- JavaScript configuration processing

### December 2 — Research Intelligence

- Direct publisher research
- Google Gemini integration
- Relevance scoring
- Trusted-source filtering
- Research pipeline testing

### December 8–9 — Research Optimisation

- Research workflow review
- Freshness filtering
- Duplicate detection logic
- Existing research checks
- Google Sheets storage
- Research Agent publication

### December 10 — Editorial Automation

- Article Generation Agent
- Notes Generation Agent
- Slack integration
- Editorial notification formatting
- Workflow scheduling
- Publication of all three workflows

---

## 12. Testing and Deployment Status

| Component | Historical Status |
|---|---|
| Research discovery | Tested |
| Brand configuration | Tested |
| Publisher research | Tested |
| Gemini research analysis | Tested |
| Relevance filtering | Tested |
| Research deduplication | Implemented |
| Google Sheets integration | Configured |
| Article generation | Manually tested |
| Notes generation | Manually tested |
| Slack delivery | Manually tested |
| Research workflow | Published |
| Article workflow | Published |
| Notes workflow | Published |
| Long-term scheduled execution | Not verified |
| Notes duplicate detection | Not implemented |

Publication of a workflow does not establish
continuous successful production execution.

---

## 13. Business Results

The broader marketing project combined organic
audience acquisition with editorial automation.

| Metric | Result |
|---|---:|
| Initial subscribers | 3 |
| Subscribers achieved | 249 |
| Net subscriber increase | 246 |
| Subscriber growth | 8,200% |
| Project duration | 30 days |
| Advertising spend | $0 |
| External cross-promotion | None |
| Published automation workflows | 3 |

Subscriber growth calculation:

```text
Growth (%) = ((249 - 3) / 3) × 100
Growth (%) = 8,200%
```

The organic growth results preceded the final
automation phase.

The automation should therefore be understood as
infrastructure supporting ongoing editorial
operations, not as the sole cause of subscriber
growth.

Zero advertising spend does not imply zero
implementation or operating costs.

---

## 14. Security and Privacy

Public documentation excludes:

- API keys
- OAuth credentials
- Slack authentication tokens
- Private webhook URLs
- Client email addresses
- Private spreadsheet identifiers
- Sensitive brand configuration
- Private client information

Any future workflow exports should be reviewed
and sanitised before publication.

---

## 15. Deployment Limitations

The original workflows were developed within an
n8n Cloud trial environment.

Following the expiration of the original trial,
the workflow instance became inaccessible to
the project developer.

Original executable JSON exports are therefore
not currently available.

This documentation has been reconstructed from
historical development conversations, recorded
configuration details and testing summaries.

It is intended as a technical portfolio case study,
not an immediately deployable automation package.

---

## 16. Future Development

Potential improvements include:

- Self-hosted or persistent n8n deployment
- Automated execution monitoring
- Advanced source verification
- Notes-level duplicate detection
- Editorial approval workflows
- Automated performance reporting
- AI content quality evaluation
- Error handling and retry mechanisms
- Workflow version control
- Sanitised executable workflow exports

---

## 17. Engineering Principles

The project demonstrates:

- Modular AI workflow design
- Configuration-driven automation
- Multi-source research discovery
- Structured data processing
- AI-assisted relevance evaluation
- Research deduplication
- Human-in-the-loop editorial control
- Automated content delivery
- Marketing and engineering integration

The objective was to develop a sustainable
editorial infrastructure rather than a
standalone AI content generator.

---
---

## Workflow Implementation Screenshots

### 1. Real Estate Research Agent

![Research Agent](./assets/research-agent.webp)

### 2. Article Generation Agent

![Article Generation Agent](./assets/article-agent.webp)

### 3. Notes Generation Agent

![Notes Generation Agent](./assets/notes-agent.webp)

### 4. Published Workflows

![Published Workflows](./assets/published-workflows.webp)

---

## Automated Content Delivery

### Article Delivery via Slack

![Slack Article Delivery](./assets/slack-article-delivery.webp)

### Notes Delivery via Slack

![Slack Notes Delivery](./assets/slack-notes-delivery.webp)
## Author

**Uliana — Growth Marketing Engineer**

Marketing Strategy | AI Automation |
Marketing Engineering | Business Analytics

Website: https://ulianabuilds.online/

GitHub: https://github.com/uliana-builds
