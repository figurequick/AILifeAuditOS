# Document 016 — Database Schema Specification
## AILifeAuditOS™
## Version 1.0 — Enterprise Data Architecture & Persistence Layer
## Executive Edition
## Confidential

| Item | Value |
|---|---|
| Product | AILifeAuditOS™ |
| Organization | FigureQuick™ |
| Document ID | 016 |
| Version | 1.0 |
| Classification | Confidential |
| Status | Founder Review |
| Database Platform | Firestore |
| Cache Strategy | Optional |
| Architecture | Serverless |

## Executive Summary

This document defines the production database architecture required for AILifeAuditOS Version 1.

The schema is optimized for:

> Recommendation Traceability
> Trust Measurement
> Outcome Analysis
> Future AI Learning
> Scalability

Every database record must ultimately support answering:

> What recommendation was made?
> Why was it made?
> Did the user trust it?
> Did the user complete it?
> Did it help?

## Database Architecture

Platform — Primary:

> Google Firestore

Reasons:

> Serverless
> Automatic Scaling
> Native Cloud Run Integration
> Simple Analytics Integration
> Rapid MVP Development

Collection Architecture — Version 1 contains:

> users
> audits
> auditResponses
> situationModels
> recommendations
> explanations
> trustSurveys
> followUps
> outcomes
> analytics
> auditLogs
> systemMetrics

Relationship Overview:

> User
> └─ Audit
> └─ Audit Responses
> └─ Situation Model
> └─ Recommendation
> └─ Explanation
> └─ Trust Survey
> └─ Follow Ups
> └─ Outcomes

## Collection 01 — users

Purpose:

> Stores participant identity.

Document ID:

> userId

Schema:

```json
{
  "userId": "usr_xxx",
  "email": "user@example.com",
  "firstName": "John",
  "consentAccepted": true,
  "marketingConsent": false,
  "status": "active",
  "createdAt": "timestamp",
  "updatedAt": "timestamp"
}
```

Indexes:

> email
> createdAt
> status

## Collection 02 — audits

Purpose:

> Stores completed life audits.

Document ID:

> auditId

Schema:

```json
{
  "auditId": "audit_xxx",
  "userId": "usr_xxx",
  "auditVersion": "1.0",
  "status": "completed",
  "completionTimeSeconds": 231,
  "createdAt": "timestamp"
}
```

Indexes:

> userId
> createdAt
> status

## Collection 03 — auditResponses

Purpose:

> Stores question responses.

Document ID:

> responseId

Schema:

```json
{
  "responseId": "resp_xxx",
  "auditId": "audit_xxx",
  "questionCode": "FS-01",
  "questionText": "Do you have emergency savings?",
  "responseValue": "No",
  "responseType": "single_choice",
  "createdAt": "timestamp"
}
```

Indexes:

> auditId
> questionCode

## Collection 04 — situationModels

Purpose:

> Stores generated situation analysis.

Schema:

```json
{
  "situationId": "sit_xxx",
  "auditId": "audit_xxx",
  "highestRiskDomain": "Financial Stability",
  "highestOpportunityDomain": "Career Growth",
  "dominantConstraints": [],
  "dominantStrengths": [],
  "generatedAt": "timestamp"
}
```

Indexes:

> auditId
> highestRiskDomain

## Collection 05 — recommendations

Purpose:

> Stores generated recommendations.

Schema:

```json
{
  "recommendationId": "rec_xxx",
  "auditId": "audit_xxx",
  "category": "Financial Stability",
  "family": "Emergency Savings",
  "action": "Build a $1,000 Emergency Fund",
  "urgencyScore": 9,
  "impactScore": 9,
  "effortScore": 4,
  "successScore": 8,
  "totalScore": 8.2,
  "ruleVersion": "1.0",
  "status": "generated",
  "createdAt": "timestamp"
}
```

Allowed Statuses:

> generated
> viewed
> accepted
> started
> completed
> abandoned

Indexes:

> auditId
> category
> family
> status
> createdAt

## Collection 06 — explanations

Purpose:

> Stores recommendation explanations.

Schema:

```json
{
  "explanationId": "exp_xxx",
  "recommendationId": "rec_xxx",
  "why": "",
  "impact": "",
  "effort": "",
  "timeline": "",
  "expectedOutcome": "",
  "createdAt": "timestamp"
}
```

Constraint:

> 1 Recommendation → 1 Explanation

## Collection 07 — trustSurveys

Purpose:

> Stores trust validation results.

Schema:

