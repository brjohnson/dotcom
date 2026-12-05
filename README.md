# dotcom

My personal website, [barrettjohnson.me](https://barrettjohnson.me).

I wanted to keep the site simple and use it as a place to experiment with generative art.

## The sculpture

The form on the homepage is a Möbius strip made up of 12,000 particles. Each particle has a position in three-dimensional space, projected onto a two-dimensional canvas. The particles vary in size and opacity depending on their depth, and the underlying geometry changes over time.

You can drag the sculpture to rotate it, move your cursor through it to displace the particles, or click to transform it into an organic sphere. The sphere uses a Fibonacci lattice to distribute the particles across its surface.

## How it's built

The site is a single HTML file written in HTML, CSS and vanilla JavaScript. The sculpture is generated in the browser using the Canvas 2D API, without a 3D library, external models or textures.

I built the site with ChatGPT. It's hosted on Cloudflare Workers and deployed directly from this repository.
