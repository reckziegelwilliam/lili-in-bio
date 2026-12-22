# Liam Rex · A portfolio in 3D

[Explore the constellation](https://liamrex.world/) · [Read the engineering case studies](https://www.liamrex.io/work)

Pick a point to see a project or use the legend to highlight a group. The same work is available as an HTML list, so visitors can follow the links without navigating a 3D scene.

## Run it locally

Use Node.js with npm and the included lockfile. From the repository root, run the following commands.

```sh
npm ci
npm run dev
```

Open [the local homepage](http://localhost:3000). Pick a featured project, then find the same project in the list. Try it again with reduced motion enabled. Check that you can reach the same destination with a keyboard.

## Make it your own

| To change | Start here |
| --- | --- |
| Project names, descriptions and URLs | [Project data](data/projects.json) and the [project loader](data/projects.ts) |
| Featured entries and their pages | [Featured project definitions](data/featured.ts) |
| Star positions and group styling | [Experience configuration](data/experience.ts) and [sky scene](components/experience/SkyScene.tsx) |
| The layout without animation | [Static sky](components/experience/StaticSky.tsx) |
| Graph construction | [Graph builder](lib/graph/buildGraph.ts) |

The original site receives `data/projects.json` from Project Pulse. Changes to that generated file can be overwritten on the next publish. For a fork, supply your own data and replace the featured project fallbacks, personal links, images and analytics configuration.

## Checks

Run `npm test` for Vitest and `npm run build` for the production build. The [project parity test](data/projects.parity.test.ts) documents how the data export and graph agree. The [design notes](docs/experience/) include earlier layouts and reduced-motion comparisons.

## License

The [MIT License](LICENSE) covers the original software. The project data, personal writing, identity, logos, screenshots, artwork and third-party assets are outside that code license.
