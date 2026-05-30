<script>
  let { text } = $props();

  let copied = $state(false);

  const handleCopy = async () => {
    try {
      await navigator.clipboard.writeText(text);
      copied = true;

      setTimeout(() => {
        copied = false;
      }, 1500);
    } catch (err) {
      console.error("Copy failed", err);
    }
  };
</script>

<div class="copyable-tag">
  <span class="copyable-tag__text">{text}</span>

  <button
    class="copyable-tag__button"
    onclick={handleCopy}
    aria-label="Copy text"
    type="button"
  >
    {#if copied}
      <!-- Check icon -->
      <svg
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
      >
        <path
          stroke-linecap="round"
          stroke-linejoin="round"
          d="M5 13l4 4L19 7"
        />
      </svg>
    {:else}
      <!-- Copy icon -->
      <svg
        xmlns="http://www.w3.org/2000/svg"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
      >
        <rect
          x="9"
          y="9"
          width="13"
          height="13"
          rx="2"
          ry="2"
        />
        <path d="M5 15H4a2 2 0 01-2-2V4a2 2 0 012-2h9a2 2 0 012 2v1" />
      </svg>
    {/if}
  </button>
</div>

<style>
  .copyable-tag {
    display: inline-flex;
    align-items: center;
    gap: 0.5em;

    background-color: #1E2939;
    color: #e5e7eb;
    height: 16px;

    padding: 0.4em 0.8em;
    border-radius: 0.5em;

    font-size: 12px;
    line-height: 1;
    font-weight: bold;

    transition: background-color 0.2s ease;
  }

  .copyable-tag__text {
    user-select: none;
  }

  .copyable-tag__button {
    background: none;
    border: none;
    padding: 0;
    margin: 0;

    display: flex;
    align-items: center;

    font-size: inherit;
    color: inherit;
    cursor: pointer;

    transition: transform 0.15s ease, opacity 0.2s ease;
  }

  .copyable-tag__button svg {
    width: 1em;
    height: 1em;
    display: block;
  }
</style>