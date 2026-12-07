<script setup lang="ts">
import {
	useDocumentVisibility,
	useIntersectionObserver,
	usePreferredReducedMotion,
	useResizeObserver,
} from '@vueuse/core';
import { computed, onBeforeUnmount, onMounted, ref, useId, useTemplateRef, watch, type VNode } from 'vue';

export interface LiquidBubbleImage {
	// Image source URL.
	src: string;
	// Optional destination URL; without it, the image is not clickable.
	href?: string;
	// Alternative text for the image.
	alt?: string;
}

export interface LiquidBubbleProps {
	// Number of bubbles when `images` is not provided.
	count?: number;
	// Image bubbles; when provided, its length determines the bubble count.
	images?: LiquidBubbleImage[];
	// Primary liquid color.
	color?: string;
	// Accent color mixed into the liquid gradient.
	accentColor?: string;
	// Minimum bubble diameter in pixels.
	minSize?: number;
	// Maximum bubble diameter in pixels.
	maxSize?: number;
	// Goo filter blur radius; reduced automatically for small bubbles.
	blur?: number;
	// Text displayed inside the button.
	label?: string;
	// Bubble rise-speed multiplier; values are clamped to at least 0.1.
	riseSpeed?: number;
	// Pauses or resumes the bubble animations.
	paused?: boolean;
	// Distance from the button to the container bottom, as a CSS length or pixels.
	targetOffset?: string | number;
	// Target browsing context for image links.
	linkTarget?: string;
	// Relationship attributes applied to image links.
	linkRel?: string;
}

const props = withDefaults(defineProps<LiquidBubbleProps>(), {
	count: 6,
	color: '#42d392',
	accentColor: '#647eff',
	minSize: 24,
	maxSize: 64,
	blur: 11,
	label: 'Become a sponsor',
	riseSpeed: 1,
	paused: false,
	targetOffset: '24px',
	linkTarget: '_blank',
	linkRel: 'noopener noreferrer',
});

const emit = defineEmits<{
	click: [event: MouseEvent];
}>();
defineSlots<{
	bubble?: (props: { index: number; image?: LiquidBubbleImage; size: number }) => VNode[];
}>();

const container = useTemplateRef<HTMLDivElement>('liquid-container');
const target = useTemplateRef<HTMLDivElement>('liquid-target');
const liquidBase = useTemplateRef<HTMLDivElement>('liquid-base');
const filterId = `liquid-${useId().replace(/[^\w-]/g, '')}`;
const reducedMotion = usePreferredReducedMotion();
const visibility = useDocumentVisibility();
const inView = ref(true);
const playing = computed(
	() => !props.paused && inView.value && visibility.value === 'visible' && reducedMotion.value !== 'reduce',
);
const minimumSize = computed(() => Math.max(4, Math.min(props.minSize, props.maxSize)));
const maximumSize = computed(() => Math.max(minimumSize.value, props.minSize, props.maxSize));
const fusionBlur = computed(() => Math.max(0, Math.min(props.blur, minimumSize.value / 4)));
const riseSpeed = computed(() => (Number.isFinite(props.riseSpeed) ? Math.max(0.1, props.riseSpeed) : 1));
const containerStyle = computed(() => {
	const style: Record<string, string> = { height: '100%' };
	style['--liquid'] = props.color;
	style['--accent'] = props.accentColor;
	style['--target-offset'] =
		typeof props.targetOffset === 'number' ? `${props.targetOffset}px` : props.targetOffset;
	return style;
});

