<script lang="ts">
	import { Card } from 'flowbite-svelte';
</script>

<div class="flex items-center justify-center min-h-screen flex-col">
	<h2 class="text-2xl font-semibold text-gray-900 dark:text-white mb-4 ml-4 mt-8">How to create an account</h2>
	<Card padding="none" size="xl" class="max-w-xl flex flex-col">
		<figure class="flex flex-col justify-center items-center p-8 text-center bg-white rounded-t-lg border-b border-gray-200 md:rounded-t-none md:rounded-tl-lg md:border-e dark:bg-gray-800 dark:border-gray-700 mb-4">
		  <blockquote class="mx-auto mb-4 max-w-2xl text-gray-500 dark:text-gray-400">
			<h3 class="text-lg font-semibold text-gray-900 dark:text-white">1. <a href="https://ca-pleas-psv.edupoint.com/PXP2_Password_Help.aspx?S=Y" target="_blank"
				rel="noopener noreferrer">
				
				<u class="text-white" style=" text-decoration-color:#16BDCA">Set your Password</u>
				</a></h3>
			<p class="my-4 font-light"><span>
				This will lead you to the Forgot Password site on StudentVUE, but it allows you to set up your password
				for SynergyPlus. This can be the same password as your StudentVUE Password.
			</span></p>
		  </blockquote>
		  <img src="steponesignup.png" alt="" class="max-w-full h-auto">
		</figure>
		<figure class="flex flex-col justify-center items-center p-8 text-center bg-white rounded-tr-lg border-b border-gray-200 dark:bg-gray-800 dark:border-gray-700 mb-4">
		  <blockquote class="mx-auto mb-4 max-w-2xl text-gray-500 dark:text-gray-400">
			<h3 class="text-lg font-semibold text-gray-900 dark:text-white">2. Check your email</h3>
			<p class="my-4 font-light">After entering your email you should receive an email that will contain a link to set your password.
				(This may take a few minutes.)</p>
		  </blockquote>
		  <img src="steptwosignup.png" alt="" class="max-w-full h-auto">
		</figure>
		<figure class="flex flex-col justify-center items-center p-8 text-center bg-white rounded-tr-lg border-b border-gray-200 dark:bg-gray-800 dark:border-gray-700 mb-4">
		  <blockquote class="mx-auto mb-4 max-w-2xl text-gray-500 dark:text-gray-400">
			<h3 class="text-lg font-semibold text-gray-900 dark:text-white">3. Set up your new password</h3>
			<p class="my-4 font-light">You can now set up a text password alongside the default Google signin. This allows you to use Synergy+.</p>
		  </blockquote>
		  <img src="stepthreesignup.png" alt="" class="max-w-full h-auto">
		</figure>
		<figure class="flex flex-col justify-center items-center p-8 text-center bg-white rounded-bl-lg border-b border-gray-200 border-dashed md:border-b-0 md:border-e dark:bg-gray-800 dark:border-gray-700 mb-4">
		  <blockquote class="mx-auto mb-4 max-w-2xl text-gray-500 dark:text-gray-400">
			<h3 class="text-lg font-semibold text-gray-900 dark:text-white">4. <a href="https://synergyplus.vercel.app/login" target="_blank" rel="noopener noreferrer">
				<u class="text-white" style="text-decoration-color:#16BDCA">Log in</u>
			  </a>
			  to your account</h3>
			<p class="my-4 font-light">You're in! You can now use Synergy+.</p>
		  </blockquote>
		  <img src="stepfoursignup.png" alt="" class="max-w-full h-auto">
		</figure>
	  </Card>
</div>
