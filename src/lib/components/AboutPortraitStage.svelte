<script lang="ts">
  import { onMount } from "svelte";
  import { Spring } from "svelte/motion";
  import Icon from "@iconify/svelte";

  type PortraitMode = "lens" | "split" | "illustrated";

  let stageEl: HTMLDivElement | undefined = $state();
  let mode = $state<PortraitMode>("lens");
  let baseIsStyled = $state(false);
  let isHovering = $state(false);
  let isDraggingSplit = $state(false);
  let isSwapping = $state(false);
  let reducedMotion = $state(false);

  // Normalized coordinates (0..100%) inside the portrait stage
  const lensX = new Spring(54, { stiffness: 0.14, damping: 0.72 });
  const lensY = new Spring(42, { stiffness: 0.14, damping: 0.72 });
  const lensRadius = new Spring(84, { stiffness: 0.12, damping: 0.68 });
  const splitPos = new Spring(50, { stiffness: 0.16, damping: 0.74 });

  // Subtle 3D tilt springs
  const tiltX = new Spring(0, { stiffness: 0.08, damping: 0.6 });
  const tiltY = new Spring(0, { stiffness: 0.08, damping: 0.6 });

  let stageWidth = $state(420);
  let stageHeight = $state(500);

  let topImageSrc = $derived(
    mode === "split"
      ? "/selfie/selfie-styled.png"
      : mode === "illustrated"
        ? "/selfie/selfie-styled.png"
        : baseIsStyled
          ? "/selfie/selfie.png"
          : "/selfie/selfie-styled.png",
  );

  let baseImageSrc = $derived(
    mode === "split"
      ? "/selfie/selfie.png"
      : mode === "illustrated"
        ? "/selfie/selfie.png"
        : baseIsStyled
          ? "/selfie/selfie-styled.png"
          : "/selfie/selfie.png",
  );

  let lensLayerLabel = $derived(
    baseIsStyled ? "STUDIO RAW" : "DESIGN CRAFT",
  );

  let topClipPath = $derived.by(() => {
    if (mode === "illustrated") {
      return "inset(0% 0% 0% 0%)";
    }
    if (mode === "split") {
      // Reveal illustrated layer on the RIGHT of splitPos
      return `inset(0% 0% 0% ${splitPos.current.toFixed(2)}%)`;
    }
    // Lens mode: circular aperture centered at (lensX%, lensY%)
    return `circle(${lensRadius.current.toFixed(1)}px at ${lensX.current.toFixed(2)}% ${lensY.current.toFixed(2)}%)`;
  });

  function updateStageSize() {
    if (!stageEl) return;
    const rect = stageEl.getBoundingClientRect();
    if (rect.width > 0 && rect.height > 0) {
      stageWidth = rect.width;
      stageHeight = rect.height;
    }
  }

  function setMode(next: PortraitMode) {
    mode = next;
    if (next === "lens") {
      lensRadius.target = isHovering ? 104 : 82;
    } else if (next === "split") {
      splitPos.target = 50;
    }
  }

  function swapLensBase() {
    if (mode !== "lens" || isSwapping) return;
    isSwapping = true;
    const maxR = Math.hypot(stageWidth, stageHeight) * 1.05;
    lensRadius.target = maxR;

    setTimeout(() => {
      baseIsStyled = !baseIsStyled;
      lensRadius.set(0, { instant: true });
      requestAnimationFrame(() => {
        lensRadius.target = isHovering ? 104 : 82;
        isSwapping = false;
      });
    }, 280);
  }

  function handlePointerMove(e: PointerEvent) {
    if (!stageEl) return;
    const rect = stageEl.getBoundingClientRect();
    const xPct = Math.max(0, Math.min(100, ((e.clientX - rect.left) / rect.width) * 100));
    const yPct = Math.max(0, Math.min(100, ((e.clientY - rect.top) / rect.height) * 100));

    // 3D studio card tilt (desktop mouse)
    if (e.pointerType === "mouse" && !reducedMotion) {
      tiltY.target = ((xPct - 50) / 50) * 6.5;
      tiltX.target = -((yPct - 50) / 50) * 5.5;
    }

    if (mode === "lens" && !isSwapping) {
      lensX.target = xPct;
      lensY.target = yPct;
      lensRadius.target = Math.min(116, Math.max(88, rect.width * 0.25));
    } else if (mode === "split") {
      if (e.pointerType === "mouse" || isDraggingSplit) {
        splitPos.target = Math.max(6, Math.min(94, xPct));
      }
    }
  }

  function handlePointerEnter(e: PointerEvent) {
    isHovering = true;
    updateStageSize();
    handlePointerMove(e);
  }

  function handlePointerLeave() {
    isHovering = false;
    isDraggingSplit = false;
    tiltX.target = 0;
    tiltY.target = 0;
    if (mode === "lens" && !isSwapping) {
      lensRadius.target = 80;
    }
  }

  function handlePointerDown(e: PointerEvent) {
    if (mode === "split") {
      isDraggingSplit = true;
      handlePointerMove(e);
      return;
    }
    if (mode === "lens") {
      if (e.pointerType !== "mouse") {
        // On touch, move lens first if far, or swap if tapped
        handlePointerMove(e);
      }
      swapLensBase();
    } else if (mode === "illustrated") {
      mode = "lens";
      baseIsStyled = false;
      lensRadius.target = 96;
    }
  }

  function handlePointerUp() {
    isDraggingSplit = false;
  }

  onMount(() => {
    reducedMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
    updateStageSize();

    const ro = new ResizeObserver(() => updateStageSize());
    if (stageEl) ro.observe(stageEl);

    // Subtle idle orbital scan so visitors immediately notice the interactive dual-layer lens
    let rafId = 0;
    const start = performance.now();

    function tick(now: number) {
      if (!isHovering && !isSwapping && !reducedMotion) {
        const t = (now - start) * 0.001;
        if (mode === "lens") {
          lensX.target = 51 + Math.sin(t * 0.72) * 15;
          lensY.target = 41 + Math.sin(t * 1.15) * 9;
          lensRadius.target = 78 + Math.sin(t * 1.4) * 6;
        }
      }
      rafId = requestAnimationFrame(tick);
    }

    rafId = requestAnimationFrame(tick);

    return () => {
      cancelAnimationFrame(rafId);
      ro.disconnect();
    };
  });