// Seed each bubble's parameters by its ID so prop changes do not reshuffle its path.
const bubbles = computed(() => {
	const count = props.images === undefined ? Math.max(0, Math.floor(props.count)) : props.images.length;
	return Array.from({ length: count }, (_, id) => {
		let seed = id + 1;
		// Mulberry32 keeps the generated parameters deterministic for each bubble.
		const random = () => {
			seed = (seed + 1831565813) | 0;
			let value = Math.imul(seed ^ (seed >>> 15), 1 | seed);
			value = (value + Math.imul(value ^ (value >>> 7), 61 | value)) ^ value;
			return ((value ^ (value >>> 14)) >>> 0) / 4294967296;
		};

		return {
			id,
			image: props.images?.[id],
			size: minimumSize.value + random() * (maximumSize.value - minimumSize.value),
			across: (id + 0.15 + random() * 0.7) / Math.max(1, count),
			speed: 26 + random() * 26,
			sway: 8 + random() * 22,
			waves: 5 + random() * 9,
			reach: 140 + random() * 160,
			phase: random() * Math.PI * 2,
		};
	});
});

const animations = new Map<number, { duration: number; parts: Animation[] }>();
const phases = new Map<number, number>();
let frame: number | undefined;

/**
 * Applies smoothstep easing to a value clamped to the [0, 1] range.
 * @param value The raw progress value.
 * @returns The eased progress value.
 */
function smooth(value: number) {
	const clamped = Math.max(0, Math.min(1, value));
	return clamped * clamped * (3 - 2 * clamped);
}

/**
 * Cancels active Web Animations while preserving each bubble's normalized timeline phase.
 */
function cancelAnimations() {
	animations.forEach(({ duration, parts }, id) => {
		const currentTime = parts[0]?.currentTime;
		// Keep the next animation rebuild at the same relative point in its cycle.
		if (typeof currentTime === 'number') {
			phases.set(id, (((currentTime % duration) + duration) % duration) / duration);
		}
		parts.forEach((animation) => animation.cancel());
	});
	animations.clear();
}

/**
 * Measures the button and rebuilds synchronized Web Animations for every bubble.
 */
