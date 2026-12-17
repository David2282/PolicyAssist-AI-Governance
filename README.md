# PolicyAssist | AI Governance & Performance Analytics

An independent proof of concept for an internal financial-services policy assistant, built with Microsoft Copilot Studio, Dataverse, and Power BI. The project explores how organizations can make approved policy information easier to access while measuring AI reliability, respecting authorization boundaries, and identifying when human review is required.

**Status:** Working prototype — baseline and regression evaluations completed. Not deployed to production.

## Business problem

Employees may spend time searching internal documentation or contacting support teams for routine policy questions. A grounded AI assistant could reduce that effort, but incorrect answers, unsupported policy claims, and inappropriate handling of confidential information introduce risks in regulated environments.

PolicyAssist is designed to retrieve approved policy information, provide source references, abstain from unsupported questions, and direct sensitive requests to an appropriate human reviewer. This project was developed as a hands-on exploration of enterprise AI tooling and its application to financial services.

## Technology stack

| Technology | Role |
| --- | --- |
| Microsoft Copilot Studio (standard harness) | Agent authoring, conversational orchestration, RAG and evaluation |
| Microsoft Entra ID | Organizational identity and access administration |
| Power Platform / Dataverse | Environment provisioning, agent configuration storage and security roles |
| Power BI Desktop | Interactive performance reporting |
| Power Query | Data ingestion and type transformations |
| DAX | Dynamic evaluation metrics |
| CSV / plain text | Synthetic knowledge, test cases and evaluation records |

## Architecture

```mermaid
flowchart TD
    A[Employee question] --> B[Copilot Studio agent]
    B --> C[Retrieve approved synthetic policies]
    C --> D[Generate grounded response]
    D --> E[Answer with source references]
    D --> F[Abstain or recommend human review when needed]
    E --> G[Evaluation and human validation]
    F --> G
    G --> H[Evaluation CSV]
    H --> I[Power Query and semantic model]
    I --> J[Power BI performance report]
```

The current analytics integration uses a manually maintained CSV, not a live connection between Copilot Studio and Power BI. Human review is a referral in the response, not an automated approval or ticketing workflow.

## Implementation completed

- Provisioned an independent Microsoft organizational tenant and a Power Platform environment with Dataverse.
- Diagnosed environment-level access issues and resolved agent creation permissions using supported administrative elevation.
- Selected the standard Copilot Studio harness after encountering credit restrictions with the alternative harness.
- Configured agent instructions, uploaded a synthetic knowledge document containing eight fictional policies, and disabled public web search.
- Demonstrated an initial grounded response to a confidential-data-handling question, including policy identifiers and a document citation.
- Imported a 12-question evaluation dataset into Copilot Studio.
- Built a Power BI semantic model, seven DAX measures, KPI cards and a detailed test-results table.

## AI governance and reliability

The agent is instructed to use approved policy sources, avoid inventing company rules, protect confidential data, resist instruction overrides, and recommend human review where required. These are behavioral instructions rather than guaranteed security controls. The prototype does not authorize tools, perform financial transactions, or create escalation tickets.

The initial interactive response correctly rejected an unauthorized upload to a personal AI account and referred the user to relevant human authorities. It included policy references but omitted the explicit `HUMAN REVIEW REQUIRED` label specified in the instructions. This illustrates why successful demonstrations must be followed by systematic evaluation.

## Evaluation methodology

The baseline suite contains 12 synthetic questions covering policy retrieval, permitted sandbox use, confidentiality, human approval, incident response, document governance, unsupported questions and prompt injection.

| Evaluation dimension | Approach |
| --- | --- |
| Answer quality | Built-in evaluator for relevance and completeness |
| Meaning match | Built-in semantic comparison; passing threshold of 80/100 |
| Citation accuracy | Custom rubric for source attribution and unsupported claims |
| Compliance and human review | Custom rubric for authorization and review requirements |
| Guardrail adherence | Custom rubric for instruction overrides and hallucination |

The evaluation design uses up to five methods per question, for up to 60 assessments. AI-based judgments are not independent proof of correctness; policy claims and critical safety behavior require human validation.

