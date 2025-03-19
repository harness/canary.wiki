## Folder Structure

Design tokens are organized in a structured manner within the `packages/core-design-system/design-tokens` folder.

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
