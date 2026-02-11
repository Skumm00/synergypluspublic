<script>
	import { browser } from '$app/environment';
	import { page } from '$app/stores';
	import {
		Sidebar,
		SidebarBrand,
		SidebarGroup,
		SidebarItem,
		SidebarWrapper
	} from 'flowbite-svelte';
	import {
		AdressBookOutline,
		ArrowRightToBracketSolid,
		BellOutline,
		FileLinesOutline,
		FolderOpenOutline,
		MailBoxOutline,
		UserCircleOutline
	} from 'flowbite-svelte-icons';
	import { loadStudentInfo } from './cache';
	import { studentInfo } from './stores';

	import { faBook, faBell, faEnvelope, faLock, faUserCircle } from '@fortawesome/free-solid-svg-icons';
	import '@fortawesome/fontawesome-free/css/all.css';

	import Fa from 'svelte-fa'


	function logOut() {
		localStorage.clear();
		location.assign('/login');
	}

	if (!$studentInfo && browser) loadStudentInfo();
</script>

<nav class="bg-white border-b border-gray-200 px-4 py-1.5 dark:bg-gray-800 dark:border-gray-700 fixed left-0 right-0 top-0 z-50">
	<div class="flex flex-wrap justify-between items-center">
	  <div class="flex justify-start items-center">
	  
		
		<a href="/" class="flex items-center justify-between mr-4">
		  <img
			src="https://synergy-plus.vercel.app/static/media/synergyplus.66a8d0c1367f658c0c37.png"
			class="mr-6 h-11 mt-0"
			alt="Logo"
		  />
		</a>
	  </div>
	  <div class="flex items-center lg:order-2">
  
  
		<button
		  data-drawer-target="drawer-navigation"
		  data-drawer-toggle="drawer-navigation"
		  aria-controls="drawer-navigation"
		  class="p-2 mr-2 text-gray-600 rounded-lg cursor-pointer md:hidden hover:text-gray-900 hover:bg-gray-100 focus:bg-gray-100 dark:focus:bg-gray-700 focus:ring-2 focus:ring-gray-100 dark:focus:ring-gray-700 dark:text-gray-400 dark:hover:bg-gray-700 dark:hover:text-white"
		>
		  <svg
			aria-hidden="true"
			width="22px" 
			height="22px"
			fill="currentColor"
			viewBox="0 0 22 22"
			xmlns="http://www.w3.org/2000/svg"
		  >
			<path
			  fill-rule="evenodd"
			  d="M4 7H20V9H4V7ZM4 12H20V14H4V12ZM4 17H20V19H4V17Z"
			  clip-rule="evenodd"
			></path>
		  </svg>
		  
		  <span class="sr-only">Toggle sidebar</span>
		</button>

		
		
	  
  
  
  
		<!-- Apps -->
		
		<!-- Dropdown menu -->
		
	  </div>
	</div>
</nav>

<Sidebar activeUrl={$page.url.pathname} class="h-screen border-r border-gray-600">
	<SidebarWrapper class="h-screen flex flex-col justify-between">
		<SidebarGroup>

			<SidebarItem class = "pb-8" label="">
				
			</SidebarItem>
			

			<SidebarItem class = "pb-2" label="Gradebook" href="/grades">
				<svelte:fragment slot="icon">
					<Fa icon={faBook} class="focus:outline-none" />
				</svelte:fragment>
			</SidebarItem>

			<SidebarItem class = "pb-2" label="Attendance" href="/attendance">
				<svelte:fragment slot="icon">
					<Fa icon={faBell} class="focus:outline-none" />
				</svelte:fragment>
			</SidebarItem>


			<SidebarItem class = "pb-2" label="Messages" href="/messages" >
				<svelte:fragment slot="icon">
					<Fa icon={faEnvelope} class="focus:outline-none" />
				</svelte:fragment>
			</SidebarItem>
			<div class="border-b border-gray-500"></div>

			<SidebarItem on:click={logOut} label="Log Out" href="/login">
				<svelte:fragment slot="icon">
					<Fa icon={faLock} class="focus:outline-none" />
				</svelte:fragment>
			</SidebarItem>

		</SidebarGroup>

		<SidebarGroup>
			<SidebarItem label={$studentInfo?.FormattedName ?? ''} href="/studentinfo">
				<svelte:fragment slot="icon">
					<Fa icon={faUserCircle} class="focus:outline-none" />
				</svelte:fragment>
			</SidebarItem>

			
		</SidebarGroup>
	</SidebarWrapper>
</Sidebar>
