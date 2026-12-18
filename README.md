# sass-walkthrough

A small Sass walkthrough: SCSS partials for variables, layout and a button component, compiled to CSS for a static demo page.

## Open the demo locally

The hosted demo is currently unavailable. Build the stylesheet and open the static page directly in your browser.

```sh
git clone https://github.com/zachshallbetter/sass-walkthrough.git
cd sass-walkthrough
npm install
npm run build
```

Open [`public/index.html`](public/index.html) from your checkout. It loads the generated `public/main.css`. Run `npm run dev` while editing Sass to regenerate the stylesheet as you save.

## Repository map

- `src/main.scss`: entry point; imports the partials below.
- `src/_variables.scss`, `src/_layout.scss`, `src/_button.scss`: the partials.
- `public/index.html`: the demo page. `public/main.css` is generated and git-ignored.
- `vercel.json`: Vercel deploys `main` only.

## Verification

`npm run build` is the only check: it fails if the SCSS does not compile. There are no tests. Sass currently prints `@import` deprecation warnings during the build, because `src/main.scss` uses `@import` rather than `@use`.

## Status and limitations

A learning project, not a library. It has one dev dependency (`sass`).

## License

MIT. See [LICENSE](LICENSE).
