# SpaceXR Babylon compatibility launcher

The implementation, shader tools, benchmark and both examples now live in [spacexr-rendering](../spacexr-rendering/README.md). The npm package remains `@spacexr/3d-tiles-babylon` with the same API.

Existing root commands such as `npm run build`, `npm run check`, `npm run example:implicit-grid` and `npm run example:google-3d-tiles` forward to the new workspace. Install dependencies in the new framework with `npm run framework:install`.

Open [SpaceXR-Framework.code-workspace](../spacexr-rendering/SpaceXR-Framework.code-workspace) for library development or [SpaceXR-Applications.code-workspace](../spacexr-rendering/SpaceXR-Applications.code-workspace) for Explorer and the tile service. Restart development servers that still serve the old paths.

This repository no longer owns publishable source packages. The local migration backup is ignored and exists only for rollback. Source revisions and preserved package identities are recorded in the new rendering repository. No push or publication has been performed.
