<script lang="ts">
  import Icon from "@iconify/svelte";

  const navLinks = [
    { href: "/", label: "Home" },
    { href: "/about", label: "About" },
    { href: "/projects", label: "Projects" },
    { href: "/career", label: "Career" },
    { href: "/contact", label: "Contact" },
  ];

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
      label: "Twitter",
      href: "https://twitter.com/marcellokabora",
      icon: "mdi:twitter",
    },
    {
      label: "Email",
      href: "mailto:marcellokabora@gmail.com",
      icon: "material-symbols:mail-outline",
    },
  ];

  function scrollToTop() {
    window.scrollTo({ top: 0, behavior: "smooth" });
  }
</script>

<footer
  class="relative overflow-hidden bg-[#07070b] border-t border-white/[0.07] text-zinc-400"
>
  <!-- Top Gradient Hairline -->
  <div
    class="pointer-events-none absolute inset-x-0 top-0 h-px bg-gradient-to-r from-transparent via-primary-500/45 to-transparent"
  ></div>

  <!-- Subtle Ambient Glow -->
  <div
    class="pointer-events-none absolute -bottom-32 left-1/2 -translate-x-1/2 w-[560px] h-[220px] rounded-full bg-primary-600/[0.09] blur-[120px]"
  ></div>

  <div class="relative z-10 max-w-6xl mx-auto px-6 sm:px-8 pt-14 pb-10">
    <!-- Top Grid -->
    <div
      class="grid grid-cols-1 md:grid-cols-[1.5fr_1fr_1fr] gap-10 md:gap-8 pb-12"
    >
      <!-- Brand Column -->
      <div class="space-y-4">
        <a href="/" class="inline-flex items-center gap-3.5 group">
          <img
            src="/icon/mk.svg"
            alt="MK"
            class="h-9 w-auto transition-opacity duration-200 group-hover:opacity-90"
          />
          <div>
            <div class="text-sm font-semibold text-white leading-tight">
              Marcello Annicchiarico
            </div>
            <div class="text-xs font-mono text-zinc-500 mt-0.5">
              Product Engineer
            </div>
          </div>
        </a>

        <p class="text-sm text-zinc-400 leading-relaxed max-w-sm">
          Building high-performance web applications, design systems, and
          agentic digital products.
        </p>

        <div
          class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-white/[0.03] border border-white/[0.07] text-xs text-zinc-400"
        >
          <span class="h-1.5 w-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
          <span>Barcelona, ES · Open to opportunities</span>
        </div>
      </div>

      <!-- Navigation Column -->
      <div>
        <h3
          class="text-[11px] font-mono uppercase tracking-[0.2em] text-zinc-500 mb-4"
        >
          Navigation
        </h3>
        <ul class="grid grid-cols-2 gap-x-6 gap-y-2.5">
          {#each navLinks as link}
            <li>
              <a
                href={link.href}
                class="group inline-flex items-center gap-1.5 text-sm text-zinc-400 hover:text-white transition-colors duration-200"
              >
                <span>{link.label}</span>
                <Icon
                  icon="material-symbols:arrow-outward"
                  class="w-3.5 h-3.5 opacity-0 -translate-x-1 group-hover:opacity-70 group-hover:translate-x-0 transition-all duration-200 text-primary-400"
                />
              </a>
            </li>
          {/each}
        </ul>
      </div>

      <!-- Connect & Resources Column -->
      <div>
        <h3
          class="text-[11px] font-mono uppercase tracking-[0.2em] text-zinc-500 mb-4"
        >
          Connect
        </h3>

        <div class="flex items-center gap-2.5 mb-4">
          {#each socialLinks as social}
            {@const isExternal = !social.href.startsWith("mailto:")}
            <a
              href={social.href}
              target={isExternal ? "_blank" : undefined}
              rel={isExternal ? "noopener noreferrer" : undefined}
              aria-label={social.label}
              title={social.label}
              class="flex items-center justify-center w-10 h-10 rounded-xl bg-white/[0.04] hover:bg-white/[0.09] border border-white/[0.08] hover:border-primary-400/40 text-zinc-400 hover:text-white transition-all duration-200 hover:-translate-y-0.5 hover:shadow-[0_6px_20px_rgba(99,102,241,0.18)]"
            >
              <Icon icon={social.icon} class="w-4 h-4" />
            </a>
          {/each}
        </div>

        <a
          href="/Marcello Annicchiarico.pdf"
          download
          class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs font-medium text-zinc-300 hover:text-white bg-white/[0.04] hover:bg-primary-500/15 border border-white/[0.08] hover:border-primary-400/35 transition-all duration-200"
        >
          <Icon
            icon="material-symbols:download"
            class="w-3.5 h-3.5 text-primary-400"
          />
          <span>Download CV</span>
        </a>
      </div>
    </div>

    <!-- Bottom Utility Bar -->
    <div
      class="pt-6 border-t border-white/[0.06] flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-zinc-500"
    >
      <p>© 2026 Marcello Annicchiarico. All rights reserved.</p>

      <div class="flex items-center gap-4">
        <button
          type="button"
          onclick={scrollToTop}
          class="inline-flex items-center gap-1.5 text-zinc-500 hover:text-white transition-colors duration-200 cursor-pointer"
        >
          <Icon icon="material-symbols:arrow-upward" class="w-3.5 h-3.5" />
          <span>Back to top</span>
        </button>

        <span class="h-3 w-px bg-zinc-800"></span>

        <a
          href="/login"
          class="inline-flex items-center gap-1 text-zinc-600 hover:text-zinc-300 transition-colors duration-200"
          aria-label="Admin sign in"
          title="Admin"
        >
          <Icon icon="material-symbols:lock-outline" class="w-3.5 h-3.5" />
        </a>
      </div>
    </div>
  </div>
</footer>
