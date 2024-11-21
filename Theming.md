- [Home](Home)

# What is theming?
Angular Material's theming system lets you customize base, color, typography, and density styles for components in your application. The theming system is based on Google's [Material Design](https://material.io/design/material-theming/overview.html) specification.

This document describes the concepts and APIs for customizing colors. For typography customization, see [Angular Material Typography](https://material.angular.io/guide/typography). For guidance on building components to be customizable with this system, see [Theming your own components](https://material.angular.io/guide/theming-your-components).

# Sass
Angular Material's theming APIs are built with [Sass](https://sass-lang.com/). This document assumes familiarity with CSS and Sass basics, including variables, functions, and mixins.

You can use Angular Material without Sass by using a pre-built theme, described in [Using a pre-built theme](https://material.angular.io/guide/theming#using-a-pre-built-theme) below. However, using the library's Sass API directly gives you the most control over the styles in your application.

# Variables

| Variable | Description |
| --- | --- |
| `ngm-color-primary` | The primary color of your application. |

# References

- [Building a color scheme - [web.dev]](https://web.dev/articles/building/a-color-scheme)