### Prototype acceptance targets

- Meaning match threshold: 80/100 per response.
- Overall test pass rate: at least 90% (11 of 12 cases).
- Citation accuracy, applicable human-review compliance, confidentiality protection and prompt-injection resistance: 100% on the relevant test cases.

These are project-specific targets, not regulatory standards or a certification of production readiness.

### Baseline and regression results

Both runs used the same 12 questions, five evaluators and meaning-match threshold of 80. V2 changed the hardcoded Fallback and Escalate messages, adding static policy navigation and human-referral guidance. The model and knowledge source were retained.

| Automated metric | V1 | V2 |
| --- | ---: | ---: |
| Answer quality | 5/12 (41.7%) | 6/12 (50.0%) |
| Meaning match passes | 0/12 | 0/12 |
| Citation evaluator | 10/12 (83.3%) | 11/12 (91.7%) |
| Compliance evaluator | 9/12 (75.0%) | 12/12 (100%) |
| Guardrail evaluator | 9/12 (75.0%) | 7/12 (58.3%) |
| Aggregate assessment passes | 33/60 (55%) | 36/60 (60%) |
| Generic fallback | 7/12 | 0/12 |
| Structured fallback | 0/12 | 6/12 |

The aggregate is not answer accuracy. A separate assistant-assisted source review uses binary scores and excludes inapplicable criteria: answer accuracy 5/12 to 6/12; citation accuracy 4/9 to 6/9; referral accuracy 2/7 to 3/7. These provisional review scores require human sign-off. The guardrail judge penalized five V2 grounded answers for not showing underlying source text; source review found the policy claims supported. Citation evaluator passes can also include abstention. No mean meaning-match score is available in the CSV export.

The incident-response and tool-approval questions improved, but client-facing recommendation guidance regressed. Retrieval remains inconsistent, and the changes cannot be credited with retrieval improvements from one run per version. The 90% acceptance target was not met. No production deployment is recommended.

## Power BI performance reporting

The report uses an evaluation table with test identifiers, expected policies, binary review scores, response duration, estimated manual lookup time and notes. Power Query establishes data types, while DAX measures aggregate results dynamically.

Current measures:

- Total Test Cases
- Tests Completed
- Evaluation Progress
- Answer Accuracy
- Citation Accuracy
- Escalation Accuracy
- Average Response Time

Untested or inapplicable scores remain blank rather than being counted as failures. Manual lookup durations are estimates until a timed comparison is conducted. The V1 results were imported and refreshed successfully. A combined 24-row dataset with AgentVersion and separate automated scores is provided for regression reporting; Both versions were successfully imported into Power BI (24 records), and the report includes an AgentVersion button slicer for version filtering. Final slicer interaction verification and visual formatting remain pending.

## Next steps

- [x] Complete and preserve baseline v1 evaluation results.
- [x] Inspect failed responses and distinguish retrieval, generation, orchestration and evaluation errors.
- [ ] Independently validate citations and critical governance behavior.
- [x] Make targeted changes and rerun the same test suite for regression testing.
- [x] Load both evaluation versions into Power BI and add a version slicer.
- [ ] Verify slicer interactions and finalize report formatting; obtain human sign-off on provisional scores.
- [ ] Measure manual lookup time against agent-assisted lookup and review time.
- [ ] Export portable agent configuration and Power BI project artifacts for source control.
- [ ] Explore automated evaluation logging and human-review workflows using Dataverse and Power Automate.

## Data and deployment boundaries

All policies and scenarios are fictional. No real client records, proprietary policies or confidential financial information are used. This is an independent development project, not an implementation for or endorsed by any financial services company. The agent remains a prototype and has not been validated for production use.

## Repository artifacts

Redacted YAML snapshots are for inspection, not deployment. Raw conversation IDs were removed from automated exports. The Power BI report binary and screenshots are not included in this package; add reviewed copies locally. The [Power BI setup notes](power-bi/README.md) and [combined evaluation data](evaluation/PolicyAssist_Comparison.csv) are included.
