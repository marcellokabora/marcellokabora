<script lang="ts">
  import Icon from "@iconify/svelte";
  import Create from "./Create.svelte";
  import type { Project } from "$lib/types/project.types";
  import Dialog from "./Dialog.svelte";
  import { auth } from "$lib/config/firebase";
  import { signOut, type User } from "firebase/auth";
  import { onMount } from "svelte";
  import { scale, fly, fade } from "svelte/transition";
  import { elasticOut, cubicOut } from "svelte/easing";
  import { page } from "$app/stores";
  import { afterNavigate } from "$app/navigation";

  let { projects }: { projects: Project[] } = $props();

  let showCreate = $state(false);
  let showDropdown = $state(false);
  let showMobileMenu = $state(false);
  let user: User | null = $state(null);
  let dropdownRef: HTMLDivElement | undefined = $state();
  let mounted = $state(false);
  let scrollY = $state(0);

  let scrolled = $derived(scrollY > 20);

  const menuItems = [
    {
      href: "/",
      label: "Home",
      description: "Overview & highlights",
      icon: "mdi:home-variant-outline",
    },
    {
      href: "/about",
      label: "About",
      description: "Capabilities, stack & references",
      icon: "mdi:account-outline",
    },
    {
      href: "/projects",
      label: "Projects",
      description: "Selected case studies & apps",
      icon: "mdi:layers-triple-outline",
    },
    {
      href: "/career",
      label: "Career",
      description: "Experience & timeline",
      icon: "material-symbols:work-history-outline",
    },
    {
      href: "/contact",
      label: "Contact",
      description: "Start a conversation",
      icon: "material-symbols:mail-outline",
    },
  ];

  const desktopNavItems = menuItems.filter((item) => item.href !== "/contact");

  const socialLinks = [
    {
      label: "GitHub",
      href: "https://github.com/marcellokabora",
      icon: "mdi:github",
    },
    {
      label: "LinkedIn",
      href: "https://linkedin.com/in/marcellokabora",
      icon: "mdi:linkedin",
    },
    {
      label: "Download CV",
      href: "/Marcello Annicchiarico.pdf",
      icon: "material-symbols:download",
      download: true,
    },
  ];

  function isActive(href: string): boolean {
    const pathname = $page.url.pathname;
    if (href === "/") return pathname === "/";
    if (href === "/projects") {
      return pathname === "/projects" || pathname.startsWith("/project/");
    }
    return pathname === href || pathname.startsWith(`${href}/`);
  }

  let currentPageLabel = $derived.by(() => {
    const active = menuItems.find((item) => isActive(item.href));
    if (!active || active.href === "/") return "";
    return active.label;
  });

  afterNavigate(() => {
    showMobileMenu = false;
    showDropdown = false;
  });

  $effect(() => {
    if (typeof document === "undefined") return;
    document.body.style.overflow = showMobileMenu ? "hidden" : "";
    return () => {
      document.body.style.overflow = "";
    };
  });

  onMount(() => {
    mounted = true;

    // Listen to auth state changes
    const unsubscribe = auth.onAuthStateChanged((firebaseUser) => {
      user = firebaseUser;
    });

    // Handle click outside to close dropdown
    function handleClickOutside(event: MouseEvent) {
      if (
        dropdownRef &&
        !dropdownRef.contains(event.target as Node) &&
        showDropdown
      ) {
        showDropdown = false;
      }
    }

    function handleKeydown(event: KeyboardEvent) {
      if (event.key === "Escape") {
        if (showMobileMenu) showMobileMenu = false;
        if (showDropdown) showDropdown = false;
      }
    }

    document.addEventListener("click", handleClickOutside);
    window.addEventListener("keydown", handleKeydown);

    return () => {
      unsubscribe();
      document.removeEventListener("click", handleClickOutside);
      window.removeEventListener("keydown", handleKeydown);
    };
  });

  async function handleLogout() {
    try {
      await signOut(auth);
      showDropdown = false;
    } catch (error) {
      console.error("Error signing out:", error);
    }
  }

  function toggleDropdown() {
    showDropdown = !showDropdown;
  }

  function closeDropdown() {
    showDropdown = false;
  }

  function toggleMobileMenu() {
    showMobileMenu = !showMobileMenu;
  }

  function closeMobileMenu() {
    showMobileMenu = false;
  }
