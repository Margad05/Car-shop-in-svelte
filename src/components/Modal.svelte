<script>
  export let show = false;
  export let onClose = () => {};
</script>

{#if show}
  <div class="modal-backdrop" on:click={onClose} tabindex="0" on:keydown={(e) => e.key === 'Escape' && onClose()}></div>
  <div class="modal-content">
    <slot></slot>
  </div>
{/if}

<style>
  .modal-backdrop {
    position: fixed;
    top: 0; left: 0; right: 0; bottom: 0;
    background: rgba(0, 0, 0, 0.5);
  }
  .modal-content {
    position: fixed;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    background: white;
    padding: 2rem;
    border-radius: 10px;
  }
</style>