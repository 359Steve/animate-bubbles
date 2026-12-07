# animate-bubbles

[English documentation](./README.md)

一个基于 Vue 3 的液态按钮气泡组件。气泡从按钮边缘释放、与按钮短暂连接后脱离并向上漂浮。图片气泡支持揭示动画和可选链接。

## 安装

```bash
npm install animate-bubbles
```

组件要求 Vue 3.5+，并将 `@vueuse/core` 作为运行时依赖安装。

## 使用

```vue
<script setup lang="ts">
import { LiquidBubble } from 'animate-bubbles';
import 'animate-bubbles/style.css';
</script>

<template>
	<LiquidBubble
		label="支持我"
		color="#42d392"
		accent-color="#647eff"
	/>
</template>
```

组件也支持默认导入：

```ts
import LiquidBubble from 'animate-bubbles';
```

按钮结构固定；使用 `label` 设置按钮文字，不提供用于替换按钮的默认插槽。

## 图片气泡和链接

传入 `images` 后，数组中的图片会作为气泡循环显示。`href` 为可选项：传入时图片可点击打开链接，不传入时图片仅作展示。

```vue
<script setup lang="ts">
import { LiquidBubble, type LiquidBubbleImage } from 'animate-bubbles';
import 'animate-bubbles/style.css';

const images: LiquidBubbleImage[] = [
	{ src: '/images/project-a.webp', href: 'https://example.com/project-a', alt: '项目 A' },
	{ src: '/images/project-b.webp', alt: '项目 B' },
];
</script>

<template>
	<LiquidBubble :images="images" label="查看项目" />
</template>
```

## Props

| 属性 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `count` | `number` | `6` | 未传入 `images` 时的气泡数量 |
| `images` | `LiquidBubbleImage[]` | `undefined` | 图片气泡数据；传入后由数组长度决定气泡数量 |
| `color` | `string` | `#42d392` | 液体主色 |
| `accentColor` | `string` | `#647eff` | 渐变混合色 |
| `minSize` | `number` | `24` | 气泡最小直径（像素） |
| `maxSize` | `number` | `64` | 气泡最大直径（像素） |
| `blur` | `number` | `11` | 气泡融合模糊半径 |
| `label` | `string` | `Become a sponsor` | 按钮显示文字 |
| `riseSpeed` | `number` | `1` | 上升速度倍率，最小值为 `0.1` |
| `paused` | `boolean` | `false` | 暂停或继续动画 |
| `targetOffset` | `string \| number` | `24px` | 按钮距容器底部的距离；数字按像素计算 |
| `linkTarget` | `string` | `_blank` | 图片链接的打开方式 |
| `linkRel` | `string` | `noopener noreferrer` | 图片链接的 `rel` 属性 |

## 插槽和事件

- `bubble` 插槽可自定义气泡内容，提供 `index`、可选的 `image` 和像素单位的 `size`。提供 `images` 时可用它替换默认图片渲染。
- 组件触发 `click` 事件，并传出原始 `MouseEvent`。
- 根容器支持常规的 `class`、`style` 和 HTML 属性。

`LiquidBubbleImage` 包含必需的 `src` 和可选的 `href`、`alt`。链接默认在新标签页打开，并使用 `noopener noreferrer`。

系统启用“减少动态效果”时，运动气泡会隐藏；如果传入了图片，图片会以静态列表显示。

## 本地开发

```bash
npm install
npm run typecheck
npm run build
```

Vite 会将组件构建到 `dist/`：`index.js` 为 ESM 入口，`style.css` 为组件样式，`types/` 包含 TypeScript 声明。发布包包含构建产物、README 和许可证。

## 发布到 npm

确认 npm 包名可用，并已登录有权限发布的账号后，在仓库根目录执行：

```bash
npm version patch
npm publish
```

`npm publish` 会先运行 `prepublishOnly` 自动构建。发布次版本或主版本时，将 `patch` 替换为 `minor` 或 `major`。