```json
{
  "surveyId": "trust_xxx",
  "recommendationId": "rec_xxx",
  "trustScore": 5,
  "relevanceScore": 5,
  "intentToAct": "Yes",
  "createdAt": "timestamp"
}
```

Allowed Values:

> Yes
> Maybe
> No

Indexes:

> recommendationId
> trustScore
> intentToAct

## Collection 08 — followUps

Purpose:

> Tracks scheduled follow-up workflows.

Schema:

```json
{
  "followUpId": "fu_xxx",
  "recommendationId": "rec_xxx",
  "followUpType": "7_day",
  "scheduledFor": "timestamp",
  "status": "scheduled",
  "createdAt": "timestamp"
}
```

Types:

> 7_day
> 30_day

Statuses:

> scheduled
> sent
> completed
> expired

## Collection 09 — outcomes

Purpose:

> Stores recommendation outcomes.

Schema:

```json
{
  "outcomeId": "out_xxx",
  "recommendationId": "rec_xxx",
  "completionStatus": "completed",
  "outcomeScore": 5,
  "returnIntent": "Yes",
  "feedback": "",
  "finalStatus": "positive",
  "createdAt": "timestamp"
}
```

Completion Status:

> not_started
> started
> completed
> abandoned

Final Status:

> positive
> neutral
> negative

## Collection 10 — analytics

Purpose:

> Central reporting metrics.

Schema:

```json
{
  "metricId": "metric_xxx",
  "eventType": "audit_complete",
  "entityId": "audit_xxx",
  "timestamp": "timestamp",
  "metadata": {}
}
```

Event Types:

> audit_start
> audit_complete
> recommendation_generated
> recommendation_viewed
> trust_submitted
> followup_sent
> followup_completed
> outcome_recorded

## Collection 11 — auditLogs

Purpose:

> System traceability.

Schema:

```json
{
  "logId": "log_xxx",
  "entityType": "recommendation",
  "entityId": "rec_xxx",
  "action": "created",
  "performedBy": "system",
  "timestamp": "timestamp"
}
```

## Collection 12 — systemMetrics

Purpose:

> Application performance monitoring.

Schema:

```json
{
  "metricId": "sys_xxx",
  "endpoint": "/api/v1/recommendations",
  "responseTimeMs": 788,
  "statusCode": 200,
  "timestamp": "timestamp"
}
```

## Composite Firestore Indexes

Mandatory Production Indexes:

> recommendations — category + status
> recommendations — category + createdAt
> recommendations — family + createdAt
> audits — userId + createdAt
> trustSurveys — recommendationId + trustScore
> outcomes — recommendationId + finalStatus
> followUps — status + scheduledFor

## Data Lifecycle

Creation:

> User Starts Audit → Audit Created → Recommendation Created → Trust Recorded → Outcome Recorded

Data Retention:

> Recommendation Data: 24 Months Minimum
> Analytics Data: 36 Months
> Logs: 12 Months

## Security Model

Public Access:

> No direct Firestore access

All writes:

> API Only

Sensitive Fields — Encrypted at rest:

> Email
> User Identifiers

Prohibited Storage:

> Credit Cards
> Bank Accounts
> SSNs
> Medical Records
> Government IDs

## Performance Targets

| Collection | Target Query Time |
|---|---|
| audits | <150ms |
| recommendations | <150ms |
| trustSurveys | <150ms |
| outcomes | <150ms |
| analytics | <300ms |

## Future LifeOS Compatibility

Schema intentionally supports:

> Life Confidence
> Health Module
> Finance Module
> Learning Module
> Agent Layer
> Recommendation Intelligence

without major redesign.

## Certification Requirements

Database layer is certified when:

> 100% Entity Traceability
> 100% Relationship Integrity
> 0 Orphan Records
> 0 Recommendation Loss
> 0 Outcome Loss
> 0 Trust Record Loss

## Founder Directive

This database does not exist to store audits.

It exists to build the Recommendation Intelligence Asset.

Over time the most valuable data within AILifeAuditOS will be:

> Situation → Recommendation → Trust → Action → Outcome

That sequence becomes the proprietary intelligence foundation of future LifeOS products.

## Approval

FigureQuick™

AILifeAuditOS™

Document 016 – Database Schema Specification

Status: Draft v1.0

**Architecture Package Status: Complete ✅**

Next Required Document:

> 017 Development Roadmap

This roadmap should transform Documents 000–016 into a phased engineering and product delivery plan with milestones, dependencies, staffing assumptions, and release gates.
