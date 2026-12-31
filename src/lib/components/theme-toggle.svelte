<script lang="ts">
	import { onMount } from 'svelte';
	import { Moon, Sun } from '@lucide/svelte';

	let isDark = $state(false);

	onMount(() => {
		isDark = document.documentElement.classList.contains('dark');
	});

	function toggle() {
		isDark = !isDark;
		document.documentElement.classList.toggle('dark', isDark);
		try {
			localStorage.setItem('theme', isDark ? 'dark' : 'light');
		} catch {
			/* ignore (private mode) */
		}
	}
</script>

<button
	type="button"
	onclick={toggle}
	class="text-ink-soft hover:text-spot -mr-1.5 inline-flex size-11 items-center justify-center transition-colors lg:mr-0 lg:size-9"
	aria-label="深色模式"
	aria-pressed={isDark}
	title={isDark ? '切换为浅色模式' : '切换为深色模式'}
>
	{#if isDark}
		<Sun class="size-4.5" />
	{:else}
		<Moon class="size-4.5" />
	{/if}
</button>
