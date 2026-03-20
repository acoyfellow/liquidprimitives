<script lang="ts">
	import { env } from '$env/dynamic/public';
	import { onMount, tick } from 'svelte';

	/** Served from `static/hero-background.mp4`. Override with `PUBLIC_VIDEO_URL` in `.env` if needed. */
	const DEFAULT_HERO_VIDEO = '/hero-background.mp4';

	const PRIMITIVES = [
		{
			num: '01',
			word: 'AGENT',
			sub: 'HARNESSES',
			hot: 'DISPOSABLE',
			body: 'Claude Code. Codex. A million alternatives popping up every week. The harness changes exponentially. I keep catching myself getting attached to one, then watching it stop serving me. The harness is liquid. Whatever works today might not tomorrow.'
		},
		{
			num: '02',
			word: 'MODELS',
			sub: '',
			hot: 'HOT SWAPPABLE',
			body: 'Hot-swappable. Cheaper and more specific every day. The model is the brain—and I find myself swapping it out the moment a better one shows up. No model loyalty.'
		},
		{
			num: '03',
			word: 'SOURCE',
			sub: 'CODE',
			hot: 'EPHEMERAL',
			body: "Code is nearly free and nearly instantaneous. AI generates it, modifies it, discards it. The files on disk are liquid—they flow, shift, disappear. I've stopped treating code as sacred. It's the output of intent, not the intent itself. The spec is what matters."
		},
		{
			num: '04',
			word: 'DOCS',
			sub: '',
			hot: 'AUTO-GENERATED',
			body: "The runoff from specs. If the schema shifts, the docs flow to match it in the same breath. I've stopped treating docs as sacred artifacts I maintain by hand. Auto-generated. Ephemeral. Swappable."
		},
		{
			num: '05',
			word: 'PROMPTS',
			sub: '',
			hot: 'DECAYING',
			body: 'They feel like craft because they fit the current model so well—until the next model leap makes half of them noise it already knows. As models improve, the walls evaporate—and so do the input tokens I spent building them.'
		}
	];

	const chars = 'LIQUID PRIMITIVES';
	const glitchChars = '!@#$%^&*()_+-=[]{}|;:,.<>?';

	let loaded = $state(false);
	let glitchText = $state('LIQUID PRIMITIVES');
	let activeSection = $state(0);
	let textEl: SVGTextElement | undefined = $state();

	onMount(() => {
		const bootTimer = setTimeout(() => {
			loaded = true;
		}, 1200);

		const interval = setInterval(() => {
			let result = '';
			for (let i = 0; i < chars.length; i++) {
				if (Math.random() < 0.1) {
					result += glitchChars[Math.floor(Math.random() * glitchChars.length)];
				} else {
					result += chars[i];
				}
			}
			glitchText = result;
		}, 50);

		let raf = 0;
		function loop() {
			if (textEl) {
				const time = Date.now() * 0.001;
				textEl.setAttribute(
					'transform',
					`translate(${Math.sin(time * 2) * 3}, ${Math.cos(time * 3) * 2})`
				);
			}
			raf = requestAnimationFrame(loop);
		}

		void tick().then(() => {
			raf = requestAnimationFrame(loop);
		});

		function onScroll() {
			activeSection = Math.floor(window.scrollY / window.innerHeight);
		}
		window.addEventListener('scroll', onScroll, { passive: true });

		return () => {
			clearTimeout(bootTimer);
			clearInterval(interval);
			cancelAnimationFrame(raf);
			window.removeEventListener('scroll', onScroll);
		};
	});
</script>

<svelte:head>
	<title>Liquid Primitives: Building on a Stream</title>
	<meta
		name="description"
		content="Five parts I treat as ephemeral. Things that could collapse into nothing overnight. Things I'm ready to swap out without mourning."
	/>
	<link rel="icon" href="/icon.svg" type="image/svg+xml" />
</svelte:head>

