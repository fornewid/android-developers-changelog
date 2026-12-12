---
title: https://developer.android.com/design/ui/cars/guides/foundations/customize-app
url: https://developer.android.com/design/ui/cars/guides/foundations/customize-app
source: md.txt
---

> Documentation index: https://developer.android.com/design/ui/cars/llms.txt

![Three media app screens with the same layout, each styled with different accent colors and different corner shapes for tabs, chips, and buttons.](https://developer.android.com/static/design/ui/cars/guides/foundations/customize-your-app-assets/image-352-13209.png) **Figure 1.** Examples of shape and color customization

## Overview

To build a unique brand identity in the driving experience, you can opt in to
custom styling instead of using default vehicle OEM theming.

Once you opt in to custom theming, you can customize component colors and
shapes to tailor the look and feel of your app.

Learn about the following customization topics:

- [Who handles what](https://developer.android.com/design/ui/cars/guides/foundations/customize-app.md.txt#who-handles-what)
- [Color](https://developer.android.com/design/ui/cars/guides/foundations/customize-app.md.txt#color)
- [Shape](https://developer.android.com/design/ui/cars/guides/foundations/customize-app.md.txt#shape)

> [!NOTE]
> **Note:** For more information about customization options for specific templates, see [Templates overview](https://developer.android.com/design/ui/cars/guides/templates/overview.md.txt).

*** ** * ** ***

## Who handles what

Although the system determines default layouts and styling, apps and vehicle
OEMs can customize specific aspects of the visual design.

| UI element | Library default | App customization | Vehicle OEM override |
|---|---|---|---|
| Geometry and layout | Material Design layouts based on screen size | Not customizable | Choose preset layouts, for example, tab orientation or cluster map display |
| Typography | Material Design font styles, sizes, and weights | Can supply text variants for different screen sizes | Not customizable |
| Color | Monochromatic base palette | Can customize palettes and colors across components | Not customizable |
| Component size | Standard sizes for standard components (switches, tabs, etc.) | Can select size variants (large or small) for icons or grids | Not customizable |
| Shape | Default corner radius values | Can apply predefined corner radius values | Not customizable |
| Images and iconography | Standard system icons (back button, loading spinner, etc.) | Apps can provide custom images and icons | Not customizable |

> [!NOTE]
> **Note:** Before applying styling updates in code, use the Car App Library (CAL) Figma design kit to explore how your visual elements map to library design tokens.

*** ** * ** ***

## Color

The default color palette in the Car App Library (CAL) is monochromatic.
![Light theme and dark theme grids of grayscale swatches labeled with color roles, including primary, secondary, tertiary, container, surface, outline, scrim, and shadow.](https://developer.android.com/static/design/ui/cars/guides/foundations/customize-your-app-assets/image-352-13218.png) **Figure 2.** Neutral palette color tokens in the CAL

> [!NOTE]
> **Note:** For more information about how color roles are used in CAL, see the [Material Design system](https://m3.material.io/styles/color/system/overview).

Color is divided into four categories, with the following customization rules:

| Category | Usage | App-themeable |
|---|---|---|
| Custom colors | Use for brand-specific elements outside the thematic palette, such as a custom play button | Yes |
| Accent colors | Use to emphasize foreground elements, such as primary, secondary, and tertiary items | Yes |
| Background colors | Use for backgrounds and low-emphasis screen areas | No |
| Container colors | Use as fill colors for foreground elements, such as buttons | Yes |

### Choose colors for your app

For most custom styling, you can choose from the following color options:

- **Provide up to two custom accent colors**: Include light and dark variants. Android Auto and Android Automotive OS (AAOS) apply these across active tab indicators, progress bars, and primary buttons.
- **Choose from four standard Android for Cars colors**: Review the standard color options (these options are subject to future updates).

### Follow color customization guidelines

When customizing colors for your app, follow these design rules:

- **Define accent colors**: Customize standalone UI components (such as high-visibility banners) by specifying distinct accent colors.
- **Maintain color contrast**: To ensure legibility while driving, interactive elements must meet a minimum color contrast ratio of 4.5:1 against their background, while non-interactive elements must meet a 3:1 ratio. Non-compliant colors fall back to the default monochromatic palette.
- **Support day and night themes**: Supply light and dark variants for every custom color to support system-wide theme switching on Android Auto and AAOS.

![The same media app home screen shown side by side in a light theme, with dark text on a light background, and a dark theme, with light text on a dark background.](https://developer.android.com/static/design/ui/cars/guides/foundations/customize-your-app-assets/image-347-12525.png) **Figure 3.** Examples of day and night themes

*** ** * ** ***

## Shape

To reflect your brand identity, you can customize components (such as tabs,
filter chips, condensed items, banners, and images or icons) using predefined
corner radius tokens from the Material Design system.

> [!NOTE]
> **Note:** All four corners of a component share the same radius value.

![Two versions of a media app library screen. On the left, the tab indicator, chips, cards, and buttons have rounded corners. On the right, the same components have square corners.](https://developer.android.com/static/design/ui/cars/guides/foundations/customize-your-app-assets/image-347-12518.png) **Figure 4.** Predefined corner radius tokens for rectangular components

> [!NOTE]
> **Note:** For more information about corner radius tokens, see [Shapes in the Material Design system](https://m3.material.io/styles/shape/corner-radius-scale).