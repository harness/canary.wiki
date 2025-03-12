# Harness Design System Documentation

<img width="928" alt="image" src="https://github.com/user-attachments/assets/dd497d73-bdce-4446-9e7e-294efe767083" />


## Overview

The design tokens form the foundation of our design system, providing consistent variables for colors, typography, spacing, and other visual elements across our applications.

**### Design system links (read it in the same order for better understanding):**
> 
> ***Read these resources in sequence for a comprehensive understanding of the design system.*** **Each link builds upon concepts from the previous ones.**
* [Understanding Design Tokens](https://github.com/harness/canary/wiki/Intro-to-Design-tokens)
* [Harness design tokens folder structure](https://github.com/harness/canary/wiki/Harness-Design-System-folder-structure)
* [Building Design System](https://github.com/harness/canary/wiki/Building-Harness-Design-System)

## Usage Guidelines

The design tokens in this system should be used as the source of truth for all visual elements in your applications. When developing components or layouts:

1. Always reference these tokens instead of hardcoding values
2. Use the appropriate token for the context (e.g., component-specific tokens for components)
3. Consider mode variations for proper accessibility support

This structured approach ensures consistency across all applications and makes it easier to update the design system globally when needed.

> **⚠️ IMPORTANT NOTE:**
> 
> ***Do not update the design tokens manually.*** **The UX team will handle all token updates themselves.** The build process (`pnpm build:styles`) should only be run after the UX team has made their changes to the design tokens.