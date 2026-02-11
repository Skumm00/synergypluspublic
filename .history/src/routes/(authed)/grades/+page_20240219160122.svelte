<script lang="ts">
	import { getColorForGrade, removeClassID } from '$lib/index';
	import { gradebook, gradebookLoaded, studentAccount } from '$lib/stores';
	import { Button, Card, Dropdown, DropdownItem, Progressbar } from 'flowbite-svelte';
	import { ChevronDownSolid, ChevronUpSolid, MapPinOutline } from 'flowbite-svelte-icons';
	import { onMount } from 'svelte';
	import { faUser, faRotateRight, faCog } from '@fortawesome/free-solid-svg-icons';
	import '@fortawesome/fontawesome-free/css/all.css';

	import Fa from 'svelte-fa'
	import { studentInfo } from '$lib/stores';


	

	let dropdownOpen = false;

	let isHovered = false;

	function startSpinner() {
		isHovered = true;
	}

	function stopSpinner() {
		isHovered = false;
	}
	

	const showDropdown = () => {
		dropdownOpen = true;
	};

	const changeReportPeriod = async (period: number) => {
		dropdownOpen = false;

		$gradebookLoaded = false;
		$gradebook = await $studentAccount?.grades(period);
		$gradebookLoaded = true;
	};

	export function get({ params }) {
    // This function is used for server-side rendering
    const now = new Date();
    const time = now.toLocaleTimeString();
    const date = now.toLocaleDateString();
    return {
      props: {
        time,
        date,
      },
    };
  }

	let greeting = '';


	onMount(() => {
		const currentTime = new Date().getHours();

		if (currentTime >= 5 && currentTime < 12) {
		greeting = 'Good Morning';
		} else if (currentTime >= 12 && currentTime < 18) {
		greeting = 'Good Afternoon';
		} else {
		greeting = 'Good Evening';
		}
	});

	let time: string;
	let formattedDate: string;


	onMount(() => {
		const now = new Date();
		const options2: Intl.DateTimeFormatOptions = {
		hour: 'numeric',
		minute: 'numeric',
		hour12: true, // If you want to use 12-hour format, set this to true
		};
    	time = now.toLocaleTimeString(undefined, options2);

		const options = { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' };
		formattedDate = now.toLocaleDateString(undefined, options);
	});

</script>

<style>
	@keyframes spin {
	  to {
		transform: rotate(360deg);
	  }
	}
  
	.rotate-on-hover:hover {
	  animation: spin 1s linear infinite;
	}
  </style>





{#if $gradebook}




	<div class="m-4 flex flex-col justify-center">

		

		

		<div class="flex justify-center h-8">
			
		</div>


		<Card class="shadow-none dark:bg-gray-900 bg-gray-900 mt-2 border-0 dark:text-white text-xl max-w-none">

			<div class = "flex flex-row">
				<div>
					<h2 class = "text-sm">{greeting},</h2>
					<h1 style="font-size: 28px;">{$studentInfo?.FormattedName ?? ''}</h1>
					<p class = "mt-2 text-sm dark:text-blue-200 text-blue-200"> Updated at {time} • {formattedDate}</p>
				</div>

				<div class="ml-auto">
					<Button color="light" on:click={showDropdown}>
						{$gradebook.ReportingPeriod._GradePeriod}
		
						{#if dropdownOpen}
							<ChevronUpSolid size="xs" class="ml-2 focus:outline-none" />
						{:else}
							<ChevronDownSolid size="xs" class="ml-2 focus:outline-none" />
						{/if}
					</Button>
					<Dropdown bind:open={dropdownOpen}>
						{#each $gradebook.ReportingPeriods.ReportPeriod ?? [] as period, index}
							<DropdownItem on:click={() => changeReportPeriod(index)} class="flex items-center">
								{#if period._GradePeriod == $gradebook.ReportingPeriod._GradePeriod}
									<MapPinOutline size="sm" class="mr-2" />
								{/if}
								{period._GradePeriod}
							</DropdownItem>
						{/each}
					</Dropdown>
					
				</div>

				

			</div>


		</Card>

		
	</div>

	<ol class="space-y-3 px-8 pb-4">
		{#each $gradebook.Courses.Course ?? [] as course, index}
		
			<li>
				<Card 
					class="border-0 dark:text-white text-xl max-w-none flex flex-row justify-between items-center h-20"
					href="/grades/{index.toString()}"
				>
				

				<div class="w-12 h-12 flex items-center justify-center bg-primary-600 rounded-full mr-4">
					<span class="text-3xl tracking-tight font-extrabold lg:text-3xl text-gray-100 dark:text-gray-100 whitespace-nowrap">{course._Period}</span>
				</div>
				<div class="flex flex-col">
					<span class="line-clamp-1 mb-1" style="font-weight: bold">{removeClassID(course._Title)}</span>
					<span style="display: flex; align-items: center;">
						<Fa icon={faUser} style="margin-right: 0.3rem; font-size: 0.9rem;" />
						<span class="text-sm">{course._Staff}</span>
					  </span>				</div>

				<div class="flex flex-col shrink-0 ml-auto mr-4 w-1/3">
					<span class="shrink-0 ml-auto mr-2 pb-2" style="font-weight: bold">
						{course.Marks.Mark._CalculatedScoreRaw}%
						({course.Marks.Mark._CalculatedScoreString})
					</span>
					
				</div>



					
				

					
					
				</Card>
			</li>
		{/each}
	</ol>
{/if}
