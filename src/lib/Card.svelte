<script lang="ts">
    import cardBack from '$lib/assets/cardback.png';

	let { card = 0, back = false, class: c = "" } = $props();

	function getCard(num: number) {
		let suit;
		if (num < 14) {
			suit = 'Spades';
		} else if (num < 27) {
			suit = 'Diamonds';
		} else if (num < 40) {
			suit = 'Clubs';
		} else {
			suit = 'Hearts';
		}
		let cardNum = num % 13;
		switch (cardNum) {
			case 1:
				return { card: 'Ace', suit };
			case 2:
			case 3:
			case 4:
			case 5:
			case 6:
			case 7:
			case 8:
			case 9:
			case 10:
				return { card: String(cardNum), suit };
			case 11:
				return { card: 'Jack', suit };
			case 12:
				return { card: 'Queen', suit };
			default:
				return { card: 'King', suit };
		}
	}
</script>

{#if !back}
    {#each [getCard(card)] as c, i (i)}
        <div class="card text-{c.suit === 'Hearts' || c.suit === 'Diamonds' ? 'red-800' : 'black'} {c}">
            <p class="text-{c.card === 'Queen' || c.card === 'Jack' ? '5' : '7'}xl font-bold">{c.card}</p>
            <p class="absolute top-2 text-2xl">{c.suit}</p>
            <p class="absolute bottom-2 rotate-180 text-2xl">{c.suit}</p>
        </div>
    {/each}
{:else}
    <img src={cardBack} class="card {c}" alt="Card Back" />
{/if}

<style>
	.card {
		height: 14rem;
		width: 10rem;
		border-radius: 0.5rem;
		background-color: white;
		display: flex;
		align-items: center;
		justify-content: center;
		position: relative;
		user-select: none;
	}
</style>
