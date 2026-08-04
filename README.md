# Vue IDB Cache

<!-- github-readme-standard: full -->

Vue IDB Cache is a Vue 3 example application that fetches images from an API and caches them in IndexedDB for later visits.

## What is Vue IDB Cache?

This repository demonstrates an image gallery whose browser-side cache is backed by IndexedDB. It keeps the cache implementation, gallery UI, and IndexedDB access as separate project concerns.

It is an application example, not a published package; `package.json` marks it private.

## Why Vue IDB Cache?

- Repeated image loads should be able to reuse browser-local data rather than always re-fetching it.
- IndexedDB caching is easier to reason about when its data access is kept behind a small utility/composable boundary.
- The project gives a concrete Vue 3, TypeScript, Vite, Pinia, and TailwindCSS example rather than a framework-agnostic abstraction.

## How it works

1. The gallery requests image data from its configured API.
2. The cache layer stores image responses in IndexedDB.
3. Later loads read cached images when available and render them in the gallery.

## Quick start

### Requirements

- Node.js
- pnpm; the repository rejects other package managers during install.
- An Unsplash API key for fetching image data.

### Install

```sh
pnpm install
```

Create `.env` with your own key:

```sh
UNSPLASH_KEY=replace-with-your-key
```

### Run the gallery

```sh
pnpm dev
```

Vite starts on port `4200` in the current project configuration.

## Architecture

- `src/composables/` contains the image-cache composable.
- `src/idb.ts` contains the IndexedDB utility layer.
- `src/components/` and `src/views/` render the gallery and application views.

## Known limitations

- Fetching new images requires a valid Unsplash API key; never commit that key.
- This is an example application rather than a reusable published package.
- The repository has no detected top-level license, so reuse terms are not currently granted.

## Verify

```sh
pnpm lint
pnpm build
```

## License

No license is currently granted.
