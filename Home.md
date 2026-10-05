Welcome to the incident-investigator wiki!
# Incident Investigator — V1 Development Guide

## AI Safety Intelligence for Industrial Operations

### Understand incidents. Find the evidence. Prevent recurrence.

Incident Investigator is the first product in our AI Safety Intelligence
platform for industrial operations.

The V1 focuses on one core workflow:

# RECONSTRUCT → VERIFY → REPORT → LEARN

The goal is to help industrial safety teams understand how a workplace
incident unfolded, verify important observations against video evidence,
create a structured investigation report, and preserve the investigation
as safety intelligence.

---

# 1. V1 Objective

The first version will allow a user to:

1. Create an investigation
2. Enter incident information
3. Upload incident video
4. Process the video
5. Detect people and relevant equipment
6. Track people and equipment through time
7. Analyse movement and interaction
8. Reconstruct activity around the incident
9. Build a BEFORE / DURING / EVENT / AFTER timeline
10. Link observations to exact video timestamps
11. Replay the reconstructed activity sequence
12. Ask questions about the incident
13. Review AI observations
14. Generate an investigation report
15. Save the investigation as structured data

---

# 2. V1 Core Experience

The most important V1 experience is:

## Activity Reconstruction

Example:

### BEFORE

14:29:42 — Worker enters loading zone  
[View Evidence]

14:30:08 — Worker approaches pallet  
[View Evidence]

14:30:37 — Worker moves through operating area  
[View Evidence]

### DURING

14:30:51 — Forklift enters operating area  
[View Evidence]

14:31:02 — Worker and forklift trajectories converge  
[View Evidence]

### EVENT

14:31:05 — Potential near-miss identified for review  
[View Evidence]

### AFTER

14:31:09 — Worker moves away from equipment path  
[View Evidence]

The investigator can then select:

## ▶ Play Activity Reconstruction

The system plays the relevant evidence clips in chronological order.

---

# 3. Evidence-Linked AI

Every important AI observation should be verifiable.

The system follows:

AI Observation

↓

Timestamp

↓

Video Evidence

↓

Human Verification

Every observation should provide:

- Description
- Timestamp
- Evidence
- Confidence where appropriate
- Investigator status

Investigator actions:

- Confirm
- Edit
- Reject
- Add Note

AI does not make the final investigation decision.

---

# 4. Main Product Screens

## Screen 1 — Dashboard

Show:

- Total Investigations
- Under Review
- Completed
- Recent Investigations

Main action:

[+ New Investigation]

---

## Screen 2 — New Investigation

Fields:

- Incident Name
- Incident Type
- Location
- Date
- Approximate Event Time
- Description
- Video Upload

Action:

[Start Investigation]

---

## Screen 3 — Investigation Workspace

This is the most important screen.

### Video Player

Show:

- Video
- Current timestamp
- Evidence markers
- Playback controls

### Ask the Incident

Allow natural-language questions.

Example:

"What happened before the near-miss?"

### Activity Reconstruction

BEFORE

DURING

EVENT

AFTER

Every observation includes:

Timestamp + View Evidence

### Investigator Actions

- Confirm
- Edit
- Reject
- Add Note
- View Evidence
- Play Activity Reconstruction
- Generate Report
- Mark Reviewed

---

# 5. V1 Technical Architecture

## Frontend

Next.js + TypeScript

Responsibilities:

- Dashboard
- Investigation forms
- Video player
- Timeline
- Activity Replay
- Evidence viewer
- Investigation questions
- Report interface

---

## Backend

Python + FastAPI

Responsibilities:

- Investigation API
- Video upload
- Video processing
- AI pipeline
- Evidence retrieval
- Investigation queries
- Reporting
- Authentication

---

## Database

PostgreSQL

Core entities:

- users
- organisations
- investigations
- videos
- detected_entities
- tracks
- activity_events
- evidence
- observations
- investigator_reviews
- reports

---

## Video Processing

FFmpeg + OpenCV

Responsibilities:

- Video metadata
- Frame extraction
- Clip generation
- Timestamp handling
- Evidence clips

---

## Computer Vision

Initial capabilities:

- Person detection
- Forklift detection
- Vehicle detection
- Relevant object detection
- Tracking
- Basic pose estimation
- Movement analysis
- Trajectory analysis

---

# 6. AI Pipeline

The initial pipeline is:

Video

↓

Frame / Clip Processing

↓

Person + Equipment Detection

↓

Tracking

↓

Pose / Movement

↓

Trajectory

↓

Interaction

↓

Activity Events

↓

Temporal Reconstruction

↓

Evidence Retrieval

↓

AI Investigation

↓

Human Review

---

# 7. Activity Intelligence Direction

The longer-term technical direction is:

Video / RGB

+

Pose / Skeleton

+

Human Motion

+

Trajectory

+

Human-Object Interaction

+

Human-Equipment Interaction

+

Temporal Information

+

Language / Context

↓

## Multimodal Human Activity Intelligence

↓

Understand

↓

Reconstruct

↓

Reason

↓

Investigate

↓

Evidence

↓

Learn

---

# 8. Development Milestones

## M1 — Investigation Foundation

Build:

Create Investigation
→ Upload Video
→ Save
→ Open
→ Play Video
→ Accurate Timestamp

This is the FIRST development milestone.

---

## M2 — Detection

Detect:

- People
- Forklifts
- Vehicles
- Relevant objects

---

## M3 — Tracking

Track people and equipment through the video.

---

## M4 — Movement & Interaction

Analyse:

- Movement
- Trajectories
- Person/equipment interaction

---

## M5 — Activity Reconstruction

Generate:

BEFORE → DURING → EVENT → AFTER

---

## M6 — Activity Replay

Automatically play the relevant evidence clips in chronological order.

---

## M7 — Evidence-Linked AI

Connect observations directly to supporting video.

---

## M8 — Ask the Incident

Allow evidence-grounded natural-language investigation.

---

## M9 — Reporting

Generate a human-reviewable investigation report.

---

## M10 — Learn

Store completed investigations as structured incident intelligence.

---

# 9. First Coding Task

DO NOT start by building the entire AI platform.

Start with:

## Milestone 1 — Investigation & Video Foundation

Required functionality:

- Create investigation
- Enter incident details
- Upload MP4
- Save investigation
- Display investigation on dashboard
- Open investigation
- Play uploaded video
- Display accurate timestamp
- Save investigation status

### Acceptance Criteria

A user can:

Create Investigation

↓

Upload Video

↓

Return to Dashboard

↓

Open Investigation

↓

Play Video

↓

See Accurate Timestamp

If this works, Milestone 1 is complete.

---

# 10. V1 Development Principle

Do not build every industrial safety feature.

The first objective is to make one workflow exceptional:

# RECONSTRUCT → VERIFY → REPORT → LEARN

The strongest V1 experience should be:

> Upload an incident video and quickly understand how the incident unfolded,
> with every important observation connected to evidence.

---

# 11. Product Mission

## Make human activity understandable to AI and useful to organisations.

---

# 12. Long-Term Vision

# Intelligence for the Physical World.