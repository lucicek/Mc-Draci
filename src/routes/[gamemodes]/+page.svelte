<script>
  import Leaderboard from "$lib/leaderboard/Leaderboard.svelte";
  let { data } = $props();
</script>

<Leaderboard data={data} type={'gamemode'} />