<script>
  import Leaderboard from "$lib/leaderboard/Leaderboard.svelte";
  import { gamemodes as key } from "$lib/gamemodes.svelte.js";
  let { data } = $props();
  

</script>

<Leaderboard data={data} type={'overall'} />

