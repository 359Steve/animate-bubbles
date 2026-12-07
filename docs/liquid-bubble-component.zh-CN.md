# 让按钮长出气泡：LiquidBubble 组件介绍

一个按钮可以只是一个按钮，也可以成为一段动效的起点。`LiquidBubble` 是一个 Vue 3 液态气泡按钮组件：气泡从按钮边缘鼓起，与按钮短暂相连，再断开并向上漂浮。传入图片后，图片气泡还会带有由中心向外展开的揭示效果。

这篇文章介绍它适合什么场景、如何快速接入，以及组件背后的交互设计。

## 适合放在哪里

液态气泡效果适合用来突出页面中的一个主要操作，例如赞助入口、作品集链接、订阅按钮或活动 CTA。它不是通用布局容器：按钮结构固定，项目只需要通过 `label` 设置按钮文案，气泡则可以通过数量、颜色、速度和图片数据进行配置。

## 快速开始

安装组件，并在应用入口导入样式：

```bash
npm install animate-bubbles
```

```vue
<script setup lang="ts">
import { LiquidBubble } from 'animate-bubbles';
import 'animate-bubbles/style.css';
</script>

<template>
	<div class="bubble-stage">
		<LiquidBubble
			label="支持这个项目"
			color="#42d392"
			accent-color="#647eff"
			:count="7"
		/>
	</div>
</template>

<style scoped>
.bubble-stage {
	height: 320px;
}
</style>
```

组件会填满父元素的高度，因此示例为舞台容器设置了明确高度。按钮本身始终由组件渲染；默认插槽不能替换按钮内容，文案通过 `label` 传入。

## 让气泡携带图片

图片气泡可以用于展示项目、团队成员或合作伙伴。`href` 是可选的：有链接时图片可点击打开，没有链接时图片只负责展示。

```vue
<script setup lang="ts">
import { LiquidBubble, type LiquidBubbleImage } from 'animate-bubbles';
import 'animate-bubbles/style.css';

const projects: LiquidBubbleImage[] = [
	{
		src: '/images/project-one.webp',
		href: 'https://example.com/project-one',
		alt: '项目一',
	},
	{
		src: '/images/project-two.webp',
		alt: '项目二',
	},
];
</script>

<template>
	<LiquidBubble :images="projects" label="探索我们的项目" />
</template>
```

链接默认在新标签页打开，并带有 `noopener noreferrer`。如需调整链接行为，可设置 `link-target` 和 `link-rel`。

## 常用配置

- `count`：未提供 `images` 时的气泡数量。
- `min-size` / `max-size`：随机气泡直径范围，单位为像素。
- `color` / `accent-color`：控制液体主色和渐变混合色。
- `blur`：控制气泡融合效果。
- `rise-speed`：调整气泡上升速度。
- `paused`：由应用控制动画暂停或继续。
- `target-offset`：设置按钮距舞台底部的距离。
- `click` 事件：在按钮被点击时接收原始 `MouseEvent`。

组件还提供名为 `bubble` 的具名插槽，可自定义气泡本身的内容；它不会替换底部按钮。完整参数说明请查看[英文 README](../README.md)或[中文 README](../README.zh-CN.md)。

## 动效如何保持流畅

动画几何会根据按钮的实际尺寸重新计算。每个气泡有稳定的参数序列，因此调整颜色或尺寸不会让气泡突然换一条出生轨迹。气泡会先沿按钮胶囊形边缘长出液桥，随后逐渐脱离并独立上升；动画关键帧交由 Web Animations API 播放，避免每一帧都触发 Vue 状态更新。

组件也会在容器尺寸变化时重新计算轨迹，并在页面不可见或组件滚出视口时暂停动画。用户系统开启“减少动态效果”后，运动动画会关闭；图片气泡会以静态列表呈现。

## 小结

`LiquidBubble` 把一个固定结构的按钮和一组可配置气泡组合在一起。接入时准备好容器尺寸、设置按钮文案，再按需要传入颜色、数量或图片，就可以为页面的重点操作添加轻量而有辨识度的动效。