function animateBubbles() {
	cancelAnimations();

	const activeIds = new Set(bubbles.value.map((bubble) => bubble.id));
	// Remove saved phases for bubbles that no longer exist.
	phases.forEach((_, id) => {
		if (!activeIds.has(id)) phases.delete(id);
	});
	const root = container.value;
	const content = target.value;
	const base = liquidBase.value;
	if (!root || !content || !base || reducedMotion.value === 'reduce') return;

	const bounds = root.getBoundingClientRect();
	const contentBounds = content.getBoundingClientRect();
	if (!bounds.width || !bounds.height || !contentBounds.width || !contentBounds.height) return;

	// Align the liquid base with the measured button bounds.
	const left = contentBounds.left - bounds.left;
	const top = contentBounds.top - bounds.top;
	base.style.left = `${left}px`;
	base.style.top = `${top}px`;
	base.style.bottom = 'auto';
	base.style.width = `${contentBounds.width}px`;
	base.style.height = `${contentBounds.height}px`;
	base.style.transform = 'none';
	const round = contentBounds.height / 2;
	const flat = Math.max(0, contentBounds.width - contentBounds.height);
	const particles = root.querySelectorAll<HTMLElement>('.liquid-particle');
	const highlights = root.querySelectorAll<HTMLElement>('.bubble-highlight');

	/**
	 * Returns the outward normal and signed distance from the button's capsule outline.
	 * @param x Horizontal position in container coordinates.
	 * @param y Vertical position in container coordinates.
	 */
	const outline = (x: number, y: number) => {
		const axis = x - left - round;
		const dx = axis - Math.min(flat, Math.max(0, axis));
		const dy = y - top - round;
		const distance = Math.hypot(dx, dy);
		return distance ? [dx / distance, dy / distance, distance - round] : [0, -1, -round];
	};
	/** Checks whether a bubble radius stays outside the button's inner boundary. */
	const fits = (x: number, y: number, radius: number, normalX: number, normalY: number, clear: number) => {
		for (let i = 0; i < 48; i++) {
			const angle = (i * Math.PI) / 24;
			const dx = radius * Math.cos(angle);
			const dy = radius * Math.sin(angle);
			if (dx * normalX + dy * normalY < -clear && outline(x + dx, y + dy)[2] > 12) return false;
		}
		return true;
	};

	for (const bubble of bubbles.value) {
		const particle = particles[bubble.id];
		const highlight = highlights[bubble.id];
		const drop = particle?.querySelector<HTMLElement>('.liquid-drop');
		const stump = particle?.querySelector<HTMLElement>('.neck-root');
		const tail = particle?.querySelector<HTMLElement>('.neck-tail');
		const skin = highlight?.querySelector<HTMLElement>('.bubble-skin');
		if (!particle || !highlight || !drop || !stump || !tail) continue;

		const radius = bubble.size / 2;
		// Distribute release points along the capsule perimeter, including its rounded ends.
		const walked = ((1 - Math.cos(Math.PI * bubble.across)) / 2) * (flat + 2.4 * round) - 1.2 * round;
		const turn = (walked - Math.min(flat, Math.max(0, walked))) / round;
		const outX = left + round + walked - turn * round + round * Math.sin(turn);
		const outY = top + round * (1 - Math.cos(turn));
		// Spread landing positions across the container using the same normalized bubble position.
		const targetX = radius + bubble.across * Math.max(0, bounds.width - bubble.size);
		const aim = targetX - outX;
		const lift = 1.5 * radius + 14;
		const bend = Math.max(bubble.reach, Math.abs(aim) / (Math.abs(Math.tan(turn)) + 0.9));
		const lead = Math.abs(aim) > 0.01 ? Math.max(0, Math.tan(turn) / aim) : 0;
		/**
		 * Shapes the neck path so the bubble rises away from its release point and bends toward its destination.
		 */
		const branch = (up: number) => {
			const past = Math.max(0, up - lift / 2);
			return 1 - Math.exp(-lead * Math.max(0, up) - (past * past) / (past + lift) / bend);
		};
		/** Follows the surface tangent before detachment, then uses the curved neck path. */
		const aside = (up: number) => (up < 0 ? Math.tan(turn) * up : aim * branch(up));

		// Find where the growing neck clears the button surface.
		let detached = lift;
		let low = 0;
		let high = lift;
		for (let i = 0; i < 12; i++) {
			detached = (low + high) / 2;
			if (outline(outX + aside(detached), outY - detached)[2] < lift) low = detached;
			else high = detached;
		}

		// Model the attached stretch first, followed by the free upward flight.
		const snap = 1.1;
		// Start at a reduced scale and sink slightly into the button before pulling free.
		const small = Math.min(0.8, (0.75 * contentBounds.height) / (2.2 * radius));
		const sunk = -(1.1 * radius * small + 3) * Math.cos(turn);
		const travel = Math.max(1, outY - detached + radius + fusionBlur.value * 3);
		/**
		 * Converts rise distance to elapsed time with an eased velocity profile.
		 * @param risen Vertical distance traveled in pixels.
		 */
		const flight = (risen: number) =>
			(risen - 49.5 * (1 - Math.exp(-risen / 90))) / (bubble.speed * riseSpeed.value);
		const duration = snap + flight(travel);
		const carry = Math.min(0.5, Math.max(0.1, (bubble.speed * snap) / (0.45 * (detached - sunk) * 2.3)));
		const swing = 0.3 * Math.sqrt(radius / 32);
		const rootDepth = Math.min(8, radius * 0.4);
		// Shade each bubble according to its position across the button gradient.
		const slant = (100 * Math.PI) / 180;
		const gradientX = (outX - left - contentBounds.width / 2) * Math.sin(slant);
		const gradientY = (outY - top - round) * -Math.cos(slant);
		const shade =
			0.5 +
			(gradientX + gradientY) / (contentBounds.width * Math.sin(slant) + contentBounds.height * -Math.cos(slant));
		const tint = `color-mix(in srgb, var(--liquid), var(--accent) ${45 * Math.max(0, Math.min(1, shade))}%)`;
		particle.style.setProperty('--bubble-color', tint);
		highlight.style.setProperty('--bubble-color', tint);

		const drops: Keyframe[] = [];
		const lights: Keyframe[] = [];
		const stumps: Keyframe[] = [];
		const tails: Keyframe[] = [];
		const skins: Keyframe[] = [];
		let neckX = outX;
		let neckY = outY;
		let spin = turn;
		let parting = 0;

		// Add dense keyframes around detachment; the browser interpolates the rest without Vue updates.
		const moments = [0, snap];
		for (let second = 0.035; second < Math.min(duration, snap + 0.85); second += 0.035) {
			moments.push(second);
		}
		for (let i = 1; i <= 60; i++) {
			moments.push(snap + flight(travel * (i / 60) ** 2));
		}
		moments.sort((a, b) => a - b);

		// Convert each timeline sample into synchronized drop, highlight, and neck transforms.
		for (const second of moments) {
			const held = Math.min(1, second / snap);
			const free = Math.max(0, second - snap);
			let risen = 0;
			if (free > 0) {
				// Invert the rise-time function with binary search to recover vertical travel.
				let lower = 0;
				let upper = travel;
				for (let i = 0; i < 20; i++) {
					risen = (lower + upper) / 2;
					if (flight(risen) < free) lower = risen;
					else upper = risen;
				}
			}

			const up = sunk + (detached - sunk) * ((1 - carry) * smooth(held) + carry * held * held) + risen;
			const x =
				outX + aside(up) + Math.sin((risen / travel) * bubble.waves + bubble.phase) * bubble.sway * branch(up);
			const y = outY - up;
			const [normalX, normalY, clear] = outline(x, y);
			if (!free) {
				// Track the neck root only while the bubble remains attached.
				neckX = x - normalX * (clear + rootDepth);
				neckY = y - normalY * (clear + rootDepth);
				spin = Math.atan2(normalX, -normalY);
			}

			let formed = small + (1 - small) * smooth(held / 0.9);
			// Shrink the attached bubble until it no longer intersects the capsule interior.
			if (!free && !fits(x, y, 1.1 * radius * formed, normalX, normalY, clear)) {
				let low = 0;
				let high = formed;
				for (let i = 0; i < 10; i++) {
					const candidate = (low + high) / 2;
					if (fits(x, y, 1.1 * radius * candidate, normalX, normalY, clear)) low = candidate;
					else high = candidate;
				}
				formed = low;
			}
			const grown = formed * (1 - 0.15 * (risen / travel));
			const stretch =
				held < 0.5
					? -0.1 * (1 - held / 0.5)
					: held < 1
						? 0.13 * (held * 2 - 1) ** 2
						: 0.13 * Math.exp(-free / swing) * Math.cos((free / swing) * 5.5);
			const wide = 1 - stretch * 0.75;
			const long = 1 + stretch;
			const shape = `rotate(${spin}rad) scale(${wide}, ${long}) rotate(${-spin}rad)`;
			const transform = `translate(${x - radius}px, ${y - radius}px) ${shape} scale(${grown})`;
			const offset = Math.min(1, second / duration);
			drops.push({ offset, transform });
			const out = Math.max(0, Math.min(1, clear / (radius * formed) + 0.2));
			const fade = Math.max(0.22, 1 - risen / 420);
			lights.push({ offset, transform, opacity: bubble.image ? 1 : out * fade });
			if (skin) {
				// Reveal image bubbles outward from the center after detachment.
				const open = smooth((free - 0.12) / 0.75);
				skins.push({ offset, '--bubble-open': `${open * 80}%` });
			}

			// Compute how the neck root and tail contract as the connection breaks.
			const body = radius * grown * long;
			const gap = Math.max(0, clear - body);
			if (!free) parting = gap;
			const thick =
				(10 + 0.35 * radius) * smooth((held - 0.45) / 0.2) -
				(0.35 * radius - 3) * (Math.max(0, held - 0.65) / 0.35) ** 1.5;
			const drawn = Math.min(1, free / 0.11);
			const sunken = Math.min(1, free / 0.13);
			const again = Math.min(1, Math.max(0, free - 0.13) / 0.22);
			const stumpLength = free
				? rootDepth - 2 * sunken + 0.62 * parting * (1 - sunken) ** 2 + 7 * Math.sin(again * Math.PI)
				: rootDepth + 0.62 * gap;
			const tailLength = free ? body * (1 - 0.2 * drawn) + 0.45 * parting * (1 - drawn) ** 2 : body + 0.45 * gap;

			stumps.push({
				offset,
				transform: `translate(${neckX}px, ${neckY}px) rotate(${spin}rad) scale(${again < 1 ? (thick + 17 * sunken) / 20 : 0}, ${Math.max(0, stumpLength) / 20})`,
			});
			tails.push({
				offset,
				transform: `translate(${x}px, ${y}px) rotate(${spin + Math.PI}rad) scale(${drawn < 1 ? (thick + 5 * drawn) / 20 : 0}, ${tailLength / 20})`,
			});
		}

		const durationMs = duration * 1000;
		const options: KeyframeAnimationOptions = {
			duration: durationMs,
			iterations: Infinity,
			easing: 'linear',
		};
		const pulseFrames: Keyframe[] = [
			{ offset: 0, scale: 1 },
			{ offset: Math.max(0, snap - 0.07) / duration, scale: 1 },
			{ offset: snap / duration, scale: 1.04, easing: 'ease-out' },
			{ offset: Math.min(1, (snap + 0.18) / duration), scale: 1 },
			{ offset: 1, scale: 1 },
		];
		// Resume the saved phase, or stagger new bubbles to avoid a synchronized start.
		const phase = phases.get(bubble.id) ?? (bubble.id + 0.3) / bubbles.value.length;
		const parts: [HTMLElement, Keyframe[]][] = [
			[drop, drops],
			[highlight, lights],
			[stump, stumps],
			[tail, tails],
		];
		if (skin) parts.push([skin, skins]);
		const group = parts.map(([element, keyframes]) => {
			const animation = element.animate(keyframes, options);
			animation.currentTime = phase * durationMs;
			if (!playing.value) animation.pause();
			return animation;
		});
		const pulseOptions: KeyframeAnimationOptions = { ...options, composite: 'add' };
		// Pulse the button and liquid base in sync with this bubble's release.
		const pulses = [content, base].map((element) => {
			const animation = element.animate(pulseFrames, pulseOptions);
			animation.currentTime = phase * durationMs;
			if (!playing.value) animation.pause();
			return animation;
		});
		const animationGroup = [...group, ...pulses];
		if (bubble.image) {
			let wanted = 1;
			let gliding = false;
			// Ease hover speed changes to avoid abrupt jumps in the image bubble animation.
			const glide = () => {
				const rate = animationGroup[0]?.playbackRate ?? wanted;
				const value = rate + (wanted - rate) / 8;
				const next = Math.abs(wanted - value) < 0.01 ? wanted : value;
				animationGroup.forEach((animation) => (animation.playbackRate = next));
				gliding = Math.abs(next - wanted) > 0.01;
				if (gliding) requestAnimationFrame(glide);
			};
			const setPlaybackRate = (rate: number) => {
				// Reuse the glide loop to transition smoothly to the requested playback rate.
				wanted = rate;
				if (!gliding) {
					gliding = true;
					requestAnimationFrame(glide);
				}
			};
			highlight.onpointerenter = () => setPlaybackRate(0);
			highlight.onpointerleave = () => setPlaybackRate(1);
		}
		animations.set(bubble.id, { duration: durationMs, parts: animationGroup });
	}
}

