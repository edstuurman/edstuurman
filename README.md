# Ed Stuurman (エドワード・スターマン)

Senior Infrastructure & Reliability Engineer based in Japan, focused on resilient AWS and Terraform multi-region architecture, Linux/Proxmox homelabbing, and zero-dependency static web tooling. I write and build across [stuurman.com](https://www.stuurman.com), [home-lab.net](https://www.home-lab.net), and [alwaysroute.com](https://www.alwaysroute.com).

## Open-Source Projects

### Static Publishing & Astro / Unified Ecosystem

| Project | Distribution | Description |
| :--- | :--- | :--- |
| [`the-navigator`](https://github.com/edstuurman/the-navigator) | [GitHub](https://github.com/edstuurman/the-navigator) · [GitLab](https://gitlab.com/src9061948/the-navigator) | Open-source Astro 7 + Tailwind CSS v4 static publishing theme. Listed on [Astro Themes](https://astro.build/themes/details/the-navigator/) & [Statichunt](https://statichunt.com/themes/astro-the-navigator) · Demos: [Vercel](https://the-navigator-sage.vercel.app/) · [stuurman.com](https://www.stuurman.com/). |
| [`rehype-mermaid-a11y`](https://github.com/edstuurman/rehype-mermaid-a11y) | [npm](https://www.npmjs.com/package/rehype-mermaid-a11y) | Rehype plugin and zero-dependency zoom lightbox fixing Mermaid ARIA roles and flowchart clipping. |
| [`rehype-tech-tooltips`](https://github.com/edstuurman/rehype-tech-tooltips) | [npm](https://www.npmjs.com/package/rehype-tech-tooltips) | Build-time `<abbr>` and acronym enrichment plugin with zero-runtime dictionary bytes. |
| [`remark-youtube-facade`](https://github.com/edstuurman/remark-youtube-facade) | [npm](https://www.npmjs.com/package/remark-youtube-facade) | Privacy-first click-to-load YouTube facade with build-time cached thumbnails and optional Astro integration. |
| [`remark-carousel`](https://github.com/edstuurman/remark-carousel) | [npm](https://www.npmjs.com/package/remark-carousel) | Zero-dependency Remark plugin converting fenced `carousel` blocks into filterable galleries with filmstrip thumbnails and fullscreen lightbox. |
| [`astro-sitemap-images`](https://github.com/edstuurman/astro-sitemap-images) | [npm](https://www.npmjs.com/package/astro-sitemap-images) | Zero-dependency Astro integration enriching XML sitemaps with Google `<image:image>` metadata, git-backed `<lastmod>`, and `sitemap.xml` aliasing. |
| [`astro-og-satori`](https://github.com/edstuurman/astro-og-satori) | [npm](https://www.npmjs.com/package/astro-og-satori) | Static 1200×630 Open Graph card generator and Astro integration powered by Satori, Resvg, Sharp, and content-addressed disk caching. |
| [`astro-justified-gallery`](https://github.com/edstuurman/astro-justified-gallery) | [npm](https://www.npmjs.com/package/astro-justified-gallery) | Zero-CLS build-time justified photo gallery grid, accessible lightbox controller, and deduplicated responsive WebP image ladder for Astro. |

### AWS Infrastructure & CI/CD

| Project | Distribution | Description |
| :--- | :--- | :--- |
| [`terraform-aws-mrap-static-site`](https://github.com/edstuurman/terraform-aws-mrap-static-site) | [Terraform Registry](https://registry.terraform.io/modules/edstuurman/mrap-static-site/aws/latest) · [OpenTofu Registry](https://search.opentofu.org/module/edstuurman/mrap-static-site/aws/latest) | Active-active multi-region S3 + MRAP + CloudFront SigV4a OAC Terraform & OpenTofu module across up to 17 AWS regions. |
| [`terraform-aws-s3-contact-form`](https://github.com/edstuurman/terraform-aws-s3-contact-form) | — | Zero-port contact pipeline (CloudFront OAC + Node.js 22 Lambda + WebCrypto PoW + S3 `.eml` drop) retiring third-party form SaaS. |
| [`s3-cloudfront-etag-deploy`](https://github.com/edstuurman/s3-cloudfront-etag-deploy) | [GitHub Marketplace](https://github.com/marketplace/actions/s3-cloudfront-etag-deploy) · [GitLab CI/CD Catalog](https://gitlab.com/explore/catalog/edstuurman/s3-cloudfront-etag-deploy) | Zero-dependency Bash ETag-delta S3 uploader with 4-tier caching and smart CloudFront invalidation (GitHub Action & GitLab CI/CD Component). |

### Zero-Dependency IndieWeb & SEO CLIs

| Project | Distribution | Description |
| :--- | :--- | :--- |
| [`send-webmentions`](https://github.com/edstuurman/send-webmentions) | [npm](https://www.npmjs.com/package/send-webmentions) | W3C Webmention endpoint discovery and sender CLI with SSRF protection for static sites. |
| [`gsc-index-check`](https://github.com/edstuurman/gsc-index-check) | [npm](https://www.npmjs.com/package/gsc-index-check) | Pure `node:crypto` Google Search Console URL Inspection & Sitemap submission CLI for CI/CD. |
| [`posse-syndicate`](https://github.com/edstuurman/posse-syndicate) | [npm](https://www.npmjs.com/package/posse-syndicate) | Idempotent Markdown POSSE syndication CLI for DEV.to, Bluesky AT Protocol, and Mastodon. |
| [`static-seo-audit`](https://github.com/edstuurman/static-seo-audit) | [npm](https://www.npmjs.com/package/static-seo-audit) · [GitHub Marketplace](https://github.com/marketplace/actions/static-seo-audit) · [GitLab CI/CD Catalog](https://gitlab.com/explore/catalog/edstuurman/static-seo-audit) | Post-build static HTML SEO gate checking heading hierarchy, canonical/meta/OG tags, `<img alt>`, and JSON-LD Schema.org graphs (CLI, GitHub Action & GitLab Component). |
| [`llms-txt-verify`](https://github.com/edstuurman/llms-txt-verify) | [npm](https://www.npmjs.com/package/llms-txt-verify) · [GitHub Marketplace](https://github.com/marketplace/actions/llms-txt-verify) · [GitLab CI/CD Catalog](https://gitlab.com/explore/catalog/edstuurman/llms-txt-verify) | `llmstxt.org` specification linter, CJK-aware token budget verifier, and local/remote link checker (CLI, GitHub Action & GitLab Component). |
| [`post-deploy-ping`](https://github.com/edstuurman/post-deploy-ping) | [npm](https://www.npmjs.com/package/post-deploy-ping) · [GitHub Marketplace](https://github.com/marketplace/actions/post-deploy-ping) · [GitLab CI/CD Catalog](https://gitlab.com/explore/catalog/edstuurman/post-deploy-ping) | Unified IndexNow batch dispatcher and Internet Archive Wayback Machine snapshotter reading sitemaps (CLI, GitHub Action & GitLab Component). |

---

**Elsewhere:** [stuurman.com/blog/](https://www.stuurman.com/blog/) · [/now/](https://www.stuurman.com/now/) · [/colophon/](https://www.stuurman.com/colophon/) · [GitHub](https://github.com/edstuurman) · [GitLab](https://gitlab.com/edstuurman) · [DEV.to](https://dev.to/edstuurman) · [Bluesky](https://bsky.app/profile/edstuurman.bsky.social) · [Mastodon](https://mastodon.social/@edstuurman)
