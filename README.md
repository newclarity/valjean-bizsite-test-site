# Valjean business test site

A sample school website converted from WordPress to [Hugo](https://gohugo.io/) by [Valjean](https://valjean.app/), served at `bizsite.newclarity.us` to test the whole move on a subdomain: conversion, hosting and redirects. The school is made up.

To repeat the conversion, install Valjean (newer than v0.1.2) and Hugo, then run these from this folder:

```bash
valjean convert --force bizsite.newclarity.us.yaml
```

```bash
hugo
```

```bash
valjean redirects build bizsite.newclarity.us.yaml
```

`wordpress/bizsite.sql` is the old WordPress database, with 30 pages and 8 posts. Its user accounts are made up and have no passwords. `bizsite.newclarity.us.yaml` holds the choices for the conversion, and `services.json` describes the Cloudflare redirects.

## Where the content came from

- Pages, posts and menus: the "University Website" blueprint in the [WordPress Blueprints gallery](https://github.com/WordPress/blueprints/tree/trunk/blueprints/organization-kentwood), made by WordPress.com with its Kentwood theme, licensed GPL-2.0 or later (see `LICENSE`). The site address, authors and e-mail addresses were replaced with made-up ones, and entries sent through the old contact form were removed.
- Pictures: all CC0 (public domain). `library-statue`, `campus`, `hurdles` and `sports-day-track` (cropped) are from pxhere.com, photos [890086](https://pxhere.com/en/photo/890086), [1007350](https://pxhere.com/en/photo/1007350) and [441782](https://pxhere.com/en/photo/441782). The logo is by Takashi Irie. The rest are from WordPress's Twenty Twenty-Four and Twenty Twenty-Five themes.

## What was done by hand

- The theme in `layouts/` and `static/css/`, including the header and footer. Valjean converted the front page's text (`content/_index.md`) and the menus (in `hugo.toml`); `layouts/home.html` lays that text out, and adds the links the old buttons lacked.
- The old contact page had a form. A static site can't receive one, so Valjean leaves it out and says so. The page gives the e-mail address.
