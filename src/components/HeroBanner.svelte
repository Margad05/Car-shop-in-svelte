<script>
  import { onMount, onDestroy } from 'svelte';

  let images = [
    { src: '/images/11.jpg', alt: 'Mountain with Nissan' },
    { src: '/images/22.jpg', alt: 'City road view' },
    { src: '/images/33.jpg', alt: 'Off-road Nissan' }
  ];

  let currentIndex = 0;
  let interval;
  let isPlaying = true;
  const delay = 2200;

  function showNext() {
    currentIndex = (currentIndex + 1) % images.length;
  }

  function showPrev() {
    currentIndex = (currentIndex - 1 + images.length) % images.length;
  }

  function startSlideshow() {
    clearInterval(interval);
    interval = setInterval(() => {
      showNext();
    }, delay);
    isPlaying = true;
  }

  function stopSlideshow() {
    clearInterval(interval);
    isPlaying = false;
  }

  function togglePlayPause() {
    isPlaying ? stopSlideshow() : startSlideshow();
  }

  function manualNext() {
    showNext();
    stopSlideshow();
  }

  function manualPrev() {
    showPrev();
    stopSlideshow();
  }

  onMount(() => startSlideshow());
  onDestroy(() => clearInterval(interval));
</script>

<style>
  .hero-container {
    position: relative;
    width: 100%;
    height: 400px;
    overflow: hidden;
    border-radius: 10px;
  }

  .hero-image {
    position: absolute;
    top: 0; 
    left: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    transition: opacity 0.7s ease;
    opacity: 0;
  }

  .hero-image.active {
    opacity: 1;
    z-index: 1;
  }

  .overlay {
    position: absolute;
    top: 25%;
    left: 10%;
    color: white;
    max-width: 500px;
    z-index: 2;
  }

  .overlay h1 {
    font-size: 2.8rem;
    font-weight: bold;
    text-shadow: 1px 1px 8px rgba(0,0,0,0.6);
  }

  .overlay p {
    font-size: 1.2rem;
    margin-top: 1rem;
    text-shadow: 1px 1px 6px rgba(0,0,0,0.5);
  }

  .glass-buttons {
    position: absolute;
    bottom: 20px;
    left: 50%;
    transform: translateX(-50%);
    z-index: 3;
    display: flex;
    gap: 1rem;
  }

  .glass-buttons button {
    backdrop-filter: blur(10px);
    background: rgba(255, 255, 255, 0.15);
    border: 1px solid rgba(255, 255, 255, 0.3);
    color: #fff;
    font-size: 1.2rem;
    padding: 0.5rem 0.8rem;
    border-radius: 10px;
    cursor: pointer;
    transition: background 0.3s;
    box-shadow: 0 4px 20px rgba(0,0,0,0.2);
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .glass-buttons button:hover {
    background: rgba(255, 255, 255, 0.3);
  }

  svg {
    width: 20px;
    height: 20px;
    fill: white;
  }

  @media (max-width: 600px) {
    .overlay h1 {
      font-size: 1.8rem;
    }

    .overlay p {
      font-size: 1rem;
    }

    .glass-buttons button {
      font-size: 0.9rem;
      padding: 0.4rem 0.8rem;
    }

    svg {
      width: 18px;
      height: 18px;
    }
  }
</style>

<div class="hero-container">
  {#each images as img, index}
    <img
      src={img.src}
      alt={img.alt}
      class="hero-image {index === currentIndex ? 'active' : ''}"
    />
  {/each}

  <div class="overlay">
    <h1>Imagine the possibilities</h1>
    <p>The award-winning 2025 Nissan Rogue and Pathfinder.</p>
  </div>

  <div class="glass-buttons">
    <button on:click={manualPrev}>
      <!-- Left arrow SVG -->
      <svg viewBox="0 0 24 24"><path d="M15 18l-6-6 6-6"/></svg>
    </button>

    <button on:click={togglePlayPause}>
      {#if isPlaying}
        <svg viewBox="0 0 24 24"><path d="M6 19h4V5H6v14zm8-14v14h4V5h-4z"/></svg>
      {:else}
        <svg viewBox="0 0 24 24"><path d="M8 5v14l11-7z"/></svg>
      {/if}
    </button>

    <button on:click={manualNext}>
      <svg viewBox="0 0 24 24"><path d="M9 6l6 6-6 6"/></svg>
    </button>
  </div>
</div>
