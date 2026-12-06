<script lang="ts">
  import { fade, fly, slide } from "svelte/transition";
  import Icon from "@iconify/svelte";
  import MetaTags from "$lib/components/MetaTags.svelte";
  import { companies } from "$lib/data/companies";
  import CompanyDescription from "./CompanyDescription.svelte";

  const careerEntries = companies.map((company) => ({
    ...company,
    badgeIcon: company.icon || company.logo,
    techList: company.technologies
      ? company.technologies
          .split(",")
          .map((t) => t.trim())
          .filter(Boolean)
      : [],
    href: company.link
      ? company.link.startsWith("//")
        ? `https:${company.link}`
        : company.link
      : undefined,
  }));

  const stats = [
    {
      icon: "material-symbols:work-history",
      value: "10+",
      label: "Years Exp",
    },
    {
      icon: "material-symbols:corporate-fare",
      value: `${companies.length}`,
      label: "Companies",
    },
    {
      icon: "material-symbols:public",
      value: "3",
      label: "Countries",
    },
    {
      icon: "material-symbols:groups-outline",
      value: "50+",
      label: "Projects",
    },
  ];

  let timelineRef: HTMLElement | null = null;
  const itemRefs: (HTMLElement | null)[] = [];
  let scrollProgress = $state(0);
  let activeIndex = $state(0);
  let spineTop = $state(160);
  let spineBottom = $state(160);
  let expandedCards = $state<Record<string, boolean>>({});

  function toggleAchievements(companyName: string) {
    expandedCards[companyName] = !expandedCards[companyName];
    requestAnimationFrame(updateTimelineProgress);
  }

  function updateTimelineProgress() {
    if (!timelineRef || typeof window === "undefined") return;

    const rect = timelineRef.getBoundingClientRect();
    const firstEl = itemRefs[0];
    const lastEl = itemRefs[careerEntries.length - 1];

    if (firstEl) {
      const firstRect = firstEl.getBoundingClientRect();
      spineTop = firstRect.top + firstRect.height / 2 - rect.top;
    }
    if (lastEl) {
      const lastRect = lastEl.getBoundingClientRect();
      spineBottom = rect.bottom - (lastRect.top + lastRect.height / 2);
    }

    const focalPoint = window.innerHeight * 0.48;
    const trackHeight = Math.max(rect.height - spineTop - spineBottom, 1);
    const rawProgress = (focalPoint - (rect.top + spineTop)) / trackHeight;
    scrollProgress = Math.min(1, Math.max(0, rawProgress));

    let closestIdx = 0;
    let minDistance = Infinity;

    for (let i = 0; i < careerEntries.length; i++) {
      const el = itemRefs[i];
      if (!el) continue;
      const itemRect = el.getBoundingClientRect();
      const nodeAnchor = itemRect.top + itemRect.height / 2;
      const distance = Math.abs(nodeAnchor - focalPoint);
      if (distance < minDistance) {
        minDistance = distance;
        closestIdx = i;
      }
    }

    activeIndex = closestIdx;
  }

  $effect(() => {
    updateTimelineProgress();
    const timer = setTimeout(updateTimelineProgress, 150);
    return () => clearTimeout(timer);
  });
</script>

<svelte:window
  onscroll={updateTimelineProgress}
  onresize={updateTimelineProgress}
/>

<MetaTags
  title="Marcello Annicchiarico | Career"
  url="https://marcellokabora.com/career"
/>