</script>

<div class="relative w-full max-w-[440px] mx-auto select-none">
  <!-- Ambient Studio Halo Behind Portrait -->
  <div
    class="pointer-events-none absolute -inset-8 rounded-full opacity-70 blur-[70px] transition-opacity duration-700"
    style="background: radial-gradient(circle at 30% 35%, rgba(99, 102, 241, 0.28), transparent 55%), radial-gradient(circle at 75% 65%, rgba(59, 130, 246, 0.24), transparent 55%);"
  ></div>

  <!-- Subtle Rotating Architectural Blueprint Ring Behind Stage -->
  <svg
    viewBox="0 0 500 500"
    aria-hidden="true"
    class="pointer-events-none absolute -inset-7 w-[calc(100%+3.5rem)] h-[calc(100%+3.5rem)] text-white/[0.07] hidden sm:block animate-[spin_65s_linear_infinite]"
  >
    <circle
      cx="250"
      cy="250"
      r="238"
      fill="none"
      stroke="currentColor"
      stroke-width="1"
      stroke-dasharray="4 10"
    />
    <circle
      cx="250"
      cy="250"
      r="224"
      fill="none"
      stroke="url(#portraitRingGrad)"
      stroke-width="1.25"
      stroke-dasharray="90 280"
      stroke-linecap="round"
    />
    <defs>
      <linearGradient id="portraitRingGrad" x1="0%" y1="0%" x2="100%" y2="100%">
        <stop offset="0%" stop-color="#818cf8" stop-opacity="0.7" />
        <stop offset="100%" stop-color="#60a5fa" stop-opacity="0.1" />
      </linearGradient>
    </defs>
  </svg>

  <!-- 3D Perspective Stage Container -->
  <div class="relative [perspective:1200px]">
    <!-- svelte-ignore a11y_no_noninteractive_tabindex -->
    <!-- svelte-ignore a11y_no_static_element_interactions -->
    <div
      bind:this={stageEl}
      onpointerenter={handlePointerEnter}
      onpointermove={handlePointerMove}
      onpointerleave={handlePointerLeave}
      onpointerdown={handlePointerDown}
      onpointerup={handlePointerUp}
      onkeydown={(e) => {
        if (e.key === "Enter" || e.key === " ") {
          e.preventDefault();
          if (mode === "lens") swapLensBase();
          else setMode(mode === "split" ? "illustrated" : "lens");
        }
      }}
      tabindex="0"
      role="button"
      aria-label="Interactive dual portrait of Marcello Annicchiarico. Move cursor to explore Studio and Illustrated layers, or activate to swap."
      style:transform="rotateX({tiltX.current.toFixed(2)}deg) rotateY({tiltY.current.toFixed(2)}deg)"
      class="group relative aspect-[4/4.7] w-full rounded-[2rem] overflow-hidden bg-[#0c0c10] border border-white/[0.12] shadow-[0_30px_90px_-20px_rgba(0,0,0,0.9),0_0_50px_-15px_rgba(99,102,241,0.28)] cursor-crosshair focus-visible:ring-2 focus-visible:ring-primary-400 outline-none will-change-transform {mode ===
      'split'
        ? 'cursor-ew-resize touch-none'
        : ''}"
    >
      <!-- Base Portrait Layer -->
      <img
        src={baseImageSrc}
        alt="Marcello Annicchiarico studio portrait"
        draggable="false"
        class="absolute inset-0 w-full h-full object-cover object-[50%_20%] scale-[1.12] brightness-[0.95] contrast-[1.04] pointer-events-none select-none"
      />

      <!-- Top Revealed Portrait Layer (Clipped via Lens, Split, or Full) -->
      <img
        src={topImageSrc}
        alt=""
        aria-hidden="true"
        draggable="false"
        style:clip-path={topClipPath}
        class="absolute inset-0 w-full h-full object-cover object-[50%_20%] scale-[1.12] pointer-events-none select-none will-change-[clip-path]"
      />

      <!-- Seamless Dark Studio Edge Vignette & Bottom Dissolve -->
      <div
        class="pointer-events-none absolute inset-0"
        style="background: radial-gradient(ellipse 74% 66% at 50% 42%, transparent 48%, rgba(10, 10, 14, 0.55) 84%, rgba(10, 10, 14, 0.92) 100%);"
      ></div>
      <div
        class="pointer-events-none absolute inset-x-0 bottom-0 h-36 bg-gradient-to-t from-[#09090d] via-[#09090d]/70 to-transparent"
      ></div>

      <!-- Subtle Dynamic Studio Rim Specular Following Pointer -->
      <div
        class="pointer-events-none absolute inset-0 transition-opacity duration-500 {isHovering
          ? 'opacity-100'
          : 'opacity-40'}"
        style="background: radial-gradient(circle 220px at {lensX.current}% {lensY.current}%, rgba(129, 140, 248, 0.14), transparent 72%); mix-blend-mode: screen;"
      ></div>

      <!-- Precision Corner Viewfinder Brackets -->
      <div class="pointer-events-none absolute top-4 left-4 w-4 h-4 border-t border-l border-white/25 rounded-tl-sm"></div>
      <div class="pointer-events-none absolute top-4 right-4 w-4 h-4 border-t border-r border-white/25 rounded-tr-sm"></div>

      <!-- Top Status Micro-Header Inside Viewfinder -->
      <div class="pointer-events-none absolute top-4 inset-x-5 flex items-center justify-between text-[10px] font-mono uppercase tracking-[0.18em] text-zinc-300/80">
        <span class="inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full bg-black/50 backdrop-blur-md border border-white/10">
          <span class="w-1.5 h-1.5 rounded-full bg-secondary-400 animate-pulse"></span>
          {#if mode === "lens"}
            {baseIsStyled ? "Art / Raw Lens" : "Studio / Craft Lens"}
          {:else if mode === "split"}
            Studio ↔ Craft
          {:else}
            Illustrated Edition
          {/if}
        </span>

        <span class="px-2 py-1 rounded-full bg-black/45 backdrop-blur-md border border-white/10 text-zinc-400">
          52.52°N · 41.39°N
        </span>
      </div>

      <!-- LENS MODE OVERLAY: Glowing Precision Aperture Ring -->
      {#if mode === "lens" && !isSwapping}
        <div
          class="pointer-events-none absolute -translate-x-1/2 -translate-y-1/2 rounded-full transition-opacity duration-300"
          style:left="{lensX.current}%"
          style:top="{lensY.current}%"
          style:width="{lensRadius.current * 2}px"
          style:height="{lensRadius.current * 2}px"
          style="box-shadow: 0 0 0 1.5px rgba(129, 140, 248, 0.78), 0 0 28px rgba(99, 102, 241, 0.45), inset 0 0 22px rgba(96, 165, 250, 0.25);"
        >
          <!-- Subtle Outer Dashed Ring -->
          <div
            class="absolute -inset-2 rounded-full border border-dashed border-secondary-400/35"
          ></div>

          <!-- Micro Label Attached to Bottom Rim of Aperture -->
          <div
            class="absolute left-1/2 -bottom-6 -translate-x-1/2 whitespace-nowrap px-2 py-0.5 rounded-full bg-black/80 backdrop-blur-md border border-primary-400/40 text-[9px] font-mono tracking-[0.18em] text-primary-200 shadow-lg"
          >
            {lensLayerLabel}
          </div>
        </div>
      {/if}

      <!-- SPLIT MODE OVERLAY: Luminous Vertical Laser Curtain & Handle -->
      {#if mode === "split"}
        <div
          class="pointer-events-none absolute inset-y-0 w-px -translate-x-1/2 bg-gradient-to-b from-transparent via-primary-400 to-secondary-400 shadow-[0_0_18px_rgba(99,102,241,0.95)]"
          style:left="{splitPos.current}%"
        >
          <div
            class="absolute top-1/2 left-1/2 -translate-x-1/2 -translate-y-1/2 w-9 h-9 rounded-full bg-[#0e0e14]/90 backdrop-blur-md border border-primary-400/70 shadow-[0_0_24px_rgba(99,102,241,0.6)] flex items-center justify-center text-white"
          >
            <Icon icon="mdi:arrow-left-right" class="w-4 h-4 text-primary-200" />
          </div>
        </div>

        <!-- Side Layer Callouts -->
        <div class="pointer-events-none absolute bottom-20 left-5 px-2.5 py-1 rounded-md bg-black/60 backdrop-blur-md border border-white/10 text-[10px] font-mono uppercase tracking-widest text-zinc-200">
          Engineering
        </div>
        <div class="pointer-events-none absolute bottom-20 right-5 px-2.5 py-1 rounded-md bg-primary-500/20 backdrop-blur-md border border-primary-400/35 text-[10px] font-mono uppercase tracking-widest text-primary-200">
          Design
        </div>
      {/if}

      <!-- Bottom Identity Signature Overlay -->
      <div class="pointer-events-none absolute bottom-4 inset-x-5 flex items-end justify-between gap-3">
        <div>
          <div class="text-base font-bold text-white tracking-tight leading-tight">
            Marcello Annicchiarico
          </div>
          <div class="text-xs text-zinc-400 mt-0.5 flex items-center gap-1.5">
            <span>Berlin · Barcelona</span>
            <span class="text-zinc-600">•</span>
            <span class="text-secondary-300 font-mono text-[11px]">@marcellokabora</span>
          </div>
        </div>

        <div class="hidden sm:flex items-center gap-1 text-[10px] font-mono text-zinc-400 bg-black/55 backdrop-blur-md px-2.5 py-1 rounded-full border border-white/10">
          <Icon
            icon={mode === "lens"
              ? "mdi:cursor-default-click-outline"
              : mode === "split"
                ? "mdi:gesture-swipe-horizontal"
                : "mdi:auto-fix"}
            class="w-3.5 h-3.5 text-primary-400"
          />
          <span>
            {#if mode === "lens"}
              Click to swap
            {:else if mode === "split"}
              Drag to compare
            {:else}
              Click for lens
            {/if}
          </span>
        </div>
      </div>
    </div>
  </div>

  <!-- Sleek Floating Mode Dock Directly Below Stage -->
  <div class="mt-3.5 flex items-center justify-between gap-2 px-1">
    <div
      role="tablist"
      aria-label="Portrait display mode"
      class="inline-flex items-center gap-1 p-1 rounded-full bg-[#121217]/95 backdrop-blur-xl border border-zinc-800/90 shadow-lg"
    >
      <button
        type="button"
        role="tab"
        aria-selected={mode === "lens"}
        onclick={() => setMode("lens")}
        class="cursor-pointer inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-medium transition-all duration-200 {mode ===
        'lens'
          ? 'bg-gradient-to-r from-primary-500 to-secondary-500 text-white shadow-[0_0_16px_rgba(99,102,241,0.4)]'
          : 'text-zinc-400 hover:text-white hover:bg-white/5'}"
      >
        <Icon icon="mdi:target" class="w-3.5 h-3.5" />
        <span>X-Ray Lens</span>
      </button>

      <button
        type="button"
        role="tab"
        aria-selected={mode === "split"}
        onclick={() => setMode("split")}
        class="cursor-pointer inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-medium transition-all duration-200 {mode ===
        'split'
          ? 'bg-gradient-to-r from-primary-500 to-secondary-500 text-white shadow-[0_0_16px_rgba(99,102,241,0.4)]'
          : 'text-zinc-400 hover:text-white hover:bg-white/5'}"
      >
        <Icon icon="mdi:compare-horizontal" class="w-3.5 h-3.5" />
        <span>Split</span>
      </button>

      <button
        type="button"
        role="tab"
        aria-selected={mode === "illustrated"}
        onclick={() => setMode("illustrated")}
        class="cursor-pointer inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full text-xs font-medium transition-all duration-200 {mode ===
        'illustrated'
          ? 'bg-gradient-to-r from-primary-500 to-secondary-500 text-white shadow-[0_0_16px_rgba(99,102,241,0.4)]'
          : 'text-zinc-400 hover:text-white hover:bg-white/5'}"
      >
        <Icon icon="mdi:brush-variant" class="w-3.5 h-3.5" />
        <span>Art</span>
      </button>
    </div>

    {#if mode === "lens"}
      <button
        type="button"
        onclick={swapLensBase}
        class="cursor-pointer inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-[#121217]/95 border border-zinc-800 hover:border-primary-500/40 text-xs font-mono text-zinc-400 hover:text-primary-300 transition-all duration-200"
        title="Invert studio and illustrated layers"
      >
        <Icon icon="mdi:swap-horizontal" class="w-3.5 h-3.5" />
        <span>Invert</span>
      </button>
    {:else}
      <span class="text-[11px] font-mono text-zinc-500 pr-1">
        {mode === "split" ? "Studio ↔ Craft" : "Graphic Edition"}
      </span>
    {/if}
  </div>
</div>
