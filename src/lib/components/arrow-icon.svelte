<script lang="ts">
	let className = '';
	export { className as class };
	export let strokeWidth = 1.5;
</script>

<!-- An SVG instead of the → glyph: font metrics put the glyph off center -->
<svg
	class={className}
	viewBox="0 0 24 24"
	fill="none"
	stroke="currentColor"
	stroke-width={strokeWidth}
	stroke-linecap="round"
	stroke-linejoin="round"
	aria-hidden="true"
>
	<path d="M4 12h16M14 6l6 6-6 6" />
</svg>
