# Concert-Life

A website to keep track of your concerts, past and upcoming.

## Requirements

- Node.js 26 or later
- pnpm: `npm install -g pnpm@latest`

This project uses pnpm.

## Setup

```bash
git clone https://github.com/Nyssa0/Concert-Life.git
cd Concert-Life
pnpm install
cp .env.example .env
```

## Run the site

```bash
pnpm dev
```

The site runs at <http://localhost:3000>.


## Commit conventions

We use [gitmoji](https://gitmoji.dev), in English: `emoji [scope] Short description`

```
✨ [concerts] Add manual concert form
🐛 [auth] Fix redirect after login
👷 [ci] Run lint on every pull request
🎉 Start Nuxt project
```

- One commit = one logical change.
- The scope is optional and lowercase.
- Start the description with a capital letter and an imperative verb: `Add`, not `Added` or `Adds`.
- No final period, 72 characters maximum.
- If the reason is not obvious, explain it in the commit body, after a blank line.
- Pull request titles follow the same format.