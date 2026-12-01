# My Blog

A blog built with [Hugo](https://gohugo.io/) and deployed to GitHub Pages.

## Usage

- Install [Hugo](https://gohugo.io/installation/) (extended edition).
- Preview locally: `hugo server -D` (opens at http://localhost:1313/myblog/).
- New post: `hugo new content posts/my-post.md`, then set `draft: false` to publish.
- Build: `hugo --minify` (output in `public/`).

## Deployment

In GitHub, go to Settings → Pages → Source and choose **GitHub Actions**. Every push to `master` runs `.github/workflows/hugo.yml` and publishes the site.
