# Project Record Instructions

## Purpose

This document defines the information required to create or update project records in the `project-origins` repository.

The goal is to maintain consistent, timestamped documentation establishing the independent origin of personal projects.

AI assistants may use this document to generate correctly formatted project records and identify which files must be created or updated.

---

## How to Use

When a new project appears, you can prompt an AI with something like:

> Using `project_record_instructions.md`, create the origin record for project X.

The AI should then:

- ask for the required inputs  
- generate `origin_declaration.md`  
- decide whether `invention_disclosure.md` is needed  
- identify that `repository_registry.md` must be updated  
- place files in `projects/<project-name>/`

---

# Repository Structure

Project records are stored using the following structure.

project-origins  
└ projects  
 └ project-name  
  ├ origin_declaration.md  
  └ invention_disclosure.md (optional)

Each project receives its own folder inside the `projects/` directory.

Example:

projects/ai-systems-lab/

---

# When a New Project Is Created

The following actions should occur when documenting a new project.

1. Create a new folder inside `projects/`
2. Create `origin_declaration.md`
3. Determine whether `invention_disclosure.md` is required
4. Update `repository_registry.md`

---

# Information Required for a Project Record

When creating a project record, the following information must be provided.

## Project Name

The name of the project.

## Creator Name

Full legal name of the project creator.

## Project Purpose

Short description explaining what the project is intended to do.

## Initial Concept Timeline

A brief history describing:

• when the idea first emerged  
• key early development steps  

## Development Environment

Description of the environment used for development, including:

• personal hardware  
• personal accounts  
• development tools  

## Employer Resource Use

Confirmation that the project was developed without:

• employer hardware  
• employer repositories  
• employer datasets  
• employer internal documentation  
• employer prompts or workflows  
• employer confidential information  

## Industry Scope

Description of the problem area or domain the project addresses.

## Repository Relationship

Identify the Git repository associated with the project if one exists.

---

# File Templates

## origin_declaration.md

Project Name — Origin Declaration

Creator  
Full legal name

Date of Origin Record  
Date

Project Name  
Project name

Project Purpose  
Brief explanation of the project and its goals.

Initial Concept Timeline  
Describe how the project idea emerged and early development milestones.

Development Environment  
Describe personal development environment and tools used.

Employer Resource Use  
Confirm that no employer hardware, repositories, datasets, internal documentation, prompts, workflows, or confidential information were used.

Industry Scope  
Describe the problem space the project addresses.

Repository Relationship  
Identify the repository associated with the project.

Recorded by  
Full legal name

Record Date  
Date

---

## invention_disclosure.md (Optional)

Create this document when the project contains a novel framework, system design, or methodology.

**Project Name — Invention Disclosure**

**Inventor**  
Full legal name

**Disclosure Date**  
Date

**Invention Title**  
Name of the concept or framework

**Summary**  
Short description of the invention.

**Problem Addressed**  
Explain the problem the invention solves.

**Proposed Solution**  
Describe the conceptual approach.

**Development Environment**  
Confirm development occurred using personal systems.

**Employer Resource Use**  
Confirm no employer resources were used.

**Disclosed by**  
Full legal name

**Disclosure Date**  
Date

---

# Registry Update Requirement

Whenever a new project repository is created, update the file `repository_registry.md` to include the repository name, purpose, and status.

---

# Goal

The purpose of this documentation system is to maintain consistent, timestamped records establishing the independent origin of personal projects.
