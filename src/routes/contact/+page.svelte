<script lang="ts">
  import Icon from "@iconify/svelte";
  import { fade, fly } from "svelte/transition";
  import { cubicOut } from "svelte/easing";
  import MetaTags from "$lib/components/MetaTags.svelte";

  const email = "marcellokabora@gmail.com";
  let copied = $state(false);
  let copyTimer: ReturnType<typeof setTimeout> | undefined;

  async function copyEmail() {
    try {
      await navigator.clipboard.writeText(email);
      copied = true;
      clearTimeout(copyTimer);
      copyTimer = setTimeout(() => {
        copied = false;
      }, 2200);
    } catch {
      window.location.href = `mailto:${email}`;
    }
  }

  const socialLinks = [
    {
      name: "LinkedIn",
      handle: "in/marcellokabora",
      url: "https://linkedin.com/in/marcellokabora",
      icon: "mdi:linkedin",
      accent: "group-hover:text-secondary-400 group-hover:border-secondary-400/40 group-hover:bg-secondary-500/15",
      description: "Professional profile & recommendations",
    },
    {
      name: "GitHub",
      handle: "@marcellokabora",
      url: "https://github.com/marcellokabora",
      icon: "mdi:github",
      accent: "group-hover:text-primary-300 group-hover:border-primary-400/40 group-hover:bg-primary-500/15",
      description: "Open-source work & code repositories",
    },
    {
      name: "Twitter / X",
      handle: "@marcellokabora",
      url: "https://twitter.com/marcellokabora",
      icon: "mdi:twitter",
      accent: "group-hover:text-sky-400 group-hover:border-sky-400/40 group-hover:bg-sky-500/15",
      description: "Thoughts on product & frontend engineering",
    },
  ];

  const quickFacts = [
    {
      icon: "material-symbols:location-on-outline",
      label: "Based in",
      value: "Barcelona, ES (CET)",
    },
    {
      icon: "material-symbols:schedule-outline",
      label: "Response time",
      value: "Within 24 hours",
    },
    {
      icon: "material-symbols:public",
      label: "Availability",
      value: "Remote & Relocation",
    },
  ];
</script>

<MetaTags
  title="Contact | Marcello Annicchiarico"
  url="https://marcellokabora.com/contact"
/>

<div
  class="relative min-h-screen overflow-hidden bg-neutral-950 text-white"
  in:fade={{ duration: 400 }}
