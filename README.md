# animate-bubbles

[简体中文](./README.zh-CN.md)

A liquid bubble button component for Vue 3. Bubbles emerge from the button edge, briefly connect to it, then detach and float upward. Image bubbles support a reveal animation and optional links.

## Installation

```bash
npm install animate-bubbles
```

The component requires Vue 3.5+ and installs `@vueuse/core` as a runtime dependency.

## Usage

```vue
<script setup lang="ts">
import { LiquidBubble } from 'animate-bubbles';
import 'animate-bubbles/style.css';
</script>

<template>
	<LiquidBubble
		label="Become a sponsor"
		color="#42d392"
		accent-color="#647eff"
	/>
</template>
```

The component is also available as the default export:

```ts
import LiquidBubble from 'animate-bubbles';
```

The button structure is fixed. Use `label` to set its text; there is no default slot for replacing the button.

## Image bubbles and links

Pass an `images` array to display looping image bubbles. The `href` field is optional: images with an `href` are clickable, while images without one are decorative.

```vue
<script setup lang="ts">
import { LiquidBubble, type LiquidBubbleImage } from 'animate-bubbles';
import 'animate-bubbles/style.css';

const images: LiquidBubbleImage[] = [
	{ src: '/images/project-a.webp', href: 'https://example.com/project-a', alt: 'Project A' },
	{ src: '/images/project-b.webp', alt: 'Project B' },
];
</script>

<template>
	<LiquidBubble :images="images" label="View projects" />
</template>
```

## Props

| Prop | Type | Default | Description |
| --- | --- | --- | --- |
| `count` | `number` | `6` | Number of bubbles when `images` is not provided |
| `images` | `LiquidBubbleImage[]` | `undefined` | Image bubbles; when provided, its length determines the bubble count |
| `color` | `string` | `#42d392` | Primary liquid color |
| `accentColor` | `string` | `#647eff` | Gradient accent color |
| `minSize` | `number` | `24` | Minimum bubble diameter in pixels |
| `maxSize` | `number` | `64` | Maximum bubble diameter in pixels |
| `blur` | `number` | `11` | Goo filter blur radius |
| `label` | `string` | `Become a sponsor` | Text displayed inside the button |
| `riseSpeed` | `number` | `1` | Rise-speed multiplier; values are clamped to at least `0.1` |
| `paused` | `boolean` | `false` | Pauses or resumes the animation |
| `targetOffset` | `string \| number` | `24px` | Distance from the button to the container bottom; numbers are pixels |
| `linkTarget` | `string` | `_blank` | Browsing context for image links |
| `linkRel` | `string` | `noopener noreferrer` | `rel` attribute for image links |

## Slots and events

- The `bubble` slot customizes bubble content. It receives `index`, optional `image`, and `size` in pixels. When `images` is provided, this slot replaces the default image rendering.
- The component emits a `click` event with the original `MouseEvent`.
- Standard `class`, `style`, and HTML attributes are forwarded to the root container.

`LiquidBubbleImage` requires `src` and optionally accepts `href` and `alt`. Links open in a new tab by default and use `noopener noreferrer`.

When reduced motion is enabled, animated bubbles are hidden. If images are provided, they are displayed as a static list.

## Local development

```bash
npm install
npm run typecheck
npm run build
```

Vite builds the component into `dist/`: `index.js` is the ESM entry, `style.css` contains the component styles, and `types/` contains TypeScript declarations. The published package includes the build output, README, and license.

## Publishing to npm

After confirming the package name is available and signing in with an account that can publish it, run these commands from the repository root:

```bash
npm version patch
npm publish
```

`npm publish` runs `prepublishOnly` to build the package. Replace `patch` with `minor` or `major` for other release types.
