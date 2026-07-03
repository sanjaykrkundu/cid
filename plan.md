# Android Camera HAL Autonomous Static Analysis Fixing System

## Project Goal

Develop a fully autonomous AI-powered system that continuously monitors static analysis issues for the Android Camera HAL codebase, generates safe fixes, validates them, builds the project, creates Perforce changelists, raises code reviews, and tracks the complete lifecycle of every issue.

The entire system must run locally within the company network.

No source code or confidential information may be uploaded to external services.

---

# Project Objectives

The system should:

* Fetch static analysis issues from a REST API.
* Track every issue locally.
* Prevent duplicate work.
* Automatically group related issues.
* Allow one review to resolve multiple CIDs.
* Generate implementation plans before modifying code.
* Fix issues using an AI coding agent.
* Build the Android Camera HAL.
* Verify the fix.
* Create Perforce changelists.
* Raise review requests.
* Track complete history.
* Learn from previous fixes.
* Provide a dashboard showing current progress.

---

# Environment

## Source Control

Perforce

## IDE

VSCode

## AI

Local LLM

## Operating System

Linux or Windows

## Database

SQLite

## Build System

Android Build System

## Static Analysis

REST API returning JSON containing CIDs.

---

# High Level Architecture

```
                        Static Analysis API
                               │
                               ▼
                     Synchronization Service
                               │
                               ▼
                         SQLite Database
                               │
        ┌──────────────┬──────────────┬───────────────┐
        │              │              │               │
        ▼              ▼              ▼               ▼
 Workflow Engine   Knowledge DB   Dashboard API   Scheduler
        │
        ▼
  Autonomous AI Pipeline
        │
 ┌──────┼───────────┬───────────┬────────────┐
 ▼      ▼           ▼           ▼            ▼
Planner Coder   Reviewer    Builder     Perforce
```

---

# Core Philosophy

The Workflow Engine controls everything.

The AI never owns workflow state.

The SQLite database is the single source of truth.

Every external operation is executed through small CLI commands.

The AI only performs reasoning and coding.

---

# Major Components

## 1. SQLite Database

Purpose

Maintain complete project state.

Tables

* cids
* fix_groups
* reviews
* workflow
* prompts
* events
* builds
* knowledge
* settings

---

## 2. Workflow Engine

Responsible for

* scheduling
* retries
* state transitions
* progress tracking
* recovery
* stopping duplicate work

The workflow should be deterministic.

---

## 3. AI Planner

Responsibilities

* Understand CID
* Read source code
* Read guidelines
* Find similar fixes
* Produce implementation plan

No code generation.

Only planning.

---

## 4. AI Coding Agent

Responsibilities

* Implement plan
* Modify minimum required files
* Follow Android Camera HAL coding guidelines

---

## 5. AI Reviewer

Responsibilities

Review generated patch.

Verify

* null safety
* resource management
* thread safety
* memory
* Android style
* logging
* performance

---

## 6. Build Agent

Responsibilities

Execute Android build.

Collect logs.

Retry once.

Report failures.

---

## 7. Verification Agent

Responsibilities

Run static analysis.

Verify

Original CID removed.

No equivalent issue remains.

No new critical issue introduced.

---

## 8. Perforce Agent

Responsibilities

Create changelist.

Populate description.

Submit review.

Track review ID.

---

## 9. Dashboard

Show

Current progress

Issue states

Reviews

Metrics

History

Knowledge

Failures

---

# Workflow

```
Sync

↓

Select Next Issue

↓

Group Related CIDs

↓

Understand

↓

Plan

↓

Implement

↓

Review

↓

Build

↓

Verify

↓

Create CL

↓

Raise Review

↓

Update Database

↓

Repeat
```

---

# CID Lifecycle

```
NEW

↓

ANALYZING

↓

PLANNING

↓

CODING

↓

REVIEWING

↓

BUILDING

↓

VERIFYING

↓

READY

↓

REVIEW_CREATED

↓

MERGED

↓

DONE
```

Failure states

```
BUILD_FAILED

VERIFY_FAILED

AI_FAILED

NEEDS_HUMAN
```

---

# CID Grouping

Multiple CIDs may represent the same root cause.

Example

```
CID 100

CID 102

CID 105
```

All caused by

Missing nullptr validation.

One review should fix all three.

SQLite stores

FixGroup

