# Design System Documentation: Design Tokens

## Overview

The design tokens form the foundation of our design system, providing consistent variables for colors, typography, spacing, and other visual elements across our applications.

### Recommended articles to read for better understanding
* [Understanding Design Tokens](https://github.com/harness/canary/wiki/Intro-to-Design-tokens)
* [Harness design tokens folder structure](https://github.com/harness/canary/wiki/Harness-Design-System-folder-structure)

## Folder Structure

### Root Files

- **`$metadata.json`**: Contains metadata information about the design token system
- **`$themes.json`**: Defines the themes available in the design system

### Brand

The `brand` folder contains brand-specific design tokens:

- JSON files for each brand (`Gitness.json`, `Harness.json`)
- These files define brand-specific primary colors.

### Breakpoint

The `breakpoint` folder defines responsive design breakpoints:

- Contains definitions for different screen sizes and viewport widths (desktop.json)
- Used for creating responsive layouts across different devices

### Components

The `components` folder contains design tokens specific to UI components:

- Organized by platform (`desktop`)
- Further organized into component categories (`base`)
- Includes tokens for common UI elements like buttons, inputs, badges, tags, and dropdown menus
- These tokens ensure consistent styling across all components in the system

### Core

The `core` folder contains the fundamental design tokens that form the basis of the design system:

- **colors_hex.json**: Color definitions in hexadecimal format (deprecated)
- **colors_lch.json**: Color definitions in LCH (Lightness, Chroma, Hue) format
- **dimensions.json**: Spacing, sizing, and other dimensional values
- **typography.json**: Font families, sizes, weights, and other typography-related tokens

### Mode

The `mode` folder contains theme variations for different visual modes:

- Organized into `dark` and `light` subfolders
- Each mode includes multiple variations:
  - Default mode
  - High contrast mode for accessibility
  - Dimmer mode for reduced brightness
  - Color blindness accommodations (deuteranopia, protanopia, tritanopia)
- These files ensure the design system is accessible to users with different visual needs

## Usage Guidelines

The design tokens in this system should be used as the source of truth for all visual elements in your applications. When developing components or layouts:

1. Always reference these tokens instead of hardcoding values
2. Use the appropriate token for the context (e.g., component-specific tokens for components)
3. Consider mode variations for proper accessibility support

This structured approach ensures consistency across all applications and makes it easier to update the design system globally when needed.