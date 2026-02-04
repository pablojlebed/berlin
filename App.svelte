<script>
    import { onMount, onDestroy } from "svelte";
    import Weather from "./src/lib/Weather.svelte";

    const targetDate = new Date("February 4, 2027 00:00:00").getTime();
    let days = "00";
    let hours = "00";
    let minutes = "00";
    let seconds = "00";
    let interval;
    let finished = false;

    function updateCountdown() {
        const now = new Date().getTime();
        const distance = targetDate - now;

        if (distance < 0) {
            finished = true;
            clearInterval(interval);
            return;
        }

        days = Math.floor(distance / (1000 * 60 * 60 * 24))
            .toString()
            .padStart(2, "0");
        hours = Math.floor(
            (distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60),
        )
            .toString()
            .padStart(2, "0");
        minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60))
            .toString()
            .padStart(2, "0");
        seconds = Math.floor((distance % (1000 * 60)) / 1000)
            .toString()
            .padStart(2, "0");
    }

    onMount(() => {
        updateCountdown();
        interval = setInterval(updateCountdown, 1000);
    });

    onDestroy(() => {
        clearInterval(interval);
    });
</script>

<div class="background-overlay"></div>
<main class="container">
    <div class="weather-widgets">
        <Weather city="Trondheim" lat={63.4305} lon={10.3951} />
        <Weather city="Berlin" lat={52.52} lon={13.405} />
    </div>

    <header class="hero">
        <h1>Until Micaela comes home</h1>
        <p class="subtitle">
            Berlin feels far, but every second brings her closer to you, Milu.
        </p>
    </header>

    <section class="countdown">
        {#if finished}
            <div class="welcome-message">Welcome Home Micaela!</div>
        {:else}
            <div class="time-block">
                <span class="number">{days}</span>
                <span class="label">Days</span>
            </div>
            <div class="time-block">
                <span class="number">{hours}</span>
                <span class="label">Hours</span>
            </div>
            <div class="time-block">
                <span class="number">{minutes}</span>
                <span class="label">Minutes</span>
            </div>
            <div class="time-block">
                <span class="number">{seconds}</span>
                <span class="label">Seconds</span>
            </div>
        {/if}
    </section>

    <footer class="footer">
        <p>February 4, 2027</p>
    </footer>
</main>

<style>
    .weather-widgets {
        display: flex;
        justify-content: center;
        gap: 1rem;
        margin-bottom: 3rem;
        animation: fadeIn 1.5s ease-out 0.5s both;
    }

    .welcome-message {
        grid-column: span 4;
        font-size: 3rem;
        font-family: "Playfair Display", serif;
        font-style: italic;
        background: linear-gradient(90deg, #ff8c61, #ff5e62);
        background-clip: text;
        -webkit-background-clip: text;
        -webkit-text-fill-color: transparent;
        animation: pulse 2s infinite;
    }

    @keyframes pulse {
        0% {
            transform: scale(1);
            opacity: 0.8;
        }
        50% {
            transform: scale(1.05);
            opacity: 1;
        }
        100% {
            transform: scale(1);
            opacity: 0.8;
        }
    }

    @media (max-width: 600px) {
        .weather-widgets {
            flex-direction: column;
            align-items: center;
        }
    }
</style>
