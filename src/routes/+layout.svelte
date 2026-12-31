<script lang="ts">
	import '../app.css';
	import Header from '#lib/components/layout/header.svelte';
	import Footer from '#lib/components/layout/footer.svelte';
	import type { LayoutProps } from './$types';

	let { children }: LayoutProps = $props();
</script>

<div class="flex min-h-screen flex-col">
	<a
		href="#main-content"
		class="bg-paper text-spot border-spot sr-only fixed top-2 left-2 z-[60] border px-3 py-2 font-mono text-xs font-semibold focus:not-sr-only"
	>
		跳至正文
	</a>
	<Header />
	<main
		id="main-content"
		tabindex="-1"
		class="mx-auto w-full max-w-[80rem] flex-1 px-4 py-8 focus:outline-none sm:px-6 lg:px-10"
	>
		{@render children()}
	</main>
	<Footer />
</div>
