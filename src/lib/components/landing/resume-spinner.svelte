<script lang="ts">
	export let text: string;
	export let url: string;

	let interval: ReturnType<typeof setInterval> = setInterval(() => {}, 0);

	const getDiameter = (text: string) => {
		return Math.floor(text.length * 3.2);
	};

	const handleMouseEnter = () => {
		if (interval) clearInterval(interval);

		interval = setInterval(() => {
			if (diameter === Math.floor(getDiameter(text) * 0.8)) {
				clearInterval(interval);
				return;
			}

			diameter -= 1;
		}, 10);
	};

	const handleMouseLeave = () => {
		if (interval) clearInterval(interval);

		interval = setInterval(() => {
			if (diameter === getDiameter(text)) {
				clearInterval(interval);
				return;
			}

			diameter += 1;
		}, 10);
	};

	$: diameter = getDiameter(text);
</script>

<div class="group relative h-24 w-24 rounded-full md:h-32 md:w-32">
	<svg class="animate-spin [animation-duration:_10s]" viewBox="0 0 140 140">
		<path
			id="text-diameter"
			d="M {diameter},0 A {diameter},{diameter} 0 0 1 -{diameter},0 A {diameter},{diameter} 0 0 1 {diameter},0"
			fill="none"
			transform="translate(70, 70)"
		/>
		<text
			class="text-md fill-secondary font-medium tracking-wide transition-[letter-spacing,_fill] group-focus-within:fill-secondary/60 group-hover:fill-secondary/60 group-hover:tracking-widest"
		>
			<textPath href="#text-diameter">
				<tspan>
					{text}
					<tspan
						class="transition-opacity duration-300 group-focus-within:opacity-0 group-hover:opacity-0 firefox:group-hover:invisible"
					>
						&nbsp; - &nbsp;{text}
					</tspan>
				</tspan>
			</textPath>
		</text>
	</svg>
	<a
		href={url}
		download="Baptiste DAUPHOUY.pdf"
		aria-label={text}
		class="absolute left-0 top-0 flex h-full w-full rotate-90 items-center justify-center rounded-full transition-[transform,_color] duration-300 hover:rotate-0 hover:text-secondary/60 focus-visible:text-secondary/60"
		on:mouseenter={handleMouseEnter}
		on:mouseleave={handleMouseLeave}
		on:focus={handleMouseEnter}
		on:blur={handleMouseLeave}
	>
		<!-- An SVG instead of the → glyph: font metrics put the glyph off the circle's center -->
		<svg
			class="h-6 w-6 md:h-8 md:w-8"
			viewBox="0 0 24 24"
			fill="none"
			stroke="currentColor"
			stroke-width="1.5"
			stroke-linecap="round"
			stroke-linejoin="round"
			aria-hidden="true"
		>
			<path d="M4 12h16M14 6l6 6-6 6" />
		</svg>
	</a>
</div>
