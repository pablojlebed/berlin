<script>
    import { onMount, onDestroy } from "svelte";
    import Weather from "./lib/Weather.svelte";
    import Map from "./lib/Map.svelte";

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

<div class="fixed inset-0 bg-black/40 z-10"></div>

<main
    class="relative z-20 w-full md:w-[90%] max-w-4xl p-6 md:p-12 backdrop-blur-xl bg-white/10 border border-white/20 rounded-[2rem] shadow-2xl text-center animate-fade-in my-4"
>
    <div
        class="grid grid-cols-2 gap-3 md:gap-4 mb-8 md:mb-12 w-full max-w-lg mx-auto"
    >
        <Weather city="Trondheim" lat={63.4305} lon={10.3951} />
        <Weather city="Berlin" lat={52.52} lon={13.405} />
    </div>

    <header class="mb-6 md:mb-12">
        <h1
            class="font-serif text-3xl md:text-6xl mb-2 md:mb-4 bg-gradient-to-r from-[#ff8c61] to-[#ff5e62] bg-clip-text text-transparent tracking-tight leading-tight"
        >
            Until Micaela comes home
        </h1>
        <p
            class="text-lg font-light opacity-90 max-w-lg mx-auto leading-relaxed"
        >
            Berlin feels far, but every second brings her closer to you, Milu.
        </p>
    </header>

    <div class="mb-6 md:mb-12">
        <Map />
    </div>

    <section
        class="grid grid-cols-2 md:grid-cols-4 gap-4 md:gap-6 mb-6 md:mb-12"
    >
        {#if finished}
            <div
                class="col-span-full text-5xl font-serif italic bg-gradient-to-r from-[#ff8c61] to-[#ff5e62] bg-clip-text text-transparent animate-pulse"
            >
                Welcome Home Micaela!
            </div>
        {:else}
            {#each [{ val: days, label: "Days" }, { val: hours, label: "Hours" }, { val: minutes, label: "Minutes" }, { val: seconds, label: "Seconds" }] as item}
                <div class="flex flex-col gap-1 md:gap-2">
                    <span
                        class="text-4xl md:text-6xl font-semibold drop-shadow-lg"
                        >{item.val}</span
                    >
                    <span
                        class="text-[0.6rem] md:text-xs uppercase tracking-[0.2em] opacity-70"
                        >{item.label}</span
                    >
                </div>
            {/each}
        {/if}
    </section>

    <footer class="opacity-60 text-sm">
        <p>February 4, 2027</p>
    </footer>
</main>

<style>
    :global(.animate-fade-in) {
        animation: fadeIn 1.5s ease-out;
    }

    @keyframes fadeIn {
        from {
            opacity: 0;
            transform: translateY(20px);
        }
        to {
            opacity: 1;
            transform: translateY(0);
        }
    }
</style>
