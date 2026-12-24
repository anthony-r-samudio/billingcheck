# BillingCheck

**Offline billing reconciliation for trades businesses**

*Anthony Rodriguez - Automation Engineering*

A Python application that identifies discrepancies between technician reports and invoicing records, handling split invoices, signed credits and ambiguous financial data.

**10,000 synthetic jobs processed in a median of 248 milliseconds** across five benchmark runs.

500-job controlled validation | Four engineering audit suites | Zero external Python dependencies

---

## Project highlights

| | Offline reconciliation engine v0.5.0 | Workflow automation prototype |
|---|---|---|
| Technology | Python standard library | FastAPI, Docker and n8n |
| Review output | Interactive HTML dashboard | Browser-based CSV uploads and automated Excel report delivery |
| Synthetic validation | 10,000 jobs in 248 ms median; 500-job controlled validation | 11 automated tests passed during Docker image build (owner-supplied logs); 18 original exceptions reduced to 17 after correction |

See the [Workflow automation case study](#workflow-automation-case-study) for the
integration architecture, synthetic results and validation limits.

## Product preview

![BillingCheck dashboard](images/dashboard-v050.png)

*Version 0.5.0 | Synthetic demonstration data.*

| Performance | Result |
|---|---:|
| Synthetic benchmark workload | 10,000 jobs |
| Median execution time | 248 ms |
| Controlled validation dataset | 500 jobs |
| Engineering audit suites | 4 |
| External Python dependencies | 0 |

## Overview

BillingCheck is an offline reconciliation application
that identifies discrepancies between technician work
reports and posted invoice records.

The project demonstrates how deterministic automation
can support financial review workflows while preserving
human oversight.

## The business problem

Trades businesses may maintain operational and
invoicing records across separate systems.

Completed work can be difficult to reconcile when
invoices are split, credited, delayed or associated
with incorrect customer records.

Manual verification can become increasingly
time-consuming as record volumes grow.

## The solution

I developed a local Python application that processes
three structured exports and generates an interactive
exception review dashboard.

The application identifies:

- Completed jobs without matching posted invoices
- Labour discrepancies in either direction
- Material charge discrepancies
- Ambiguous duplicate billing records
- Orphan records
- Conflicting customer associations
- Incomplete source information

## Example investigation

A technician reports five hours of labour
and CHF 190 in materials.

The invoicing export contains an original
invoice and a subsequent full credit.

| Record | Hours | Materials |
|---|---:|---:|
| Technician report | 5 | CHF 190 |
| Original invoice | 5 | CHF 190 |
| Credit note | -5 | CHF -190 |
| Net posted | 0 | CHF 0 |
| Difference | -5 | CHF -190 |

![Credit reconciliation example](images/credit-reconciliation.png)

*Example from the v0.3 dashboard using synthetic records.*

The application identifies the discrepancy,
preserves both invoice references and leaves
the accounting decision to the reviewer.

The credit may be entirely legitimate.
The result requires investigation and does
not establish an outstanding debt.

## Technical architecture

| Component | Implementation |
|---|---|
| Processing engine | Python |
| Data ingestion | CSV |
| Numerical calculations | Decimal |
| Record matching | Composite dictionary indexes |
| Presentation | HTML, CSS and JavaScript |
| Automated testing | unittest |
| Version control | Git |
| External dependencies | None |

## Engineering challenge

The original implementation repeatedly scanned
invoice and technician records.

Processing 10000 synthetic jobs required
55.845 seconds during the initial benchmark.

I replaced repeated scans with indexed record
lookups and precomputed occurrence counters.

The optimized implementation achieved a median
execution time of approximately 248 milliseconds
across five subsequent benchmark runs.

## Performance results

| Synthetic jobs | Median execution |
|---:|---:|
| 100 | 9.7 ms |
| 500 | 24.2 ms |
| 1000 | 34.8 ms |
| 5000 | 185.3 ms |
| 10000 | 248.0 ms |

Testing environment: Windows 11, Python 3.14.2,
HP ZBook Firefly 14 G9.

The initial baseline was measured once.
Optimized measurements used five repetitions
per workload.

## Reliability engineering

Initial validation exposed limitations in the
coverage of the original test scenarios.

Additional targeted audits identified failure
modes involving duplicate records, missing
identifiers and malformed inputs.

I introduced corrective safeguards and verified
compatibility with previously accepted outputs.

## Validation evidence

| Validation suite | Result |
|---|---:|
| Regression tests | 12/12 |
| Reliability scenarios | 11/11 |
| Input robustness scenarios | 12/12 |
| Dashboard consistency scenarios | 5/5 |
| Controlled synthetic jobs | 500 |
| Numerical comparisons | 750 |
| Benchmark executions | 25/25 |

The controlled 500-job validation produced
zero observed false positives and false negatives
against predefined expectations.

## Workflow automation case study

A reviewer can upload work orders, technician reports and invoices through a
browser and receive an Excel workbook identifying missing invoices and billing
differences for investigation.

This is a separate **synthetic automation prototype**, not the offline v0.5.0
engine or its benchmarked implementation. It connects CSV reconciliation to an
HTTP API and an automated Excel review report. The 10,000-job performance results
above apply only to the offline engine; the API has no published performance benchmark.

### Integration and implementation

```mermaid
flowchart TD
    A["Browser CSV upload through n8n"] --> B["HTTP multipart to Docker-hosted FastAPI and Uvicorn"]
    B --> C["CSV reconciliation"]
    C --> D["openpyxl Excel workbook"]
    D --> E["n8n download for human review"]
```

- **Runtime:** Python 3.14, FastAPI and Uvicorn; a Docker image packages the
  API and Excel reporting service.
- **Input and logic:** three HTTP multipart CSV uploads contain work orders,
  technician reports and invoices. The API validates the files, selects
  completed hourly jobs older than 14 days, and reconciles posted amounts
  using decimal arithmetic. Flags require human review and do not establish debt.
- **Automation:** an n8n form sends the files to `POST /report` and returns
  the XLSX response as a binary download. The earlier JSON review workflow
  used JavaScript; the Excel branch removes that JSON-specific node because
  `POST /report` returns a file.
- **Reporting:** openpyxl generates **Executive Summary**, **Exceptions** and
  **Data Quality** worksheets. The exception queue includes review status and
  notes for the reviewer’s saved copy; rerunning does not preserve those edits.
- **Integration surfaces:** a local PowerShell `curl.exe` example exercises
  multipart upload, while the Dockerfile defines a Python 3.14 container and
  runs the automated tests during image build. These provide Windows and
  container paths for cross-environment validation.

### Synthetic change test

The sample contains 100 work orders, of which 84 meet the eligibility rule.
Only invoice `D001` changes between the two input sets: materials increase
from CHF 0 to CHF 115.

| Result | Original invoices | Corrected invoices |
|---|---:|---:|
| Matched | 66 | 67 |
| Missing invoices | 9 | 9 |
| Differences | 9 | 8 |
| Flagged for review | 18 | 17 |
| Source issues | 0 | 0 |

`W001` leaves the review list after the correction. The other 17 exception
records remain identical. The project owner supplied successful Docker build
logs showing 11 passing automated tests, successful n8n execution screenshots
and both generated Excel workbooks. The available test files contain 11 test
cases, and the source and synthetic sample files support the counts above.
Complete runtime reproduction requires API, reporting implementation and n8n
workflow files outside this portfolio repository.

## Privacy and design principles

- Local data processing
- No external API requirements
- Read-only treatment of input exports
- Explicit handling of ambiguous records
- Human investigation of exceptions
- Reproducible synthetic validation

## My role

I defined the business problem, established
reconciliation requirements, directed iterative
implementation, executed validation workflows,
reviewed failure cases and maintained the
version-controlled release process.

Development included AI-assisted code generation,
technical analysis and debugging, including for the automation prototype.
I retained responsibility for requirements, integration decisions, validation
and review of the resulting documentation.

## Current status

Version 0.5.0 is a working synthetic pilot.

The application has completed reproducible
installation and distribution verification.

Independent customer evaluation, production
compatibility and financial impact remain
unverified.

The workflow automation integration is a separate local prototype validated
with synthetic inputs. Its production readiness, customer performance and
financial impact remain unverified.

## Skills demonstrated

- Requirements analysis
- Python automation
- Data reconciliation
- Algorithmic optimization
- Data quality assurance
- Regression testing
- Failure-mode analysis
- Interactive reporting
- REST API development
- Docker containerization
- Workflow orchestration with n8n
- HTTP integration
- Automated Excel reporting
- Cross-environment validation
- Technical documentation
- Git release management

---

Developed by Anthony Rodriguez.
