# Understanding Design Tokens

Design tokens are named variables storing visual attributes that ensure cross-platform consistency in design systems.

Suggested tool to understand design token: [designtokens.fyi](https://designtokens.fyi/)

## Design Tokens:

Design tokens are a methodology for expressing design decisions in a platform-agnostic way. They serve as a single source of truth for our design system's visual properties such as:

- Colors
- Typography
- Spacing
- Sizing
- Border radii
- Animation durations
- And more...


## Why Use Design Tokens?

Design tokens help bridge the gap between design and development by:

1. **Maintaining consistency** across different platforms and products
2. **Scaling design systems** efficiently
3. **Simplifying updates** by changing values in a central location
4. **Facilitating communication** between designers and developers


# Understanding `$type` in Design Tokens

## What is `$type`?

In design token systems, `$type` is a metadata property that specifies the category or data type of a token. It provides semantic meaning to the token value and guides how the token should be processed, validated, and transformed for different platforms.

## Purpose of `$type`

The `$type` property serves several critical functions:

1. **Validation**: Ensures token values conform to expected formats
2. **Transformation**: Informs tools how to convert tokens for different platforms
3. **Categorization**: Groups related tokens together
4. **Documentation**: Clarifies the intended purpose of tokens
5. **IDE Support**: Enables auto-completion and validation in development tools

## Common `$type` Values

Design token systems commonly use these `$type` values:

### Visual Properties

- **`color`**: Color values in any format (HEX, RGB, HSL, LCH)
- **`dimension`**: Size values with units (px, rem, em)
- **`fontFamily`**: Font stack definitions
- **`fontWeight`**: Numerical or named font weights
- **`fontSize`**: Font size values with units
- **`lineHeight`**: Line height values (unitless or with units)
- **`letterSpacing`**: Letter spacing values
- **`borderRadius`**: Border radius values
- **`borderWidth`**: Border width values
- **`opacity`**: Opacity values (0-1 or percentages)

### Layout Properties

- **`spacing`**: Margin, padding, or general spacing values
- **`sizing`**: Width, height dimensions
- **`shadow`**: Box or text shadow values
- **`gradient`**: Gradient definitions

### Animation Properties

- **`duration`**: Time values for animations
- **`easing`**: Easing function definitions
- **`animation`**: Complete animation definitions

## Examples from our Design System

In our design token files, you can find various uses of `$type`:

### Color Type Example

```json
"colors": {
  "$type": "color",
  "pure": {
    "white": {
      "$value": "lch(100% 0 134.54)"
    }
  }
}
```

### Spacing Type Example

```json
"spacing": {
  "2": {
    "$type": "spacing",
    "$value": "8px"
  }
}
```

### Typography Type Example
```json
"tracking": {
  "normal": {
    "$type": "letterSpacing",
    "$value": "0em",
    "$description": "Default body text"
  }
}
```

### Nested `$type`
```json
"colors": {
  "$type": "color",  // Parent type applies to all children
  "brand": {
    "primary": {
      "$value": "lch(55.49% 81.78 25.67)"
    }
  }
}
```

# Understanding `$value` in Design Tokens

In design token systems, `$value` is a fundamental property that stores the actual value of a design token. It's one of the core properties in the Design Tokens Format (DTF) specification and plays a crucial role in how tokens are defined and referenced.

## What `$value` Represents

The $value property is what makes design tokens functional and usable across platforms. It holds the actual data or value assigned to a design token, which can be:

1. **Literal values**: Direct CSS values like colors, dimensions, or typography settings
```json
"white": {
  "$value": "lch(100% 0 134.54)"
}
   ```
2. References to other tokens: Creating a token hierarchy through aliasing
```json
"background-primary": {
  "$value": "{colors.pure.white}"
}
   ```
3. Mathematical operations: Computed values based on other tokens
```json
"spacing-large": {
  "$value": "{spacing.base} * 2"
}
```

## Examples from our Design System

Let's explore concrete examples from our existing design tokens folder:

### 1. Color Tokens

From `/design-tokens/core/colors_lch.json`:

```json
{
  "colors": {
    "$type": "color",
    "pure": {
      "white": {
        "$value": "lch(100% 0 134.54)"
      },
      "black": {
        "$value": "lch(2.44% 1.49 285.81)"
      }
    },
    "chrome": {
      "50": {
        "$value": "lch(98.27% 0.36 135.2)"
      },
      "100": {
        "$value": "lch(90.71% 0.38 284.93)"
      }
    }
  }
}

```

These color tokens define our palette, from pure colors to various shades. They can be referenced across the system, ensuring color consistency.

### 2. Typography Tokens

From `/design-tokens/core/typography.json`:

```json
{
  "tracking": {
    "tighter": {
      "$type": "letterSpacing",
      "$value": "-0.05em",
      "$description": "Very tight, display text"
    },
    "tight": {
      "$type": "letterSpacing",
      "$value": "-0.02em",
      "$description": "Headings"
    },
    "normal": {
      "$type": "letterSpacing",
      "$value": "0em",
      "$description": "Default body text"
    }
  }
}
```

### 3. Spacing Tokens

From `/design-tokens/core/dimensions.json`:

```json
{
  "spacing": {
    "0": {
      "$type": "spacing",
      "$value": "0px"
    },
    "1": {
      "$type": "spacing",
      "$value": "4px"
    },
    "2": {
      "$type": "spacing",
      "$value": "8px"
    }
  }
}
```

### 4. Component-Specific Tokens

From `/design-tokens/components/desktop/base/btn.json`:

```json
{
  "btn": {
    "size": {
      "sm": {
        "$type": "sizing",
        "$value": "{size.7}"
      },
      "default": {
        "$type": "sizing",
        "$value": "{size.8}"
      },
      "lg": {
        "$type": "sizing",
        "$value": "{size.10}"
      }
    },
    "gap": {
      "sm": {
        "$type": "spacing",
        "$value": "{spacing.1-half}"
      }
    }
  }
}
```

and more...


### References:
1. https://tr.designtokens.org/format/