</script>

<svelte:window bind:scrollY />

<!-- Mobile Top Navbar -->
<header
  class="fixed top-0 left-0 right-0 z-50 lg:hidden transition-all duration-300 {scrolled
    ? 'bg-[#0a0a0a]/90 backdrop-blur-xl border-b border-zinc-800/80 shadow-[0_10px_30px_rgba(0,0,0,0.45)]'
    : 'bg-gradient-to-b from-[#0a0a0a]/90 via-[#0a0a0a]/55 to-transparent border-b border-transparent'}"
>
  <div
    class="flex items-center justify-between px-4 sm:px-6 transition-all duration-300 ease-out {scrolled
      ? 'h-16'
      : 'h-20'}"
  >
    <!-- Left: Logo + Current Route Context -->
    <a
      href="/"
      onclick={closeMobileMenu}
      class="flex items-center gap-2.5 min-w-0 group"
      aria-label="Marcello Annicchiarico Home"
    >
      <img
        src="/icon/mk.svg"
        alt="MK"
        class="w-auto flex-shrink-0 transition-all duration-300 ease-out group-active:scale-95 {scrolled
          ? 'h-8'
          : 'h-12'}"
      />
      {#if currentPageLabel}
        <span class="h-4 w-px bg-zinc-700/80"></span>
        <span
          class="text-xs font-mono uppercase tracking-widest text-zinc-300 truncate"
        >
          {currentPageLabel}
        </span>
      {/if}
    </a>

    <!-- Right: Quick Contact + Menu Trigger -->
    <div class="flex items-center gap-2">
      {#if !isActive("/contact")}
        <a
          href="/contact"
          class="inline-flex items-center gap-1.5 h-9 px-3 rounded-xl text-xs font-medium text-primary-200 bg-primary-500/15 hover:bg-primary-500/25 border border-primary-400/30 transition-all duration-200 active:scale-95"
        >
          <Icon icon="material-symbols:mail-outline" class="w-3.5 h-3.5" />
          <span>Contact</span>
        </a>
      {/if}

      <button
        type="button"
        onclick={toggleMobileMenu}
        aria-label={showMobileMenu ? "Close navigation menu" : "Open navigation menu"}
        aria-expanded={showMobileMenu}
        aria-controls="mobile-sidenav"
        class="flex items-center justify-center w-10 h-10 rounded-xl transition-all duration-200 cursor-pointer bg-white/[0.06] hover:bg-white/[0.12] active:scale-95 border border-white/10 text-white backdrop-blur-md"
      >
        <Icon
          icon={showMobileMenu ? "material-symbols:close" : "material-symbols:menu"}
          class="text-xl"
        />
      </button>
    </div>
  </div>
</header>

<!-- Enhanced Mobile Sidenav Drawer -->
{#if showMobileMenu}
  <div class="fixed inset-0 z-[60] lg:hidden">
    <!-- Frosted Backdrop -->
    <button
      type="button"
      aria-label="Close navigation menu"
      onclick={closeMobileMenu}
      transition:fade={{ duration: 220 }}
      class="absolute inset-0 w-full h-full bg-black/70 backdrop-blur-md cursor-default"
    ></button>

    <!-- Sidenav Panel -->
    <aside
      id="mobile-sidenav"
      aria-label="Mobile navigation"
      transition:fly={{ x: 320, duration: 300, easing: cubicOut }}
      class="absolute top-0 right-0 h-[100dvh] w-[min(86vw,320px)] bg-[#0c0c11]/95 backdrop-blur-2xl border-l border-zinc-800/90 shadow-[-24px_0_60px_rgba(0,0,0,0.8)] flex flex-col overflow-hidden"
    >
      <!-- Subtle Edge Highlight & Ambient Glow -->
      <div
        class="pointer-events-none absolute inset-y-0 left-0 w-px bg-gradient-to-b from-primary-500/60 via-secondary-400/25 to-transparent"
      ></div>
      <div
        class="pointer-events-none absolute -top-20 -right-16 w-52 h-52 rounded-full bg-primary-600/18 blur-3xl"
      ></div>
      <div
        class="pointer-events-none absolute -bottom-24 -left-16 w-52 h-52 rounded-full bg-secondary-500/12 blur-3xl"
      ></div>

      <!-- Drawer Header -->
      <div
        class="relative z-10 flex items-center justify-between px-5 h-16 border-b border-zinc-800/80 flex-shrink-0"
      >
        <a
          href="/"
          onclick={closeMobileMenu}
          class="flex items-center gap-3 min-w-0"
        >
          <img src="/icon/mk.svg" alt="MK" class="h-8 w-auto flex-shrink-0" />
          <div class="min-w-0">
            <div class="text-sm font-semibold text-white leading-tight truncate">
              Marcello A.
            </div>
            <div class="text-[11px] font-mono text-zinc-400 truncate">
              Product Engineer
            </div>
          </div>
        </a>

        <button
          type="button"
          onclick={closeMobileMenu}
          aria-label="Close navigation menu"
          class="flex items-center justify-center w-9 h-9 rounded-xl bg-white/[0.05] hover:bg-white/[0.1] active:scale-95 border border-white/10 text-zinc-300 hover:text-white transition-all cursor-pointer"
        >
          <Icon icon="material-symbols:close" class="text-xl" />
        </button>
      </div>

      <!-- Navigation Links -->
      <div class="relative z-10 flex-1 overflow-y-auto px-4 py-5">
        <div
          class="px-2 mb-2.5 text-[10px] font-mono uppercase tracking-[0.2em] text-zinc-500"
        >
          Navigation
        </div>

        <nav class="flex flex-col gap-1.5">
          {#each menuItems as item, i}
            {@const active = isActive(item.href)}
            <a
              href={item.href}
              onclick={closeMobileMenu}
              aria-current={active ? "page" : undefined}
              in:fly={{
                x: 24,
                duration: 280,
                delay: 50 + i * 35,
                easing: cubicOut,
              }}
              class="group relative flex items-center gap-3.5 px-3 py-2.5 rounded-2xl border transition-all duration-200 active:scale-[0.99] {active
                ? 'bg-gradient-to-r from-primary-500/20 via-primary-500/10 to-secondary-500/10 border-primary-500/35 text-white shadow-[0_6px_24px_-6px_rgba(99,102,241,0.3)]'
                : 'bg-transparent border-transparent text-zinc-300 hover:text-white hover:bg-white/[0.04] hover:border-zinc-800/80'}"
            >
              <div
                class="w-9 h-9 rounded-xl flex items-center justify-center flex-shrink-0 border transition-colors duration-200 {active
                  ? 'bg-primary-500/20 border-primary-400/35 text-primary-300'
                  : 'bg-white/[0.04] border-white/[0.06] text-zinc-400 group-hover:text-white group-hover:border-zinc-700'}"
              >
                <Icon icon={item.icon} class="w-4 h-4" />
              </div>

              <div class="flex-1 min-w-0">
                <div class="text-sm font-semibold leading-tight">
                  {item.label}
                </div>
                <div
                  class="text-[11px] truncate mt-0.5 {active
                    ? 'text-zinc-300'
                    : 'text-zinc-500 group-hover:text-zinc-400'}"
                >
                  {item.description}
                </div>
              </div>

              {#if active}
                <span
                  class="w-2 h-2 rounded-full bg-secondary-400 shadow-[0_0_10px_rgba(96,165,250,0.9)] flex-shrink-0"
                ></span>
              {:else}
                <Icon
                  icon="material-symbols:chevron-right"
                  class="w-4 h-4 text-zinc-600 group-hover:text-zinc-300 group-hover:translate-x-0.5 transition-all flex-shrink-0"
                />
              {/if}
            </a>
          {/each}
        </nav>

        <!-- Quick Links Strip -->
        <div class="mt-6 pt-5 border-t border-zinc-800/80">
          <div
            class="px-2 mb-2.5 text-[10px] font-mono uppercase tracking-[0.2em] text-zinc-500"
          >
            Connect & Resources
          </div>
          <div class="grid grid-cols-3 gap-2">
            {#each socialLinks as link}
              <a
                href={link.href}
                target={link.download ? undefined : "_blank"}
                rel={link.download ? undefined : "noopener noreferrer"}
                download={link.download ? true : undefined}
                onclick={closeMobileMenu}
                class="flex flex-col items-center justify-center gap-1.5 py-2.5 px-2 rounded-xl bg-white/[0.03] hover:bg-white/[0.08] border border-zinc-800/80 hover:border-zinc-700 text-zinc-400 hover:text-white transition-all duration-200"
              >
                <Icon icon={link.icon} class="w-4 h-4 text-secondary-400" />
                <span class="text-[11px] font-medium truncate max-w-full">
                  {link.label === "Download CV" ? "CV" : link.label}
                </span>
              </a>
            {/each}
          </div>
        </div>
      </div>

      <!-- Drawer Footer: Auth Section -->
      <div
        class="relative z-10 p-4 border-t border-zinc-800/80 bg-[#09090d]/80 flex-shrink-0"
      >
        {#if user}
          <div
            class="rounded-2xl bg-white/[0.03] border border-zinc-800/90 p-3"
          >
            <div class="flex items-center gap-2.5 mb-3">
              <div
                class="w-8 h-8 rounded-lg bg-primary-500/15 border border-primary-500/30 flex items-center justify-center text-primary-300 flex-shrink-0"
              >
                <Icon icon="material-symbols:account-circle" class="w-5 h-5" />
              </div>
              <div class="min-w-0">
                <div class="text-[10px] font-mono uppercase tracking-wider text-zinc-500">
                  Signed in
                </div>
                <div class="text-xs text-white font-medium truncate">
                  {user.email}
                </div>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-2">
              <button
                type="button"
                onclick={() => {
                  showCreate = true;
                  closeMobileMenu();
                }}
                class="px-3 py-2 text-xs font-medium text-white bg-primary-500/20 hover:bg-primary-500/30 border border-primary-400/30 rounded-xl flex items-center justify-center gap-1.5 transition-all cursor-pointer"
              >
                <Icon icon="material-symbols:add-circle" class="w-4 h-4" />
                <span>New Project</span>
              </button>
              <button
                type="button"
                onclick={() => {
                  handleLogout();
                  closeMobileMenu();
                }}
                class="px-3 py-2 text-xs font-medium text-red-400 hover:text-red-300 bg-red-500/10 hover:bg-red-500/15 border border-red-500/20 rounded-xl flex items-center justify-center gap-1.5 transition-all cursor-pointer"
              >
                <Icon icon="material-symbols:logout" class="w-4 h-4" />
                <span>Sign Out</span>
              </button>
            </div>
          </div>
        {:else}
          <a
            href="/login"
            onclick={closeMobileMenu}
            class="w-full px-4 py-2.5 text-center text-xs font-medium text-zinc-300 hover:text-white bg-white/[0.04] hover:bg-white/[0.08] border border-zinc-800 hover:border-zinc-700 rounded-xl flex items-center justify-center gap-2 transition-all duration-200"
          >
            <Icon icon="material-symbols:login" class="w-4 h-4 text-primary-400" />
            <span>Admin Sign In</span>
          </a>
        {/if}
      </div>
    </aside>
  </div>
{/if}

<!-- Desktop Navigation -->
{#if mounted}
  <nav
    class="hidden lg:grid grid-cols-[1fr_auto_1fr] fixed top-0 left-0 right-0 z-50 px-8 items-center transition-all duration-300 ease-out {scrolled
      ? 'py-3.5 bg-[#0a0a0a]/90 backdrop-blur-xl border-b border-white/[0.08] shadow-[0_12px_40px_rgba(0,0,0,0.5)]'
      : 'py-5 bg-gradient-to-b from-black/85 via-black/45 to-transparent'}"
  >
    <!-- Logo left -->
    <a
      href="/"
      class="justify-self-start flex items-center group"
      aria-label="Marcello Annicchiarico Home"
    >
      <img
        src="/icon/mk.svg"
        alt="MK"
        class="w-auto transition-all duration-300 ease-out origin-left group-hover:opacity-90 {scrolled
          ? 'h-9'
          : 'h-16'}"
      />
    </a>

    <!-- Centered Frosted Navigation Pill -->
    <div
      in:fly={{ y: -16, duration: 500, delay: 80, easing: cubicOut }}
      class="justify-self-center flex items-center gap-1 p-1.5 rounded-full border transition-all duration-300 {scrolled
        ? 'bg-white/[0.04] border-white/[0.08]'
        : 'bg-black/45 backdrop-blur-xl border-white/[0.1] shadow-[0_8px_32px_rgba(0,0,0,0.45)]'}"
    >
      {#each desktopNavItems as item}
        {@const active = isActive(item.href)}
        <a
          href={item.href}
          aria-current={active ? "page" : undefined}
          class="text-sm font-medium px-4 py-1.5 rounded-full transition-all duration-200 {active
            ? 'text-white bg-white/[0.13] shadow-[inset_0_1px_0_rgba(255,255,255,0.16)]'
            : 'text-zinc-300 hover:text-white hover:bg-white/[0.06]'}"
        >
          {item.label}
        </a>
      {/each}
    </div>

    <!-- Right Actions: Contact CTA + Admin Menu (when signed in) -->
    <div
      in:fly={{ y: -16, duration: 500, delay: 160, easing: cubicOut }}
      class="justify-self-end flex items-center gap-2.5"
    >
      <a
        href="/contact"
        aria-current={isActive("/contact") ? "page" : undefined}
        class="inline-flex items-center gap-2 text-sm font-medium px-5 py-2 rounded-full border transition-all duration-200 active:scale-95 {isActive(
          '/contact',
        )
          ? 'text-white bg-gradient-to-r from-primary-500 to-primary-600 border-primary-400/50 shadow-[0_0_24px_rgba(99,102,241,0.45)]'
          : 'text-white bg-primary-500/15 hover:bg-primary-500/25 border-primary-400/35 hover:border-primary-400/60 backdrop-blur-xl shadow-[0_4px_20px_rgba(99,102,241,0.15)] hover:shadow-[0_0_24px_rgba(99,102,241,0.3)]'}"
      >
        <Icon
          icon="material-symbols:mail-outline"
          class="w-4 h-4 {isActive('/contact')
            ? 'text-white'
            : 'text-primary-300'}"
        />
        <span>Contact</span>
      </a>

      {#if user}
        <div
          class="relative"
          bind:this={dropdownRef}
          in:scale={{ duration: 400, easing: elasticOut, start: 0.6 }}
        >
          <button
            type="button"
            aria-label="Admin menu"
            class="flex items-center justify-center w-9 h-9 rounded-full transition-all duration-200 cursor-pointer bg-white/[0.08] hover:bg-white/[0.15] border border-white/15"
            onclick={toggleDropdown}
          >
            <Icon
              icon="material-symbols:account-circle"
              class="text-white text-xl"
            />
          </button>

          {#if showDropdown}
            <div
              class="absolute right-0 top-12 z-[999] min-w-[210px] bg-[#0f0f15]/95 backdrop-blur-xl rounded-2xl shadow-2xl border border-zinc-800 overflow-hidden"
            >
              <div class="px-4 py-3 border-b border-zinc-800">
                <div class="text-[11px] font-mono uppercase tracking-wider text-zinc-500 mb-0.5">
                  Signed in
                </div>
                <div class="text-sm text-white truncate">{user.email}</div>
              </div>
              <div class="py-1">
                <button
                  type="button"
                  onclick={() => {
                    showCreate = true;
                    closeDropdown();
                  }}
                  class="w-full px-4 py-2.5 text-left text-sm text-zinc-300 hover:text-white hover:bg-white/5 flex items-center gap-3 transition-colors cursor-pointer"
                >
                  <Icon icon="material-symbols:add-circle" class="text-lg text-primary-400" />
                  <span>Create Project</span>
                </button>
                <button
                  type="button"
                  onclick={() => {
                    handleLogout();
                    closeDropdown();
                  }}
                  class="w-full px-4 py-2.5 text-left text-sm text-red-400 hover:text-red-300 hover:bg-red-500/10 flex items-center gap-3 transition-colors border-t border-zinc-800 cursor-pointer"
                >
                  <Icon icon="material-symbols:logout" class="text-lg" />
                  <span>Sign Out</span>
                </button>
              </div>
            </div>
          {/if}
        </div>
      {/if}
    </div>
  </nav>
{/if}

{#if showCreate}
  <Dialog bind:showModal={showCreate}>
    <Create bind:showCreate {projects} />
  </Dialog>
{/if}
