# DAL

## Colors

* primary
    - default
    - container
* onPrimary
    - default
    - container
* secondary
    - default
    - container
* onSecondary
    - default
    - container
* tertiary
    - default
    - container
* onTertiary
    - default
    - container
* surface (backgrounds and large areas)
    - default
    - container (container variants at different elevations)
    - containerLow 
    - containerHigh
* onSurface (text on large areas)
    - default
    - variant (lighter)
* outline (borders and dividers)
    - default
    - variant (lighter)
* feature (for reusable feature colors e.g. boost, superlike)
    - default (unused)
* onFeature (text on feature colors)
    - default (unused)
* error (error background)
    - default
    - container
* onError (error text)
    - default
    - container
* inverse (for inverted use cases like premium white on black features or tooltips)
    - surface
    - onSurface
    - primary

## Typography

* display (biggest text on screen)
    - small
    - medium
    - large
* heading
    - small
    - medium
    - large
* body
    - small
    - medium
    - large
* caption
    - default (could have more granularity)

## Spacing

* xxs = 2
* xs = 4
* sm = 8
* md = 12
* lg = 16
* xl = 20
* _2xl = 24
* _3xl = 32
* _4xl = 48

## Corner Radii

* none = 0
* xs = 4
* sm = 8
* md = 12
* lg = 16
* lgIncreased = 20
* xl = 28
* xlIncreased = 32
* xxl = 48
* full = rounded/infinite

## Shadows

### Elevations

* Level 0
    - no shadow
* Level 1
    - #33000000, radius: 3, x: 0, y: 1
* Level 2
    - #33000000, radius: 6, x: 0, y: 2
* Level 3
    - #33000000, radius: 8, x: 0, y: 4
* Level 4
    - #33000000, radius: 10, x: 0, y: 6
* Level 5
    - #33000000, radius: 14, x: 0, y: 8

## Borders

* outline
* outlineVariant
* divider

## State

### Opacities

* default = 1
* disabled = 0.38

## Components

### Buttons

* primary
    - primary background
    - onPrimary foreground
    - primary border
* tonal
    - containerHigh background
    - onSurface foreground
    - containerHigh border