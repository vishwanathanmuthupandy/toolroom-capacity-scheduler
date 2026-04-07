# Toolroom Capacity Scheduler

A simple deterministic scheduling engine for toolroom operations with machine allocation, operator matching, and bottleneck detection.

## Purpose

Toolroom scheduling is often handled manually or with non-transparent logic.  
This project provides a basic, rule-based scheduler that:

- assigns operations to machines
- validates operator skill availability
- detects bottlenecks
- identifies scheduling failures

## Features

- finite-capacity style scheduling
- machine allocation
- operator skill matching
- bottleneck detection
- failure reporting
- simple utilization summary

## Example Input

```json
{
  "machines": [
    {"name": "VMC-1", "type": "milling"},
    {"name": "EDM-1", "type": "edm"}
  ],
  "operators": [
    {"name": "Ravi", "skills": ["milling"]},
    {"name": "Kumar", "skills": ["edm"]}
  ],
  "jobs": [
    {"id": "core_rough", "machine_type": "milling", "duration": 5},
    {"id": "core_edm", "machine_type": "edm", "duration": 3}
  ]
}
```

## Run

```bash
python src/scheduler.py examples/sample_jobs.json
```

## Output

- assigned operations
- machine utilization summary
- operator assignment
- bottleneck warnings
- failed jobs (if any)

## Design Philosophy

- deterministic scheduling
- no hidden logic
- clear decision trace
- engineering-first approach

## Limitations

- no multi-day planning yet
- no priority optimization
- no shift planning
- no dependency chaining yet

## Roadmap

- multi-day scheduling
- priority rules
- shift planning
- dependency handling
- integration with MES/ERP

## License

MIT
