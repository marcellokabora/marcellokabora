<script lang="ts">
  import type { Project } from "$lib/types/project.types";
  import MetaTags from "$lib/components/MetaTags.svelte";
  import Projects from "$lib/components/Projects.svelte";
  import { formatDate, getImg, imgPlaceholder } from "$lib/utils/functions";
  import { Spring } from "svelte/motion";
  import { fade, fly } from "svelte/transition";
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

  let activeSpotlightIdx = $state(0);
  let spotlightPaused = $state(false);
  let activeFilter = $state("");
  let heroScrollY = $state(0);
  let catalogSectionEl: HTMLElement | undefined = $state();

  const pageProgress = new Spring(0, { stiffness: 0.1, damping: 0.65 });
  const pointerX = new Spring(0, { stiffness: 0.06, damping: 0.5 });
  const pointerY = new Spring(0, { stiffness: 0.06, damping: 0.5 });

  const activeSpotlight = $derived(
    spotlightProjects[activeSpotlightIdx] ?? spotlightProjects[0],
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

  function updateScrollState() {
    if (typeof window === "undefined") return;
    heroScrollY = Math.min(window.scrollY, 600);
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
      .slice(0, 4);
  }

  onMount(() => {
    updateScrollState();
    const interval = setInterval(() => {
      if (!spotlightPaused && spotlightProjects.length > 1) {
        activeSpotlightIdx =
          (activeSpotlightIdx + 1) % spotlightProjects.length;
      }
    }, 4500);
    return () => clearInterval(interval);
  });
</script>

<svelte:window
  onscroll={updateScrollState}
  onresize={updateScrollState}
  onmousemove={handlePointerMove}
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
  <!-- Continuous Ambient Architectural Grid & Cursor-Reactive Orbs -->
  <div class="pointer-events-none fixed inset-0 z-0 overflow-hidden">
    <div
      class="absolute inset-0 bg-[linear-gradient(to_right,rgba(255,255,255,0.02)_1px,transparent_1px),linear-gradient(to_bottom,rgba(255,255,255,0.02)_1px,transparent_1px)] bg-[size:64px_64px] [mask-image:radial-gradient(ellipse_at_center,black_30%,transparent_80%)]"
    ></div>
    <div
      class="absolute top-1/5 left-1/4 w-[520px] h-[520px] rounded-full bg-primary-600/12 blur-[150px]"
      style:transform="translate3d({pointerX.current * 28}px, {pointerY.current *
        22 -
        pageProgress.current * 70}px, 0)"
    ></div>
    <div
      class="absolute bottom-1/5 right-1/4 w-[520px] h-[520px] rounded-full bg-secondary-500/10 blur-[150px]"
      style:transform="translate3d({-pointerX.current * 28}px, {-pointerY.current *
        22 +
        pageProgress.current * 70}px, 0)"
    ></div>
  </div>

  <!-- Redesigned Split Editorial & Interactive Spotlight Hero -->
  <header
    class="relative z-10 overflow-hidden pt-28 pb-14 lg:pt-34 lg:pb-20 px-4 sm:px-6"
    in:fade={{ duration: 700 }}
  >
    <!-- Parallax Photography Backdrop -->
    <div class="pointer-events-none absolute inset-0 overflow-hidden">
      <img
        src="/photo/coding-blue.webp"
        alt=""
        class="w-full h-full object-cover opacity-25 will-change-transform"
        style:transform="translate3d(0, {heroScrollY * 0.22}px, 0) scale(1.08)"
      />
      <div
        class="absolute inset-0 bg-gradient-to-r from-[#0a0a0a]/90 via-[#0a0a0a]/80 to-[#0a0a0a]/90"
      ></div>
      <div
        class="absolute inset-0 bg-gradient-to-b from-[#0a0a0a]/55 via-transparent to-[#0a0a0a]"
      ></div>
    </div>

    <div
      class="relative z-10 max-w-6xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-10 xl:gap-12 items-center"
    >
      <!-- Left: Editorial Copy + Interactive Category Tiles -->
      <div class="lg:col-span-7">
        <div in:fly={{ y: -14, duration: 500, delay: 100 }}>
          <span
            class="inline-flex items-center gap-2.5 px-3.5 py-1.5 mb-5 rounded-full text-xs font-semibold uppercase tracking-widest bg-primary-500/15 border border-primary-400/30 text-primary-300 backdrop-blur-md"
          >
            <span class="w-2 h-2 rounded-full bg-secondary-400 animate-pulse"
            ></span>
            {projects.length} Shipped Products
          </span>
        </div>

        <h1
          class="text-4xl sm:text-5xl xl:text-6xl font-bold tracking-tight leading-[1.08] mb-5 bg-clip-text text-transparent bg-gradient-to-b from-white via-zinc-100 to-zinc-400"
          in:fly={{ y: 24, duration: 650, delay: 180 }}
        >
          Products Engineered for Real-World Impact
        </h1>

        <p
          class="text-base sm:text-lg text-[#a0a0a0] leading-relaxed max-w-2xl mb-7"
          in:fly={{ y: 20, duration: 600, delay: 260 }}
        >
          Explore a decade of production web apps, design systems, interactive
          data visualizations, and mobile products — filter by category or jump
          straight into any case study.
        </p>

        <!-- Interactive Category Quick-Filter Tiles -->
        <div
          class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 mb-7"
          in:fly={{ y: 18, duration: 550, delay: 330 }}
        >
          {#each heroCategories as cat}
            {@const isSelected = activeFilter === cat.type}
            <button
              type="button"
              onclick={() => selectHeroCategory(cat.type)}
              class="cursor-pointer group rounded-2xl p-3 text-left border backdrop-blur-xl transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] hover:-translate-y-0.5 flex items-center gap-3 {isSelected
                ? 'bg-primary-500/20 border-primary-400/60 shadow-[0_0_22px_rgba(99,102,241,0.25)]'
                : 'bg-[#14141a]/85 border-zinc-800/90 hover:border-zinc-700'}"
            >
              <div
                class="w-9 h-9 rounded-xl flex items-center justify-center flex-shrink-0 transition-transform duration-300 group-hover:scale-105 {cat.accent ===
                'primary'
                  ? 'bg-primary-500/15 text-primary-400'
                  : 'bg-secondary-500/15 text-secondary-400'}"
              >
                <Icon icon={cat.icon} class="w-4 h-4" />
              </div>
              <div class="min-w-0">
                <div class="text-lg font-bold text-white leading-none">
                  {cat.count}
                </div>
                <div class="text-[11px] text-zinc-400 mt-1 truncate">
                  {cat.label}
                </div>
              </div>
            </button>
          {/each}
        </div>

        <!-- Hero Action Row -->
        <div
          class="flex flex-wrap items-center gap-3"
          in:fly={{ y: 18, duration: 550, delay: 400 }}
        >
          <button
            type="button"
            onclick={scrollToCatalog}
            class="cursor-pointer inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-primary-500 hover:bg-primary-600 text-white/95 text-sm font-semibold transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] hover:shadow-[0_0_24px_rgba(99,102,241,0.4)] hover:-translate-y-0.5"
          >
            <span>Browse All Work</span>
            <Icon icon="material-symbols:arrow-downward" class="w-4 h-4" />
          </button>

          <a
            href="/career"
            class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-[#16161c] hover:bg-zinc-800/90 border border-zinc-800 hover:border-zinc-700 text-white text-sm font-semibold transition-all duration-300"
          >
            <Icon
              icon="material-symbols:work-history"
              class="w-4 h-4 text-secondary-400"
            />
            <span>Career Timeline</span>
          </a>
        </div>
      </div>

      <!-- Right: Interactive Featured Spotlight Deck -->
      {#if activeSpotlight}
        <!-- svelte-ignore a11y_no_static_element_interactions -->
        <div
          class="lg:col-span-5"
          in:fly={{ y: 28, duration: 700, delay: 260 }}
          onmouseenter={() => (spotlightPaused = true)}
          onmouseleave={() => (spotlightPaused = false)}
        >
          <div
            class="relative rounded-3xl bg-[#14141a]/90 backdrop-blur-xl border border-zinc-800/90 p-3.5 sm:p-4 shadow-[0_24px_60px_rgba(0,0,0,0.65),inset_0_1px_0_0_rgba(255,255,255,0.07)]"
            style:transform="translate3d({pointerX.current * -8}px, {pointerY.current *
              -8}px, 0)"
          >
            <!-- Browser Window Chrome Header -->
            <div
              class="flex items-center justify-between gap-2 px-2 pb-3 border-b border-zinc-800/80 mb-3"
            >
              <div class="flex items-center gap-1.5">
                <span class="w-2.5 h-2.5 rounded-full bg-zinc-700"></span>
                <span class="w-2.5 h-2.5 rounded-full bg-zinc-700"></span>
                <span class="w-2.5 h-2.5 rounded-full bg-zinc-700"></span>
              </div>
              <span
                class="px-2.5 py-0.5 rounded-md bg-[#0b0b0f] border border-zinc-800/90 text-[11px] font-mono text-zinc-400 truncate max-w-[200px]"
              >
                /project/{activeSpotlight.name}
              </span>
              <span
                class="text-[10px] font-mono uppercase tracking-wider text-primary-300 bg-primary-500/15 border border-primary-400/30 px-2 py-0.5 rounded-full"
              >
                Spotlight
              </span>
            </div>

            {#key activeSpotlight.name}
              <a
                href="/project/{activeSpotlight.name}"
                data-sveltekit-preload-data="hover"
                in:fade={{ duration: 280 }}
                class="group block no-underline"
              >
                <div
                  class="relative h-56 sm:h-64 rounded-2xl overflow-hidden border border-white/10 bg-zinc-950 mb-3.5"
                >
                  <img
                    src={getSpotlightCover(activeSpotlight)}
                    alt={activeSpotlight.title}
                    class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-105"
                    onerror={(e) => {
                      const target = e.target as HTMLImageElement;
                      if (target.src !== imgPlaceholder) {
                        target.src = imgPlaceholder;
                      }
                    }}
                  />
                  <div
                    class="absolute inset-0 bg-gradient-to-t from-[#0a0a0a]/90 via-black/25 to-transparent"
                  ></div>

                  <div
                    class="absolute top-3 left-3 right-3 flex items-center justify-between gap-2"
                  >
                    {#if activeSpotlight.type}
                      <span
                        class="px-2.5 py-1 rounded-full text-[11px] font-mono font-semibold uppercase tracking-wider bg-black/70 backdrop-blur-md border border-white/15 text-secondary-300"
                      >
                        {activeSpotlight.type}
                      </span>
                    {/if}
                    {#if activeSpotlight.date}
                      <span
                        class="px-2.5 py-1 rounded-full text-[11px] font-mono bg-black/65 backdrop-blur-md border border-white/10 text-zinc-300"
                      >
                        {formatDate(activeSpotlight.date)}
                      </span>
                    {/if}
                  </div>

                  <div
                    class="absolute bottom-3 left-3.5 right-3.5 flex items-end justify-between gap-3"
                  >
                    <div class="min-w-0">
                      <h2
                        class="text-xl font-bold text-white capitalize truncate group-hover:text-primary-300 transition-colors"
                      >
                        {activeSpotlight.title}
                      </h2>
                      {#if activeSpotlight.slogan}
                        <p class="text-xs text-zinc-300 truncate mt-0.5">
                          {activeSpotlight.slogan}
                        </p>
                      {/if}
                    </div>
                    <span
                      class="w-9 h-9 rounded-xl bg-primary-500 group-hover:bg-primary-400 text-white flex items-center justify-center flex-shrink-0 shadow-[0_0_20px_rgba(99,102,241,0.5)] transition-all duration-300 group-hover:scale-105"
                    >
                      <Icon
                        icon="material-symbols:arrow-outward"
                        class="w-4 h-4"
                      />
                    </span>
                  </div>
                </div>

                <!-- Spotlight Tech Stack Pills -->
                <div class="flex flex-wrap items-center gap-1.5 min-h-[26px]">
                  {#each parseSpotlightTags(activeSpotlight.lang) as tag}
                    <span
                      class="px-2.5 py-0.5 text-[11px] font-mono rounded-md bg-[#0d0d12] border border-zinc-800 text-zinc-300 capitalize"
                    >
                      {tag}
                    </span>
                  {/each}
                </div>
              </a>
            {/key}

            <!-- Spotlight Selector Dots / Stepper -->
            {#if spotlightProjects.length > 1}
              <div
                class="flex items-center justify-between gap-2 mt-3.5 pt-3 border-t border-zinc-800/80"
              >
                <div class="flex items-center gap-1.5">
                  {#each spotlightProjects as proj, idx (proj.name)}
                    <button
                      type="button"
                      aria-label="Preview {proj.title}"
                      onclick={() => (activeSpotlightIdx = idx)}
                      class="cursor-pointer h-1.5 rounded-full transition-all duration-300 {activeSpotlightIdx ===
                      idx
                        ? 'w-7 bg-gradient-to-r from-primary-400 to-secondary-400'
                        : 'w-2 bg-zinc-700 hover:bg-zinc-500'}"
                    ></button>
                  {/each}
                </div>
                <span class="text-[11px] font-mono text-zinc-500">
                  0{activeSpotlightIdx + 1} / 0{spotlightProjects.length}
                </span>
              </div>
            {/if}
          </div>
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