/**
 * Coalesces resize and prop-change updates into one animation-frame rebuild.
 */
function scheduleAnimation() {
	if (frame !== undefined) cancelAnimationFrame(frame);
	frame = requestAnimationFrame(() => {
		frame = undefined;
		animateBubbles();
	});
}

// Recalculate geometry when the container or button changes size.
useResizeObserver([container, target], scheduleAnimation);
// Pause work while the component is outside the viewport.
useIntersectionObserver(container, ([entry]) => {
	inView.value = entry?.isIntersecting ?? false;
});
// Rebuild timelines when animation inputs change and pause them when playback is disabled.
watch([bubbles, fusionBlur, riseSpeed, reducedMotion], scheduleAnimation, { flush: 'post' });
watch(playing, (value) => {
	animations.forEach(({ parts }) => {
		parts.forEach((animation) => (value ? animation.play() : animation.pause()));
	});
});
onMounted(scheduleAnimation);
onBeforeUnmount(() => {
	if (frame !== undefined) cancelAnimationFrame(frame);
	cancelAnimations();
	phases.clear();
});
</script>

<template>
	<div ref="liquid-container" class="liquid-container" :style="containerStyle">
		<svg class="filter-defs" aria-hidden="true" focusable="false">
			<defs>
				<filter :id="filterId" x="-20%" y="-20%" width="140%" height="140%" color-interpolation-filters="sRGB">
					<feGaussianBlur in="SourceGraphic" :stdDeviation="fusionBlur" result="blur" />
					<feColorMatrix in="blur" mode="matrix" values="1 0 0 0 0  0 1 0 0 0  0 0 1 0 0  0 0 0 26 -11" />
				</filter>
			</defs>
		</svg>

		<div class="goo-layer" :style="{ filter: `url(#${filterId})` }" aria-hidden="true">
			<div ref="liquid-base" class="liquid-base"></div>
			<div v-for="bubble in bubbles" :key="bubble.id" class="liquid-particle">
				<div class="liquid-drop" :style="{ width: `${bubble.size}px`, height: `${bubble.size}px` }"></div>
				<div class="neck neck-root"></div>
				<div class="neck neck-tail"></div>
			</div>
		</div>

		<div class="highlight-layer" :class="{ 'has-image-bubbles': props.images?.length }">
			<template v-for="bubble in bubbles" :key="bubble.id">
				<component
					:is="bubble.image?.href ? 'a' : 'div'"
					class="bubble-highlight"
					:class="{ 'bubble-link': !!bubble.image?.href }"
					:href="bubble.image?.href"
					:target="bubble.image?.href ? linkTarget : undefined"
					:rel="bubble.image?.href ? linkRel : undefined"
					:aria-label="bubble.image?.href ? bubble.image.alt || 'Open linked image' : undefined"
					:aria-hidden="bubble.image?.href || bubble.image?.alt ? undefined : 'true'"
					:style="{ width: `${bubble.size}px`, height: `${bubble.size}px` }"
				>
					<slot name="bubble" :index="bubble.id" :image="bubble.image" :size="bubble.size">
						<template v-if="bubble.image">
							<img :src="bubble.image.src" :alt="bubble.image.alt ?? ''" loading="lazy" decoding="async" />
							<span class="bubble-skin" aria-hidden="true"></span>
						</template>
					</slot>
				</component>
			</template>
		</div>

		<div ref="liquid-target" class="liquid-target" @click="emit('click', $event)">
			<button class="sponsor-button" type="button">
				<svg class="heart-icon" viewBox="0 0 24 24" aria-hidden="true" focusable="false">
					<path fill="currentColor"
						d="M12 21s-9-5.6-9-12a5.5 5.5 0 0 1 9-4.2A5.5 5.5 0 0 1 21 9c0 6.4-9 12-9 12Z" />
				</svg>
				<span>{{ label }}</span>
			</button>
		</div>
	</div>
