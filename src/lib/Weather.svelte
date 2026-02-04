<script>
  import { onMount } from 'svelte';
  import { Clouds, Sun, CloudRain, Snowflake, Thermometer } from 'lucide-svelte';

  export let city;
  export let lat;
  export let lon;

  let weather = null;
  let loading = true;
  let error = null;

  async function fetchWeather() {
    try {
      const response = await fetch(`https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current=temperature_2m,weather_code`);
      const data = await response.json();
      weather = data.current;
      loading = false;
    } catch (e) {
      error = "Failed to load weather";
      loading = false;
    }
  }

  function getWeatherIcon(code) {
    if (code === 0) return Sun;
    if (code >= 1 && code <= 3) return Clouds;
    if (code >= 51 && code <= 67) return CloudRain;
    if (code >= 71 && code <= 77) return Snowflake;
    return Clouds;
  }

  onMount(fetchWeather);
</script>

<div class="weather-card">
  <div class="city-info">
    <span class="city-name">{city}</span>
    {#if !loading && !error}
      <svelte:component this={getWeatherIcon(weather.weather_code)} size={20} class="icon" />
    {/if}
  </div>
  
  <div class="temp-info">
    {#if loading}
      <span class="loading">...</span>
    {:else if error}
      <span class="error">!</span>
    {:else}
      <span class="temp">{Math.round(weather.temperature_2m)}°C</span>
    {/if}
  </div>
</div>

<style>
  .weather-card {
    background: rgba(255, 255, 255, 0.1);
    backdrop-filter: blur(8px);
    border: 1px solid rgba(255, 255, 255, 0.2);
    padding: 1rem 1.5rem;
    border-radius: 1.25rem;
    display: flex;
    justify-content: space-between;
    align-items: center;
    min-width: 160px;
    transition: transform 0.3s ease;
  }

  .weather-card:hover {
    transform: translateY(-2px);
    background: rgba(255, 255, 255, 0.15);
  }

  .city-info {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 0.25rem;
  }

  .city-name {
    font-size: 0.8rem;
    text-transform: uppercase;
    letter-spacing: 1px;
    opacity: 0.8;
  }

  .temp {
    font-size: 1.5rem;
    font-weight: 600;
  }

  .loading, .error {
    font-size: 1rem;
    opacity: 0.5;
  }

  :global(.icon) {
    opacity: 0.9;
  }
</style>