↓

Members

↓

Review

↓

All CIDs linked.

---

# Duplicate Prevention

Every issue receives a fingerprint.

Fingerprint generated from

* checker
* file
* function
* normalized root cause

If fingerprint already exists

Reuse existing FixGroup.

Never create duplicate reviews.

---

# Knowledge Base

Every merged review becomes knowledge.

Store

* CID
* Root cause
* Files changed
* Diff summary
* Review
* Build result
* Reviewer comments
* Lessons learned

Future issues search this knowledge first.

---

# CLI Design

The AI never directly performs database or Perforce operations.

Instead it executes CLI commands.

Examples

```
camera-ai sync

camera-ai next

camera-ai status analyzing

camera-ai build

camera-ai verify

camera-ai p4 create-cl

camera-ai review create

camera-ai complete
```

All commands should return structured JSON.

Example

```
{
  "success": true,
  "group_id": 15,
  "status": "BUILDING",
  "message": "Build completed."
}
```

Never return free-form text intended for parsing.

---

# Directory Structure

```
camera-ai/

    .cline/

        workflows/

        skills/

        guidelines/

    scripts/

    cli/

    database/

    knowledge/

    prompts/

    config/

    dashboard/

    logs/

    workspace/

    tests/
```

---

# Configuration

Configurable values

* API endpoint
* API token
* Build command
* Workspace path
* Perforce settings
* Review template
* Parallel workers
* Retry counts
* Database path

Stored in JSON or YAML.

---

# Dashboard Features

Home

* New issues
* Active fixes
* Build failures
* Reviews
* Success rate

Issue Details

* CID
* Checker
* File
* Function
* Review
* Status
* Timeline

Review Details

* Changelist
* Diff
* Build
* Review URL

Knowledge

* Search previous fixes
* Similar issues
* Root causes

Metrics

* AI success rate
* Build success
* Average fix time
* Top checkers
* Most problematic files

---

# Event Logging

Every action generates an event.

Examples

Planning started

Patch generated

Build passed

Verification failed

Review created

Review merged

Timeline must be available for every CID.

---

# Safety Rules

Never

* Disable warnings
* Suppress issues without justification
* Modify unrelated code
* Submit failing builds
* Ignore verification
* Skip review
* Delete generated code unless required
* Modify files outside the planned scope

---

# AI Prompt Strategy

Planner Prompt

Input

* CID
* Code
* Previous fixes
* Guidelines

Output

* Root cause
* Plan
* Risk

Coder Prompt

Input

* Plan
* Workspace
* Relevant files

Output

* Code changes

Reviewer Prompt

Input

* Diff
* Guidelines

Output

* Approval
* Required improvements

---

# Long-Term Learning

Every completed review updates the knowledge base.

Future fixes should retrieve similar historical examples before planning.

This enables progressively better fixes over time without retraining the LLM.

---

# Future Enhancements

* Parallel workers
* Multiple workspaces
* Distributed execution
* Automatic regression testing
* Embedding-based similarity search
* RAG over previous reviews
* Human approval queue
* Slack/Mattermost notifications
* CI integration
* Automatic merge after approval

---

# Implementation Phases

## Phase 1

Foundation

* Project structure
* SQLite
* CLI
* Logging
* Configuration

## Phase 2

Static Analysis

* API sync
* CID tracking
* Grouping
* Status management

## Phase 3

AI

* Planner
* Coding agent
* Reviewer
* Prompt management

## Phase 4

Verification

* Build
* Static analysis
* Retry
* Reporting

## Phase 5

Perforce

* Workspace
* Changelists
* Review creation

## Phase 6

Dashboard

* Backend
* Frontend
* Metrics
* Search

## Phase 7

Knowledge

* Historical fixes
* Similarity search
* Learning from merged reviews

---

# Design Principles

1. SQLite is the single source of truth.
2. Every operation must be resumable after interruption.
3. AI performs reasoning only; deterministic operations are delegated to CLI commands.
4. Every workflow step must be logged.
5. Every state transition must be recoverable.
6. All external systems must be accessed through well-defined interfaces.
7. The system must be fully offline except for approved internal services such as the static analysis API and Perforce.
8. The architecture should allow replacing the AI model without changing the workflow engine.
9. Every completed review should improve future fixes through the knowledge base.
10. Reliability and traceability take priority over speed.
