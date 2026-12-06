<script lang="ts">
  import type { Project } from "$lib/types/project.types.js";
  import { formatDate, getImg, imgPlaceholder } from "$lib/utils/functions";
  import Icon from "@iconify/svelte";
  import { flip } from "svelte/animate";
  import { cubicOut } from "svelte/easing";
  import { fade, fly, scale } from "svelte/transition";

  interface Props {
    projects: Project[];
    hideSearch?: boolean;
    filter?: string;
  }

  let { projects, hideSearch, filter = $bindable("") }: Props = $props();

  let search = $state("");
  let sortBy = $state<"newest" | "az">("newest");
  let searchInputEl: HTMLInputElement | undefined = $state();
  let revealedMap = $state<Record<string, boolean>>({});

  const filterOptions = [
    { type: "", icon: "mdi:apps", label: "All" },
    { type: "webapp", icon: "mdi:web", label: "Webapp" },
    { type: "website", icon: "mdi:globe", label: "Website" },
    { type: "mobile", icon: "mdi:cellphone", label: "Mobile" },
    { type: "design", icon: "mdi:palette-outline", label: "Design" },
  ];

  let filtered: Project[] = $derived.by(() => {
    const q = search.trim().toLowerCase();
    const list = projects.filter((item) => {
      const matchesFilter = filter
        ? item.type?.toLowerCase() === filter.toLowerCase()
        : true;
      if (!matchesFilter) return false;
      if (!q) return true;
      return (
        item.name?.toLowerCase().includes(q) ||
        item.title?.toLowerCase().includes(q) ||
        item.slogan?.toLowerCase().includes(q) ||
        item.lang?.toLowerCase().includes(q)
      );
    });

    if (sortBy === "az") {
      return [...list].sort((a, b) => a.title.localeCompare(b.title));
    }
    return [...list].sort(
      (a, b) => new Date(b.date).valueOf() - new Date(a.date).valueOf(),
    );
  });

  let dropdownOpen = $state(false);
  let dropdownEl: HTMLDivElement | undefined = $state();

  const selectedOption = $derived(
    filterOptions.find((option) => option.type === filter) ?? filterOptions[0],
  );

  function toggleFilter(type: string) {
    filter = type === "" ? "" : filter === type ? "" : type;
  }

  function selectFilter(type: string) {
    filter = type;
    dropdownOpen = false;
  }

  function clearFilters() {
    filter = "";
    search = "";
  }

  function handleWindowClick(event: MouseEvent) {
    if (dropdownOpen && !dropdownEl?.contains(event.target as Node)) {
      dropdownOpen = false;
    }
  }

  function handleWindowKeydown(event: KeyboardEvent) {
    if (event.key === "Escape") {
      dropdownOpen = false;
      if (document.activeElement === searchInputEl && search) {
        search = "";
      }
      return;
    }
    const target = event.target as HTMLElement | null;
    const isEditable =
      target?.tagName === "INPUT" ||
      target?.tagName === "TEXTAREA" ||
      target?.isContentEditable;
    if (event.key === "/" && !isEditable && !hideSearch) {
      event.preventDefault();
      searchInputEl?.focus();
    }
  }

  function getProjectCount(type: string): number {
    if (!type) return projects.length;
    return projects.filter(
      (project) => project.type?.toLowerCase() === type.toLowerCase(),
    ).length;
  }

  function getProjectImageUrl(project: Project): string {
    if (!project.cover) return imgPlaceholder;
    return getImg(project.cover);
  }

  function parseTechTags(lang?: string): string[] {
    if (!lang) return [];
    return lang
      .split(",")
      .map((t) => t.trim())
      .filter(Boolean);
  }

  function revealOnScroll(node: HTMLElement, key: string) {
    if (typeof IntersectionObserver === "undefined") {
      revealedMap[key] = true;
      return;
    }
    const observer = new IntersectionObserver(
      (entries) => {
        for (const entry of entries) {
          if (entry.isIntersecting) {
            revealedMap[key] = true;
            observer.unobserve(node);
          }
        }
      },
      { threshold: 0.08, rootMargin: "40px 0px -20px 0px" },
    );
    observer.observe(node);
    return {
      destroy() {
        observer.disconnect();
      },
    };
  }
