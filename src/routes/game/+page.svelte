<script lang="ts">
	import Card from '$lib/Card.svelte';
</script>

<!-- Other Player's Hand -->
<div class="relative flex">
	{#each [0, 1, 2, 3, 4] as i (i)}
		<Card back={true} class="absolute left-[-{i}cm]" />
		<p>{i}</p>
	{/each}
</div>

