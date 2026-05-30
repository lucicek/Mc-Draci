<!--
<script>
import { page } from '$app/state'
  const pathname = $derived(page.url.pathname)
  let { children } = $props();
</script>

<nav>
  <a href="/" class={pathname === '/' ? 'active' : ''}>Home</a>
  <a href="/sword" class={pathname === '/sword' ? 'active' : ''}>sword</a>
</nav>

{@render children()}

<style>
  nav{
    width: 100%;
    height: 30px;
    background-color: aqua;
  }

  .active{
    color: blueviolet;
    background-color: chocolate;
  }
</style>
-->

<script>
  import { gamemodes } from "$lib/gamemodes.svelte.js";
  import Header from "$lib/header/Header.svelte";
  import Navbar from "$lib/navbar/Navbar.svelte";
  import PlayerInfo from "$lib/overall/PlayerInfo.svelte";

  let { data, children } = $props();
</script>

<svelte:head>
  <title>
    Mc Draci
  </title>
  <link rel="icon" type="image/png" href="/favicon.png">
</svelte:head>

<Header players={data.players} />
<Navbar />

{@render children()}

<style>
  :global(body){
    font-family: Arial;
    margin: 0;
    padding: 0;
    background-color: lab(6.90687 -1.08861 -5.89681);
    padding-top: 37px;
  }

  :global(::-webkit-scrollbar) {
      width: 4px;
      height: 4px;
  }

  /* background */
  :global(::-webkit-scrollbar-track) {
      background: transparent
  }

  :global(::-webkit-scrollbar-thumb) {
      background: #869AAF;
      border-radius: 10px;
  }

  :global(::-webkit-scrollbar-thumb:hover) {
      background: #869AAF;
  }
</style>