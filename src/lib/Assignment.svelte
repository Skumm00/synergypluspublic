<script lang="ts">
	import DateBadge from '$lib/DateBadge.svelte';
	import { getColorForGrade } from '$lib/index';
	import { hypotheticalGradebook } from '$lib/stores';
	import {
		Badge,
		Button,
		Card,
		Checkbox,
		Dropdown,
		DropdownItem,
		Input,
		Progressbar
	} from 'flowbite-svelte';
	import { ChevronDownSolid, InfoCircleOutline } from 'flowbite-svelte-icons';
	import { onDestroy } from 'svelte';
	import { writable } from 'svelte/store';

	export let name: string;
	export let pointsEarned: number;
	export let pointsPossible: number;
	export let id: string;
	export let category: string | undefined = undefined;
	export let date: Date | undefined = undefined;
	export let hypotheticalMode = false;
	export let hidden = false;
	export let notForGrade = false;
	export let hypothetical = false;
	export let hypotheticalCategoryOptions: string[] = [];

	let categoryDropdownOpen = false;

	const getCategoryColor = (category: string) => {
		if (category.match(/final/i)) return 'red';
		if (category.match(/test|quiz|assessment/i)) return 'purple';
		if (category.match(/homework|classwork|activity|activities/i)) return 'green';
		return 'primary';
	};

	$: percentage = hypotheticalMode
		? ($hypotheticalGradebook[id].pointsEarned / $hypotheticalGradebook[id].pointsPossible) * 100
		: (pointsEarned / pointsPossible) * 100;

	let pointsEarnedInput = writable($hypotheticalGradebook[id].pointsEarned.toString());
	let pointsPossibleInput = writable($hypotheticalGradebook[id].pointsPossible.toString());

	const earnedUnsubscribe = pointsEarnedInput.subscribe((pointsEarned) => {
		$hypotheticalGradebook[id].pointsEarned = parseFloat(pointsEarned);
	});

	const possibleUnsubscribe = pointsPossibleInput.subscribe((pointsPossible) => {
		$hypotheticalGradebook[id].pointsPossible = parseFloat(pointsPossible);
	});

	const hypotheticalUnsubscribe = hypotheticalGradebook.subscribe((gradebook) => {
		if (!gradebook[id]) {
			console.error(`Missing expected hypothetical assignment ${id} with name ${name}`);
			return;
		}

		if (gradebook[id].pointsEarned !== parseFloat($pointsEarnedInput))
			$pointsEarnedInput = gradebook[id].pointsEarned.toString();

		if (gradebook[id].pointsPossible !== parseFloat($pointsPossibleInput))
			$pointsPossibleInput = gradebook[id].pointsPossible.toString();
	});

	onDestroy(() => {
		earnedUnsubscribe();
		possibleUnsubscribe();
		hypotheticalUnsubscribe();
	});
</script>

<Card class="dark:text-white max-w-none flex flex-row items-center sm:p-4">
	<div class="mr-2">
		{#if hypotheticalMode && hypothetical}
			<Input bind:value={name} class="w-48 inline" />

			{#if hypotheticalCategoryOptions.length > 0}
				<Button color="light">
					{category ?? 'Category'}
					<ChevronDownSolid size="xs" class="ml-2 focus:outline-none" />
				</Button>

				<Dropdown bind:open={categoryDropdownOpen}>
					{#each hypotheticalCategoryOptions as category}
						<DropdownItem
							on:click={() => {
								$hypotheticalGradebook[id].category = category;
								categoryDropdownOpen = false;
							}}
						>
							{category}
						</DropdownItem>
					{/each}
				</Dropdown>
			{/if}
		{:else}

		<span class="text-gray-400">

		
		<div class = "pb-1 text-gray-100">
			<span>{name}</span>
		</div>
			

	
		{#if category && !hypothetical}
			
				{category} | 
		{/if}
		{#if percentage == Infinity}
			Extra Credit |
		{/if}
		{#if hypotheticalMode ? isNaN($hypotheticalGradebook[id].pointsEarned) : isNaN(pointsEarned)}
			Not Graded | 
		{/if}
		{#if notForGrade}
			
				{#if hypotheticalMode}
					<Checkbox bind:checked={$hypotheticalGradebook[id].notForGrade}>
						<span class="text-xs">Not For Grade</span>
					</Checkbox>
				{:else}
					Not For Grade
				{/if}
			|
		{/if}
		</span>
		{/if}
		

		{#if hypothetical && name != 'Hypothetical Assignment'}
			<Badge border color="dark">Hypothetical Assignment</Badge>
		{/if}
		{#if date}
			<DateBadge {date} />
		{/if}
	</div>

	<div class="mb-2 w-48 ml-auto shrink-0">
		<Progressbar
		color={getColorForGrade(percentage)}
		progress={Math.min(isNaN(percentage) ? 0 : percentage, 100)}
		animate={true}
		class="ml-auto sm:block w-full shrink-0"
		size="h-2"
		
	/>
	{#if hypotheticalMode}
			<div class="flex items-center">
				<Input type="number" size="sm" bind:value={$pointsEarnedInput} />
				<span class="mx-1"> / </span>
				<Input type="number" size="sm" bind:value={$pointsPossibleInput} />
			</div>
		{:else if isNaN(pointsEarned)}
			<div class="flex justify-between">
			<span>???/{pointsPossible}</span>
			<span class="ml-auto">
				{#if percentage != Infinity}
					(Not Entered)
				{/if}
			</span>
		</div>
		{:else}
		<div class="flex justify-between">
			<span>{pointsEarned}/{pointsPossible}</span>
			<span class="ml-auto">
				{#if percentage != Infinity}
					({Math.round(percentage * 100) / 100}%)
				{/if}
			</span>
		</div>
			
		{/if}
	</div>

	
	
</Card>
