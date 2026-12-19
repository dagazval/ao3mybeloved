<div align="center">
<img width=500 height=500 alt="PCBanner" src="https://github.com/dagazval/ao3mybeloved/blob/main/ao3-hugo/static/img/devon_transparent.png" />
</div>

# AO3 My Beloved

A lightweight, zero-database static reading log and chapter archive live at [ao3mybeloved.nomikkh.net](https://ao3mybeloved.nomikkh.net). Built to port a custom Anchor CMS theme into an isolated, maintenance-free subdomain, the entire site was conceived, rebuilt, and deployed in **under 24 hours**.

## Why Astro → Hugo?
This project originally started as an **Astro** prototype[cite: 2]. While Astro worked well locally, deploying it to traditional shared Apache hosting (cPanel) introduced trailing-slash routing bugs, 403/404 directory resolution issues, and Vite cache collisions. 

Rather than fighting the toolchain, I scrapped the Astro build and rebuilt the site in **Hugo Extended (Go)**. Hugo's single-binary workflow, sub-50ms compile times, and explicit control over directory paths (`uglyURLs = false`) made it a much cleaner fit for Apache on disk.

## Key Highlights
* **Zero-bloat architecture:** Pure static HTML/CSS compiled from Markdown via Go templates (`baseof.html`, `list.html`, `single.html`) with zero database compute or Node dependencies.
* **Asset pipeline:** Stylesheets are managed natively through Hugo's asset pipeline (`resources.Get`) to preserve the original Anchor CMS typography and bypass local OS MIME-type quirks.
* **Subdomain isolation:** Custom Apache `.htaccess` rules allow the Hugo subdomain to run independently alongside the parent domain's PHP CMS without rewrite .