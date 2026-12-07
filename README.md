# brj dotcom

My personal website, [barrettjohnson.me](https://barrettjohnson.me) - rebuilt with AI to keep myself relevant.

## particles

The sculpture on the homepage starts as a Möbius strip made up of 12,000 particles. Each particle has a position in three-dimensional space, projected onto a two-dimensional canvas. The particles vary in size and opacity depending on their depth, and the underlying geometry changes over time.

You can drag the sculpture to rotate it, move your cursor through it to displace the particles, or click to cycle through seven forms: a Möbius strip, an organic sphere, a torus, an Earth globe, a trefoil knot, a saddle surface and a New York rooftop water tower. The sphere uses a Fibonacci lattice to distribute the particles across its surface. The globe uses [Natural Earth](https://www.naturalearthdata.com/) 1:110 million geographic land polygons and different particle brightness for land and ocean. The water tower is generated from procedural geometry representing its wooden tank, conical roof, metal bands, ladder and cross-braced supports. The same particles interpolate between each form.

## how it's built

The site is a single HTML file written in HTML, CSS and vanilla JavaScript. The sculpture is generated in the browser using the Canvas 2D API, without a 3D library, external models or textures.

I built the site with ChatGPT. It's hosted on Cloudflare Workers and deployed directly from this repository.
