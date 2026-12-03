# cturner8 portfolio

[Astro](https://astro.build) portfolio site.

## Run it yourself

All commands are run from the root of the project, from a terminal:

| Command        | Action                                       |
| :------------- | :------------------------------------------- |
| `pnpm install` | Installs dependencies                        |
| `pnpm dev`     | Starts local dev server at `localhost:4321`  |
| `pnpm build`   | Build your production site to `./dist/`      |
| `pnpm preview` | Preview your build locally, before deploying |

Note: if you want to edit your RSS feed styles (in `public/rss-styles.xsl`), that does _not_ have hot reloading, so you will have to refresh the page with every change.

## Draft posts

Name work-in-progress posts with a `*.draft.md` or `*.draft.mdx` suffix. Draft
posts are included by `pnpm dev`, but excluded from production builds and
deployments.

To publish a draft, rename the file without the `.draft` suffix and commit the
change.

## pnpm - Merge Conflicts

When resolving lockfile merge conflicts, run the following when the lockfile is in a conflicted state (no changes have been accepted or rejected):

```sh
pnpm install --fix-lockfile
git checkout --ours -- pnpm-lock.yaml
git add pnpm-lock.yaml
pnpm install
```
