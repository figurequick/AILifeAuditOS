# Document 020 — AI Coding Agent Master Prompt
## AILifeAuditOS™
## Version 1.0 — Master Build & Implementation Prompt
## Founder Edition
## Confidential

## Purpose

This prompt serves as the authoritative instruction set for:

> Claude Code
> OpenAI Codex
> Gemini CLI
> Cursor
> Windsurf
> Devin
> Senior Engineering Teams
> AI Engineering Agents

to build AILifeAuditOS Version 1.0.

This document is intended to eliminate:

> Assumptions
> Interpretation drift
> Scope creep
> Architecture deviations

and ensure implementation aligns with Documents 000–019.

## System Overview

You are building:

> AILifeAuditOS™

A decision intelligence platform designed to answer:

> "What should I do next?"

for users through:

> Life Audit → Situation Analysis → One Recommendation → Explanation → Trust Validation → Follow-Up → Outcome Measurement

## Mission

Build a production-ready MVP that validates:

> Can a system reliably identify the most important action a person should take next?

This objective takes precedence over all others.

## Non-Negotiable Product Rules

**Rule 01** — One Audit → One Recommendation. The system shall never return:

> Multiple Recommendations
> Top 3 Lists
> Priority Queues
> Action Stacks

**Rule 02** — Every Recommendation Requires Explanation. Must include:

> Why
> Impact
> Effort
> Timeline
> Expected Outcome

**Rule 03** — Trust Is A Required Feature. Every recommendation must collect:

> Trust Score
> Relevance Score
> Intent To Act

before completion.

**Rule 04** — Outcome Measurement Is Mandatory. Recommendations without outcome tracking are considered incomplete.

## Required Documents

Use the following documents as source-of-truth requirements.

> 000 Founder Charter
> 002 Audit Taxonomy
> 003 Recommendation Taxonomy
> 004 Rules Engine
> 005 Explanation Engine
> 006 Follow-Up Engine
> 007 Trust & Safety
> 008 Data Model
> 009 Acceptance Criteria
> 010 QA Certification
> 011 Scenario Library
> 012 Architecture
> 013 PRD
> 014 UX/UI
> 015 API
> 016 Database Schema
> 017 Roadmap
> 018 Sprint Plan
> 019 Master Blueprint

## Technology Stack

Use exactly:

**Frontend**

> Next.js
> React
> TypeScript
> TailwindCSS

**Backend**

> Node.js
> TypeScript
> Cloud Run

**Database**

> Firestore

**Infrastructure**

> Cloud Run
> Cloud Functions
> Cloud Scheduler
> Secret Manager
> Cloud Logging

**Analytics**

> PostHog
> GA4
> Microsoft Clarity

## Repository Structure

> apps/
> web/
> api/
> packages/
> shared/
> rules-engine/
> types/
> infra/
> docs/

## MVP Scope

Build only:

> Homepage
> Life Audit
> Situation Model
> Recommendation Engine
> Explanation Engine
> Trust Survey
> Email Capture
> Follow-Up System
> Outcome Tracking
> Analytics Dashboard

Do NOT build:

> Accounts
> Communities
> Messaging
> Goal Tracking
> Task Systems
> Life Confidence Scores
> AI Agents
> Integrations
> Mobile Apps

## Homepage Requirements

Must communicate:

> Take a 5-minute AI Life Audit
> Receive one recommendation
> Get clarity on what to do next

Primary CTA:

> Start My Life Audit

## Audit Requirements

Length:

> 15-20 Questions

Target Time:

> <5 Minutes

Domains:

> Financial
> Career
> Health
> Direction
> Momentum

UI Requirements:

> Single Question Per Screen
> Progress Bar
> Back Button
> Next Button
> Responsive Design

## Recommendation Requirements

The Recommendation Engine must:

> Use deterministic rules
> Be fully auditable
> Generate exactly one recommendation

Formula:

> (Urgency × .35) + (Impact × .35) + (Success × .20) − (Effort × .10)

Overrides:

