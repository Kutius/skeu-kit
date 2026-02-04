# skeu-kit

A small collection of skeuomorphic (tactile) UI components. The goal of this repository is to build and showcase UI elements that feel physical through lighting, material, depth, and interaction.

## Goals

- Collect and document interesting skeuomorphic component implementations.
- Keep each component reusable and easy to extract.
- Support both light and dark themes to observe how materials and lighting adapt.

## What is included

Current components (work in progress):

- `src/components/base/RetroKnob.vue` knob (drag to rotate, value binding)
- `src/components/base/RockerSwitch.vue` rocker switch (3D perspective, LED state)
- `src/components/DevicePanel.vue` panel container (used for presentation)

Entry page: `src/pages/index.vue`

## Tech stack

- Vue 3 + TypeScript + Vite
- Vue Router (with `unplugin-vue-router` for route organization)
- Tailwind CSS v4
- VueUse (theme handling in `src/composables/dart.ts`)

## Local development

This repo includes `bun.lock` and uses Bun by default:

```bash
bun install
bun run dev
```

Other scripts:

```bash
# production build
bun run build

# preview the build output
bun run preview

# eslint auto-fix (only .ts/.vue under src)
bun run fix
```

## Conventions

- Components are kept mostly self-contained (template, interaction, and styles in one `.vue` file).
- This is not intended to be a general-purpose UI library; it is closer to a set of reusable implementation references.
- Prefer CSS/Tailwind for lighting and depth; avoid introducing external UI libraries unless necessary.
- Dark mode is not a simple invert; shadows/highlights are adjusted to match the new lighting context.

## Adding a new component

1. Create a new component under `src/components/base/`.
2. Add a demo on `src/pages/index.vue` (or create a new page).
3. Reuse `src/components/DevicePanel.vue` for consistent presentation when applicable.

## License

MIT
