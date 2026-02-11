<script lang="ts">
	import { browser } from '$app/environment';
	import { Card } from 'flowbite-svelte';

	let email = '[email protected]';
	if (browser) email = 'hello@synergy+.org';
</script>

<div class="flex items-center justify-center min-h-screen">
	<Card size="lg" class="gap-4">
		<h1 class="text-2xl text-white">About the privacy of Synergy+</h1>

		<span>we're private!</span>


		
	</Card>
</div>
