---
name: add-post
description: Create a new Astro portfolio post skeleton, with optional draft selection and GitHub repository metadata. Use when the user asks to add, scaffold, or draft a blog post in this repository.
---

# Add a portfolio post

Create one post under `src/content/posts/<slug>/`. Follow the repository's post schema and draft behavior; do not create or modify generated `dist/` content.

## Inputs

Accept these optional inputs from the request:

- `draft=yes` or `draft=no`; also accept natural-language equivalents. Default to `draft=yes` when it is omitted.
- `github=<url>`; the URL must identify a GitHub repository, not an issue, pull request, discussion, or file.

Also use any supplied post title, summary, or content ideas. If a usable title cannot be inferred from the request or repository metadata, ask for one before writing files.

## Workflow

1. Determine the destination slug.
   - If the GitHub URL is present, use the repository name as the initial candidate.
   - Otherwise, derive it from the requested title.
   - Lowercase it, replace runs of non-alphanumeric characters with hyphens, and trim leading or trailing hyphens.
   - Check every existing post slug and directory. Do not overwrite an existing post; choose a non-destructive alternative with the user if the slug is already in use.
2. If a valid GitHub repository URL is supplied, inspect that repository.
   - Prefer repository metadata available through GitHub MCP, GitHub CLI, or the repository's public GitHub page.
   - Read at minimum the repository name, description, topics, default branch, and primary languages. Read the README or a relevant manifest only when needed to identify concrete features or technologies.
   - Only populate claims that are directly supported by the metadata or repository files. Do not invent accomplishments, motivations, features, versions, demos, or personal experience.
   - If discovery fails or the repository is inaccessible, continue with the minimal skeleton and state which metadata could not be populated.
3. Create `src/content/posts/<slug>/index.draft.mdx` for a draft, or `src/content/posts/<slug>/index.mdx` for a published post.
4. Populate frontmatter using the schema in `src/content.config.ts`:

   ```yaml
   ---
   title: <repository or user-provided title>
   slug: <destination slug>
   description: <concise repository description or user-provided summary>
   added: "<D Month YYYY>"
   tags: []
   ---
   ```

   - `title`, `slug`, `description`, `added`, and `tags` are always required.
   - Use today's local date in the existing `D Month YYYY` style.
   - For a GitHub repository, use its description when available and repository topics as tags. Normalize tags to lowercase, hyphenated values and omit values that would not produce practical root-relative `/tag/<tag>` links.
   - Do not add `updated`, `image`, or custom frontmatter unless the user supplied it or the corresponding repository-local evidence is available.
5. Populate the body according to the available input.
   - Without a GitHub URL, use an empty `description` string and `tags: []` unless the user supplied values, then leave the body empty after the closing frontmatter delimiter.
   - With a GitHub URL, add a concise starting skeleton:

     ```mdx
     _Project: [<repository name>](<github-url>)_

     ## What I Built

     <repository description>

     ### Tech Stack

     - <verified primary language or technology>
     ```

   - Add a verified `Key Features` list only when the README or repository metadata clearly establishes the items.
   - Use repository-relative MDX component imports only when the user requested a supported component, such as `Video.astro`; do not add cover-image references unless a corresponding image was created or supplied beside the post.
6. Run `pnpm check` after creating the post. Report any schema or MDX issue rather than silently leaving an invalid draft.

## Safety and scope

- Preserve unrelated posts and working-tree changes.
- Treat repository metadata as starting material, not as text to copy wholesale.
- Keep the generated article factual and brief enough for the user to continue writing.
