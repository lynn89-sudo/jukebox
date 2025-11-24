<script>
    import { fly, slide } from "svelte/transition";
    import { onMount } from "svelte";
    import { base } from "$app/paths";

    let toggle = $state(false);
    onMount(() => {
        setTimeout(() => {
            toggle = true;
        }, 100);
    })

</script>
<svelte:head>
    <title>Jukebox</title>
</svelte:head>
<style>
    #centerThis {
        position: absolute;
        top: 50%;
        left: 50%;
        transform: translate(-50%, -60%);
        padding: 20px;
    }
    #centerThis h1 {
        font-family: "Playwrite FR Trad", Montserrat, Space Grotesk, Futura;
        color: white;
        font-weight: 800;
        font-size: 50px;

        user-select: none;
        -webkit-user-select: none;
        -moz-user-select: none;
        -ms-user-select: none;
    }
    #centerThis button {
        color: white;
        background-color: rgb(167, 55, 107);
        border: 5px solid rgb(90, 4, 44);
    }
    #centerThis button:hover {
        box-shadow: 0px 5px 20px rgb(56, 4, 45);
    }

    #background {
        background-image: repeating-linear-gradient(30deg, rgb(184, 10, 132), rgb(184, 10, 132) 25px, purple 25px, purple 50px);
    }
</style>
{#if toggle}
    <div transition:slide id="background" class="backgroundDiv"></div>
    <div transition:fly={{duration:1500, y:-300}} id="centerThis">
        <h1>jukebox</h1>
        <h2><button onclick={() => { window.location.href = base + "/menu" }}>Enter</button></h2>
    </div>
{/if}
