<script>
	import { greet } from "../../service/greet";


	let name = 'Wallace';
    
	
</script>



<p class="text-2xl">Greet button</p>
<div class="flex justify-center">
	<button onclick={()=> greet(name)} class="cursor-pointer bg-orange-500 px-5 py-3 rounded hover:bg-orange-400 w-50  text-white transition-colors duration-500 ease-in-out">Greet</button>
</div>