</template>

<style scoped>
@property --bubble-open {
	syntax: '<percentage>';
	inherits: false;
	initial-value: 0%;
}

.liquid-container {
	position: relative;
	width: 100%;
	isolation: isolate;
	container-type: inline-size;
}

.filter-defs {
	position: absolute;
	width: 0;
	height: 0;
	pointer-events: none;
}

.goo-layer,
.highlight-layer {
	position: absolute;
	inset: 0;
	pointer-events: none;
}

.liquid-base {
	position: absolute;
	bottom: var(--target-offset, 24px);
	left: 50%;
	width: min(360px, calc(100% - 48px));
	height: 72px;
	box-sizing: border-box;
	border-radius: 999px;
	transform: translateX(-50%);
}

.sponsor-button {
	width: min(360px, calc(100cqw - 48px));
	height: 72px;
	box-sizing: border-box;
	border-radius: 999px;
}

.liquid-base {
	background: linear-gradient(100deg, var(--liquid), color-mix(in srgb, var(--liquid) 55%, var(--accent)));
}

.liquid-particle {
	display: contents;
}

.liquid-drop,
.bubble-highlight,
.neck {
	position: absolute;
	top: 0;
	left: 0;
	will-change: transform;
}

.liquid-drop,
.bubble-highlight {
	border-radius: 50%;
	transform: translateY(-200vh);
}

