<script>
  import CopyableTag from './CopyableTag.svelte';
  import InfoIcon from '$lib/assets/leaderboard-icons/info-icon.png';
  import ServerIcon from '$lib/assets/leaderboard-icons/server-icon.png';

  let infoItems = ['Titles', 'Points'];

  let infoButtonExists = false;
  let selectedIndex = $state(null);
  let infoClicked = $state(false);
  let position = $state({ top: 0, left: 0 });

  let buttonRef;

  function infoAction() {
    const rect = buttonRef.getBoundingClientRect();

    position = {
      top: rect.bottom + window.scrollY,
      left: rect.left + rect.width / 2 + window.scrollX
    };

    infoClicked = !infoClicked;
  }
</script>

<div class="leaderboard-navbar">
  {#if infoButtonExists}
      

    <button
      bind:this={buttonRef}
      class="info-button"
      onclick={infoAction}
    >
      <img src={InfoIcon} alt="Info" />
      Informace
    </button>

    {#if infoClicked}
      <div
        class="info"
        style={`
          position: absolute;
          top: ${position.top + 20}px;
          left: ${position.left}px;
          transform: translateX(-50%);
        `}
      >
        <div class="info-navbar">
          {#each infoItems as infoItem, index}
            <div
              onclick={() => selectedIndex = index}
              class:selected={selectedIndex === index}
            >
              {infoItem}
            </div>
          {/each}
        </div>
        <div>hello</div>
      </div>
    {/if}
  {/if}
  <div class="server-description">
    <img src={ServerIcon} alt="Server" />
    <div class="server-info">
      SERVER IP
      <CopyableTag text="mc.draci.org" />
    </div>
    <div class="server-discord"></div>
  </div>

</div>

<style>
  .leaderboard-navbar {
  display: flex;
  align-items: center;
  justify-content: end;
  width: 100%;
  margin-bottom: 16px;
}

.info-button {
  background-color: #1E2939;
  border: none;
  display: flex;
  flex-direction: row;
  align-items: center;
  justify-content: center;
  padding: 8px 12px;
  font-size: 14px;
  color: white;
  column-gap: 8px;
  transform-origin: center;
  border-radius: 6px;
  transition: background-color 0.15s, transform 0.2s;
  cursor: pointer;
  height: 36px;
  margin-right: 18px;
}

.info-button img {
  width: 15px;
}

.info-button:hover {
  background-color: #1C2634;
}

.info-button:active {
  transform: scale(0.95);
}

.server-description {
  display: flex;
  flex-direction: row;
}

.server-description img {
  width: 50px;
  margin-right: 12px;
}

.server-info {
  display: flex;
  flex-direction: column;
  font-size: 12px;
  font-weight: bold;
  color: #99A1AF;
  gap: 6px;
}

.info {
  width: 286px;
  height: 398px;
  padding: 16px;
  background-color: #121822;
  border: 1px solid #18202A;
  color: white
}

.info-navbar {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(100px, 1fr));
  background-color: #222A38;
  border-radius: 10px;
  padding: 3px;
}

.info-navbar div {
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 4px 8px;
  font-size: 16px;
  color: #99A1A8;
  cursor: pointer;
}

.info-navbar div.sellected {
  color: white;
  background-color: #283041;
  border: 1px #39455C solid;
  border-radius: 6px;
}
</style>