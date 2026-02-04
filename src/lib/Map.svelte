<script>
    import { onMount } from "svelte";
    import * as d3 from "d3-selection";
    import * as d3Geo from "d3-geo";
    import * as topojson from "topojson-client";

    let width = 800;
    let height = 600;
    let svg;

    // Coordinates
    const berlin = [13.405, 52.52];
    const trondheim = [10.3951, 63.4305];

    onMount(async () => {
        const response = await fetch(
            "https://cdn.jsdelivr.net/npm/world-atlas@2/countries-50m.json",
        );
        const world = await response.json();
        const countries = topojson.feature(world, world.objects.countries);

        // Center on the midpoint between the cities, but slightly adjusted for visual balance
        const center = [
            (berlin[0] + trondheim[0]) / 2,
            (berlin[1] + trondheim[1]) / 2,
        ];

        // Projection focusing on Europe
        const projection = d3Geo
            .geoAzimuthalEqualArea()
            .rotate([-center[0], -center[1]]) // Center exactly on the midpoint
            .scale(1600) // Zoom out slightly
            .translate([width / 2, height / 2]);

        const path = d3Geo.geoPath().projection(projection);

        const svgEl = d3.select(svg);

        // Draw countries
        svgEl
            .selectAll("path.country")
            .data(countries.features)
            .enter()
            .append("path")
            .attr("d", path)
            .attr("class", "country")
            .attr("fill", "#ffffff")
            .attr("fill-opacity", "0.1")
            .attr("stroke", "#ffffff")
            .attr("stroke-width", "0.5")
            .attr("stroke-opacity", "0.2");

        // Draw connection line
        const link = { type: "LineString", coordinates: [berlin, trondheim] };

        svgEl
            .append("path")
            .datum(link)
            .attr("d", path)
            .attr("class", "connection-line")
            .attr("fill", "none")
            .attr("stroke", "url(#gradient)")
            .attr("stroke-width", "2")
            .attr("stroke-linecap", "round");

        // Draw cities
        const cities = [
            { name: "Berlin", coords: berlin },
            { name: "Trondheim", coords: trondheim },
        ];

        svgEl
            .selectAll("circle.city")
            .data(cities)
            .enter()
            .append("circle")
            .attr("cx", (d) => projection(d.coords)[0])
            .attr("cy", (d) => projection(d.coords)[1])
            .attr("r", 4)
            .attr("fill", "#ff8c61")
            .attr("class", "city-dot");
    });
</script>

<div
    class="map-container relative w-full aspect-video max-w-2xl mx-auto overflow-hidden rounded-xl opacity-80 hover:opacity-100 transition-opacity duration-700"
>
    <svg
        bind:this={svg}
        viewBox="0 0 {width} {height}"
        class="w-full h-full drop-shadow-2xl"
    >
        <defs>
            <linearGradient id="gradient" x1="0%" y1="0%" x2="100%" y2="0%">
                <stop offset="0%" stop-color="#ff8c61" />
                <stop offset="100%" stop-color="#ff5e62" />
            </linearGradient>
        </defs>
    </svg>
</div>

<style>
    :global(.city-dot) {
        filter: drop-shadow(0 0 4px rgba(255, 140, 97, 0.6));
        animation: pulse 3s infinite;
    }

    :global(.connection-line) {
        stroke-dasharray: 1000;
        stroke-dashoffset: 1000;
        animation: dash 3s ease-out forwards;
    }

    @keyframes pulse {
        0% {
            r: 4;
            opacity: 1;
        }
        50% {
            r: 6;
            opacity: 0.8;
        }
        100% {
            r: 4;
            opacity: 1;
        }
    }

    @keyframes dash {
        to {
            stroke-dashoffset: 0;
        }
    }
</style>
