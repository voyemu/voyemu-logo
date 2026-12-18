# Voyemu Logo

[Русский](README.ru.md)

![Voyemu](voyemu-social-preview.png)

The GitHub social preview is available as a [1280×640 PNG](voyemu-social-preview.png) and as a [vector layout](voyemu-social-preview.svg).

SVG logo artwork, PNG exports, grid variants, and the existing SVGO configuration for Voyemu.

The black and white transparent variants include the complete logo, figure, lettering, and circular versions. Files ending in `_grid.svg` retain their construction grid. `voyemu-logo-white-black-1920-720` is the multimedia startup export.

## Optimize SVG files

Install dependencies and optimize the production SVG files:

```sh
npm ci
npm run optimize
```

The command uses `config/config-svgo.js` and optimizes production SVG files.
Construction grids (`_grid.svg`) are excluded. The command also excludes the
`_source.svg` naming pattern; no files with this suffix are currently included.

Voyemu keeps the production copies it needs in its own repository. Building or running the application does not require this repository.

All logo assets, including SVG, PNG, and grid variants, are available under the [MIT License](LICENSE).
