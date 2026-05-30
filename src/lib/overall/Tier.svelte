<script>
  let { player, tier } = $props();
  let playerTier = $derived(player[tier] ?? 'UNRANKED');
</script>

<div class="tier-container">
  <div class={`icon-container ${playerTier.toLowerCase()}`}>
    <img class="icon" src={`/assets/gamemode-icons/${tier.toLowerCase()}.svg`} alt="">
  </div>

  <div class={`tier-text ${playerTier.toLowerCase()}`}>
    {playerTier}
  </div>
</div>

<style>
  .tier-container{
    display: flex;
    justify-content: center;
    flex-direction: column;
    align-items: center;
  }

  .icon-container{
    margin: 0;
    width: 28px;
    height: 28px;
    display: flex;
    justify-content: center;
    align-items: center;
    background-color: black !important;;
    border-radius: 100px;
    border: 2px solid;
  }

  .icon{
    width: 20px;
    height: 20px;
  }

  .tier-text{
    font-size: 14px;
    font-weight: 700;
    padding: 2px 4px;
    border-radius: 8.4px;
    margin-top: -1px;
    min-width: 28px;
    text-align: center;
  }

  /* HT1 */
  .ht1{
    background-color: #6D5D2C;
    color: #E4B438;
    border-color: #6D5D2C;
  }

  /* LT1 */
  .lt1{
    background-color: #584C25;
    color: #D5B355;
    border-color: #584C25;
  }

  /* HT2 */
  .ht2{
    background-color: #5E6979;
    color: #C1CEE4;
    border-color: #5E6979;
  }

  .lt2{
    background-color: #4A505A;
    color: #A0A79E;
    border-color: #4A505A;
  }

  .ht3{
    background-color: #6B4B36;
    color: #F89F59;
    border-color: #6B4B36;
  }

  .lt3{
    background-color: #593722;
    color: #C67B42;
    border-color: #593722;
  }

  .ht4{
    background-color: #303144;
    color: #817297;
    border-color: #303144;
  }

  .lt4{
    background-color: #2C2E40;
    color: #635B79;
    border-color: #2C2E40;
  }

  .ht5{
    background-color: #2B2C3D;
    color: #897BA1;
    border-color: #2B2C3D;
  }

  .lt5{
    background-color: #262A3A;
    color: #655B79;
    border-color: #262A3A;
  }
</style>