<div class="overflow-x-hidden bg-black text-white">
	<video
		autoplay
		loop
		muted
		playsinline
		class="fixed inset-0 h-full w-full object-cover"
		style="opacity: 0.4;"
	>
		<source src={env.PUBLIC_VIDEO_URL ?? DEFAULT_HERO_VIDEO} type="video/mp4" />
	</video>

	<div
		class="pointer-events-none fixed inset-0 z-20 opacity-30"
		style="background: repeating-linear-gradient(0deg, transparent, transparent 2px, rgba(0,0,0,0.3) 2px, rgba(0,0,0,0.3) 4px);"
	></div>

	<div
		class="fixed inset-0 z-50 flex items-center justify-center bg-black transition-opacity duration-1000"
		style:opacity={loaded ? 0 : 1}
		style:pointer-events={loaded ? 'none' : 'auto'}
	>
		<div class="text-center">
			<div class="relative">
				<p
					class="font-mono absolute text-sm tracking-[0.5em]"
					style="color: #ff0040; transform: translate(-4px, 0); opacity: 0.7;"
				>
					INITIALIZING
				</p>
				<p
					class="font-mono absolute text-sm tracking-[0.5em]"
					style="color: #00ff40; transform: translate(4px, 0); opacity: 0.7;"
				>
					INITIALIZING
				</p>
				<p class="font-mono text-sm tracking-[0.5em] text-white">INITIALIZING</p>
			</div>
			<div class="mx-auto mt-8 h-1 w-48 overflow-hidden bg-white/10">
				<div
					class="h-full bg-white"
					style="animation: bootProgress 1.2s ease-out forwards;"
				></div>
			</div>
		</div>
	</div>

	<div class="relative z-20">
		<section class="flex h-screen items-center justify-center">
			<div
				class="relative"
				style="opacity: {loaded ? 1 : 0}; transition-delay: 0.5s; transition-property: opacity; transition-duration: 1s;"
			>
				<svg width="100%" height="300" viewBox="0 0 1000 300" class="overflow-visible">
					<defs>
						<filter id="noise">
							<feTurbulence type="fractalNoise" baseFrequency="0.9" numOctaves="1" result="noise" />
							<feDisplacementMap in="SourceGraphic" in2="noise" scale="3" />
						</filter>
					</defs>

					<text
						x="500"
						y="180"
						text-anchor="middle"
						class="font-mono font-bold"
						style="font-size: clamp(40px, 10vw, 120px); fill: #ff0040; opacity: 0.8;"
						transform="translate(-2, -1)"
					>
						{glitchText}
					</text>

					<text
						x="500"
						y="180"
						text-anchor="middle"
						class="font-mono font-bold"
						style="font-size: clamp(40px, 10vw, 120px); fill: #00ff40; opacity: 0.8; mix-blend-mode: screen;"
						transform="translate(2, 1)"
					>
						{glitchText}
					</text>

					<text
						bind:this={textEl}
						x="500"
						y="180"
						text-anchor="middle"
						class="font-mono font-bold"
						style="font-size: clamp(40px, 10vw, 120px); fill: #ffffff;"
						filter="url(#noise)"
					>
						LIQUID PRIMITIVES
					</text>
				</svg>
			</div>
		</section>

		{#each PRIMITIVES as prim, i (prim.num)}
			{@const isActive = activeSection === i + 1}
			<section class="relative flex h-screen items-center overflow-hidden px-6 sm:px-8">
				<div
					class="pointer-events-none absolute inset-0 flex select-none items-center justify-center overflow-hidden"
					style="opacity: {isActive ? 0.06 : 0.02}; transition: opacity 0.5s;"
				>
					<span
						class="font-mono text-[40vw] font-black sm:text-[50vw] lg:text-[60vw]"
					>
						{prim.num}
					</span>
				</div>

				<div
					class="relative z-10 w-full max-w-full px-0 sm:px-8 lg:px-16"
					style="opacity: {isActive ? 1 : 0.2}; transform: {isActive
						? 'translateX(0) rotate(0deg)'
						: 'translateX(-30px) rotate(-1deg)'}; transition: all 0.6s cubic-bezier(0.16, 1, 0.3, 1);"
				>
					<div
						class="mb-4 inline-block border px-3 py-1 font-mono text-xs tracking-wider"
						style="border-color: {isActive ? '#ff0040' : 'rgba(255,255,255,0.2)'}; color: {isActive
							? '#ff0040'
							: 'rgba(255,255,255,0.4)'}; animation: {isActive
							? 'blink 1s steps(1) infinite'
							: 'none'};"
					>
						{prim.hot}
					</div>

					<div class="mb-6 flex flex-col gap-2 sm:mb-8 lg:flex-row lg:items-baseline lg:gap-4">
						<h2
							class="text-4xl font-black tracking-tighter sm:text-5xl md:text-6xl lg:text-[10vw] leading-none"
							style="-webkit-text-stroke: {isActive
								? 'none'
								: '1px white'}; color: {isActive ? 'white' : 'transparent'}; transition: all 0.5s;"
						>
							{prim.word}
						</h2>
						{#if prim.sub}
							<span
								class="text-2xl font-light tracking-tight sm:text-3xl md:text-4xl lg:text-[6vw]"
								style="color: {isActive ? 'rgba(255,255,255,0.4)' : 'rgba(255,255,255,0.1)'}; transition: color 0.5s;"
							>
								{prim.sub}
							</span>
						{/if}
					</div>

					<p
						class="max-w-3xl text-base leading-relaxed text-white/60 sm:text-lg md:text-xl lg:text-2xl"
					>
						{prim.body}
					</p>

					<div
						class="mt-8 h-px origin-left bg-white"
						style="transform: {isActive ? 'scaleX(1)' : 'scaleX(0)'}; transition: transform 0.8s cubic-bezier(0.16, 1, 0.3, 1); max-width: 300px;"
					></div>
				</div>

				<div
					class="absolute right-4 top-1/2 hidden -translate-y-1/2 font-mono text-[10px] sm:block lg:right-8 xl:right-16 lg:text-xs"
					style="writing-mode: vertical-rl; opacity: {isActive ? 0.5 : 0.1}; transition: opacity 0.5s;"
				>
					PRIMITIVE_{prim.num}
				</div>
			</section>
		{/each}
	</div>
</div>
