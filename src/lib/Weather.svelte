<script>
    import { onMount } from "svelte";
    import { Cloud, Sun, CloudRain, Snowflake } from "lucide-svelte";

    export let city;
    export let lat;
    export let lon;

    let weather = null;
    let loading = true;
    let error = null;

    async function fetchWeather() {
        try {
            const response = await fetch(
                `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current=temperature_2m,weather_code`,
            );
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
        if (code >= 1 && code <= 3) return Cloud;
        if (code >= 51 && code <= 67) return CloudRain;
        if (code >= 71 && code <= 77) return Snowflake;
        return Cloud;
    }

    onMount(fetchWeather);
</script>

<div
    class="bg-white/10 backdrop-blur-md border border-white/20 p-2 md:p-4 rounded-2xl flex items-center justify-between min-w-[130px] md:min-w-[160px] w-full transition-transform hover:-translate-y-1 hover:bg-white/15"
>
    <div class="flex flex-col items-start gap-1">
        <span
            class="text-[0.65rem] md:text-xs uppercase tracking-widest opacity-80"
            >{city}</span
        >
        {#if !loading && !error}
            <svelte:component
                this={getWeatherIcon(weather.weather_code)}
                size={18}
                class="opacity-90 md:w-5 md:h-5"
            />
        {/if}
    </div>

    <div class="font-semibold text-lg md:text-2xl">
        {#if loading}
            <span class="opacity-50 text-base">...</span>
        {:else if error}
            <span class="opacity-50 text-base">!</span>
        {:else}
            {Math.round(weather.temperature_2m)}°C
        {/if}
    </div>
</div>
