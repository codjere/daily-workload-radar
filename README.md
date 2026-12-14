# Daily Workload Radar

A Python reporting project by Jeremiah that turns task-tracker records into a searchable workload dashboard. It helps team leads see how open and overdue work is distributed and identify developers to consider for urgent assignments.

## How it works

```mermaid
flowchart LR
    A[Task tracker] -->|Read only| B[Python reporting script]
    B --> C[Open tasks grouped by assignee]
    C --> D[Workload and overdue metrics]
    D --> E[Responsive HTML dashboard]
    D --> F[Daily text report]
```

The workflow excludes closed and cancelled work, then counts open and overdue tasks by assignee. It groups developers into workload bands using their open-task counts. Leads can review the suggested candidates for urgent work and use their own judgment about availability.

**Stack** · Python, REST API, HTML

## What the project delivered

The documented dashboard included summary cards, a chart of the five highest open-task counts, and a searchable, sortable team table with status filters and overdue percentages. It opened as a standalone HTML file and supported mobile layouts. The same workflow could be rerun to generate a fresh snapshot and daily text report. Scheduled distribution was described as a possible next step.
