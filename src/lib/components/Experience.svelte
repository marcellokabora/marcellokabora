<script lang="ts">
  import { companies } from "$lib/data/companies";
  import Icon from "@iconify/svelte";

  const recentCompanies = companies.slice(0, 6);

  const experience = recentCompanies.map((company) => ({
    timeRange: company.time.replace(/From /g, ""),
    role: company.title,
    company: company.name,
    desc: company.slogan,
    logo: company.logo,
    technologies: company.technologies
      ? company.technologies
          .split(",")
          .map((t) => t.trim())
          .filter(Boolean)
      : [],
    link: company.link
      ? company.link.startsWith("//")
        ? `https:${company.link}`
        : company.link
      : undefined,
    achievements: company.achievements ?? [],
    icon: company.icon || company.logo,
  }));

  let timelineRef: HTMLElement | null = null;
  const itemRefs: (HTMLElement | null)[] = [];
  let scrollProgress = $state(0);
  let activeIndex = $state(0);
  let spineTop = $state(160);
  let spineBottom = $state(160);

  function updateTimelineProgress() {
    if (!timelineRef || typeof window === "undefined") return;

    const rect = timelineRef.getBoundingClientRect();
    const firstEl = itemRefs[0];
    const lastEl = itemRefs[experience.length - 1];

    if (firstEl) {
      const firstRect = firstEl.getBoundingClientRect();
      spineTop = firstRect.top + firstRect.height / 2 - rect.top;
    }
    if (lastEl) {
      const lastRect = lastEl.getBoundingClientRect();
      spineBottom = rect.bottom - (lastRect.top + lastRect.height / 2);
    }

    const focalPoint = window.innerHeight * 0.52;
    const trackHeight = Math.max(rect.height - spineTop - spineBottom, 1);
    const rawProgress = (focalPoint - (rect.top + spineTop)) / trackHeight;
    scrollProgress = Math.min(1, Math.max(0, rawProgress));

    let closestIdx = 0;
    let minDistance = Infinity;

    for (let i = 0; i < experience.length; i++) {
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

<section class="relative py-28 px-4 w-full overflow-hidden">
  <!-- Ambient Background Glows -->
  <div
    class="pointer-events-none absolute top-1/4 left-1/3 -translate-x-1/2 -translate-y-1/2 w-[500px] h-[500px] bg-primary-600/10 rounded-full blur-[140px]"
  ></div>
  <div
    class="pointer-events-none absolute bottom-1/4 right-1/3 translate-x-1/2 w-[500px] h-[500px] bg-secondary-600/10 rounded-full blur-[140px]"
  ></div>

  <div class="relative z-10 max-w-5xl mx-auto">
    <!-- Section Header -->
    <div class="text-center max-w-2xl mx-auto mb-20">
      <h2
        class="text-sm font-bold text-secondary-400 uppercase tracking-widest mb-2"
      >
        Career Journey
      </h2>
      <h3 class="text-4xl md:text-5xl font-bold text-white mb-4 tracking-tight">
        Professional Experience
      </h3>
      <p class="text-[#a0a0a0] text-base md:text-lg leading-relaxed">
        Over a decade building scalable frontend architectures, design systems,
        and product experiences across European tech startups.
      </p>
    </div>

    <!-- Timeline Container -->
    <div bind:this={timelineRef} class="relative">
      <!-- Base Vertical Track -->
      <div
        class="absolute left-6 md:left-1/2 top-0 bottom-0 w-0.5 bg-gradient-to-b from-transparent via-zinc-700/80 to-transparent md:-translate-x-1/2"
      ></div>

      <!-- Scroll-Driven Glow Progress Track -->
      <div
        style:top="{spineTop}px"
        style:bottom="{spineBottom}px"
        class="absolute left-6 md:left-1/2 w-0.5 md:-translate-x-1/2 pointer-events-none"
      >
        <div
          style:height="{scrollProgress * 100}%"
          class="relative w-full bg-gradient-to-b from-primary-500 via-secondary-400 to-primary-400 rounded-full shadow-[0_0_18px_rgba(99,102,241,0.85)] transition-[height] duration-150 ease-out"
        >
          {#if scrollProgress > 0.02 && scrollProgress < 0.99}
            <span
              class="absolute -bottom-1 left-1/2 -translate-x-1/2 w-2.5 h-2.5 rounded-full bg-secondary-300 shadow-[0_0_12px_rgba(96,165,250,1)]"
            ></span>
          {/if}
        </div>
      </div>

      {#each experience as job, i (job.company)}
        {@const isActive = activeIndex === i}
        {@const isReached = i <= activeIndex}
        {@const isLeft = i % 2 === 0}

        <div
          bind:this={itemRefs[i]}
          class="relative flex flex-col md:flex-row items-start mb-10 md:-mb-20 last:mb-0 md:last:mb-0 group"
        >
          <!-- Desktop Horizontal Connector Beam + Terminal Dot -->
          <div
            class="hidden md:flex items-center absolute top-1/2 -translate-y-1/2 w-10 pointer-events-none {isLeft
              ? 'right-1/2 mr-7 flex-row-reverse'
              : 'left-1/2 ml-7 flex-row'}"
          >
            <div
              class="h-px flex-1 transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] {isLeft
                ? 'bg-gradient-to-l'
                : 'bg-gradient-to-r'} {isActive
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

          <!-- Timeline Company Node -->
          <div
            class="absolute left-6 md:left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2 z-20 flex items-center justify-center"
          >
            <span
              class="absolute -inset-2 rounded-2xl bg-gradient-to-br from-primary-500/30 to-secondary-500/30 blur-md transition-opacity duration-500 {isActive
                ? 'opacity-100'
                : 'opacity-0 group-hover:opacity-60'}"
            ></span>
            <div
              class="relative w-12 h-12 md:w-14 md:h-14 rounded-2xl bg-[#0a0a0a] p-1.5 flex items-center justify-center overflow-hidden border transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] {isActive
                ? 'border-primary-400 ring-4 ring-primary-500/20 shadow-[0_0_26px_rgba(129,140,248,0.5)] scale-110'
                : isReached
                  ? 'border-secondary-500/50 shadow-xl group-hover:border-primary-400/70 group-hover:scale-105'
                  : 'border-zinc-700/90 shadow-xl group-hover:border-secondary-400/60 group-hover:scale-105'}"
            >
              {#if job.icon}
                <img
                  src={job.icon}
                  alt="{job.company} logo"
                  class="w-full h-full object-cover rounded-[10px]"
                />
              {:else}
                <Icon icon="mdi:domain" class="w-7 h-7 text-zinc-500" />
              {/if}
            </div>
          </div>

          <!-- Card Wrapper -->
          <div
            class="w-full pl-16 md:pl-0 md:w-[calc(50%-4.25rem)] {isLeft
              ? 'md:mr-auto'
              : 'md:ml-auto'}"
          >
            <article
              class="relative bg-gradient-to-b from-zinc-900/95 to-[#121215]/95 backdrop-blur-xl rounded-2xl p-5 sm:p-6 md:p-7 border transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] overflow-hidden shadow-[inset_0_1px_0_0_rgba(255,255,255,0.06)] group-hover:-translate-y-1 {isActive
                ? 'border-primary-400/55 shadow-[inset_0_1px_0_0_rgba(255,255,255,0.1),0_16px_40px_-12px_rgba(99,102,241,0.3)]'
                : 'border-zinc-800 hover:border-zinc-700 shadow-[inset_0_1px_0_0_rgba(255,255,255,0.05),0_8px_28px_-6px_rgba(0,0,0,0.5)]'}"
            >
              <!-- Subtle Ambient Corner Wash when Active or Hovered -->
              <div
                class="pointer-events-none absolute inset-0 bg-gradient-to-br from-primary-500/[0.07] via-transparent to-secondary-500/[0.05] transition-opacity duration-500 {isActive
                  ? 'opacity-100'
                  : 'opacity-0 group-hover:opacity-70'}"
              ></div>

              <!-- Top Specular Accent Line -->
              <div
                class="pointer-events-none absolute inset-x-6 top-0 h-px bg-gradient-to-r from-transparent via-primary-400/80 to-transparent transition-opacity duration-500 {isActive
                  ? 'opacity-100'
                  : 'opacity-0 group-hover:opacity-60'}"
              ></div>

              <!-- Meta Row: Time Range + Slogan + External Link -->
              <div
                class="relative z-10 flex items-start justify-between gap-3 mb-4"
              >
                <div class="flex flex-wrap items-center gap-2 min-w-0">
                  <span
                    class="inline-flex items-center gap-1.5 font-mono text-xs font-medium px-3 py-1 rounded-full border transition-all duration-300 {isActive
                      ? 'text-primary-200 bg-primary-500/20 border-primary-400/45 shadow-[0_0_14px_rgba(99,102,241,0.2)]'
                      : 'text-secondary-300 bg-secondary-500/10 border-secondary-500/25'}"
                  >
                    <span
                      class="w-1.5 h-1.5 rounded-full {isActive
                        ? 'bg-primary-300 animate-pulse'
                        : 'bg-secondary-400'}"
                    ></span>
                    {job.timeRange}
                  </span>

                  {#if job.desc}
                    <span
                      class="text-xs font-medium text-zinc-300/90 bg-zinc-800/70 border border-zinc-700/70 px-2.5 py-1 rounded-full"
                    >
                      {job.desc}
                    </span>
                  {/if}
                </div>

                {#if job.link}
                  <a
                    href={job.link}
                    target="_blank"
                    rel="noopener noreferrer"
                    aria-label="Visit {job.company}"
                    class="w-8 h-8 flex-shrink-0 rounded-lg bg-zinc-800/70 border border-zinc-700/70 hover:border-primary-400/60 hover:bg-primary-500/15 text-zinc-400 hover:text-primary-300 flex items-center justify-center transition-all duration-200 ease-[cubic-bezier(0.4,0,0.2,1)]"
                  >
                    <Icon icon="mdi:arrow-top-right" class="w-4 h-4" />
                  </a>
                {/if}
              </div>

              <!-- Company & Role -->
              <div class="relative z-10 mb-4">
                <h4
                  class="text-xl md:text-2xl font-bold text-white tracking-tight"
                >
                  {job.company}
                </h4>
                <p
                  class="text-sm md:text-base font-semibold mt-0.5 transition-colors duration-300 {isActive
                    ? 'text-primary-300'
                    : 'text-[#a0a0a0] group-hover:text-zinc-200'}"
                >
                  {job.role}
                </p>
              </div>

              <!-- Key Achievements -->
              {#if job.achievements.length > 0}
                <ul class="relative z-10 space-y-2.5">
                  {#each job.achievements as achievement}
                    <li
                      class="text-sm leading-relaxed flex items-start gap-2.5 transition-colors duration-300 {isActive
                        ? 'text-zinc-200'
                        : 'text-zinc-400 group-hover:text-zinc-300'}"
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
              {/if}

              <!-- Technologies Pills -->
              {#if job.technologies.length > 0}
                <div
                  class="relative z-10 flex flex-wrap gap-1.5 mt-5 pt-4 border-t border-zinc-800/90"
                >
                  {#each job.technologies as tech}
                    <span
                      class="px-2.5 py-1 text-[11px] font-mono rounded-md bg-zinc-800/60 border border-zinc-700/60 text-zinc-300 group-hover:border-zinc-600 group-hover:text-white transition-colors duration-200"
                    >
                      {tech}
                    </span>
                  {/each}
                </div>
              {/if}
            </article>
          </div>
        </div>
      {/each}
    </div>

    <!-- View All Button -->
    <div class="flex justify-center mt-20">
      <a
        href="/career"
        class="group inline-flex items-center gap-3 px-8 py-4 bg-[#1a1a1a] hover:bg-zinc-900 border border-zinc-800 hover:border-primary-400/60 rounded-full text-white transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] hover:shadow-[0_0_24px_rgba(99,102,241,0.25)] hover:-translate-y-0.5"
      >
        <Icon
          icon="mdi:briefcase-outline"
          class="w-5 h-5 text-secondary-400 group-hover:text-primary-400 transition-colors duration-300"
        />
        <span class="font-medium">Explore All {companies.length} Companies</span
        >
        <Icon
          icon="mdi:arrow-right"
          class="w-5 h-5 text-zinc-400 group-hover:text-white group-hover:translate-x-1 transition-all duration-300"
        />
      </a>
    </div>
  </div>
</section>
