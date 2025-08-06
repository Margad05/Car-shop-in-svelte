<script>
  import { cart } from '../stores.js';
  let name = '';
  let email = '';
  let errors = {};

  function submitForm() {
    errors = {};
    if (!name) errors.name = 'Name required';
    if (!email.includes('@')) errors.email = 'Valid email required';
    if (Object.keys(errors).length === 0) alert('Order submitted!');
  }
</script>

<h1>Checkout</h1>
<form on:submit|preventDefault={submitForm}>
  <input type="text" placeholder="Name" bind:value={name} />
  {#if errors.name}<span>{errors.name}</span>{/if}

  <input type="email" placeholder="Email" bind:value={email} />
  {#if errors.email}<span>{errors.email}</span>{/if}

  <button type="submit">Submit</button>
</form>