>
  <!-- Ambient Background Atmosphere (replaces harsh photo background) -->
  <div
    class="pointer-events-none absolute -top-40 left-1/2 -translate-x-1/2 w-[780px] h-[460px] rounded-full bg-primary-600/20 blur-[160px]"
  ></div>
  <div
    class="pointer-events-none absolute top-[28%] -right-32 w-[480px] h-[480px] rounded-full bg-secondary-600/14 blur-[150px]"
  ></div>
  <div
    class="pointer-events-none absolute top-[55%] -left-40 w-[440px] h-[440px] rounded-full bg-primary-700/12 blur-[150px]"
  ></div>
  <div
    class="pointer-events-none absolute inset-x-0 top-0 h-[760px] opacity-[0.22]"
    style="background-image: radial-gradient(rgba(255,255,255,0.16) 1px, transparent 1px); background-size: 28px 28px; mask-image: radial-gradient(ellipse 75% 65% at 50% 22%, black 20%, transparent 100%);"
  ></div>

  <div class="relative z-10 max-w-6xl mx-auto px-5 sm:px-8 pt-32 lg:pt-40 pb-24">
    <!-- Hero Header -->
    <header class="max-w-3xl mb-14 lg:mb-16">
      <div in:fly={{ y: -12, duration: 500, easing: cubicOut }}>
        <span
          class="inline-flex items-center gap-2 px-3.5 py-1.5 mb-6 rounded-full text-xs font-medium bg-white/[0.04] border border-white/[0.1] text-zinc-300 backdrop-blur-md"
        >
          <span class="h-2 w-2 rounded-full bg-emerald-400 animate-pulse"></span>
          <span>Open to new opportunities · Barcelona & Remote</span>
        </span>
      </div>

      <h1
        in:fly={{ y: 20, duration: 600, delay: 80, easing: cubicOut }}
        class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight leading-[1.08] bg-clip-text text-transparent bg-gradient-to-b from-white via-zinc-100 to-zinc-400 mb-5"
      >
        Let's start a conversation.
      </h1>

      <p
        in:fly={{ y: 20, duration: 600, delay: 160, easing: cubicOut }}
        class="text-base sm:text-lg text-zinc-400 leading-relaxed max-w-2xl"
      >
        Whether you're hiring a Product Engineer, scaling frontend architecture,
        or building agentic AI systems — reach out directly and I'll get back to
        you promptly.
      </p>
    </header>

    <!-- Primary Contact Bento Grid -->
    <div
      in:fly={{ y: 24, duration: 650, delay: 220, easing: cubicOut }}
      class="grid grid-cols-1 lg:grid-cols-12 gap-6 mb-12 md:mb-0"
    >
      <!-- Left: Direct Email Featured Card -->
      <div
        class="lg:col-span-7 relative overflow-hidden rounded-3xl bg-[#0e0e14]/85 backdrop-blur-2xl border border-white/[0.09] p-7 sm:p-9 flex flex-col justify-between shadow-[0_24px_80px_rgba(0,0,0,0.5)]"
      >
        <!-- Top Hairline & Glow -->
        <div
          class="pointer-events-none absolute inset-x-0 top-0 h-px bg-gradient-to-r from-transparent via-primary-400/60 to-transparent"
        ></div>
        <div
          class="pointer-events-none absolute -top-24 -right-24 w-64 h-64 rounded-full bg-primary-500/15 blur-3xl"
        ></div>

        <div class="relative">
          <div class="flex items-center justify-between gap-4 mb-6">
            <span
              class="inline-flex items-center gap-2 text-[11px] font-mono uppercase tracking-[0.2em] text-primary-300"
            >
              <Icon icon="material-symbols:mail-outline" class="w-4 h-4" />
              Direct Email
            </span>
            <span
              class="text-[11px] font-mono text-zinc-500 px-2.5 py-1 rounded-full bg-white/[0.03] border border-white/[0.06]"
            >
              Preferred
            </span>
          </div>

          <p class="text-sm text-zinc-400 mb-2">
            Drop me a line anytime at
          </p>
          <a
            href="mailto:{email}"
            class="inline-block text-xl sm:text-3xl font-semibold tracking-tight text-white hover:text-primary-300 transition-colors duration-200 break-all"
          >
            {email}
          </a>

          <!-- Action Buttons -->
          <div class="flex flex-wrap items-center gap-3 mt-7">
            <a
              href="mailto:{email}"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-xl text-sm font-semibold text-white bg-gradient-to-r from-primary-500 to-primary-600 hover:from-primary-400 hover:to-primary-600 shadow-[0_8px_28px_rgba(99,102,241,0.35)] hover:shadow-[0_12px_36px_rgba(99,102,241,0.5)] active:scale-[0.98] transition-all duration-200"
            >
              <Icon icon="material-symbols:send-outline" class="w-4 h-4" />
              <span>Write an Email</span>
            </a>

            <button
              type="button"
              onclick={copyEmail}
              class="inline-flex items-center gap-2 px-5 py-3 rounded-xl text-sm font-medium border transition-all duration-200 active:scale-[0.98] cursor-pointer {copied
                ? 'text-emerald-300 bg-emerald-500/15 border-emerald-400/35'
                : 'text-zinc-200 hover:text-white bg-white/[0.05] hover:bg-white/[0.1] border-white/[0.1] hover:border-white/[0.2]'}"
            >
              <Icon
                icon={copied
                  ? "material-symbols:check-circle-outline"
                  : "material-symbols:content-copy-outline"}
                class="w-4 h-4"
              />
              <span>{copied ? "Copied to clipboard" : "Copy address"}</span>
            </button>
          </div>
        </div>

        <!-- Bottom Info Strip -->
        <div
          class="relative mt-10 pt-6 border-t border-white/[0.07] grid grid-cols-1 sm:grid-cols-3 gap-4"
        >
          {#each quickFacts as fact}
            <div class="flex items-start gap-2.5">
              <div
                class="flex h-8 w-8 shrink-0 items-center justify-center rounded-lg bg-white/[0.04] border border-white/[0.07] text-primary-300"
              >
                <Icon icon={fact.icon} class="w-4 h-4" />
              </div>
              <div class="min-w-0">
                <div class="text-[11px] font-mono uppercase tracking-wider text-zinc-500">
                  {fact.label}
                </div>
                <div class="text-xs font-medium text-zinc-200 mt-0.5">
                  {fact.value}
                </div>
              </div>
            </div>
          {/each}
        </div>
      </div>

      <!-- Right: Social Channels Card -->
      <div
        class="lg:col-span-5 relative overflow-hidden rounded-3xl bg-[#0e0e14]/85 backdrop-blur-2xl border border-white/[0.09] p-7 sm:p-8 flex flex-col justify-between shadow-[0_24px_80px_rgba(0,0,0,0.5)]"
      >
        <div
          class="pointer-events-none absolute inset-x-0 top-0 h-px bg-gradient-to-r from-transparent via-secondary-400/45 to-transparent"
        ></div>

        <div>
          <div
            class="text-[11px] font-mono uppercase tracking-[0.2em] text-zinc-500 mb-5"
          >
            Social & Profiles
          </div>

          <div class="space-y-3">
            {#each socialLinks as social}
              <a
                href={social.url}
                target="_blank"
                rel="noopener noreferrer"
                class="group flex items-center gap-4 p-3.5 rounded-2xl bg-white/[0.03] hover:bg-white/[0.06] border border-white/[0.07] hover:border-white/[0.15] transition-all duration-200"
              >
                <div
                  class="flex h-11 w-11 shrink-0 items-center justify-center rounded-xl bg-white/[0.04] border border-white/[0.08] text-zinc-300 transition-all duration-200 {social.accent}"
                >
                  <Icon icon={social.icon} class="w-5 h-5" />
                </div>

                <div class="min-w-0 flex-1">
                  <div class="flex items-center gap-2">
                    <span class="text-sm font-semibold text-white">
                      {social.name}
                    </span>
                    <span class="text-xs font-mono text-zinc-500 truncate">
                      {social.handle}
                    </span>
                  </div>
                  <p class="text-xs text-zinc-400 truncate mt-0.5">
                    {social.description}
                  </p>
                </div>

                <Icon
                  icon="material-symbols:arrow-outward"
                  class="w-4 h-4 shrink-0 text-zinc-600 group-hover:text-white group-hover:translate-x-0.5 group-hover:-translate-y-0.5 transition-all duration-200"
                />
              </a>
            {/each}
          </div>
        </div>

        <div class="mt-6 pt-5 border-t border-white/[0.07]">
          <a
            href="/Marcello Annicchiarico.pdf"
            download
            class="group flex items-center justify-between gap-3 px-4 py-3 rounded-2xl bg-primary-500/10 hover:bg-primary-500/18 border border-primary-400/25 hover:border-primary-400/45 transition-all duration-200"
          >
            <div class="flex items-center gap-3">
              <Icon
                icon="material-symbols:description-outline"
                class="w-5 h-5 text-primary-300"
              />
              <div>
                <div class="text-sm font-semibold text-white leading-tight">
                  Download Resume
                </div>
                <div class="text-[11px] font-mono text-zinc-400 mt-0.5">
                  PDF · Updated 2026
                </div>
              </div>
            </div>
            <Icon
              icon="material-symbols:download"
              class="w-5 h-5 text-primary-300 group-hover:translate-y-0.5 transition-transform duration-200"
            />
          </a>
        </div>
      </div>
    </div>

    <!-- Mobile Quick-Connect QR Codes -->
    <section class="md:hidden">
      <div class="mb-6">
        <span
          class="text-[11px] font-mono uppercase tracking-[0.2em] text-primary-300"
        >
          In-Person Networking
        </span>
        <h2 class="text-2xl font-bold text-white mt-1.5">Quick Connect QR</h2>
        <p class="text-sm text-zinc-400 mt-1">
          Scan directly to open my profiles or projects
        </p>
      </div>

      <div class="space-y-4">
        <div
          class="rounded-3xl bg-[#0e0e14]/85 border border-primary-400/25 p-6 text-center backdrop-blur-xl"
        >
          <div class="inline-flex items-center gap-2 mb-4">
            <Icon icon="mdi:linkedin" class="w-5 h-5 text-secondary-400" />
            <h3 class="text-base font-semibold text-white">LinkedIn Profile</h3>
          </div>
          <div class="bg-white p-3.5 rounded-2xl inline-block shadow-lg">
            <img
              src="/qrcode/linkedin.png"
              alt="LinkedIn QR Code"
              class="w-44 h-44"
            />
          </div>
          <p class="text-zinc-400 text-xs mt-3">Scan to connect on LinkedIn</p>
        </div>

        <div class="grid grid-cols-2 gap-4">
          <div
            class="rounded-3xl bg-[#0e0e14]/85 border border-white/[0.08] p-4 text-center backdrop-blur-xl"
          >
            <h3 class="text-sm font-semibold text-white mb-3">Portfolio</h3>
            <div class="bg-white p-2.5 rounded-xl inline-block">
              <img
                src="/qrcode/portfolio.png"
                alt="Portfolio QR Code"
                class="w-28 h-28"
              />
            </div>
            <p class="text-zinc-500 text-xs mt-2.5">View my work</p>
          </div>

          <div
            class="rounded-3xl bg-[#0e0e14]/85 border border-white/[0.08] p-4 text-center backdrop-blur-xl"
          >
            <h3 class="text-sm font-semibold text-white mb-3">7echno</h3>
            <div class="bg-white p-2.5 rounded-xl inline-block">
              <img
                src="/qrcode/7echno.png"
                alt="7echno Project QR Code"
                class="w-28 h-28"
              />
            </div>
            <p class="text-zinc-500 text-xs mt-2.5">Explore project</p>
          </div>
        </div>
      </div>
    </section>
  </div>
</div>