<div class="min-h-screen bg-neutral-950 text-white overflow-hidden">
  <!-- Hero Section -->
  <header
    class="relative flex items-center overflow-hidden min-h-[58vh]"
    in:fade={{ duration: 700 }}
  >
    <div class="absolute inset-0 z-0">
      <img
        src="/photo/coding-purple.jpg"
        alt="Career background"
        class="w-full h-full object-cover scale-105 opacity-45"
      />
      <div
        class="absolute inset-0 bg-gradient-to-b from-neutral-950/60 via-neutral-950/75 to-neutral-950"
      ></div>
      <div
        class="pointer-events-none absolute -top-24 left-1/4 w-96 h-96 bg-primary-600/20 rounded-full blur-[130px]"
      ></div>
      <div
        class="pointer-events-none absolute bottom-0 right-1/4 w-96 h-96 bg-secondary-600/15 rounded-full blur-[130px]"
      ></div>
    </div>

    <div
      class="relative z-10 container mx-auto max-w-5xl px-4 sm:px-6 py-20 pt-32 w-full text-center"
    >
      <div in:fly={{ y: -16, duration: 500, delay: 100 }}>
        <span
          class="inline-flex items-center gap-2 px-3.5 py-1.5 mb-5 rounded-full text-xs font-semibold uppercase tracking-widest bg-primary-500/15 border border-primary-400/30 text-primary-300 backdrop-blur-md"
        >
          <Icon icon="material-symbols:work-history" class="text-sm" />
          Career Journey
        </span>
      </div>

      <h1
        class="text-4xl sm:text-6xl lg:text-7xl font-bold tracking-tight mb-5 bg-clip-text text-transparent bg-gradient-to-b from-white via-zinc-100 to-zinc-400"
        in:fly={{ y: 24, duration: 650, delay: 200 }}
      >
        Professional Experience
      </h1>

      <p
        class="text-base sm:text-lg md:text-xl text-[#a0a0a0] max-w-2xl mx-auto mb-10 leading-relaxed"
        in:fly={{ y: 20, duration: 600, delay: 300 }}
      >
        Over a decade shipping design systems, AI-enabled developer workflows,
        and high-scale web products across startups in Berlin, Barcelona, and
        Italy.
      </p>

      <div
        class="grid grid-cols-2 sm:flex sm:flex-wrap gap-3 justify-center max-w-xl sm:max-w-none mx-auto"
        in:fly={{ y: 20, duration: 600, delay: 400 }}
      >
        {#each stats as stat}
          <div
            class="flex items-center gap-3 px-5 py-3 rounded-2xl bg-[#1a1a1a]/80 backdrop-blur-xl border border-zinc-800/90 shadow-[inset_0_1px_0_0_rgba(255,255,255,0.06)]"
          >
            <div
              class="w-9 h-9 rounded-xl bg-primary-500/15 border border-primary-500/25 flex items-center justify-center flex-shrink-0"
            >
              <Icon icon={stat.icon} class="text-secondary-400 text-lg" />
            </div>
            <div class="text-left">
              <div class="text-xl font-bold text-white leading-none">
                {stat.value}
              </div>
              <div class="text-xs text-zinc-400 mt-1">{stat.label}</div>
            </div>
          </div>
        {/each}
      </div>
    </div>
  </header>

  <!-- Timeline Section -->
  <section class="relative py-16 pb-28 px-4 sm:px-6">
    <!-- Subtle Ambient Section Glows -->
    <div
      class="pointer-events-none absolute top-1/4 left-1/4 -translate-x-1/2 w-[520px] h-[520px] bg-primary-600/10 rounded-full blur-[150px]"
    ></div>
    <div
      class="pointer-events-none absolute bottom-1/4 right-1/4 translate-x-1/2 w-[520px] h-[520px] bg-secondary-600/10 rounded-full blur-[150px]"
    ></div>

    <div class="relative z-10 max-w-5xl mx-auto">
      <div bind:this={timelineRef} class="relative">
        <!-- Base Spine -->
        <div
          class="absolute left-7 md:left-10 top-0 bottom-0 w-0.5 bg-gradient-to-b from-transparent via-zinc-800 to-transparent -translate-x-1/2"
        ></div>

        <!-- Scroll-Driven Laser Progress Spine -->
        <div
          style:top="{spineTop}px"
          style:bottom="{spineBottom}px"
          class="absolute left-7 md:left-10 w-0.5 -translate-x-1/2 pointer-events-none"
        >
          <div
            style:height="{scrollProgress * 100}%"
            class="relative w-full bg-gradient-to-b from-primary-500 via-secondary-400 to-primary-400 rounded-full shadow-[0_0_18px_rgba(99,102,241,0.85)] transition-[height] duration-150 ease-out"
          >
            {#if scrollProgress > 0.01 && scrollProgress < 0.99}
              <span
                class="absolute -bottom-1 left-1/2 -translate-x-1/2 w-2.5 h-2.5 rounded-full bg-secondary-300 shadow-[0_0_12px_rgba(96,165,250,1)]"
              ></span>
            {/if}
          </div>
        </div>

        <div class="space-y-6 md:space-y-7">
          {#each careerEntries as company, i (company.name)}
            {@const isActive = activeIndex === i}
            {@const isReached = i <= activeIndex}

            <div bind:this={itemRefs[i]} class="relative pl-18 md:pl-28 group">
              <!-- Horizontal Connector Beam + Terminal Dot (Desktop) -->
              <div
                class="hidden md:flex items-center absolute left-10 ml-9 top-1/2 -translate-y-1/2 w-9 pointer-events-none"
              >
                <div
                  class="h-px flex-1 bg-gradient-to-r transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] {isActive
                    ? 'from-primary-400 via-secondary-400/70 to-primary-400/30'
                    : isReached
                      ? 'from-secondary-500/50 to-zinc-700/40 group-hover:from-primary-400/70'
                      : 'from-zinc-700/80 to-zinc-800/30 group-hover:from-secondary-400/60'}"
                ></div>
                <span
                  class="w-1.5 h-1.5 rounded-full flex-shrink-0 transition-all duration-300 {isActive
                    ? 'bg-primary-400 shadow-[0_0_8px_rgba(129,140,248,0.9)] scale-125'
                    : 'bg-zinc-700 group-hover:bg-secondary-400'}"
                ></span>
              </div>

              <!-- Timeline SVG Brand Node -->
              <div
                class="absolute left-7 md:left-10 top-1/2 -translate-x-1/2 -translate-y-1/2 z-20 flex items-center justify-center"
              >
                <span
                  class="absolute -inset-2.5 rounded-2xl bg-gradient-to-br from-primary-500/35 to-secondary-500/30 blur-md transition-opacity duration-500 {isActive
                    ? 'opacity-100'
                    : 'opacity-0 group-hover:opacity-60'}"
                ></span>

                {#if company.href}
                  <a
                    href={company.href}
                    target="_blank"
                    rel="noopener noreferrer"
                    aria-label="{company.name} website"
                    class="relative w-14 h-14 md:w-[4.5rem] md:h-[4.5rem] rounded-2xl bg-[#0a0a0a] p-1.5 flex items-center justify-center overflow-hidden border transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] {isActive
                      ? 'border-primary-400 ring-4 ring-primary-500/20 shadow-[0_0_28px_rgba(129,140,248,0.5)] scale-105'
                      : isReached
                        ? 'border-secondary-500/50 shadow-xl hover:border-primary-400 hover:scale-105'
                        : 'border-zinc-700/90 shadow-xl hover:border-secondary-400/70 hover:scale-105'}"
                  >
                    <img
                      src={company.badgeIcon}
                      alt="{company.name} logo"
                      class="w-full h-full object-cover rounded-[11px]"
                    />
                  </a>
                {:else}
                  <div
                    class="relative w-14 h-14 md:w-[4.5rem] md:h-[4.5rem] rounded-2xl bg-[#0a0a0a] p-1.5 flex items-center justify-center overflow-hidden border transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] {isActive
                      ? 'border-primary-400 ring-4 ring-primary-500/20 shadow-[0_0_28px_rgba(129,140,248,0.5)] scale-105'
                      : isReached
                        ? 'border-secondary-500/50 shadow-xl group-hover:border-primary-400/70 group-hover:scale-105'
                        : 'border-zinc-700/90 shadow-xl group-hover:border-secondary-400/60 group-hover:scale-105'}"
                  >
                    <img
                      src={company.badgeIcon}
                      alt="{company.name} logo"
                      class="w-full h-full object-cover rounded-[11px]"
                    />
                  </div>
                {/if}
              </div>

              <!-- Case Study Card -->
              <article
                class="relative bg-gradient-to-b from-zinc-900/95 to-[#121215]/95 backdrop-blur-xl rounded-2xl p-4 sm:p-5 md:px-6 md:py-5 border transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] overflow-hidden group-hover:-translate-y-0.5 {isActive
                  ? 'border-primary-400/55 shadow-[inset_0_1px_0_0_rgba(255,255,255,0.1),0_16px_44px_-12px_rgba(99,102,241,0.28)]'
                  : 'border-zinc-800 hover:border-zinc-700 shadow-[inset_0_1px_0_0_rgba(255,255,255,0.05),0_8px_28px_-6px_rgba(0,0,0,0.5)]'}"
              >
                <!-- Ambient Corner Wash -->
                <div
                  class="pointer-events-none absolute inset-0 bg-gradient-to-br from-primary-500/[0.06] via-transparent to-secondary-500/[0.04] transition-opacity duration-500 {isActive
                    ? 'opacity-100'
                    : 'opacity-0 group-hover:opacity-70'}"
                ></div>

                <!-- Specular Top Edge Line -->
                <div
                  class="pointer-events-none absolute inset-x-8 top-0 h-px bg-gradient-to-r from-transparent via-primary-400/80 to-transparent transition-opacity duration-500 {isActive
                    ? 'opacity-100'
                    : 'opacity-0 group-hover:opacity-60'}"
                ></div>

                <!-- Top Meta & Title Header -->
                <div
                  class="relative z-10 flex flex-col lg:flex-row lg:items-center lg:justify-between gap-2.5 pb-3.5 border-b border-zinc-800/80"
                >
                  <div class="flex flex-wrap items-baseline gap-x-3 gap-y-0.5">
                    <h2
                      class="text-xl md:text-2xl font-bold text-white tracking-tight"
                    >
                      {company.name}
                    </h2>
                    <p
                      class="text-sm md:text-base font-semibold transition-colors duration-300 {isActive
                        ? 'text-primary-300'
                        : 'text-[#a0a0a0] group-hover:text-zinc-200'}"
                    >
                      {company.title}
                    </p>
                  </div>

                  <div class="flex flex-wrap items-center gap-2 lg:justify-end">
                    <span
                      class="inline-flex items-center gap-1.5 font-mono text-xs font-medium px-2.5 py-1 rounded-full border transition-all duration-300 {isActive
                        ? 'text-primary-200 bg-primary-500/20 border-primary-400/45 shadow-[0_0_14px_rgba(99,102,241,0.2)]'
                        : 'text-secondary-300 bg-secondary-500/10 border-secondary-500/25'}"
                    >
                      <span
                        class="w-1.5 h-1.5 rounded-full {isActive
                          ? 'bg-primary-300 animate-pulse'
                          : 'bg-secondary-400'}"
                      ></span>
                      {company.time}
                    </span>

                    {#if company.slogan}
                      <span
                        class="text-xs font-medium text-zinc-300/90 bg-zinc-800/70 border border-zinc-700/70 px-2.5 py-1 rounded-full"
                      >
                        {company.slogan}
                      </span>
                    {/if}

                    {#if company.href}
                      <a
                        href={company.href}
                        target="_blank"
                        rel="noopener noreferrer"
                        class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full bg-zinc-800/70 border border-zinc-700/70 hover:border-primary-400/60 hover:bg-primary-500/15 text-xs font-medium text-zinc-300 hover:text-white transition-all duration-200 ease-[cubic-bezier(0.4,0,0.2,1)] flex-shrink-0"
                      >
                        <span>Visit</span>
                        <Icon icon="mdi:arrow-top-right" class="w-3.5 h-3.5" />
                      </a>
                    {/if}
                  </div>
                </div>

                <!-- Narrative -->
                <div class="relative z-10 pt-3.5">
                  <CompanyDescription {company} />
                </div>

                <!-- Footer: Technologies + Compact Key Highlights Toggle -->
                {#if company.techList.length > 0 || (company.achievements && company.achievements.length > 0)}
                  <div
                    class="relative z-10 mt-3.5 pt-3 border-t border-zinc-800/80"
                  >
                    <div
                      class="flex flex-wrap items-center justify-between gap-2"
                    >
                      <div class="flex flex-wrap items-center gap-1.5">
                        {#each company.techList as tech}
                          <span
                            class="px-2.5 py-0.5 text-xs font-mono rounded-md bg-zinc-800/60 border border-zinc-700/60 text-zinc-300 group-hover:border-zinc-600 group-hover:text-white transition-colors duration-200"
                          >
                            {tech}
                          </span>
                        {/each}
                      </div>

                      {#if company.achievements && company.achievements.length > 0}
                        <button
                          type="button"
                          aria-expanded={!!expandedCards[company.name]}
                          onclick={() => toggleAchievements(company.name)}
                          class="ml-auto inline-flex items-center gap-1.5 px-2.5 py-1 rounded-lg bg-[#0a0a0a]/75 hover:bg-zinc-800/80 border border-zinc-800 hover:border-primary-400/50 text-xs font-mono font-medium text-zinc-300 hover:text-white transition-all duration-200 cursor-pointer group/toggle"
                        >
                          <span>Key Highlights</span>
                          <span
                            class="px-1.5 py-0.5 text-[10px] leading-none rounded bg-zinc-800/90 border border-zinc-700/70 text-zinc-400 group-hover/toggle:text-zinc-200"
                          >
                            {company.achievements.length}
                          </span>
                          <Icon
                            icon="mdi:chevron-down"
                            class="w-3.5 h-3.5 text-zinc-400 group-hover/toggle:text-primary-400 transition-transform duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] {expandedCards[
                              company.name
                            ]
                              ? 'rotate-180 text-primary-400'
                              : ''}"
                          />
                        </button>
                      {/if}
                    </div>

                    {#if company.achievements && company.achievements.length > 0 && expandedCards[company.name]}
                      <div
                        transition:slide={{ duration: 250 }}
                        onintroend={updateTimelineProgress}
                        onoutroend={updateTimelineProgress}
                      >
                        <ul
                          class="mt-3 rounded-xl bg-[#0a0a0a]/60 border border-zinc-800/80 px-4 py-3 space-y-1.5"
                        >
                          {#each company.achievements as achievement}
                            <li
                              class="text-sm text-zinc-300 leading-relaxed flex items-start gap-2.5"
                            >
                              <Icon
                                icon="mdi:chevron-right"
                                class="w-4 h-4 mt-1 flex-shrink-0 transition-colors duration-300 {isActive
                                  ? 'text-primary-400'
                                  : 'text-secondary-400/80'}"
                              />
                              <span>{achievement}</span>
                            </li>
                          {/each}
                        </ul>
                      </div>
                    {/if}
                  </div>
                {/if}
              </article>
            </div>
          {/each}
        </div>
      </div>

      <!-- Bottom CTA Card -->
      <div
        class="mt-20 bg-gradient-to-br from-zinc-900/95 via-[#141418] to-primary-950/30 border border-zinc-800 rounded-2xl p-8 sm:p-10 flex flex-col md:flex-row items-center justify-between gap-6 shadow-[inset_0_1px_0_0_rgba(255,255,255,0.06)]"
      >
        <div class="text-center md:text-left">
          <h3 class="text-2xl font-bold text-white mb-1.5">
            Want the full picture?
          </h3>
          <p class="text-[#a0a0a0] text-sm sm:text-base">
            Explore the products I shipped at these companies or download my
            resume.
          </p>
        </div>
        <div class="flex flex-wrap items-center justify-center gap-3">
          <a
            href="/projects"
            class="inline-flex items-center gap-2 px-6 py-3 rounded-full bg-primary-500 hover:bg-primary-600 text-white text-sm font-semibold transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] hover:shadow-[0_0_24px_rgba(99,102,241,0.35)] hover:-translate-y-0.5"
          >
            <Icon icon="mdi:view-grid-outline" class="w-4 h-4" />
            <span>Explore Projects</span>
          </a>
          <a
            href="/Marcello Annicchiarico.pdf"
            download
            class="inline-flex items-center gap-2 px-6 py-3 rounded-full bg-[#0a0a0a] hover:bg-zinc-900 border border-zinc-700 hover:border-secondary-400/60 text-white text-sm font-semibold transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] hover:-translate-y-0.5"
          >
            <Icon icon="mdi:download" class="w-4 h-4 text-secondary-400" />
            <span>Download CV</span>
          </a>
        </div>
      </div>
    </div>
  </section>
</div>
