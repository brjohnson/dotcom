# dotcom

The personal website of Barrett Johnson — [barrettjohnson.me](https://barrettjohnson.me).

A minimal, monochromatic homepage centered on an interactive generative sculpture.

## Generative sculpture

The sculpture is composed of 12,000 particles arranged along a parametric Möbius strip. A half-twist defines its continuous surface, while time-dependent trigonometric functions introduce fluid deformation.

Each particle has a position in three-dimensional space. A custom perspective projection maps these coordinates onto a two-dimensional canvas, with particle size and opacity varying according to depth.

The sculpture can also transform into an organic sphere. Its spherical coordinates are distributed using a Fibonacci lattice, with animated radial displacement creating an irregular surface. Particles interpolate between the two geometries to produce a continuous morph.

## Interaction

- Drag to rotate the sculpture in three dimensions.
- Click or tap to transform between the two forms.
- Move a pointer across the sculpture to repel nearby particles, which gradually return to their original positions.
- Use the pause control to stop automatic motion.

Keyboard controls and support for the system's reduced-motion preference are built in.

## Implementation

The site is written in HTML, CSS and vanilla JavaScript. The sculpture is rendered using the Canvas 2D API, with custom geometry, projection and animation logic rather than a 3D rendering library.

All geometry is generated programmatically in the browser. There are no external models, textures, frameworks or runtime dependencies.

The entire homepage is contained in a single HTML file and hosted on Cloudflare Workers as static assets, with deployments managed through GitHub.