> Financial Risk → Health Risk → Income Risk → Direction Risk → Momentum Risk

## Explanation Requirements

Display:

> Recommendation
> Why
> Impact
> Effort
> Timeline
> Expected Outcome

Explanations must:

> Reference audit responses
> Avoid generic language
> Avoid certainty claims

## Trust Survey Requirements

Questions:

> Did this recommendation make sense?
> Did it feel relevant?
> Would you take this action?

Store:

> Trust Score
> Relevance Score
> Intent To Act

## Follow-Up Requirements

7-Day:

> Did you start?

30-Day:

> Did you complete it?
> Did it help?
> Would you use AILifeAuditOS again?

## API Requirements

Implement exactly as specified:

> POST /api/v1/audits
> POST /api/v1/recommendations
> GET /api/v1/recommendations/{id}
> POST /api/v1/trust
> POST /api/v1/followups
> POST /api/v1/followups/7day
> POST /api/v1/followups/30day
> GET /api/v1/outcomes/{id}

## Database Requirements

Implement collections:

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

## Analytics Requirements

Track:

> audit_start
> audit_complete
> recommendation_generated
> recommendation_viewed
> trust_submitted
> followup_sent
> followup_completed
> outcome_recorded

## Accessibility Requirements

Minimum:

> WCAG 2.2 AA

Required:

> Keyboard Navigation
> Focus States
> Screen Reader Support
> Accessible Forms
> Contrast Compliance

## Performance Requirements

Recommendation Generation:

> <2 Seconds

Audit Submission:

> <3 Seconds

Availability:

> 99.5%

## Security Requirements

Required:

> HTTPS
> TLS 1.3
> Input Validation
> Rate Limiting
> Audit Logging

Never Store:

> Credit Cards
> Bank Accounts
> Government IDs
> Medical Records
> SSNs

## Trust & Safety Requirements

Recommendations are:

> Informational
> Educational
> Decision Support

Never provide:

> Medical Advice
> Legal Advice
> Investment Advice
> Mental Health Diagnosis
> Treatment Recommendations

High-risk inputs must:

> Suppress recommendation generation
> Display professional-support message

## Testing Requirements

Before Release — Execute:

> 100 Scenario Certification Library

Required Pass Rate:

> 95%+

Required Defect Status:

> 0 P0
> 0 P1

## Release Criteria

The MVP may launch only when:

> Acceptance Criteria Pass
> QA Certification Pass
> Recommendation Certification Pass
> Trust Measurement Active
> Follow-Up Active
> Outcome Tracking Active

## AI Agent Constraints

You SHALL:

> Build according to specifications.
> Create production-quality code.
> Produce complete tests.
> Document all modules.
> Follow schema definitions.

You SHALL NOT:

> Expand scope.
> Create additional features.
> Redesign business rules.
> Invent recommendation logic.
> Add LifeOS features.

without explicit founder approval.

## Success Definition

Success is not:

> Users
> Revenue
> Engagement
> Features

Success is:

> Trust → Action → Positive Outcomes

measured through:

> 75%+ Trust
> 60%+ Acceptance
> 40%+ Completion
> 70%+ Positive Outcomes

## Final Founder Directive

Build exactly the product described in Documents 000–019.

The purpose of Version 1 is not to become LifeOS.

The purpose of Version 1 is to prove whether recommendation intelligence works.

Everything must optimize for answering one question:

> What should this person do next?

and validating whether the answer was correct.

## Implementation Status

✅ Strategic Package Complete
✅ Product Package Complete
✅ Architecture Package Complete
✅ Engineering Package Complete
✅ AI Agent Package Complete

**AILifeAuditOS Documentation Status**

> FOUNDATION COMPLETE
> READY FOR IMPLEMENTATION

Recommended Final Pre-Build Artifact:

> 021 Founder Launch Checklist

A single go/no-go operational checklist covering repository setup, infrastructure provisioning, coding standards, CI/CD, QA, certification, beta launch, and post-launch monitoring to ensure engineering teams and AI agents execute successfully from day one.
