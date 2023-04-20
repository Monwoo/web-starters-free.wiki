Welcome to the web-starters-free wiki!

We use an hybrid turborepo starter for Svelte and Next-js


In progress with no official solution yet :
- package.json inheritance (all current solution require toolings and have some issues...)
  - https://github.com/Cosium/dry-dry => ok, but without package.json, VSCode will fail to auto-complete...
  - https://github.com/microsoft/package-inherit => Only to CHECK the package, still have to duplicate by hands...
  - Issue in discussion : https://github.com/pnpm/pnpm/issues/2405
  - Sound like package.json will not do it natively : https://github.com/npm/npm/issues/8112
  - => suggestion to use https://yeoman.io/authoring/ : https://github.com/npm/npm/issues/8112#issuecomment-173953656
  - => suggestion to use 'gulp to create template workflows' : https://github.com/npm/npm/issues/8112#issuecomment-192489694