# kibotos.dev

A static blog whose posts are Markdown files in this repository. Posts can be written and published from the blog itself, without a database.

> Status: planning. There is no application code yet; the sections below describe the intended design.

## How it works

1. Write a post in the browser at `/admin` ([Sveltia CMS](https://sveltiacms.app/en/docs/intro)), or edit the Markdown file locally and push it.
2. The editor commits the Markdown file to this repository through the GitHub API.
3. Cloudflare Workers Builds picks up the commit, builds the site with [Astro](https://astro.build), and deploys the static files.

Saving a post requires a GitHub account with write access to this repository. See [docs/specs/README.md](docs/specs/README.md) for the project documents.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).
