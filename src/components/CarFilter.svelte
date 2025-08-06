<script>
  let condition = "New";
  let make = "Nissan";
  let model = "Rogue";
  let distance = "50 miles";
  let zip = "";

  function search() {
    alert(`Searching ${condition} ${make} ${model} within ${distance} at ZIP ${zip}`);
  }
</script>

<style>
  section {
    background-color: white;
    padding: 1.5rem;
    border-radius: 1rem;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    max-width: 1500px;
    margin: 2rem auto;
    font-family: system-ui, sans-serif;
  }

  h2 {
    font-size: 1.5rem;
    font-weight: bold;
    margin-bottom: 1rem;
    font-family:' Arial, Helvetica, sans-serif';
  }

  .form-row {
    display: flex;
    align-items: center;
    gap: 1rem;
    flex-wrap: wrap;
  }

  .form-item {
    display: flex;
    flex-direction: column;
    min-width: 120px;
    flex: 1 1 120px; 
  }

  label {
    font-size: 0.875rem;
    font-weight: 500;
    color: #374151;
    margin-bottom: 0.25rem;
  }

  select,
  input[type="text"] {
    padding: 0.5rem;
    height: 40px;
    border: 1px solid #d1d5db;
    border-radius: 0.375rem;
    font-size: 0.875rem;
  }

  select:focus,
  input:focus {
    border-color: #051676c5;
    box-shadow: 0 0 0 2px rgba(167, 139, 250, 0.4);
    outline: none;
  }

  ::placeholder {
    color: #9ca3af;
  }

  .search-button {
    background-color: #0e69c4de;
    color: white;
    font-weight: 600;
    padding: 0.75rem 1.5rem;
    border-radius: 0.5rem;
    border: none;
    cursor: pointer;
    transition: background-color 0.2s;
    white-space: nowrap;
    flex-shrink: 0;
    height: 40px;
    align-self: flex-end; 
  }

  .search-button:hover {
    background-color: #061b84;
  }

  @media (max-width: 640px) {
    .form-row {
      flex-direction: column;
    }

    .form-item {
      width: 100%;
      min-width: auto;
    }

    .search-button {
      width: 100%;
      align-self: stretch;
    }
  }
</style>

<section>
  <h2>Find your next car</h2>

  <div class="form-row">
    <div class="form-item">
      <label>New/used</label>
      <select bind:value={condition}>
        <option>New</option>
        <option>Used</option>
      </select>
    </div>

    <div class="form-item">
      <label>Make</label>
      <select bind:value={make}>
        <option>Nissan</option>
        <option>Toyota</option>
        <option>Honda</option>
      </select>
    </div>

    <div class="form-item">
      <label>Model</label>
      <select bind:value={model}>
        <option>Rogue</option>
        <option>Altima</option>
        <option>Pathfinder</option>
      </select>
    </div>

    <div class="form-item">
      <label>Distance</label>
      <select bind:value={distance}>
        <option>10 miles</option>
        <option>25 miles</option>
        <option>50 miles</option>
        <option>100 miles</option>
      </select>
    </div>

    <div class="form-item">
      <label>ZIP</label>
      <input type="text" bind:value={zip} placeholder="ZIP" />
    </div>

    <button class="search-button" on:click={search}>
      Show 86 matches
    </button>
  </div>
</section>