</script>

<svelte:window onclick={handleWindowClick} onkeydown={handleWindowKeydown} />

<div class="relative flex flex-col gap-8 sm:gap-10">
  {#if !hideSearch}
    <!-- Sticky Glassmorphic Filter & Search Dock -->
    <div
      class="sticky top-[72px] lg:top-[69px] z-30 -mx-2 px-2 pt-2.5 pb-2 bg-gradient-to-b from-[#0a0a0a] via-[#0a0a0a]/85 to-transparent"
    >
      <div
        class="relative rounded-2xl bg-[#111116]/88 backdrop-blur-xl border border-zinc-800/90 p-2.5 sm:p-3 shadow-[0_16px_40px_rgba(0,0,0,0.6),inset_0_1px_0_0_rgba(255,255,255,0.06)] transition-all duration-300"
      >
        <!-- Specular Top Shimmer -->
        <div
          class="pointer-events-none absolute inset-x-10 top-0 h-px bg-gradient-to-r from-transparent via-primary-400/50 to-transparent"
        ></div>

        <div
          class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-2.5"
        >
          <!-- Mobile Category Dropdown -->
          <div class="flex items-center gap-2 sm:hidden" bind:this={dropdownEl}>
            <div class="relative flex-1">
              <button
                type="button"
                onclick={() => (dropdownOpen = !dropdownOpen)}
                aria-haspopup="listbox"
                aria-expanded={dropdownOpen}
                class="cursor-pointer w-full h-10 px-3.5 flex items-center gap-2.5 rounded-xl border bg-[#17171f] text-white text-sm font-medium transition-all duration-200 {dropdownOpen ||
                filter
                  ? 'border-primary-400/60 shadow-[0_0_14px_rgba(99,102,241,0.18)]'
                  : 'border-zinc-800'}"
              >
                <Icon
                  icon={selectedOption.icon}
                  class="w-4 h-4 text-primary-400 flex-shrink-0"
                />
                <span class="flex-1 text-left truncate">
                  {selectedOption.type ? selectedOption.label : "All Projects"}
                </span>
                <span
                  class="text-[11px] font-mono px-1.5 py-0.5 rounded-md bg-zinc-800 text-zinc-300"
                >
                  {getProjectCount(selectedOption.type)}
                </span>
                <Icon
                  icon="mdi:chevron-down"
                  class="w-4 h-4 text-zinc-400 transition-transform duration-300 {dropdownOpen
                    ? 'rotate-180 text-primary-400'
                    : ''}"
                />
              </button>

              {#if dropdownOpen}
                <ul
                  role="listbox"
                  transition:fly={{ y: -8, duration: 180 }}
                  class="absolute left-0 right-0 z-40 mt-2 p-1.5 grid gap-1 rounded-2xl border border-zinc-800 bg-[#14141b]/98 backdrop-blur-xl shadow-[0_18px_36px_rgba(0,0,0,0.7)]"
                >
                  {#each filterOptions as option}
                    <li role="option" aria-selected={filter === option.type}>
                      <button
                        type="button"
                        onclick={() => selectFilter(option.type)}
                        class="cursor-pointer w-full h-10 px-3 flex items-center gap-2.5 rounded-xl text-sm transition-colors duration-150 {filter ===
                        option.type
                          ? 'bg-primary-500/20 text-white font-semibold'
                          : 'text-zinc-300 hover:bg-zinc-800/80'}"
                      >
                        <Icon
                          icon={option.icon}
                          class="w-4 h-4 {filter === option.type
                            ? 'text-primary-300'
                            : 'text-zinc-400'}"
                        />
                        <span class="flex-1 text-left">
                          {option.type ? option.label : "All Projects"}
                        </span>
                        <span
                          class="text-[11px] font-mono px-1.5 py-0.5 rounded-md bg-zinc-800 text-zinc-400"
                        >
                          {getProjectCount(option.type)}
                        </span>
                      </button>
                    </li>
                  {/each}
                </ul>
              {/if}
            </div>

            <button
              type="button"
              onclick={() => (sortBy = sortBy === "newest" ? "az" : "newest")}
              aria-label="Toggle sort order"
              class="cursor-pointer h-10 px-3 rounded-xl bg-[#17171f] border border-zinc-800 hover:border-zinc-700 text-xs font-mono text-zinc-300 inline-flex items-center gap-1.5 flex-shrink-0"
            >
              <Icon
                icon={sortBy === "newest"
                  ? "mdi:sort-clock-descending-outline"
                  : "mdi:sort-alphabetical-ascending"}
                class="w-4 h-4 text-secondary-400"
              />
              <span>{sortBy === "newest" ? "New" : "A–Z"}</span>
            </button>
          </div>

          <!-- Tablet & Desktop Filter Pills -->
          <div
            class="hidden sm:flex flex-wrap items-center gap-1.5"
            role="tablist"
            aria-label="Filter projects by category"
          >
            {#each filterOptions as option}
              {@const isActive = filter === option.type}
              <button
                type="button"
                role="tab"
                aria-selected={isActive}
                onclick={() => toggleFilter(option.type)}
                class="cursor-pointer h-9 px-3.5 rounded-xl text-xs sm:text-sm font-medium border inline-flex items-center gap-2 transition-all duration-250 ease-[cubic-bezier(0.4,0,0.2,1)] {isActive
                  ? 'bg-gradient-to-r from-primary-500/25 to-secondary-500/20 border-primary-400/55 text-white shadow-[0_0_20px_rgba(99,102,241,0.25)]'
                  : 'bg-[#17171d]/80 border-zinc-800/90 text-zinc-400 hover:text-white hover:border-zinc-700 hover:bg-zinc-800/60'}"
              >
                <Icon
                  icon={option.icon}
                  class="w-4 h-4 {isActive
                    ? 'text-primary-300'
                    : 'text-zinc-500'}"
                />
                <span>{option.label}</span>
                <span
                  class="text-[10px] font-mono px-1.5 py-0.5 rounded-md leading-none {isActive
                    ? 'bg-primary-500/30 text-primary-200'
                    : 'bg-zinc-800/90 text-zinc-500'}"
                >
                  {getProjectCount(option.type)}
                </span>
              </button>
            {/each}
          </div>

          <!-- Right Controls: Search + Sort -->
          <div class="flex items-center gap-2">
            <div class="relative flex-1 lg:w-64">
              <Icon
                icon="material-symbols:search"
                class="w-4 h-4 text-zinc-500 absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"
              />
              <input
                bind:this={searchInputEl}
                type="text"
                bind:value={search}
                placeholder="Search title, stack..."
                aria-label="Search projects"
                class="w-full h-9 pl-9 pr-14 bg-[#0d0d12] border border-zinc-800 rounded-xl text-xs sm:text-sm text-white placeholder:text-zinc-500 focus:outline-none focus:border-primary-400 focus:ring-2 focus:ring-primary-500/15 transition-all duration-200"
              />
              {#if search}
                <button
                  type="button"
                  onclick={() => (search = "")}
                  aria-label="Clear search"
                  class="cursor-pointer absolute right-2.5 top-1/2 -translate-y-1/2 text-zinc-400 hover:text-white transition-colors"
                >
                  <Icon icon="material-symbols:close" class="w-4 h-4" />
                </button>
              {:else}
                <kbd
                  class="hidden sm:inline-flex items-center justify-center absolute right-2.5 top-1/2 -translate-y-1/2 px-1.5 py-0.5 text-[10px] font-mono text-zinc-500 bg-zinc-900 border border-zinc-800 rounded pointer-events-none"
                >
                  /
                </kbd>
              {/if}
            </div>

            <button
              type="button"
              onclick={() => (sortBy = sortBy === "newest" ? "az" : "newest")}
              title="Change sort order"
              class="hidden sm:inline-flex cursor-pointer h-9 px-3 rounded-xl bg-[#17171d]/80 border border-zinc-800 hover:border-zinc-700 text-xs font-mono text-zinc-300 hover:text-white items-center gap-1.5 transition-colors flex-shrink-0"
            >
              <Icon
                icon={sortBy === "newest"
                  ? "mdi:sort-clock-descending-outline"
                  : "mdi:sort-alphabetical-ascending"}
                class="w-4 h-4 text-secondary-400"
              />
              <span>{sortBy === "newest" ? "Newest" : "A–Z"}</span>
            </button>
          </div>
        </div>
      </div>
    </div>

    <!-- Active Results Summary Row -->
    <div class="flex items-center justify-between px-1 -mt-3 text-xs text-zinc-500">
      <span class="font-mono">
        Showing <strong class="text-zinc-200 font-semibold">{filtered.length}</strong>
        of {projects.length} projects
        {#if filter}
          in <span class="text-secondary-400 capitalize">{filter}</span>
        {/if}
      </span>
      {#if search.trim()}
        <span class="truncate max-w-[50%]">
          Query: <span class="text-primary-300 font-mono">"{search.trim()}"</span>
        </span>
      {/if}
    </div>
  {/if}

  <!-- Animated Project Cards Grid -->
  {#if filtered.length > 0}
    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
      {#each filtered as item, index (item.name)}
        {@const tags = parseTechTags(item.lang)}
        {@const isRevealed = revealedMap[item.name] ?? false}

        <div
          animate:flip={{ duration: 360, easing: cubicOut }}
          in:scale={{ duration: 260, start: 0.95, easing: cubicOut }}
          use:revealOnScroll={item.name}
          style:transition-delay="{isRevealed ? 0 : (index % 6) * 55}ms"
          class="transition-all duration-500 ease-[cubic-bezier(0.22,1,0.36,1)] {isRevealed
            ? 'opacity-100 translate-y-0'
            : 'opacity-0 translate-y-8'}"
        >
          <a
            href="/project/{item.name}"
            data-sveltekit-preload-data="hover"
            class="group relative flex flex-col h-full rounded-2xl bg-gradient-to-b from-zinc-900/95 to-[#121216]/95 border border-zinc-800/90 hover:border-primary-400/55 overflow-hidden no-underline transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] hover:-translate-y-1.5 shadow-[inset_0_1px_0_0_rgba(255,255,255,0.05),0_10px_28px_-8px_rgba(0,0,0,0.55)] hover:shadow-[inset_0_1px_0_0_rgba(255,255,255,0.1),0_20px_44px_-12px_rgba(99,102,241,0.3)]"
          >
            <!-- Specular Top Highlight -->
            <div
              class="pointer-events-none absolute inset-x-8 top-0 z-20 h-px bg-gradient-to-r from-transparent via-primary-400/80 to-transparent opacity-0 group-hover:opacity-100 transition-opacity duration-500"
            ></div>

            <!-- Cover Media Frame -->
            <div class="relative h-52 sm:h-56 overflow-hidden bg-zinc-950">
              <img
                src={getProjectImageUrl(item)}
                alt={item.title || item.name}
                loading={index < 6 ? "eager" : "lazy"}
                class="w-full h-full object-cover transition-transform duration-700 ease-[cubic-bezier(0.22,1,0.36,1)] group-hover:scale-108"
                onerror={(e) => {
                  const target = e.target as HTMLImageElement;
                  if (target.src !== imgPlaceholder) {
                    target.src = imgPlaceholder;
                  }
                }}
              />

              <!-- Subtle Gradient Vignette -->
              <div
                class="absolute inset-0 bg-gradient-to-t from-[#121216] via-black/25 to-black/15 opacity-90 group-hover:opacity-95 transition-opacity duration-300"
              ></div>

              <!-- Top Floating Badges -->
              <div
                class="absolute top-3 left-3 right-3 z-10 flex items-center justify-between gap-2"
              >
                {#if item.type}
                  <span
                    class="px-2.5 py-1 rounded-full text-[11px] font-mono font-semibold uppercase tracking-wider bg-black/70 backdrop-blur-md border border-white/15 text-secondary-300"
                  >
                    {item.type}
                  </span>
                {:else}
                  <span></span>
                {/if}

                {#if item.date}
                  <span
                    class="px-2.5 py-1 rounded-full text-[11px] font-mono bg-black/65 backdrop-blur-md border border-white/10 text-zinc-300"
                  >
                    {formatDate(item.date)}
                  </span>
                {/if}
              </div>

              <!-- Hover Action Pill -->
              <div
                class="absolute bottom-3 right-3 z-10 inline-flex items-center gap-1.5 px-3 py-1.5 rounded-full bg-primary-500/90 backdrop-blur-md text-white text-xs font-semibold shadow-[0_0_20px_rgba(99,102,241,0.5)] opacity-0 translate-y-2 group-hover:opacity-100 group-hover:translate-y-0 transition-all duration-300 ease-[cubic-bezier(0.22,1,0.36,1)]"
              >
                <span>View Project</span>
                <Icon icon="material-symbols:arrow-outward" class="w-3.5 h-3.5" />
              </div>
            </div>

            <!-- Card Body -->
            <div class="flex flex-col flex-1 justify-between p-5 pt-4 gap-4">
              <div>
                <div class="flex items-start justify-between gap-2">
                  <h3
                    class="text-lg font-bold text-white tracking-tight capitalize group-hover:text-primary-300 transition-colors duration-200"
                  >
                    {item.title}
                  </h3>

                  <div class="flex items-center gap-1.5 pt-0.5 text-zinc-500 flex-shrink-0">
                    {#if item.youtube}
                      <Icon
                        icon="mdi:youtube"
                        class="w-4 h-4 text-zinc-500 group-hover:text-secondary-400 transition-colors"
                      />
                    {/if}
                    {#if item.code}
                      <Icon
                        icon="mdi:github"
                        class="w-4 h-4 text-zinc-500 group-hover:text-zinc-300 transition-colors"
                      />
                    {/if}
                    {#if item.link}
                      <Icon
                        icon="mdi:open-in-new"
                        class="w-3.5 h-3.5 text-zinc-500 group-hover:text-primary-400 transition-colors"
                      />
                    {/if}
                  </div>
                </div>

                {#if item.slogan}
                  <p
                    class="text-sm text-[#a0a0a0] leading-relaxed mt-1.5 line-clamp-2"
                  >
                    {item.slogan}
                  </p>
                {/if}
              </div>

              {#if tags.length > 0}
                <div
                  class="flex flex-wrap items-center gap-1.5 pt-3 border-t border-zinc-800/80"
                >
                  {#each tags.slice(0, 4) as tag}
                    <span
                      class="px-2 py-0.5 text-[11px] font-mono rounded-md bg-zinc-800/60 border border-zinc-700/60 text-zinc-300 group-hover:border-zinc-600 group-hover:text-white transition-colors duration-200 capitalize"
                    >
                      {tag}
                    </span>
                  {/each}
                  {#if tags.length > 4}
                    <span
                      class="px-1.5 py-0.5 text-[10px] font-mono rounded-md bg-zinc-900 border border-zinc-800 text-zinc-500"
                    >
                      +{tags.length - 4}
                    </span>
                  {/if}
                </div>
              {/if}
            </div>
          </a>
        </div>
      {/each}
    </div>
  {:else}
    <div
      in:fade={{ duration: 200 }}
      class="rounded-2xl bg-[#141418]/90 border border-zinc-800 p-12 text-center flex flex-col items-center justify-center"
    >
      <div
        class="w-12 h-12 rounded-2xl bg-primary-500/15 border border-primary-500/30 flex items-center justify-center text-primary-400 mb-4"
      >
        <Icon icon="material-symbols:search-off" class="w-6 h-6" />
      </div>
      <h3 class="text-lg font-bold text-white mb-1">No matching projects</h3>
      <p class="text-sm text-zinc-400 mb-5 max-w-sm">
        No projects matched your current filter or search criteria.
      </p>
      <button
        type="button"
        onclick={clearFilters}
        class="cursor-pointer px-5 py-2.5 rounded-xl bg-primary-500 hover:bg-primary-600 text-white text-sm font-semibold transition-all duration-200 hover:shadow-[0_0_20px_rgba(99,102,241,0.35)]"
      >
        Reset Filters
      </button>
    </div>
  {/if}
</div>
