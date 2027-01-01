# Contributing

[فارسی](CONTRIBUTING.md)

1. Search for existing work. Fork the repository, branch from `main`, and choose one of the three collections below.
2. Copy the matching template as a UTF-8 Markdown file. Titles and body text can be Persian, English, or bilingual. Include sources, attribution, permissions, and any tests actually performed.
3. Open a PR against `dastyarsaz/community:main`. Wait for validation and editorial review. Update the same PR if a check or reviewer requests changes.

| Collection | Filename | Scope |
|---|---|---|
| [Articles](articles/) | `articles/<article-slug>.md` | Collaborative articles, tutorials, and introductions to third-party projects. Use the [article template](templates/editorial/article.md). |
| [Projects](projects/) | `projects/<github-username>__<project-slug>.md` | Your public GitHub projects. Use the [project template](templates/editorial/project.md). A Creator profile is optional. |
| [Creators](creators/) | `creators/<github-username>.md` | Your public profile. Use the [creator template](templates/editorial/creator.md). |

Article and Project slugs use lowercase ASCII letters and digits separated by single hyphens, such as `ai-in-solidworks`. The two underscores in `a-pouramini__paper-search.md` separate owner from slug. Choose a short Project slug. The Workspace suggests one based on the repository name and lets you change it before the first save. For a new Project, use a unique public `slug` in the frontmatter, such as `a-pouramini-paper-search`. Keep an existing Project's frontmatter `slug` when migrating its filename so the public URL stays the same.

For a new Project, set the public GitHub `repository_url` and fill in the verified identity fields from the template. If these fields are missing, the check supplies the expected path and metadata for a repository you own. `related_projects` takes the public GitHub URLs of other registered projects. Ordinary contributors can edit or delete only their own Projects and Creator profile. Checks verify GitHub account and repository IDs independently of the submitted frontmatter. Organization repositories follow the existing maintainer review policy.

You can also submit through the [Contributor Workspace](https://dastyarsaz.com/admin/). Preview submissions use the separate Community preview branch. Keep secrets and private data out of submissions. See [licensing](docs/licensing.md) for reuse permissions.
