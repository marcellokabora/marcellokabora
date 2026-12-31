<script lang="ts">
  import type { Project } from "$lib/types/project.types";
  import MetaTags from "$lib/components/MetaTags.svelte";
  import Projects from "$lib/components/Projects.svelte";
  import { formatDate, getImg, imgPlaceholder } from "$lib/utils/functions";
  import { Spring } from "svelte/motion";
  import { fade, fly } from "svelte/transition";
  import { cubicOut } from "svelte/easing";
  import { onMount } from "svelte";
  import Icon from "@iconify/svelte";

  let { data } = $props();

  const projects: Project[] = $derived(
    [...(data.projects ?? [])].sort(
      (a: Project, b: Project) =>
        new Date(b.date).valueOf() - new Date(a.date).valueOf(),
    ),
  );

  const preferredSpotlightIds = [
    "PlyrPro",
    "7echno",
    "ticket-monorepo",
    "heatmap",
    "appmanager",
    "chartmap",
  ];

  const spotlightProjects: Project[] = $derived.by(() => {
    const picked = preferredSpotlightIds
      .map((id) => projects.find((p) => p.name === id || p.id === id))
      .filter((p): p is Project => Boolean(p));
    if (picked.length >= 4) return picked.slice(0, 4);
    const extras = projects.filter(
      (p) => !picked.some((sel) => sel.name === p.name),
    );
    return [...picked, ...extras].slice(0, 4);
  });

  const SLIDE_DURATION_MS = 6000;

  let activeSpotlightIdx = $state(0);
  let spotlightPaused = $state(false);
  let slideElapsedMs = $state(0);
  let activeFilter = $state("");
  let heroScrollY = $state(0);
  let catalogSectionEl: HTMLElement | undefined = $state();

  const pageProgress = new Spring(0, { stiffness: 0.1, damping: 0.65 });
  const pointerX = new Spring(0, { stiffness: 0.06, damping: 0.5 });
  const pointerY = new Spring(0, { stiffness: 0.06, damping: 0.5 });

  const activeSpotlight = $derived(
    spotlightProjects[activeSpotlightIdx] ?? spotlightProjects[0],
  );

  const slideProgressPct = $derived(
    Math.min(100, (slideElapsedMs / SLIDE_DURATION_MS) * 100),
  );

  const categoryCounts = $derived.by(() => {
    const counts: Record<string, number> = {};
    for (const project of projects) {
      const type = project.type?.toLowerCase() || "other";
      counts[type] = (counts[type] || 0) + 1;
    }
    return counts;
  });

  const heroCategories = $derived.by(() => {
    const items = [
      {
        type: "webapp",
        label: "Webapps",
        icon: "mdi:web",
        accent: "primary",
        count: categoryCounts.webapp ?? 0,
      },
      {
        type: "website",
        label: "Websites",
        icon: "mdi:globe",
        accent: "secondary",
        count: categoryCounts.website ?? 0,
      },
      {
        type: "mobile",
        label: "Mobile",
        icon: "mdi:cellphone",
        accent: "primary",
        count: categoryCounts.mobile ?? 0,
      },
      {
        type: "design",
        label: "Design",
        icon: "mdi:palette-outline",
        accent: "secondary",
        count: categoryCounts.design ?? 0,
      },
    ];
    return items.filter((item) => item.count > 0);
  });

  function goToSlide(idx: number) {
    if (spotlightProjects.length === 0) return;
    activeSpotlightIdx =
      ((idx % spotlightProjects.length) + spotlightProjects.length) %
      spotlightProjects.length;
    slideElapsedMs = 0;
  }

  function nextSlide() {
    goToSlide(activeSpotlightIdx + 1);
  }

  function prevSlide() {
    goToSlide(activeSpotlightIdx - 1);
  }

  function updateScrollState() {
    if (typeof window === "undefined") return;
    heroScrollY = Math.min(window.scrollY, 700);
    const docHeight = Math.max(
      document.documentElement.scrollHeight - window.innerHeight,
      1,
    );
    pageProgress.target = Math.min(1, Math.max(0, window.scrollY / docHeight));
  }

  function handlePointerMove(e: MouseEvent) {
    if (typeof window === "undefined" || window.innerWidth < 1024) return;
    pointerX.target = (e.clientX / window.innerWidth - 0.5) * 2;
    pointerY.target = (e.clientY / window.innerHeight - 0.5) * 2;
  }

  function handleKeydown(e: KeyboardEvent) {
    const target = e.target as HTMLElement | null;
    const isEditable =
      target?.tagName === "INPUT" ||
      target?.tagName === "TEXTAREA" ||
      target?.isContentEditable;
    if (isEditable || spotlightProjects.length <= 1) return;
    if (window.scrollY > window.innerHeight * 0.65) return;

    if (e.key === "ArrowRight") {
      nextSlide();
    } else if (e.key === "ArrowLeft") {
      prevSlide();
    }
  }

  function selectHeroCategory(type: string) {
    activeFilter = activeFilter === type ? "" : type;
    if (catalogSectionEl && typeof window !== "undefined") {
      const y =
        catalogSectionEl.getBoundingClientRect().top + window.scrollY - 72;
      window.scrollTo({ top: Math.max(0, y), behavior: "smooth" });
    }
  }

  function scrollToCatalog() {
    if (catalogSectionEl && typeof window !== "undefined") {
      const y =
        catalogSectionEl.getBoundingClientRect().top + window.scrollY - 72;
      window.scrollTo({ top: Math.max(0, y), behavior: "smooth" });
    }
  }

  function getSpotlightCover(project?: Project): string {
    if (!project?.cover) return imgPlaceholder;
    return getImg(project.cover);
  }

  function parseSpotlightTags(lang?: string): string[] {
    if (!lang) return [];
    return lang
      .split(",")
      .map((t) => t.trim())
      .filter(Boolean)
      .slice(0, 5);
  }

  function getPlainSummary(info?: string, maxLen = 165): string {
    if (!info) return "";
    const cleaned = info
      .replace(/```[\s\S]*?```/g, " ")
      .replace(/`([^`]+)`/g, "$1")
      .replace(/!\[[^\]]*\]\([^)]*\)/g, " ")
      .replace(/\[([^\]]+)\]\([^)]*\)/g, "$1")
      .replace(/[#>*_~]/g, " ")
      .replace(/\s+/g, " ")
      .trim();
    if (cleaned.length <= maxLen) return cleaned;
    const sliced = cleaned.slice(0, maxLen);
    const lastPeriod = sliced.lastIndexOf(".");
    if (lastPeriod >= maxLen * 0.55) {
      return sliced.slice(0, lastPeriod + 1);
    }
    return sliced.replace(/\s+\S*$/, "") + "…";
  }

  function normalizeExternalHref(href?: string): string {
    if (!href) return "#";
    if (href.startsWith("//")) return `https:${href}`;
    if (!href.startsWith("http://") && !href.startsWith("https://")) {
      return `https://${href}`;
    }
    return href;
  }

  onMount(() => {
    updateScrollState();
    const prefersReducedMotion = window.matchMedia(
      "(prefers-reduced-motion: reduce)",
    ).matches;

    let rafId = 0;
    let lastTime = performance.now();

    function tick(now: number) {
      const dt = Math.min(100, now - lastTime);
      lastTime = now;

      if (
        !spotlightPaused &&
        !prefersReducedMotion &&
        spotlightProjects.length > 1
      ) {
        slideElapsedMs += dt;
        if (slideElapsedMs >= SLIDE_DURATION_MS) {
          slideElapsedMs = 0;
          activeSpotlightIdx =
            (activeSpotlightIdx + 1) % spotlightProjects.length;
        }
      }

      rafId = requestAnimationFrame(tick);
    }

    rafId = requestAnimationFrame(tick);

    return () => {
      cancelAnimationFrame(rafId);
    };
  });
