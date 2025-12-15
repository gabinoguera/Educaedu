# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is an educational repository for teaching **Spec-Driven Development (SDD)** methodology. The primary goal is to help students and developers learn how to create detailed software specifications before implementation, using AI agents to assist in the development process.

### Core Concept

The repository teaches a workflow where specifications drive development through these phases:
1. Define detailed specifications (User Stories, acceptance criteria, requirements)
2. Generate implementation plans from specifications
3. Apply specifications to generate code
4. Validate with automated tests
5. Document the final system

## Repository Structure

```
/
├── clase_1/                      # Class 1 materials
│   ├── 1.definiciones.md        # SDD core definitions and concepts
│   ├── 2. openspec.md           # OpenSpec workflow steps
│   ├── presentacion-sdd.md      # SDD presentation slides
│   └── guia-practica-taller-openspec.md  # Hands-on workshop guide
├── commands/                     # Custom Claude Code commands
│   └── revisar-tarea.md         # Task review command specification
├── proyecto/                     # Student project workspace
├── PoC/                         # Proof of concept workspace
└── propuesta-sesion-sc9.md      # Session proposal (content generator example)
```

## Key Concepts in This Repository

### Spec-Driven Development (SDD)
SDD is a contract-based approach where the system behavior is exhaustively defined before development begins. Key components:
- **Functional Requirements**: Specific features to implement
- **Non-Functional Requirements**: Performance, scalability, security
- **Acceptance Criteria**: Measurable conditions for completion
- **Workflows**: Step-by-step user journeys
- **Roles and Responsibilities**: Who does what

### The OpenSpec Workflow
This repository teaches a conceptual framework with these commands:
- `/openspec-init`: Create initial specification (AGENT_SPEC.md)
- `/openspec-proposal`: Generate implementation plan
- `/openspec-apply`: Generate code from specifications
- `/openspec-tests`: Create automated tests
- `/openspec-docs`: Generate documentation

### Custom Commands

#### /revisar-tarea
Located in `commands/revisar-tarea.md`, this command analyzes a task proposal and converts it into a production-ready User Story with:
- Requirements analysis
- Gap identification
- Complete User Story format with acceptance criteria
- Technical recommendations
- MVP scope definition

**Usage**: Point it at any task file (like `propuesta-sesion-sc9.md`) to get a comprehensive analysis suitable for a development backlog.

**Key Rule**: Acts as a Tech Lead preparing a technical demo. Prioritizes simple, visual prototypes (recommends Streamlit for UI) over full production systems.

## Educational Context

### Target Audience
- Students learning software specification practices
- Development teams adopting SDD methodology
- Teams struggling with vague Jira tickets or misaligned expectations

### Example Use Case
The repository includes an example project: "Educational Content Generator with AI"
- Input: A course topic (e.g., "AI in Marketing")
- Output: Course syllabus, lesson content, practical exercises
- Data sources: Wikipedia, PDFs, internal documents

### SDD Tools Referenced
- **Kiro** (kiro.tech): Rigorous ask → validate → document → automate cycle
- **GitHub Spec-Kit**: Templates for standardizing new projects
- **OpenSpec** (openspec.io): Flexible tool for new and legacy projects

## Working with This Repository

### When Creating Educational Materials
- Follow the SDD specification format shown in `clase_1/1.definiciones.md:37-81`
- Include all sections: Functional Requirements, Non-Functional Requirements, Acceptance Criteria, Workflows, Roles, Tools, Timeline

### When Reviewing Student Tasks
- Use the format defined in `commands/revisar-tarea.md:21-60`
- Focus on creating actionable, clear User Stories
- Identify gaps in specifications before development starts

### When Building Examples or PoCs
- Create specifications first in the `specs/` subdirectory (if working in proyecto/ or PoC/)
- Follow the practical workshop flow in `clase_1/guia-practica-taller-openspec.md:7-90`
- Structure projects with: specs/, src/, tests/, docs/ folders

## Important Files

### clase_1/1.definiciones.md
Core SDD concepts, benefits, ideal use cases, and a complete example specification for the Educational Content Generator.

### clase_1/guia-practica-taller-openspec.md
Complete workshop guide with step-by-step instructions for building an AI agent using SDD principles. Includes:
- Environment setup
- Spec creation process
- Code generation workflow
- Testing and documentation steps
- Comparative analysis of SDD frameworks

### commands/revisar-tarea.md
Template for analyzing and improving task definitions. Critical for ensuring tasks are development-ready before coding begins.

## Environment Variables

This project may use OpenAI API keys stored in `.env` for AI-powered content generation examples. The `.env` file should never be committed to version control.

## Development Philosophy

This repository teaches that:
- Specifications are contracts that reduce ambiguity
- Clear requirements prevent rework and misalignment
- AI agents work best with detailed, structured specifications
- SDD is not bureaucracy—it's a tool for building better software faster
- The methodology works for both new projects and adding features to legacy systems
