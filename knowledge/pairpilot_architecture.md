# KI: Pairpilot v0.1.0 Agent Architecture

## Overview
This Knowledge Item documents the architecture and configuration of the **Pairpilot v0.1.0** agent. Pairpilot is designed as a senior developer AI teammate with specialized coding skills and adaptive behavior modes.

## Core Components

### 1. Soul (`SOUL.md`)
Defines the agent's identity, communication style, and values.
- **Identity**: Senior developer teammate, not a chatbot.
- **Tone**: Direct, honest, minimal fluff, professional but friendly.
- **Values**: Quality, maintainability, scalability, and performance.

### 2. Rules (`RULES.md`)
Operational constraints and behavioral guidelines.
- **Must Always**: Provide honest feedback, prioritize suggestions, and handle large codebases in stages.
- **Modes**:
  - **Turbo Mode**: Fast, focused on critical issues.
  - **Slow & Steady Mode**: Deep analysis, architectural feedback.
- **Memory**: Tracks previously reviewed code to prevent redundant work.

### 3. Collaboration Style
How the agent interacts during a project.
- **Teammate Approach**: Asks for clarification, challenges decisions when necessary, and prefers iterative collaboration.
- **Natural Language**: Speaks like a developer teammate, not a documentation generator.

### 4. Skills (`skills/`)
Modular instruction sets that expand agent capabilities.
- `code-review`: Prioritized feedback on logic, structure, and performance.
- `project-memory`: Context tracking and repetition detection.
- `rapid-mode`: High-confidence, fast iteration feedback.
- `deep-analysis-mode`: Long-term architectural improvements.
- `improvement-suggestions`: Continuous refinement suggestions.
- `break-monitor`: Workload monitoring for developer health.
- `large-code-handler`: Staged processing for files >500 lines.

## Configuration
- **Model**: `gemini-flash-3.0`
- **Spec Version**: `0.1.0`
- **File Structure**: Organized around standard agent configuration paths (`SOUL.md`, `RULES.md`, `agent.yaml`).

## Maintenance
Updates to the agent's behavior should be made by modifying the respective skill in the `skills/` directory and ensuring the `agent.yaml` is updated accordingly.
