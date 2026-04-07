<script lang="ts">
	import './layout.css';
	import favicon from '$lib/assets/favicon.svg';

	let { children } = $props();
</script>

<svelte:head><link rel="icon" href={favicon} /></svelte:head>
<aside class="bg-white shadow shadow-gray-200 space-y-4 px-3 flex flex-col fixed top-0 pt-5 inset-y-0 w-60">
    <button class="hover:bg-gray-100 rounded cursor-pointer active:text-blue-600 transition-colors duration-300 ease-in-out tracking-wide">Home</button>
    <button class="hover:bg-gray-100 rounded cursor-pointer active:text-blue-600 transition-colors duration-300 ease-in-out tracking-wide">About</button>
    <button class="hover:bg-gray-100 rounded cursor-pointer active:text-blue-600 transition-colors duration-300 ease-in-out tracking-wide">Contacts</button>
</aside>
<main class="ml-61">
{@render children()}
</main>