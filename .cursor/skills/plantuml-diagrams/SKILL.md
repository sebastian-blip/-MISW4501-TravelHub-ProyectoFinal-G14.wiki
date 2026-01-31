---
name: plantuml-diagrams
description: Create PlantUML diagrams (entity diagrams and Gantt charts) and generate PNG images using Kroki.io. Use when the user asks to create diagrams, entity models, Gantt charts, or mentions PlantUML.
---

# PlantUML Diagrams with Kroki.io

## Quick Start

Generate PNG from `.puml` files using Kroki.io:

```bash
curl -s -X POST https://kroki.io/plantuml/png --data-binary @diagram.puml -o diagram.png
```

**CRITICAL**: Kroki.io has a ~1000 byte limit. Keep `.puml` files under 1000 bytes or you'll get "Error 400".

## Entity Diagrams

```plantuml
@startuml
entity "EntityName" as entity_name {
  * id : UUID <<PK>>
  --
  field_name : type
  created_at : timestamp
}

entity_name ||--o{ other_entity : "relationship"
@enduml
```

## Gantt Charts with Colors

```plantuml
@startgantt
scale 3
title Project Schedule
Project starts 2026-02-01

[Sprint 1] as [S1] lasts 14 days
[Sprint 2] as [S2] starts at [S1]'s end and lasts 14 days

[Task Name] as [T1] lasts 14 days
[T1] is colored in LightBlue

[Task 2] as [T2] starts at [S1]'s end and lasts 14 days
[T2] is colored in LightGreen

legend right
  Blue=S1 Green=S2
end legend
@endgantt
```

### Available Colors
`LightBlue`, `LightGreen`, `Salmon`, `Plum`, `Gold`, `Coral`

## Workflow

1. Create `.puml` file in `diagramas/` folder
2. Check file size: `wc -c diagram.puml` (must be < 1000)
3. Generate PNG: `curl -s -X POST https://kroki.io/plantuml/png --data-binary @diagram.puml -o diagram.png`
4. Verify: `file diagram.png` (should say "PNG image data")

## Troubleshooting

If `file diagram.png` returns "ASCII text":
- The `.puml` file is too large (>1000 bytes)
- Shorten task names
- Remove legend or use shorter legend text
- Use shorter aliases