</script>

<svelte:window
  onscroll={updateScrollState}
  onresize={updateScrollState}
  onmousemove={handlePointerMove}
  onkeydown={handleKeydown}
/>

<MetaTags
  title="Marcello Annicchiarico | Projects"
  url="https://marcellokabora.com/projects"
/>

<!-- Top Fixed Laser Scroll Progress Bar -->
<div
  class="fixed top-0 left-0 right-0 z-[55] h-[2px] bg-transparent pointer-events-none"
>
  <div
    style:width="{pageProgress.current * 100}%"
    class="h-full bg-gradient-to-r from-primary-500 via-secondary-400 to-primary-400 shadow-[0_0_14px_rgba(99,102,241,0.9)]"
  ></div>
</div>

<!-- Note: no overflow-hidden on root container so sticky toolbar in Projects works natively -->
<div
  class="relative min-h-screen bg-[#0a0a0a] text-white selection:bg-primary-500 selection:text-white"
>
  <!-- Continuous Ambient Architectural Grid & Cursor-Reactive Orbs (Catalog below) -->
  <div class="pointer-events-none fixed inset-0 z-0 overflow-hidden">
    <div
      class="absolute inset-0 bg-[linear-gradient(to_right,rgba(255,255,255,0.02)_1px,transparent_1px),linear-gradient(to_bottom,rgba(255,255,255,0.02)_1px,transparent_1px)] bg-[size:64px_64px] [mask-image:radial-gradient(ellipse_at_center,black_30%,transparent_80%)]"
    ></div>
    <div
      class="absolute bottom-1/5 right-1/4 w-[520px] h-[520px] rounded-full bg-secondary-500/10 blur-[150px]"
      style:transform="translate3d({-pointerX.current * 28}px, {-pointerY.current *
        22 +
        pageProgress.current * 70}px, 0)"
    ></div>
  </div>

  <!-- =================================================================== -->
  <!-- FULL-WIDTH BACKGROUND CAROUSEL HERO + ACTIVE PROJECT STAGE          -->
  <!-- =================================================================== -->
  <!-- svelte-ignore a11y_no_static_element_interactions -->
  <header
    onmouseenter={() => (spotlightPaused = true)}
    onmouseleave={() => (spotlightPaused = false)}
    class="relative z-10 w-full overflow-hidden pt-28 pb-12 lg:pt-36 lg:pb-16 px-4 sm:px-6"
    in:fade={{ duration: 650 }}
  >
    <!-- Full-Width Cross-Fading Project Cover Background Carousel -->
    <div class="pointer-events-none absolute inset-0 overflow-hidden bg-[#08080b]">
      {#each spotlightProjects as proj, idx (proj.name)}
        {@const isCurrent = idx === activeSpotlightIdx}
        <div
          class="absolute inset-0 transition-opacity duration-1000 ease-out {isCurrent
            ? 'opacity-100'
            : 'opacity-0'}"
          aria-hidden={!isCurrent}
        >
          <img
            src={getSpotlightCover(proj)}
            alt={isCurrent ? `${proj.title} cover` : ""}
            class="w-full h-full object-cover will-change-transform transition-transform duration-[6000ms] ease-out"
            style:transform="translate3d({pointerX.current * -10}px, {heroScrollY *
              0.2 +
              pointerY.current * -8}px, 0) scale({isCurrent ? 1.06 : 1.12})"
            onerror={(e) => {
              const target = e.target as HTMLImageElement;
              if (target.src !== imgPlaceholder) {
                target.src = imgPlaceholder;
              }
            }}
          />
        </div>
      {/each}

      <!-- Cinematic Scrims: Dark Left for Intro + Vivid Translucent Right for Active Project -->
      <div
        class="absolute inset-0 bg-gradient-to-r from-[#0a0a0a]/95 via-[#0a0a0a]/78 to-[#0a0a0a]/45"
      ></div>
      <div
        class="absolute inset-0 bg-gradient-to-b from-[#0a0a0a]/75 via-transparent to-[#0a0a0a]"
      ></div>
      <div
        class="absolute inset-x-0 bottom-0 h-36 bg-gradient-to-t from-[#0a0a0a] via-[#0a0a0a]/75 to-transparent"
      ></div>
    </div>

    <div class="relative z-10 max-w-6xl mx-auto">
      <div
        class="grid grid-cols-1 lg:grid-cols-12 gap-10 xl:gap-12 items-end"
      >
        <!-- Left: Projects Editorial Intro + Category Quick-Filter Tiles -->
        <div class="lg:col-span-7">
          <div in:fly={{ y: -14, duration: 500, delay: 80 }}>
            <span
              class="inline-flex items-center gap-2.5 px-3.5 py-1.5 mb-5 rounded-full text-xs font-semibold uppercase tracking-widest bg-primary-500/15 border border-primary-400/30 text-primary-300 backdrop-blur-md"
            >
              <span class="w-2 h-2 rounded-full bg-secondary-400 animate-pulse"
              ></span>
              {projects.length} Shipped Products
            </span>
          </div>

          <h1
            class="text-4xl sm:text-5xl xl:text-6xl font-bold tracking-tight leading-[1.08] mb-5 bg-clip-text text-transparent bg-gradient-to-b from-white via-zinc-100 to-zinc-300 drop-shadow-[0_4px_24px_rgba(0,0,0,0.6)]"
            in:fly={{ y: 24, duration: 650, delay: 160 }}
          >
            Products Engineered for Real-World Impact
          </h1>

          <p
            class="text-base sm:text-lg text-zinc-300/90 leading-relaxed max-w-2xl mb-7 drop-shadow-[0_2px_10px_rgba(0,0,0,0.75)]"
            in:fly={{ y: 20, duration: 600, delay: 240 }}
          >
            Explore a decade of production web apps, design systems, interactive
            data visualizations, and mobile products — filter by category or
            jump straight into any case study.
          </p>

          <!-- Interactive Category Quick-Filter Tiles -->
          <div
            class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 mb-7"
            in:fly={{ y: 18, duration: 550, delay: 310 }}
          >
            {#each heroCategories as cat}
              {@const isSelected = activeFilter === cat.type}
              <button
                type="button"
                onclick={() => selectHeroCategory(cat.type)}
                class="cursor-pointer group rounded-2xl p-3 text-left border backdrop-blur-xl transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] hover:-translate-y-0.5 flex items-center gap-3 {isSelected
                  ? 'bg-primary-500/25 border-primary-400/60 shadow-[0_0_22px_rgba(99,102,241,0.3)]'
                  : 'bg-black/50 border-white/10 hover:bg-black/65 hover:border-white/25'}"
              >
                <div
                  class="w-9 h-9 rounded-xl flex items-center justify-center flex-shrink-0 transition-transform duration-300 group-hover:scale-105 {cat.accent ===
                  'primary'
                    ? 'bg-primary-500/20 text-primary-300'
                    : 'bg-secondary-500/20 text-secondary-300'}"
                >
                  <Icon icon={cat.icon} class="w-4 h-4" />
                </div>
                <div class="min-w-0">
                  <div class="text-lg font-bold text-white leading-none">
                    {cat.count}
                  </div>
                  <div class="text-[11px] text-zinc-300 mt-1 truncate">
                    {cat.label}
                  </div>
                </div>
              </button>
            {/each}
          </div>

          <!-- Hero Action Row -->
          <div
            class="flex flex-wrap items-center gap-3"
            in:fly={{ y: 18, duration: 550, delay: 370 }}
          >
            <button
              type="button"
              onclick={scrollToCatalog}
              class="cursor-pointer inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-primary-500 hover:bg-primary-600 text-white/95 text-sm font-semibold transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] hover:shadow-[0_0_24px_rgba(99,102,241,0.45)] hover:-translate-y-0.5"
            >
              <span>Browse All Work</span>
              <Icon icon="material-symbols:arrow-downward" class="w-4 h-4" />
            </button>

            <a
              href="/career"
              class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-black/50 hover:bg-black/75 backdrop-blur-md border border-white/15 hover:border-white/30 text-white text-sm font-semibold transition-all duration-300"
            >
              <Icon
                icon="material-symbols:work-history"
                class="w-4 h-4 text-secondary-400"
              />
              <span>Career Timeline</span>
            </a>
          </div>
        </div>

        <!-- Right: Open Floating Active Project Stage (directly over the full-width carousel) -->
        {#if activeSpotlight}
          <div
            class="lg:col-span-5 lg:border-l lg:border-white/15 lg:pl-8 xl:pl-10 flex flex-col justify-between"
            in:fly={{ y: 24, duration: 650, delay: 240 }}
          >
            <!-- Carousel Controls Header -->
            <div class="flex items-center justify-between gap-3 mb-5">
              <div class="inline-flex items-center gap-2 text-xs font-mono uppercase tracking-widest text-secondary-300">
                <span class="w-2 h-2 rounded-full bg-primary-400 animate-pulse"></span>
                <span>Featured</span>
                <span class="text-zinc-500">·</span>
                <span class="text-zinc-300">
                  0{activeSpotlightIdx + 1} / 0{spotlightProjects.length}
                </span>
              </div>

              {#if spotlightProjects.length > 1}
                <div class="flex items-center gap-1.5">
                  <button
                    type="button"
                    onclick={prevSlide}
                    aria-label="Previous featured project"
                    class="cursor-pointer w-8 h-8 rounded-full bg-black/50 hover:bg-white/15 border border-white/15 hover:border-white/35 backdrop-blur-md flex items-center justify-center text-white transition-all duration-200"
                  >
                    <Icon icon="material-symbols:arrow-back" class="w-4 h-4" />
                  </button>
                  <button
                    type="button"
                    onclick={nextSlide}
                    aria-label="Next featured project"
                    class="cursor-pointer w-8 h-8 rounded-full bg-black/50 hover:bg-white/15 border border-white/15 hover:border-white/35 backdrop-blur-md flex items-center justify-center text-white transition-all duration-200"
                  >
                    <Icon
                      icon="material-symbols:arrow-forward"
                      class="w-4 h-4"
                    />
                  </button>
                </div>
              {/if}
            </div>

            <!-- Active Project Details -->
            {#key activeSpotlight.name}
              <div in:fly={{ y: 14, duration: 360, easing: cubicOut }}>
                <!-- Type & Date Badges -->
                <div class="flex flex-wrap items-center gap-2 mb-3.5">
                  {#if activeSpotlight.type}
                    <span
                      class="px-2.5 py-0.5 rounded-full text-[11px] font-mono font-semibold uppercase tracking-wider bg-primary-500/20 border border-primary-400/40 text-primary-200 backdrop-blur-md"
                    >
                      {activeSpotlight.type}
                    </span>
                  {/if}
                  {#if activeSpotlight.date}
                    <span
                      class="px-2.5 py-0.5 rounded-full text-[11px] font-mono bg-black/50 border border-white/15 text-zinc-300 backdrop-blur-md"
                    >
                      {formatDate(activeSpotlight.date)}
                    </span>
                  {/if}
                </div>

                <!-- Active Project Title -->
                <a
                  href="/project/{activeSpotlight.name}"
                  data-sveltekit-preload-data="hover"
                  class="group inline-block no-underline mb-2"
                >
                  <h2
                    class="text-3xl sm:text-4xl font-bold text-white capitalize tracking-tight leading-tight group-hover:text-primary-300 transition-colors drop-shadow-[0_4px_20px_rgba(0,0,0,0.75)]"
                  >
                    {activeSpotlight.title}
                  </h2>
                </a>

                <!-- Active Project Slogan & Summary -->
                {#if activeSpotlight.slogan}
                  <p
                    class="text-base sm:text-lg text-zinc-100 font-medium leading-snug mb-2 drop-shadow-[0_2px_12px_rgba(0,0,0,0.8)]"
                  >
                    {activeSpotlight.slogan}
                  </p>
                {/if}

                {#if activeSpotlight.info}
                  <p
                    class="text-sm text-zinc-300/90 leading-relaxed mb-5 drop-shadow-[0_2px_10px_rgba(0,0,0,0.85)]"
                  >
                    {getPlainSummary(activeSpotlight.info)}
                  </p>
                {/if}

                <!-- Tech Stack Pills -->
                {#if parseSpotlightTags(activeSpotlight.lang).length > 0}
                  <div class="flex flex-wrap items-center gap-1.5 mb-6">
                    {#each parseSpotlightTags(activeSpotlight.lang) as tag}
                      <span
                        class="px-2.5 py-1 text-[11px] font-mono rounded-lg bg-black/55 backdrop-blur-md border border-white/15 text-zinc-200 capitalize"
                      >
                        {tag}
                      </span>
                    {/each}
                  </div>
                {/if}

                <!-- Active Project Actions -->
                <div class="flex flex-wrap items-center gap-2.5">
                  <a
                    href="/project/{activeSpotlight.name}"
                    data-sveltekit-preload-data="hover"
                    class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-white text-neutral-950 hover:bg-primary-400 hover:text-white text-sm font-semibold transition-all duration-300 shadow-[0_8px_28px_rgba(0,0,0,0.45)] hover:-translate-y-0.5"
                  >
                    <span>Open Case Study</span>
                    <Icon
                      icon="material-symbols:arrow-outward"
                      class="w-4 h-4"
                    />
                  </a>

                  {#if activeSpotlight.link}
                    <a
                      href={normalizeExternalHref(activeSpotlight.link)}
                      target="_blank"
                      rel="noopener noreferrer"
                      class="inline-flex items-center gap-1.5 px-4 py-2.5 rounded-xl bg-black/55 hover:bg-white/15 backdrop-blur-md border border-white/15 hover:border-white/35 text-white text-sm font-medium transition-all duration-200"
                    >
                      <Icon
                        icon="material-symbols:captive-portal"
                        class="w-4 h-4 text-secondary-300"
                      />
                      <span>Live</span>
                    </a>
                  {/if}

                  {#if activeSpotlight.code}
                    <a
                      href="https://github.com/marcellokabora/{activeSpotlight.code}"
                      target="_blank"
                      rel="noopener noreferrer"
                      aria-label="View {activeSpotlight.title} source on GitHub"
                      class="inline-flex items-center justify-center w-10 h-10 rounded-xl bg-black/55 hover:bg-white/15 backdrop-blur-md border border-white/15 hover:border-white/35 text-zinc-200 hover:text-white transition-all duration-200"
                    >
                      <Icon icon="mdi:github" class="w-4 h-4" />
                    </a>
                  {/if}
                </div>
              </div>
            {/key}
          </div>
        {/if}
      </div>

      <!-- Full-Width Bottom Carousel Slide Bar -->
      {#if spotlightProjects.length > 1}
        <div
          role="tablist"
          aria-label="Featured projects carousel"
          class="mt-12 lg:mt-14 grid grid-cols-2 lg:grid-cols-4 gap-3"
        >
          {#each spotlightProjects as proj, idx (proj.name)}
            {@const isCurrent = idx === activeSpotlightIdx}
            <button
              type="button"
              role="tab"
              aria-selected={isCurrent}
              onclick={() => goToSlide(idx)}
              class="cursor-pointer group relative text-left pt-3 pb-1 transition-all duration-300"
            >
              <!-- Track & Live Progress Bar -->
              <div
                class="absolute inset-x-0 top-0 h-[2px] rounded-full bg-white/15 overflow-hidden"
              >
                {#if isCurrent}
                  <div
                    class="h-full bg-gradient-to-r from-primary-400 via-secondary-400 to-primary-300 transition-[width] duration-75 ease-linear"
                    style:width="{slideProgressPct}%"
                  ></div>
                {/if}
              </div>

              <div class="flex items-center gap-2.5">
                <span
                  class="font-mono text-[11px] {isCurrent
                    ? 'text-primary-300 font-semibold'
                    : 'text-zinc-500 group-hover:text-zinc-300'}"
                >
                  0{idx + 1}
                </span>
                <span
                  class="text-xs sm:text-sm font-semibold capitalize truncate {isCurrent
                    ? 'text-white'
                    : 'text-zinc-400 group-hover:text-zinc-100'}"
                >
                  {proj.title}
                </span>
                {#if proj.type}
                  <span
                    class="hidden sm:inline ml-auto text-[10px] font-mono uppercase tracking-wider {isCurrent
                      ? 'text-secondary-300'
                      : 'text-zinc-400/80 group-hover:text-zinc-200'}"
                  >
                    {proj.type}
                  </span>
                {/if}
              </div>
            </button>
          {/each}
        </div>
      {/if}
    </div>
  </header>

  <!-- Catalog Section with Sticky Menu & Animated Grid -->
  <section
    id="projects-catalog"
    bind:this={catalogSectionEl}
    class="relative z-10 max-w-6xl mx-auto px-4 sm:px-6 pt-4 pb-24"
  >
    <Projects {projects} bind:filter={activeFilter} />
  </section>
</div>
