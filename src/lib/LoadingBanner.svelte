<script lang="ts">
	import { Spinner } from 'flowbite-svelte';
	import { fade, fly } from 'svelte/transition';

	export let show = true;
	export let loadingMsg = 'Loading...';
	import { Card } from 'flowbite-svelte';

</script>

{#if show}


<Card class="pt-10 mt-14 fixed justify-center items-center h-25 w-full shadow-none dark:bg-gray-900 bg-gray-900 border-0 dark:text-white text-xl max-w-none">

	<div class="flex justify-center items-center pt-4 mt-5 mr-5">
		<div class="left-1/2 fixed top-10rem bg-gray-900 rounded-lg opacity-90 z-10">
			<div><Spinner size="5" class="m-4" />
			<span class="dark:text-white mr-4 justify-center items-center">{loadingMsg}</span>
		</div>
	</div>


</Card>

	
{/if}
