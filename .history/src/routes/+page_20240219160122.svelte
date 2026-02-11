<script lang="ts">
	import { browser } from '$app/environment';
	import { goto } from '$app/navigation';
	import { studentAccount } from '$lib/stores';
	import { StudentAccount } from '$lib/synergy';
	import { Button, Card } from 'flowbite-svelte';
	import {
		ChartOutline,
		ClockOutline,
		EyeSlashOutline,
		GithubSolid,
		GridPlusOutline,
		BuildingOutline
	} from 'flowbite-svelte-icons';

	if (browser && localStorage.getItem('token')) {
		if (!$studentAccount) {
			const { username, password, domain } = JSON.parse(localStorage.getItem('token') ?? '{}');
			$studentAccount = new StudentAccount(domain, username, password);
		}

		goto('/grades');
	}
</script>


<div class="flex items-center justify-center min-h-screen bg-gray-900 text-gray-100">

  <section>
    <div
      class="mx-auto max-w-screen-xl px-4 py-32 lg:flex lg:h-screen lg:items-center"
    >
      <div class="mx-auto max-w-4xl text-center">
        <h1
          class="bg-gradient-to-r from-green-300 via-blue-500 to-purple-600 bg-clip-text text-4xl font-extrabold text-transparent sm:text-5xl"
        >
          StudentVue sucks.<br>
  
          <span class="sm:block text-3xl"> But it doesn't have to. </span>
        </h1>
  
        <p class="mx-auto mt-4 max-w-xl sm:text-xl/relaxed">
          Introducing Synergy+, the modern gradebook for StudentVue.
        </p>
  
        <div class="mt-8 flex flex-wrap justify-center gap-4">
          
          <a href = "/login">
            <button id='btn-more' class='block w-full rounded border bg-blue-600 border-blue-600 px-12 py-3 text-sm font-medium text-white hover:bg-blue-600 focus:outline-none focus:ring active:bg-blue-500 sm:w-auto' data-target='drop'><i></i>Log In</button>
          </a>
          
          <a href = "/signup">
            <button id='btn-more' class='block w-full rounded border border-blue-600 px-12 py-3 text-sm font-medium text-white hover:bg-blue-600 focus:outline-none focus:ring active:bg-blue-500 sm:w-auto' data-target='drop' style="background-color:#1d4ed8"><i></i>Sign Up</button>
          </a>
          
        </div>
        
      </div>
    </div>
  </section>

  



  <script src="https://cdnjs.cloudflare.com/ajax/libs/flowbite/1.8.0/flowbite.min.js"></script>

</div>