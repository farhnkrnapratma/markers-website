# markers-website

The website for [Markers](https://github.com/farhnkrnapratma/markers), at [markers.fkp.my.id](https://markers.fkp.my.id): the documentation and a full-width playground that converts HTML to Markdown in the browser with the Markers WebAssembly build.

- Pages are MDRS files in [`content/`](content), rendered to HTML at build time by [`@mdrs/core`](https://github.com/farhnkrnapratma/mdrs).
- Layout, editor and code blocks come from [docs-kit](https://github.com/farhnkrnapratma/docs-kit).
- The site is static (SvelteKit with `adapter-static`) and is served by Cloudflare Workers static assets.

## Develop

```sh
bun install
bun run dev          # generate the pages and start Vite
bun run check        # Biome and svelte-check
bun run coverage     # unit tests with the coverage gate
bun run build && bun run test:e2e   # Playwright and axe on every page, desktop and mobile
```

## License

MIT OR Apache-2.0.
