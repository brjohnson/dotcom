# dotcom

Personal website of Barrett Johnson. A minimal, monochromatic homepage built around an interactive, procedurally generated sculpture.

- Intended domain: [barrettjohnson.me](https://barrettjohnson.me) (custom domain migration in progress)
- Deployment preview: [dotcom.brjcode.workers.dev](https://dotcom.brjcode.workers.dev/)

## Sculpture

The current iteration renders 12,000 particles as a deforming Möbius strip. The strip uses a parametric half-twist, animated surface deformation, perspective projection and depth-dependent particle opacity. An organic sphere, sampled using a Fibonacci distribution, serves as a secondary form.

- Drag to rotate the sculpture.
- Click or tap to morph between forms.
- Hover or touch to repel nearby particles.
- Focus the sculpture and use arrow keys to rotate, or Enter/Space to morph.
- Use the pause control to stop automatic motion. The initial animation state respects the system's reduced-motion preference.

All geometry is generated in JavaScript; there are no external models or textures.

## Stack

- HTML, CSS and vanilla JavaScript
- Canvas 2D with custom 3D projection
- Cloudflare Workers static assets
- GitHub-based deployment

No application framework, runtime dependencies, bundler or build step.

## Local development

Clone the repository and open `index.html` in a browser, or serve it locally:

```sh
git clone https://github.com/brjohnson/dotcom.git
cd dotcom
python3 -m http.server 8000
```

Open http://localhost:8000.

## Repository structure

```text
index.html       Homepage, styles and particle engine
wrangler.jsonc   Cloudflare Worker configuration
README.md        Project documentation
```

## Deployment

The main branch is connected to Cloudflare Workers. Changes pushed to GitHub trigger deployment through the configured Cloudflare build integration.

To deploy manually with Node.js and an authenticated Cloudflare account:

```sh
npx wrangler deploy
```

The Worker is named `dotcom`. Custom domains are managed in Cloudflare under the Worker's Domains & Routes settings. Domain registration remains with Namecheap.

The current asset directory is the repository root. Before adding private material or additional project files, move public assets into a dedicated directory and update the Wrangler configuration.

## Future directions

- Explore additional procedural forms and architectural wireframes.
- Incorporate original line drawings into the sculpture.
- Add a selected works page.
- Profile rendering performance across desktop and mobile devices.

## Contact

[get@barrettjohnson.me](mailto:get@barrettjohnson.me)
