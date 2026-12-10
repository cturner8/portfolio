# Agent instructions

## Commands

Run commands from the repository root with the pinned pnpm version from `package.json`.

- Install dependencies: `pnpm install --frozen-lockfile`
- Start development: `pnpm dev` (serves `http://127.0.0.1:40745`)
- Astro/type/content validation: `pnpm check`
- Production build: `pnpm build`
- Local production preview: `pnpm preview`
- CI-equivalent source verification: `pnpm verify`
- Dependency health checks used in CI: `pnpm verify:deps`

## Skills

- [add-post](.agents/skills/add-post/SKILL.md): use for adding new posts, with required frontmatter

## Architecture

- This is an Astro 7 static site (`output: "static"`). Pages are generated during `astro build`; `dist/` is build output and should not be edited.
- `src/content.config.ts` owns the `posts` content collection, its Zod schema, and draft filtering. Production excludes `*.draft.md` and `*.draft.mdx`; development includes them.
- Post MD/MDX lives under `src/content/posts/<post-directory>/`. Post routes are generated from each entry's explicit `slug` in `src/pages/post/[slug].astro`, while tag routes are generated from their `tags` in `src/pages/tag/[tag].astro`.
- `src/layouts/SiteLayout.astro` is the shared document shell and conditionally derives the global tag list from the post collection. `BlogPostLayout.astro` adds post metadata, optimized cover images, reading time, tags, and rendered MDX content.
- The reading-time remark plugin in `src/plugins/readingTime.ts` writes `minutesRead` into Astro's rendered frontmatter. `src/pages/post/[slug].astro` passes that value through to `BlogPostLayout.astro`.
- Post collections also feed the posts index, tag pages, and RSS endpoint. Sorting and tag changes can therefore require coordinated updates across `src/pages/posts.astro`, `src/pages/rss.xml.ts`, and the tag/static-path pages.
- `src/content/settings.json` is the source of truth for site identity and profile links. `astro.config.ts` builds canonical URLs from `ASTRO_SITE`, with `cturner8.github.io` as the local/default value.
- Deployment workflows publish the static output to GitHub Pages and, manually, AWS. The AWS workflow treats `_astro/` as immutable hashed assets and serves all other output as revalidated content.

## Repository-specific conventions

- Keep strict TypeScript/Astro compatibility: `tsconfig.json` enables `strict`, unused-local/parameter checks, and `verbatimModuleSyntax`. Run `pnpm check` after changing `.astro`, `.ts`, or content schemas.
- Post frontmatter requires `title`, `slug`, `description`, `added`, and `tags`. `updated` and `image` are optional. Keep covers and other post-specific assets beside the post entry and use relative image paths. Always reference `src/content.config.ts` as the source of truth.
- Name work-in-progress entries `*.draft.md` or `*.draft.mdx`; publish by removing `.draft`.
- Post content is written in British English, not American English. For example, colour not color, organise not organize.
- Reuse the inferred `Post` type from `src/content.config.ts` or `CollectionEntry<"posts">` rather than duplicating content shapes.
- Use `getCollection("posts")` for post-derived UI and static paths so development/production draft behaviour stays centralized in the collection loader.
- Keep site links root-relative because the configured Astro base is `/`. Use data from `src/content/settings.json` instead of duplicating profile metadata in components.
- Global design tokens and cross-page styling live in `src/style/global.css`; component-only styling belongs in that component's scoped `<style>` block. The CSS uses the `--font` variable populated by Astro Fonts.
- MDX posts may import components with paths relative to the post directory. The existing `Video.astro` component is the shared YouTube embed.
- Preserve the existing Prettier settings in `.prettierrc` (two spaces, double quotes, semicolons, trailing commas). VS Code formats Astro separately with the Astro extension.
- `public/rss-styles.xsl` has no hot reload in development; refresh the RSS page after changing it.
- Dependency resolution is security-sensitive: `pnpm-workspace.yaml` enables strict dependency build/trust controls, and GitHub Actions are pinned to commit digests. Preserve the lockfile and avoid changing those constraints incidentally.
- PR CI audits production dependencies, checks compatible outdated dependencies, runs `pnpm check`, and builds. Changes that affect only other paths may fall outside the workflow path filters.
