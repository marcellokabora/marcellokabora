<script lang="ts">
  import { fly, fade } from "svelte/transition";
  import { cubicOut } from "svelte/easing";
  import { onMount } from "svelte";
  import HeroWave3D from "./HeroWave3D.svelte";

  let mounted = $state(false);
  let pointerX = $state(0);
  let pointerY = $state(0);

  function handlePointerMoveNorm(nx: number, ny: number) {
    pointerX = nx;
    pointerY = ny;
  }

  onMount(() => {
    mounted = true;
  });
</script>

<section
  class="relative h-screen flex flex-col justify-center items-center overflow-hidden w-full [perspective:1200px]"
>
  <!-- Base Rich Dark Background -->
  <div class="absolute inset-0 bg-neutral-950 z-0"></div>

  <!-- Ambient Glow Orbs with Mouse Depth Parallax -->
  <div
    style="transform: translate3d({pointerX * -28}px, {pointerY * -22}px, 0);"
    class="absolute top-[-18%] left-[-8%] w-[520px] h-[520px] bg-primary-600 rounded-full mix-blend-screen filter blur-[136px] opacity-20 animate-pulse transition-transform duration-500 ease-out pointer-events-none z-0"
  ></div>
  <div
    style="transform: translate3d({pointerX * 32}px, {pointerY * 24}px, 0);"
    class="absolute bottom-[-18%] right-[-8%] w-[600px] h-[600px] bg-secondary-600 rounded-full mix-blend-screen filter blur-[136px] opacity-20 animate-pulse delay-1000 transition-transform duration-500 ease-out pointer-events-none z-0"
  ></div>

  <!-- Interactive 3D Wave / Terrain Mesh -->
  <HeroWave3D onPointerMoveNorm={handlePointerMoveNorm} />

  <!-- Top & Bottom Edge Vignettes for Seamless Section Blending -->
  <div
    class="absolute inset-x-0 top-0 h-28 bg-gradient-to-b from-neutral-950 via-neutral-950/40 to-transparent pointer-events-none z-[2]"
  ></div>
  <div
    class="absolute inset-x-0 bottom-0 h-36 bg-gradient-to-t from-neutral-950 via-neutral-950/70 to-transparent pointer-events-none z-[2]"
  ></div>

  <div
    style="transform: rotateX({pointerY * -2.2}deg) rotateY({pointerX * 2.6}deg) translate3d({pointerX * 6}px, {pointerY * 4}px, 0);"
    class="z-10 text-center px-4 max-w-5xl relative transition-transform duration-300 ease-out [transform-style:preserve-3d]"
  >
    {#if mounted}
      <h1
        in:fly={{ y: 30, duration: 1000, delay: 0, easing: cubicOut }}
        class="text-6xl md:text-8xl font-bold tracking-tighter mb-6 bg-clip-text text-transparent bg-gradient-to-b from-white via-zinc-200 to-zinc-500 leading-tight px-8 py-4 drop-shadow-[0_8px_32px_rgba(0,0,0,0.65)]"
      >
        Designing the Future <br /> of Digital Experiences
      </h1>
      <p
        in:fly={{ y: 30, duration: 1000, delay: 200, easing: cubicOut }}
        class="text-zinc-300 text-xl md:text-2xl mb-12 max-w-2xl mx-auto leading-relaxed px-8 drop-shadow-[0_2px_12px_rgba(0,0,0,0.8)]"
      >
        Marcello Annicchiarico — Crafting premium digital experiences and
        scaling engineering teams.
      </p>

      <div
        in:fly={{ y: 30, duration: 1000, delay: 400, easing: cubicOut }}
        class="flex flex-col md:flex-row gap-4 justify-center items-center"
      >
        <a
          href="/projects"
          class="bg-gradient-to-r from-primary-500 to-primary-600 text-white px-8 py-4 rounded-full font-semibold text-lg hover:from-primary-600 hover:to-primary-700 transition-all duration-300 transform hover:scale-105 active:scale-95 cursor-pointer hover:shadow-[0_0_20px_rgba(168,85,247,0.3)]"
        >
          View My Work
        </a>
        <a
          href="/contact"
          class="px-8 py-4 rounded-full font-semibold text-lg text-white border-2 border-secondary-500/50 bg-secondary-500/10 hover:bg-secondary-500/20 hover:border-secondary-400 transition-all duration-300 cursor-pointer backdrop-blur-sm"
        >
          Let's Connect
        </a>
      </div>
    {/if}
  </div>

  <!-- Scroll Indicator -->
  {#if mounted}
    <div
      in:fade={{ duration: 1000, delay: 600 }}
      class="absolute bottom-10 left-1/2 transform -translate-x-1/2 animate-bounce max-md:hidden z-10"
    >
      <svg
        class="w-6 h-6 text-zinc-500"
        fill="none"
        stroke="currentColor"
        viewBox="0 0 24 24"
        ><path
          stroke-linecap="round"
          stroke-linejoin="round"
          stroke-width="2"
          d="M19 14l-7 7m0 0l-7-7m7 7V3"
        ></path></svg
      >
    </div>
  {/if}
</section>
