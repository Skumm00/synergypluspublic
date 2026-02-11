<script lang="ts">
	import { browser } from '$app/environment';
	import LoadingBanner from '$lib/LoadingBanner.svelte';
	import { loadGradebook } from '$lib/cache';
	import { gradebook, gradebookLoaded } from '$lib/stores';

	if (!$gradebook && browser) loadGradebook();

	const loadingMessages = [
        "As seen on TV!",
        "Should not be used while driving.",
        "1% sugar!",
        "Don't stare at the bugs!",
        "Awesome!",
        "100% pure!",
        "Cheaters get banned!",
		"You can toggle assignments in 'Trends'!",
		"Coming to stores near you!",
		"It's here!",
		"Forcing dark mode since 2023!",
		"It's finished! Kinda!",
		"Kind of math free!",
		"Call your Mom!",
		"Excitement!",
		"More than 2 sold!",
		"One of a kind (not really)!",
		"Heaps of hits on YouTube!",
		"The navbar doesn't do anything!",
		"Check it out!",
		"Holy cow, man!",
		"It's your grades!",
		"Reticulating splines!",
		"SynergyPlus, whoo!",
		"Singleplayer!",
		"Keyboard compatible!",
		"I've got a bad feeling about this!",
		"We use fuzzy logic!",
		"That's no moon!",
		"You can access GPA now!",
		"Create!",
		"Fetching grades!",
		"Priming grades...",
		"Exclusive!",
		"The bee's knees!",
		"Down with O.P.P.!",
		"Kinda closed source!",
		"Wow!",
		"Not on steam!",
		"¿Dónde está la biblioteca?",
		"Awesome community!",
		"We're off!",
		"Fade to Black!",
		"Enhanced!",
		"90% bug free!",
		"NP is not in P!",
		"12 herbs and spices!",
		"<LOADING_SPLASH>",
		"9/10 dentists recommend us!",
		"Ask your doctor!",
		"Indie!",
		"e4 e6 d4 d5!",
		"Ceci n'est pas une splash screen!",
		"Euclidian!",
		"Now in 2D!",
		"Inspirational!",
		"FHS CS Club is cool!",
		"Complex cellular automata!",
		"Thousands of features!",
		"Try it!",
		"Sensational!",
		"Guaranteed!",
		"Macroscopic!",
		"You totally failed that test!",
		"Now in 10 frames per second!",
		"Runs on Chromebooks now!",
		"Dark mode for all!",
		"I'm sure you did great on your test!",
		"Only taking 7 APs this year?",
		"Tell your friends about us!",
		"Good luck!",
		"GPA screen fixed!",
		"Skipping tests is easy!",
		"Google En Passant!",
		"It's never not okay to fail!",
		"I'm proud of you :) !",
		"That test was curved!",
		"That test wasn't curved!",
		"Scoring 1610!",
		"Hello, World!",
		"Vertices and Edges!",
		"3/7 Bridges remain in Königsberg!",
		"O(n log n) time!",
		"Hypersonic!",
		"300x Faster!",
		"Limited Edition!",
    ];


	function getRandomLoadingMsg() {
        return loadingMessages[Math.floor(Math.random() * loadingMessages.length)];
    }

</script>

<LoadingBanner show={!$gradebookLoaded} loadingMsg={getRandomLoadingMsg()}/>



<slot />
