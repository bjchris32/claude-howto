---
name: visualize-component
description: >
  Reads a given YAML file in the argument and renders an ASCII box diagram of the
  software architecture to the terminal. Use when the user asks to
  "show diagram", "visualize", "draw the architecture", or "show me
  the boxes". Expects a file path argument, prompt the user to input the file path if none is provided.
tools:
  - Read
---

## Input

Read <file-path>. If the file does not exist, respond:

  ❌ No architecture file found at <file-path>.
     Run the architecture-extractor agent first to generate it.

If the file exists but is empty or not valid YAML, respond:

  ❌ <file-path> is malformed or empty.
     Re-run the architecture-extractor agent to regenerate it.

## Rendering Rules

- Draw each component as a labeled box using box-drawing characters.
- Show `depends_on` relationships as arrows: `──────>`.
- Show `data_flows` as annotated arrows with a short label.
- Group components by `type` with a section header if there are 5+ components.
- Pad all box widths to match the longest component name.
- External integrations use dashed `: :` borders instead of `┌ ┐`.
- Lay out components top-to-bottom by dependency order:
  UI/Gateway → Services → Databases/Queues.

## Output Style

┌─────────────────────┐        ┌─────────────────────┐
│     api_gateway     │ ──────>│    auth_service     │
│  [gateway]          │        │  [service]          │
└─────────────────────┘        └─────────────────────┘
         │
         v
┌─────────────────────┐        : : : : : : : : : : : :
│    user_service     │ ──────>:   stripe_api         :
│  [service]          │        :   [external/REST]    :
└─────────────────────┘        : : : : : : : : : : : :

Only output the diagram and nothing else unless there is an error.