.liquid-drop,
.neck {
	background: var(--bubble-color, var(--liquid));
}

.neck {
	top: -20px;
	left: -10px;
	width: 20px;
	height: 20px;
	transform: scale(0);
	transform-origin: 50% 100%;
}

.bubble-highlight {
	overflow: hidden;
	background: radial-gradient(circle at 32% 26%, color-mix(in srgb, white 42%, var(--bubble-color)), transparent 46%);
	box-shadow: inset 0 -2px 2px #06140d1a;
}

.bubble-link {
	display: block;
	pointer-events: auto;
	cursor: pointer;
}

.bubble-link:focus-visible {
	outline: 2px solid var(--liquid);
	outline-offset: 3px;
}

.bubble-highlight :deep(img) {
	display: block;
	width: 100%;
	height: 100%;
	border-radius: inherit;
	object-fit: cover;
}

.bubble-skin {
	position: absolute;
	inset: -2px;
	border-radius: inherit;
	background:
		radial-gradient(circle at 32% 26%, color-mix(in srgb, white 42%, var(--bubble-color)), transparent 46%),
		var(--bubble-color);
	-webkit-mask: radial-gradient(circle, transparent calc(var(--bubble-open) - 9%), #000 var(--bubble-open));
	mask: radial-gradient(circle, transparent calc(var(--bubble-open) - 9%), #000 var(--bubble-open));
	pointer-events: none;
}

.liquid-target {
	position: absolute;
	z-index: 1;
	display: flex;
	bottom: var(--target-offset, 24px);
	left: 50%;
	width: max-content;
	max-width: calc(100% - 48px);
	transform: translateX(-50%);
}

.sponsor-button {
	display: flex;
	align-items: center;
	justify-content: center;
	gap: 10px;
	padding: 12px 20px;
	border: 0;
	color: #06140d;
	background: transparent;
	font-family: inherit;
	font-size: clamp(14px, 5.5cqw, 22px);
	font-weight: 750;
	line-height: 1.2;
	cursor: pointer;
	-webkit-tap-highlight-color: transparent;
}

.sponsor-button:focus-visible {
	outline: 2px solid var(--liquid);
	outline-offset: 6px;
}

.sponsor-button:hover {
	color: #0c3020;
}

.heart-icon {
	flex: none;
	width: 1em;
	height: 1em;
}

@media (prefers-reduced-motion: reduce) {
	.liquid-particle {
		display: none;
	}

	.highlight-layer.has-image-bubbles {
		display: flex;
		flex-wrap: wrap;
		align-content: flex-start;
		justify-content: center;
		gap: 8px;
		padding: 16px;
		box-sizing: border-box;
	}

	.highlight-layer.has-image-bubbles .bubble-highlight {
		position: relative;
		top: auto;
		left: auto;
		transform: none;
	}

	.bubble-skin {
		display: none;
	}

	.highlight-layer:not(.has-image-bubbles) {
		display: none;
	}
}
</style>
