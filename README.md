# brj dotcom

My personal website, [barrettjohnson.me](https://barrettjohnson.me) - rebuilt with AI to keep myself relevant.

## particles

The sculptures on the homepage are made up of 6,000 to 30,000 particles, depending on screen size and rendering performance, in three-dimensional space. Click or tap to cycle through different objects, with the particles smoothly interpolating between forms. Drag to rotate the sculptures or move your cursor through them to displace the particles.

## how it's built

The site is written in HTML, CSS and vanilla JavaScript, with geographic data in a separate file. The sculptures are generated in the browser using the Canvas 2D API, without a 3D library, external models or textures.

I built the site with ChatGPT. It's hosted on Cloudflare Workers and deployed directly from this repository.
