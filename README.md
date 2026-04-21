# project-origins

A documentation system for establishing the independent origin of personal software projects.

This repository maintains contemporaneous records that separate personal work from employer work — including project origin declarations, invention disclosures, development environment statements, and a registry of personal repositories.

## Why This Exists

Employment agreements often include IP assignment clauses that can be interpreted broadly. This repository creates a clear, timestamped record showing that your personal projects were:

- conceived independently
- built on personal hardware and accounts
- developed outside employer infrastructure and responsibilities

## Repository Structure

```
project-origins/
├── README.md
├── independent_creation_principles.md   # Your guiding principles
├── origin_tracking_policy.md            # Policy for what gets documented
├── development_environment.md           # Your personal dev environment record
├── repository_registry.md               # Registry of your personal repos
├── record_history.md                    # Log of when records were added
├── project_record_instructions.md       # How to create new project records (AI-friendly)
└── projects/
    └── <project-name>/
        ├── origin_declaration.md        # Required for every project
        └── invention_disclosure.md      # Optional — for novel frameworks/systems
```

## Getting Started

1. **Fill in the root documents** — update `development_environment.md`, `independent_creation_principles.md`, and `repository_registry.md` with your information.
2. **Document each personal project** — for every project, create a folder under `projects/` and add an `origin_declaration.md`.
3. **Add an invention disclosure** if the project contains a novel framework, methodology, or system design worth calling out explicitly.
4. **Keep records current** — update `repository_registry.md` when you create new repos and append to `record_history.md` when you add new records.

## Using AI to Generate Records

`project_record_instructions.md` is written so an AI assistant can help you. Prompt it like:

> Using `project_record_instructions.md`, create the origin record for my project [X].

The AI will ask for the required inputs and generate correctly formatted files.

## Example Project

See `projects/example-project/` for a filled-in sample you can use as reference.
