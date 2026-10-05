# Collected Coding standards

## Introduction

### Purpose

This is to have a central place for coding standards.

This is formated for use with LLM, just copy the 'Coding standars' section in to the llm guide document.

## Coding standards

### Comment guidelines

- Prioritize Self-Documenting Code First
  - Make code readable by design: The primary vehicle for communication is clean, well-structured code with descriptive, meaningful variable and function names.
  - Do not excuse bad code: Comments must never be used to mask or explain poorly written or overly clever code; unreadable code should be rewritten rather than commented.
- Avoid Redundant and Obvious Comments
  - Omit obvious explanations: Avoid commenting on self-explanatory statements or line-by-line syntax (such as commenting `i = i + 1; // Add 1 to i`).
  - Reduce visual clutter: Line-by-line commenting and closing-brace tags add visual noise, increase reading time, and create maintenance overhead without providing useful information.
- Explain the purpose," Not the What or How
  - Focus on intent and context: Comments should explain the reasoning, business logic, or specific requirements behind the code rather than merely summarizing what the code does.
  - Complement the code: Executable code clarifies what action is occurring, so comments should justify non-obvious design choices, performance considerations, or API constraints.
- Keep Comments Concise, Clear, and Direct
  - Be brief and focused: Write brief, simple, and direct comments that explain necessary details without overwhelming the reader or using unnecessary jargon.
  - Maintain proper structure: Write in complete, grammatically correct sentences using clear, professional language.
  - Dispel confusion: Ensure comments clarify the codebase rather than causing confusion through jokes, obscure references, or ambiguous remarks.
- Clarify Complex, Non-Obvious, or Unidiomatic Logic
  - Explain complex algorithms: Use comments to break down intricate logic, algorithmic choices, performance trade-offs, or mathematical formulas.
  - Document unidiomatic choices: Provide explanations for non-standard code or workarounds so other developers do not mistakenly alter or "optimize" necessary logic.
- Document Assumptions, Preconditions, and Edge Cases
  - State requirements explicitly: Clearly list any preconditions, system state expectations, or environment assumptions required for code execution.
  - Outline parameters and edge cases: Document expected parameters, return values, thrown exceptions, and boundary condition handling.
- Include External Links and Attribution
  - Link to specifications and issue trackers: Add references to RFC standards, design documentation, or bug tracker issue numbers when applying bug fixes or implementing specific requirements.
- Maintain Style Consistency Across the Codebase
  - Follow unified conventions: Establish and maintain a consistent commenting style, typography, and formatting structure throughout the project.
  - Respect language-specific guidelines: Align documentation formats with established language or organizational standards (such as Effective Dart or PEP 8).

