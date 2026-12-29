---
name: 'Turtle Links'
git: 'https://github.com/chandertech/turtlelinks'
skills: 'TypeScript, Svelte, Supabase, Tailwind'
---

Turtle Links is a link management web app I was contracted to work on in 2023. It was meant to replace [Firebase Dynamic Links](https://firebase.google.com/support/dynamic-links-faq), which Google had announced it was shutting down. You pick a subdomain, then create short links under it that redirect to wherever you want, such as a page inside your app. It's no longer online.

## No dedicated back end

There's no separate back-end service. The dashboard reads and writes most of its data straight from the browser through [Supabase](https://supabase.com/), and Postgres row level security policies decide what each user can see and change. The only server code is a handful of small SvelteKit routes for things that need secret keys, like sending invites and registering domains.

## Features

- Short links with custom suffixes, resolved by a separate SvelteKit app that handles the redirects
- Subdomains registered on the fly through the Vercel domains API, with a mock version for local development
- Organizations, so a team can share links, with email invites for new members
- Passwordless login with Supabase magic links

The screenshots below show a redesign I did later, running on sample data.

<Img src="ex1.webp" alt="The Turtle Links dashboard, listing each organization's subdomains" />

<Img src="ex2.webp" alt="The short links set up under one subdomain" />

<Img src="ex3.webp" alt="An organization's members page" />
