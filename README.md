# Ed Stuurman

Senior Infrastructure & Reliability Engineer based in Japan, focused on resilient AWS and Terraform multi-region architecture, Linux/Proxmox homelabbing, and zero-dependency static web tooling. I write and build across [stuurman.com](https://www.stuurman.com), [home-lab.net](https://www.home-lab.net), and [alwaysroute.com](https://www.alwaysroute.com).

## Open-Source Projects

### Static Publishing & Astro / Unified Ecosystem

| Project | Distribution | Description |
| :--- | :--- | :--- |
| [`the-navigator`](https://github.com/edstuurman/the-navigator) | [Astro Themes](https://astro.build/themes/details/the-navigator/) · [Statichunt](https://statichunt.com/themes/astro-the-navigator) · [Live Demo](https://the-navigator-sage.vercel.app/) | Open-source Astro 7 + Tailwind CSS v4 static publishing theme. |
| [`rehype-mermaid-a11y`](https://github.com/edstuurman/rehype-mermaid-a11y) | [npm](https://www.npmjs.com/package/rehype-mermaid-a11y) | Rehype plugin and zero-dependency zoom lightbox fixing Mermaid ARIA roles and flowchart clipping. |
| [`rehype-tech-tooltips`](https://github.com/edstuurman/rehype-tech-tooltips) | [npm](https://www.npmjs.com/package/rehype-tech-tooltips) | Build-time `<abbr>` and acronym enrichment plugin with zero-runtime dictionary bytes. |
| [`remark-youtube-facade`](https://github.com/edstuurman/remark-youtube-facade) | [npm](https://www.npmjs.com/package/remark-youtube-facade) | Privacy-first click-to-load YouTube facade with build-time cached thumbnails and optional Astro integration. |

### AWS Infrastructure & CI/CD

| Project | Distribution | Description |
| :--- | :--- | :--- |
| [`terraform-aws-mrap-static-site`](https://github.com/edstuurman/terraform-aws-mrap-static-site) | [Terraform Registry](https://registry.terraform.io/modules/edstuurman/mrap-static-site/aws/latest) | Active-active multi-region S3 + MRAP + CloudFront SigV4a OAC Terraform module across up to 17 AWS regions. |
| [`terraform-aws-s3-contact-form`](https://github.com/edstuurman/terraform-aws-s3-contact-form) | — | Zero-port contact pipeline (CloudFront OAC + Node.js 22 Lambda + WebCrypto PoW + S3 `.eml` drop) retiring third-party form SaaS. |
| [`s3-cloudfront-etag-deploy`](https://github.com/edstuurman/s3-cloudfront-etag-deploy) | [GitHub Marketplace](https://github.com/marketplace/actions/s3-cloudfront-etag-deploy) · [GitLab CI/CD Catalog](https://gitlab.com/explore/catalog/edstuurman/s3-cloudfront-etag-deploy) | Zero-dependency Bash ETag-delta S3 uploader with 4-tier caching and smart CloudFront invalidation (GitHub Action & GitLab CI/CD Component). |

### Zero-Dependency IndieWeb & SEO CLIs

| Project | Distribution | Description |
| :--- | :--- | :--- |
| [`send-webmentions`](https://github.com/edstuurman/send-webmentions) | [npm](https://www.npmjs.com/package/send-webmentions) | W3C Webmention endpoint discovery and sender CLI with SSRF protection for static sites. |
| [`gsc-index-check`](https://github.com/edstuurman/gsc-index-check) | [npm](https://www.npmjs.com/package/gsc-index-check) | Pure `node:crypto` Google Search Console URL Inspection & Sitemap submission CLI for CI/CD. |
| [`posse-syndicate`](https://github.com/edstuurman/posse-syndicate) | [npm](https://www.npmjs.com/package/posse-syndicate) | Idempotent Markdown POSSE syndication CLI for DEV.to, Bluesky AT Protocol, and Mastodon. |

---

**Elsewhere:** [stuurman.com/blog/](https://www.stuurman.com/blog/) · [/now/](https://www.stuurman.com/now/) · [/colophon/](https://www.stuurman.com/colophon/) · [GitHub](https://github.com/edstuurman) · [GitLab](https://gitlab.com/edstuurman) · [DEV.to](https://dev.to/edstuurman) · [Bluesky](https://bsky.app/profile/edstuurman.bsky.social) · [Mastodon](https://mastodon.social/@edstuurman)
