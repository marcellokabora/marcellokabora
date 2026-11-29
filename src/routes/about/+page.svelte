<script lang="ts">
  import { onMount } from "svelte";
  import { fade, fly } from "svelte/transition";
  import { Spring } from "svelte/motion";
  import Icon from "@iconify/svelte";
  import MetaTags from "$lib/components/MetaTags.svelte";
  import {
    items,
    knowledgeCategories,
    type KnowledgeItem,
  } from "$lib/data/knowledge";

  interface Chapter {
    id: string;
    num: string;
    label: string;
    watermark: string;
    icon: string;
  }

  const chapters: Chapter[] = [
    {
      id: "overview",
      num: "01",
      label: "Overview",
      watermark: "IDENTITY",
      icon: "mdi:compass-outline",
    },
    {
      id: "skills",
      num: "02",
      label: "Capabilities",
      watermark: "CRAFT",
      icon: "mdi:layers-triple-outline",
    },
    {
      id: "leadership",
      num: "03",
      label: "Leadership",
      watermark: "IMPACT",
      icon: "mdi:account-group-outline",
    },
    {
      id: "tools",
      num: "04",
      label: "Tech Stack",
      watermark: "ECOSYSTEM",
      icon: "mdi:radar",
    },
    {
      id: "references",
      num: "05",
      label: "References",
      watermark: "PROOF",
      icon: "mdi:verified",
    },
  ];

  const heroStats = [
    {
      value: "15+",
      label: "Years Experience",
      sub: "Web & Product",
      icon: "material-symbols:work-history",
      accent: "primary",
    },
    {
      value: "50+",
      label: "Products Shipped",
      sub: "SaaS & B2B",
      icon: "material-symbols:rocket-launch-outline",
      accent: "secondary",
    },
    {
      value: "8+",
      label: "Startups Scaled",
      sub: "EU Tech Hubs",
      icon: "material-symbols:trending-up",
      accent: "primary",
    },
    {
      value: "4+",
      label: "Devs Mentored",
      sub: "Frontend Leads",
      icon: "material-symbols:groups-outline",
      accent: "secondary",
    },
  ];

  const capabilities = [
    {
      num: "01",
      title: "AI & Agentic Systems",
      icon: "mdi:robot-outline",
      accent: "primary",
      tags: ["Copilot", "Claude", "Gemini", "MCP"],
      description:
        "Integrating LLMs, MCP servers, and agentic workflows to accelerate engineering velocity and power intelligent product experiences.",
    },
    {
      num: "02",
      title: "Frontend Architecture",
      icon: "mdi:code-braces",
      accent: "secondary",
      tags: ["SvelteKit", "React", "Angular", "TypeScript"],
      description:
        "Architecting fast, resilient web applications from high-growth SaaS products to mission-critical enterprise platforms.",
    },
    {
      num: "03",
      title: "Product & UX Design",
      icon: "mdi:palette-outline",
      accent: "primary",
      tags: ["Figma", "Interaction", "Accessibility"],
      description:
        "Crafting intuitive, accessible interfaces that reduce cognitive load and turn complex workflows into effortless experiences.",
    },
    {
      num: "04",
      title: "Data Visualization",
      icon: "mdi:chart-timeline-variant",
      accent: "secondary",
      tags: ["D3.js", "Highcharts", "Three.js"],
      description:
        "Transforming dense financial, IoT, and telemetry datasets into interactive real-time visual analytics and dashboards.",
    },
    {
      num: "05",
      title: "Technical Leadership",
      icon: "mdi:briefcase-outline",
      accent: "primary",
      tags: ["Roadmaps", "Monorepos", "Standards"],
      description:
        "Guiding framework strategy, code quality standards, and cross-functional alignment between product, design, and engineering.",
    },
    {
      num: "06",
      title: "Design Systems & UI",
      icon: "mdi:brush-variant",
      accent: "secondary",
      tags: ["Tailwind CSS", "Storybook", "Tokens"],
      description:
        "Building shared component libraries, design tokens, and fluid micro-interactions for consistent multi-product ecosystems.",
    },
    {
      num: "07",
      title: "Data & API Architecture",
      icon: "mdi:database-outline",
      accent: "primary",
      tags: ["PostgreSQL", "Firebase", "tRPC", "GraphQL"],
      description:
        "Designing type-safe APIs, relational and real-time data layers, authentication flows, and scalable backend integrations.",
    },
    {
      num: "08",
      title: "Cloud & Delivery",
      icon: "mdi:rocket-launch-outline",
      accent: "secondary",
      tags: ["CI/CD", "Docker", "AWS", "Vercel"],
      description:
        "Shipping production-grade releases with automated testing, CI/CD pipelines, edge hosting, and performance observability.",
    },
  ];

  const leadershipPillars = [
    {
      step: "01",
      title: "Team Leadership",
      metric: "3–4 Engineers",
      context: "Multi-Product Squads",
      icon: "mdi:account-supervisor-outline",
      accent: "primary",
      description:
        "Led frontend squads across multiple B2B and consumer products. Focused on clear architectural direction, constructive code review culture, and high-ownership execution.",
    },
    {
      step: "02",
      title: "Mentorship & Growth",
      metric: "4+ Devs Mentored",
      context: "Angular · React · Svelte",
      icon: "mdi:school-outline",
      accent: "secondary",
      description:
        "Guided junior and mid-level developers into autonomous contributors through pair programming, component design workshops, and living engineering playbooks.",
    },
    {
      step: "03",
      title: "Architecture & Migrations",
      metric: "2 Major Migrations",
      context: "YUKKALab & BuildingMinds",
      icon: "mdi:source-branch",
      accent: "primary",
      description:
        "Spearheaded transitions from legacy stacks to modern Angular and unified scattered UI codebases into shared component libraries without stalling feature delivery.",
    },
    {
      step: "04",
      title: "AI-Augmented Workflows",
      metric: "Team-Wide AI",
      context: "Fast Track · Copilot & MCP",
      icon: "mdi:auto-fix",
      accent: "secondary",
      description:
        "Pioneered AI adoption at Fast Track by establishing GitHub Copilot conventions, MCP integrations, and AI-ready Design System documentation across teams.",
    },
  ];

  const recommendations = [
    {
      company: "SMAVA",
      role: "Frontend Engineering · Berlin",
      logo: "/company/smava.png",
      file: "/recommendation/SMAVA recommendation.jpg",
      type: "image",
      badge: "Verified Scan",
      description:
        "Recognized for frontend craftsmanship, rapid iteration on high-conversion fintech funnels, and strong collaboration across product and engineering.",
    },
    {
      company: "EVA Global",
      role: "Senior Frontend Developer",
      logo: "/company/evaglobal.png",
      file: "/recommendation/EVA recommendation.pdf",
      type: "pdf",
      badge: "Official PDF",
      description:
        "Endorsed for architecting a comprehensive React & Storybook UI library and elevating frontend reliability across an enterprise EV charging platform.",
    },
    {
      company: "Passnfly",
      role: "Frontend Product Engineer",
      logo: "",
      file: "/recommendation/Passnfly recommendation.pdf",
      type: "pdf",
      badge: "Official PDF",
      description:
        "Commended for full-lifecycle ownership, intuitive interface design, and delivering dependable customer-facing travel automation software.",
    },
  ];

  const descriptions: Record<string, string> = {
    copilot:
      "AI pair-programming and agentic coding assistant integrated into daily architecture, review, and delivery workflows.",
    chatgpt:
      "OpenAI multimodal reasoning models used for rapid prototyping, specification synthesis, and conversational UX.",
    gemini:
      "Google DeepMind multimodal LLM powering real-time assistant features and structured generative workflows.",
    claude:
      "Anthropic's frontier model leveraged for deep architectural reasoning, complex refactors, and agent orchestration.",
    n8n: "Fair-code workflow automation platform connecting APIs, webhooks, and multi-step AI agent pipelines.",
    langchain:
      "Framework for composing tool-using LLM applications, retrieval pipelines, and structured agent chains.",
    temporal:
      "Durable execution platform ensuring long-running distributed workflows and AI pipelines never lose state.",
    nodejs:
      "Event-driven JavaScript runtime powering scalable API services, build tooling, and real-time servers.",
    deno: "Secure TypeScript-first runtime built in Rust with native web standards and modern tooling.",
    svelte:
      "Compiler-driven UI framework producing surgical, zero-overhead reactive interfaces — powering this portfolio.",
    angular:
      "Enterprise TypeScript framework used across large-scale fintech, analytics, and smart-building platforms.",
    vue: "Progressive reactive UI framework used for modular product surfaces and design-system components.",
    react:
      "Component architecture library used extensively for SaaS dashboards, shared UI kits, and interactive apps.",
    reactnative:
      "Cross-platform native mobile framework bringing React component ergonomics to iOS and Android.",
    expo: "Unified mobile toolchain and runtime streamlining React Native builds, OTA updates, and native APIs.",
    next: "Full-stack React framework with server rendering, hybrid routing, and edge performance optimization.",
    turborepo:
      "Incremental Rust-powered monorepo build system accelerating multi-package TypeScript workspaces.",
    nx: "Smart monorepo orchestrator with computation caching, module boundaries, and enterprise Angular/React tooling.",
    jquery:
      "Foundational DOM library maintained during legacy modernization and progressive framework migrations.",
    formly:
      "Schema-driven dynamic form engine for Angular enabling maintainable enterprise data-entry workflows.",
    d3: "Low-level data-driven visualization engine for custom interactive network graphs, heatmaps, and financial charts.",
    highchart:
      "Enterprise charting suite configured for real-time financial time series and multi-axis analytics dashboards.",
    pwa: "Progressive Web App capabilities delivering offline resilience, service workers, and installable web experiences.",
    typescript:
      "Strict static type system used end-to-end to guarantee refactor safety and self-documenting contracts.",
    tailwindcss:
      "Utility-first CSS token system enabling rapid, consistent, zero-bloat dark-mode interface engineering.",
    vite: "Next-generation frontend build tool with instant HMR and optimized Rollup production bundles.",
    vitest:
      "Blazing-fast Vite-native unit and component test runner with first-class TypeScript support.",
    jest: "Battle-tested JavaScript testing framework for unit, snapshot, and integration test suites.",
    playwright:
      "End-to-end browser automation framework validating critical user flows across Chromium, WebKit, and Firefox.",
    sass: "CSS preprocessor powering modular token architectures, mixins, and themeable enterprise stylesheets.",
    eslint:
      "Static analysis tooling enforcing consistent code quality, accessibility rules, and architectural boundaries.",
    webpack:
      "Highly configurable module bundler tuned for code splitting, federated modules, and asset pipelines.",
    zod: "TypeScript-first schema validation library securing runtime API payloads, forms, and environment configs.",
    astro:
      "Content-focused islands architecture delivering zero-JS-by-default performance for marketing and docs sites.",
    nuxt: "Intuitive full-stack Vue meta-framework with hybrid rendering, auto-imports, and modular server routes.",
    electron:
      "Cross-platform desktop runtime combining Chromium and Node.js for native-feeling desktop applications.",
    figma:
      "Collaborative interface design and variable token platform bridging product design and code connect.",
    miro: "Distributed architecture whiteboarding tool for system diagrams, event storming, and sprint planning.",
    abstract:
      "Design version-control workflow used to govern design reviews and handoff specifications.",
    photoshop:
      "Industry-standard raster imaging suite for visual compositing, asset retouching, and lighting.",
    illustrator:
      "Precision vector studio for custom iconography, brand marks, and scalable SVG illustrations.",
    storybook:
      "Isolated component workshop powering interactive UI documentation, visual testing, and design-system adoption.",
    material:
      "Accessible component primitives and Material Design foundations customized for enterprise Angular & React apps.",
    bootstrap:
      "Responsive layout and component toolkit utilized across rapid prototypes and legacy web portals.",
    tinkercad:
      "3D modeling and electronics simulation workspace for rapid spatial and hardware prototyping.",
    framer:
      "Interactive motion design and high-fidelity web publishing tool for expressive transitions.",
    threejs:
      "WebGL 3D rendering library powering interactive shaders, particle waves, and spatial web scenes.",
    git: "Distributed version control system underpinning branching strategies, clean history, and code reviews.",
    npm: "JavaScript package ecosystem and workspace script orchestration.",
    firebase:
      "Google cloud app platform providing real-time Firestore databases, authentication, and serverless hosting.",
    php: "Server-side scripting language used in full-stack CMS backends and custom web integrations.",
    mysql:
      "Proven relational database engine powering structured transactional web applications.",
    wordpress:
      "Extensible CMS architecture customized with bespoke themes, REST endpoints, and editorial workflows.",
    webflow:
      "Visual web development platform delivering custom interactions and client-editable CMS collections.",
    builder:
      "Headless visual CMS integrating drag-and-drop page composition directly with registered React/Vue code components.",
    postgresql:
      "Advanced open-source relational database trusted for complex queries, JSONB, and data integrity.",
    mongodb:
      "Document-oriented NoSQL database enabling flexible schemas and horizontal scalability.",
    trpc: "End-to-end typesafe RPC layer sharing TypeScript types directly between server procedures and UI clients.",
    graphql:
      "Declarative API query language eliminating over-fetching across complex multi-entity frontend views.",
    supabase:
      "Open-source Postgres platform with row-level security, instant APIs, auth, and real-time subscriptions.",
    prisma:
      "Type-safe Node.js & TypeScript ORM with declarative data modeling and automated migrations.",
    redis:
      "In-memory data store used for sub-millisecond caching, rate limiting, and pub/sub queues.",
    drizzle:
      "Lightweight, SQL-like TypeScript ORM built for serverless edge environments and zero overhead.",
    firefox:
      "Gecko-based browser & DevTools used for CSS grid/flexbox inspection and standards verification.",
    chrome:
      "Primary Chromium profiling environment for Core Web Vitals, flamegraphs, and memory auditing.",
    safari:
      "WebKit testing target ensuring smooth animations and rendering fidelity across macOS and iOS.",
    edge: "Enterprise Chromium browser verified for cross-platform Windows compatibility.",
    vsc: "Daily code editor customized with Copilot agents, MCP extensions, and workspace diagnostics.",
    slack:
      "Async engineering communication hub integrated with CI alerts, PR notifications, and incident channels.",
    docker:
      "Containerization platform guaranteeing reproducible local services and production deployments.",
    postman:
      "API exploration and automated contract-testing workspace for REST and GraphQL services.",
    pnpm: "Fast, disk-efficient package manager using content-addressable storage for strict monorepos.",
    github:
      "Central platform for source control, pull-request reviews, Copilot workflows, and open-source collaboration.",
    gitlab:
      "Self-managed and cloud DevSecOps lifecycle platform with integrated CI/CD runners.",
    jira: "Agile sprint tracking, epic roadmapping, and release coordination across product squads.",
    azure:
      "Enterprise cloud infrastructure hosting smart-building services, identity, and DevOps pipelines.",
    asana:
      "Cross-functional project tracking aligning design, marketing, and engineering milestones.",
    vercel:
      "Zero-config edge cloud delivering instant preview deployments and global serverless frontend hosting.",
    aws: "Core cloud infrastructure for S3 assets, Lambda compute, CloudFront CDNs, and scalable services.",
    googlecloud:
      "Cloud platform powering AI APIs, containerized workloads, and global Firebase infrastructure.",
    netlify:
      "Modern Jamstack deployment workflow with atomic builds, edge functions, and branch previews.",
    githubactions:
      "Automated CI/CD workflows running type-checks, Playwright suites, and zero-downtime releases.",
    notion:
      "Connected knowledge base for ADRs (Architecture Decision Records), RFCs, and team onboarding.",
    linear:
      "High-velocity issue tracker built for keyboard-driven product engineering teams.",
  };

  let spineContainerEl: HTMLElement | undefined = $state();
  const sectionEls: Record<string, HTMLElement | null> = {};
  let sectionOffsets = $state<Record<string, number>>({
    overview: 0,
    skills: 0,
    leadership: 0,
    tools: 0,
    references: 0,
  });

  let activeChapterId = $state("overview");
  let activeCategoryId = $state("ai");
  let toolSearch = $state("");
  let selectedTool = $state<KnowledgeItem>(
    knowledgeCategories[0]?.items[0] ?? items[0],
  );
  let hoveredCapability = $state<string | null>(null);
  let heroScrollY = $state(0);
  let revealed = $state<Record<string, boolean>>({
    overview: true,
    skills: false,
    leadership: false,
    tools: false,
    references: false,
  });

  // Smooth springs for page progress, timeline laser spine, and pointer parallax
  const pageProgress = new Spring(0, { stiffness: 0.1, damping: 0.65 });
  const spineProgress = new Spring(0, { stiffness: 0.1, damping: 0.65 });
  const pointerX = new Spring(0, { stiffness: 0.06, damping: 0.5 });
  const pointerY = new Spring(0, { stiffness: 0.06, damping: 0.5 });

  let activeCategory = $derived(
    knowledgeCategories.find((cat) => cat.id === activeCategoryId) ??
      knowledgeCategories[0],
  );

  let visibleTools = $derived.by(() => {
    const q = toolSearch.trim().toLowerCase();
    if (q) {
      return items.filter(
        (item) =>
          item.title.toLowerCase().includes(q) ||
          item.name.toLowerCase().includes(q) ||
          (descriptions[item.name]?.toLowerCase().includes(q) ?? false),
      );
    }
    if (activeCategoryId === "all") {
      return items;
    }
    return activeCategory.items;
  });

  function selectCategory(categoryId: string) {
    activeCategoryId = categoryId;
    toolSearch = "";
    if (categoryId === "all") {
      selectedTool = items[0];
      return;
    }
    const cat = knowledgeCategories.find((c) => c.id === categoryId);
    if (cat && cat.items.length > 0) {
      selectedTool = cat.items[0];
    }
  }

  function getToolCategoryLabel(toolName: string): string {
    const found = knowledgeCategories.find((cat) =>
      cat.items.some((i) => i.name === toolName),
    );
    return found?.shortLabel ?? "Tech Stack";
  }

  function normalizeHref(link?: string): string {
    if (!link) return "#";
    return link.startsWith("//") ? `https:${link}` : link;
  }

  function updateScrollState() {
    if (typeof window === "undefined") return;

    heroScrollY = Math.min(window.scrollY, 700);

    const docHeight = Math.max(
      document.documentElement.scrollHeight - window.innerHeight,
      1,
    );
    pageProgress.target = Math.min(1, Math.max(0, window.scrollY / docHeight));

    // Spine progress across the connected content sections
    if (spineContainerEl) {
      const spineRect = spineContainerEl.getBoundingClientRect();
      const focal = window.innerHeight * 0.52;
      const rawSpine = (focal - spineRect.top) / Math.max(spineRect.height, 1);
      spineProgress.target = Math.min(1, Math.max(0, rawSpine));
    }

    // Active chapter detection + per-section normalized viewport offset (-1..1) for parallax
    const focalY = window.innerHeight * 0.38;
    let currentId = chapters[0].id;
    const nextOffsets: Record<string, number> = { ...sectionOffsets };

    for (const chapter of chapters) {
      const el = sectionEls[chapter.id];
      if (!el) continue;
      const r = el.getBoundingClientRect();
      const centerDelta =
        (r.top + r.height * 0.35 - window.innerHeight * 0.5) /
        Math.max(window.innerHeight, 1);
      nextOffsets[chapter.id] = Math.max(-1, Math.min(1, centerDelta));

      if (r.top < window.innerHeight * 0.92) {
        revealed[chapter.id] = true;
      }

      if (r.top <= focalY) {
        currentId = chapter.id;
      }
    }

    sectionOffsets = nextOffsets;
    activeChapterId = currentId;
  }

  function scrollToChapter(chapterId: string, instant = false) {
    if (typeof window === "undefined") return;
    activeChapterId = chapterId;
    revealed[chapterId] = true;

    if (chapterId === "overview") {
      window.scrollTo({ top: 0, behavior: instant ? "auto" : "smooth" });
      return;
    }

    const el = sectionEls[chapterId];
    if (el) {
      const navOffset = window.innerWidth >= 1024 ? 96 : 28;
      const y = el.getBoundingClientRect().top + window.scrollY - navOffset;
      window.scrollTo({
        top: Math.max(0, y),
        behavior: instant ? "auto" : "smooth",
      });
    }
  }

  function handlePointerMove(e: MouseEvent) {
    if (typeof window === "undefined" || window.innerWidth < 1024) return;
    pointerX.target = (e.clientX / window.innerWidth - 0.5) * 2;
    pointerY.target = (e.clientY / window.innerHeight - 0.5) * 2;
  }

  function registerSection(node: HTMLElement, id: string) {
    sectionEls[id] = node;

    const observer = new IntersectionObserver(
      (entries) => {
        for (const entry of entries) {
          if (entry.isIntersecting) {
            revealed[id] = true;
            observer.unobserve(node);
          }
        }
      },
      { threshold: 0.06, rootMargin: "0px 0px -20px 0px" },
    );
    observer.observe(node);

    return {
      destroy() {
        observer.disconnect();
        if (sectionEls[id] === node) {
          sectionEls[id] = null;
        }
      },
    };
  }

  onMount(() => {
    updateScrollState();

    const initialHash = window.location.hash.replace("#", "").toLowerCase();
    if (initialHash && chapters.some((c) => c.id === initialHash)) {
      requestAnimationFrame(() => {
        scrollToChapter(initialHash, true);
      });
    }

    const onHashChange = () => {
      const hash = window.location.hash.replace("#", "").toLowerCase();
      if (hash && chapters.some((c) => c.id === hash)) {
        scrollToChapter(hash, false);
      }
    };

    window.addEventListener("hashchange", onHashChange);
    return () => {
      window.removeEventListener("hashchange", onHashChange);
    };
  });
</script>

<svelte:window
  onscroll={updateScrollState}
  onresize={updateScrollState}
  onmousemove={handlePointerMove}
/>

<MetaTags
  title="Marcello Annicchiarico | About - Tech Leader & Frontend Architect"
  url="https://marcellokabora.com/about"
/>

<!-- Top Fixed Laser Scroll Progress Bar -->
<div class="fixed top-0 left-0 right-0 z-[55] h-[2px] bg-transparent pointer-events-none">
  <div
    style:width="{pageProgress.current * 100}%"
    class="h-full bg-gradient-to-r from-primary-500 via-secondary-400 to-primary-400 shadow-[0_0_14px_rgba(99,102,241,0.9)]"
  ></div>
</div>

<div class="relative min-h-screen bg-[#0a0a0a] text-white selection:bg-primary-500 selection:text-white pb-24 lg:pb-0">
  <!-- Continuous Ambient Architectural Grid & Cursor-Reactive Orbs -->
  <div class="pointer-events-none fixed inset-0 z-0 overflow-hidden">
    <div
      class="absolute inset-0 bg-[linear-gradient(to_right,rgba(255,255,255,0.02)_1px,transparent_1px),linear-gradient(to_bottom,rgba(255,255,255,0.02)_1px,transparent_1px)] bg-[size:64px_64px] [mask-image:radial-gradient(ellipse_at_center,black_30%,transparent_80%)]"
    ></div>
    <div
      class="absolute top-1/5 left-1/4 w-[520px] h-[520px] rounded-full bg-primary-600/12 blur-[150px]"
      style:transform="translate3d({pointerX.current * 32}px, {pointerY.current * 24 -
        pageProgress.current * 80}px, 0)"
    ></div>
    <div
      class="absolute bottom-1/6 right-1/4 w-[520px] h-[520px] rounded-full bg-secondary-500/10 blur-[150px]"
      style:transform="translate3d({-pointerX.current * 32}px, {-pointerY.current * 24 +
        pageProgress.current * 80}px, 0)"
    ></div>
  </div>

  <!-- =================================================================== -->
  <!-- SECTION 01: HERO / IDENTITY OVERVIEW                                -->
  <!-- =================================================================== -->
  <header
    id="overview"
    use:registerSection={"overview"}
    class="relative z-10 overflow-hidden pt-28 pb-16 lg:pt-36 lg:pb-20 px-4 sm:px-6"
    in:fade={{ duration: 700 }}
  >
    <!-- Parallax Photography Backdrop that seamlessly dissolves into #0a0a0a -->
    <div class="pointer-events-none absolute inset-0 overflow-hidden">
      <img
        src="/gallery/keyboard.jpg"
        alt=""
        class="w-full h-full object-cover opacity-20 will-change-transform"
        style:transform="translate3d(0, {heroScrollY * 0.22}px, 0) scale(1.08)"
      />
      <div
        class="absolute inset-0 bg-gradient-to-r from-[#0a0a0a]/85 via-[#0a0a0a]/80 to-[#0a0a0a]/90"
      ></div>
      <div
        class="absolute inset-0 bg-gradient-to-b from-[#0a0a0a]/60 via-transparent to-[#0a0a0a]"
      ></div>
    </div>

    <div class="relative z-10 max-w-6xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-10 xl:gap-12 items-center">
      <!-- Left: Narrative & Actions -->
      <div class="lg:col-span-7">
        <div in:fly={{ y: -14, duration: 500, delay: 100 }}>
          <span
            class="inline-flex items-center gap-2.5 px-3.5 py-1.5 mb-5 rounded-full text-xs font-semibold uppercase tracking-widest bg-primary-500/15 border border-primary-400/30 text-primary-300 backdrop-blur-md"
          >
            <span class="w-2 h-2 rounded-full bg-secondary-400 animate-pulse"
            ></span>
            Full Stack & Product Engineer
          </span>
        </div>

        <h1
          class="text-4xl sm:text-5xl xl:text-6xl font-bold tracking-tight leading-[1.08] mb-5 bg-clip-text text-transparent bg-gradient-to-b from-white via-zinc-100 to-zinc-400"
          in:fly={{ y: 24, duration: 650, delay: 180 }}
        >
          Bridging Design Craft & Scalable Engineering
        </h1>

        <p
          class="text-base sm:text-lg text-[#a0a0a0] leading-relaxed max-w-2xl mb-6"
          in:fly={{ y: 20, duration: 600, delay: 260 }}
        >
          I transform complex product visions into fast, accessible, and highly
          refined web experiences. Combining 15+ years of frontend architecture,
          design systems, and AI-powered workflows, I make intricate software
          feel effortless.
        </p>

        <div
          class="flex flex-wrap gap-2 mb-8"
          in:fly={{ y: 18, duration: 550, delay: 320 }}
        >
          {#each ["Design Systems", "Agentic AI Workflows", "Data Visualization", "Frontend Leadership"] as pill}
            <span
              class="px-3 py-1 rounded-lg bg-[#15151b]/90 border border-zinc-800 text-xs font-mono text-zinc-300"
            >
              {pill}
            </span>
          {/each}
        </div>

        <div
          class="flex flex-wrap items-center gap-3"
          in:fly={{ y: 18, duration: 550, delay: 380 }}
        >
          <button
            type="button"
            onclick={() => scrollToChapter("skills")}
            class="cursor-pointer inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-primary-500 hover:bg-primary-600 text-white/95 text-sm font-semibold transition-all duration-300 ease-[cubic-bezier(0.4,0,0.2,1)] hover:shadow-[0_0_24px_rgba(99,102,241,0.4)] hover:-translate-y-0.5"
          >
            <span>Explore Capabilities</span>
            <Icon icon="material-symbols:arrow-downward" class="w-4 h-4" />
          </button>

          <a
            href="/Marcello Annicchiarico.pdf"
            download
            class="inline-flex items-center gap-2 px-5 py-3 rounded-xl bg-[#16161c] hover:bg-zinc-800/90 border border-zinc-800 hover:border-zinc-700 text-white text-sm font-semibold transition-all duration-300"
          >
            <Icon
              icon="material-symbols:download"
              class="w-4 h-4 text-primary-400"
            />
            <span>Download CV</span>
          </a>

          <a
            href="https://youtu.be/RaaI-0Jj8vE"
            target="_blank"
            rel="noopener noreferrer"
            class="inline-flex items-center gap-2 px-4 py-3 rounded-xl bg-secondary-500/10 hover:bg-secondary-500/20 border border-secondary-500/25 text-secondary-300 text-sm font-medium transition-all duration-300"
          >
            <Icon icon="mdi:play-circle-outline" class="w-4 h-4" />
            <span>Watch Intro</span>
          </a>
        </div>
      </div>

      <!-- Right: Layered Portrait & Metrics Card -->
      <div
        class="lg:col-span-5"
        in:fly={{ y: 28, duration: 700, delay: 260 }}
      >
        <div
          class="relative rounded-3xl bg-[#141418]/90 backdrop-blur-xl border border-zinc-800/90 p-4 shadow-[0_20px_50px_rgba(0,0,0,0.6)]"
          style:transform="translate3d({pointerX.current * -8}px, {pointerY.current *
            -8}px, 0)"
        >
          <div
            class="relative h-72 sm:h-80 rounded-2xl overflow-hidden mb-4 border border-white/10 group"
          >
            <img
              src="/selfie/marcello-bridge.jpg"
              alt="Marcello Annicchiarico"
              class="w-full h-full object-cover object-[center_38%] transition-transform duration-700 group-hover:scale-105"
            />
            <div
              class="absolute inset-0 bg-gradient-to-t from-[#0a0a0a]/85 via-transparent to-transparent"
            ></div>
            <div class="absolute bottom-3 left-3 right-3 flex items-center justify-between gap-2">
              <div>
                <div class="text-sm font-bold text-white">
                  Marcello Annicchiarico
                </div>
                <div class="text-xs text-zinc-300">
                  Berlin · Barcelona · Remote EU
                </div>
              </div>
              <span
                class="px-2.5 py-1 rounded-full text-[11px] font-mono bg-black/65 backdrop-blur-md border border-white/15 text-secondary-300"
              >
                @marcellokabora
              </span>
            </div>
          </div>

          <div class="grid grid-cols-2 gap-2.5">
            {#each heroStats as stat}
              <div
                class="rounded-xl bg-[#0d0d12] border border-zinc-800/90 p-3 flex items-center gap-3 hover:border-primary-500/35 transition-colors duration-300"
              >
                <div
                  class="w-9 h-9 rounded-lg flex items-center justify-center flex-shrink-0 {stat.accent ===
                  'primary'
                    ? 'bg-primary-500/15 text-primary-400'
                    : 'bg-secondary-500/15 text-secondary-400'}"
                >
                  <Icon icon={stat.icon} class="w-4 h-4" />
                </div>
                <div>
                  <div class="text-lg font-bold text-white leading-none">
                    {stat.value}
                  </div>
                  <div class="text-[11px] text-zinc-400 mt-1">
                    {stat.label}
                  </div>
                </div>
              </div>
            {/each}
          </div>
        </div>
      </div>
    </div>
  </header>

  <!-- =================================================================== -->
  <!-- CONNECTED SECTIONS WITH SCROLL-DRIVEN VERTICAL SPINE                -->
  <!-- =================================================================== -->
  <div bind:this={spineContainerEl} class="relative z-10 max-w-6xl mx-auto px-4 sm:px-6 pb-28">
    <!-- Subtle Continuous Architectural Spine Connecting All Sections on Desktop -->
    <div
      class="hidden xl:block pointer-events-none absolute -left-6 top-6 bottom-28 w-px bg-gradient-to-b from-transparent via-zinc-800 to-transparent"
    >
      <div
        style:height="{spineProgress.current * 100}%"
        class="relative w-full bg-gradient-to-b from-primary-500 via-secondary-400 to-primary-400 shadow-[0_0_14px_rgba(99,102,241,0.85)]"
      >
        {#if spineProgress.current > 0.02 && spineProgress.current < 0.98}
          <span
            class="absolute -bottom-1 left-1/2 -translate-x-1/2 w-2.5 h-2.5 rounded-full bg-secondary-300 shadow-[0_0_12px_rgba(96,165,250,1)]"
          ></span>
        {/if}
      </div>
    </div>

    <!-- Vertical Bridge Connector from Hero -->
    <div class="flex flex-col items-center py-6">
      <div class="w-px h-12 bg-gradient-to-b from-transparent via-primary-500/50 to-secondary-400/60"></div>
      <div class="w-2.5 h-2.5 rounded-full bg-secondary-400/80 shadow-[0_0_12px_rgba(96,165,250,0.8)]"></div>
    </div>

    <!-- ================================================================= -->
    <!-- SECTION 02: CORE CAPABILITIES (#skills)                           -->
    <!-- ================================================================= -->
    <section
      id="skills"
      use:registerSection={"skills"}
      class="relative pt-8 pb-16 scroll-mt-32"
    >
      <!-- Parallax Background Watermark -->
      <div
        class="pointer-events-none select-none hidden md:block absolute -top-4 right-0 font-bold text-8xl lg:text-9xl leading-none tracking-tighter text-white/[0.025]"
        style:transform="translate3d(0, {(sectionOffsets.skills ?? 0) * -36}px, 0)"
      >
        02 / CRAFT
      </div>

      <div
        class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-10 transition-all duration-700 ease-[cubic-bezier(0.22,1,0.36,1)] {revealed.skills
          ? 'opacity-100 translate-y-0'
          : 'opacity-0 translate-y-6'}"
      >
        <div>
          <div class="inline-flex items-center gap-2 text-xs font-mono uppercase tracking-widest text-secondary-400 mb-2">
            <span class="w-6 h-px bg-secondary-400/60"></span>
            <span>02 / Capabilities</span>
          </div>
          <h2 class="text-3xl sm:text-4xl font-bold text-white tracking-tight">
            End-to-End Product Capabilities
          </h2>
        </div>
        <p class="text-sm sm:text-base text-[#a0a0a0] max-w-md">
          Eight interconnected disciplines uniting interface polish, data
          visualization, and resilient cloud architecture.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-4">
        {#each capabilities as cap, i}
          {@const isPrimary = cap.accent === "primary"}
          {@const isDimmed =
            hoveredCapability !== null && hoveredCapability !== cap.num}
          <!-- svelte-ignore a11y_no_static_element_interactions -->
          <div
            onmouseenter={() => (hoveredCapability = cap.num)}
            onmouseleave={() => (hoveredCapability = null)}
            style:transition-delay="{revealed.skills ? 0 : i * 45}ms"
            class="group relative flex flex-col justify-between rounded-2xl bg-[#141418]/90 backdrop-blur-xl border border-zinc-800/90 p-5 sm:p-6 transition-all duration-500 ease-[cubic-bezier(0.22,1,0.36,1)] hover:-translate-y-1.5 {isPrimary
              ? 'hover:border-primary-500/50 hover:shadow-[0_14px_34px_-8px_rgba(99,102,241,0.26)]'
              : 'hover:border-secondary-500/50 hover:shadow-[0_14px_34px_-8px_rgba(59,130,246,0.26)]'} {!revealed.skills
              ? 'opacity-0 translate-y-8'
              : isDimmed
                ? 'lg:opacity-65 translate-y-0'
                : 'opacity-100 translate-y-0'}"
          >
            <div>
              <div class="flex items-center justify-between mb-4">
                <div
                  class="w-10 h-10 rounded-xl flex items-center justify-center border transition-transform duration-300 group-hover:scale-110 {isPrimary
                    ? 'bg-primary-500/15 border-primary-500/30 text-primary-400'
                    : 'bg-secondary-500/15 border-secondary-500/30 text-secondary-400'}"
                >
                  <Icon icon={cap.icon} class="w-5 h-5" />
                </div>
                <span
                  class="font-mono text-xs font-semibold tracking-widest text-zinc-600 group-hover:text-zinc-400 transition-colors"
                >
                  {cap.num}
                </span>
              </div>

              <h3 class="text-lg font-bold text-white mb-2 tracking-tight">
                {cap.title}
              </h3>
              <p class="text-sm text-[#a0a0a0] leading-relaxed mb-4">
                {cap.description}
              </p>
            </div>

            <div class="flex flex-wrap gap-1.5 pt-3 border-t border-white/5">
              {#each cap.tags as tag}
                <span
                  class="px-2 py-0.5 rounded-md text-[11px] font-mono font-medium {isPrimary
                    ? 'bg-primary-500/10 text-primary-300 border border-primary-500/20'
                    : 'bg-secondary-500/10 text-secondary-300 border border-secondary-500/20'}"
                >
                  {tag}
                </span>
              {/each}
            </div>
          </div>
        {/each}
      </div>
    </section>

    <!-- Visual Section Connector -->
    <div class="flex items-center gap-4 py-4">
      <div class="h-px flex-1 bg-gradient-to-r from-transparent via-zinc-800 to-primary-500/30"></div>
      <div class="w-8 h-8 rounded-full bg-[#141418] border border-zinc-800 flex items-center justify-center text-primary-400">
        <Icon icon="mdi:account-group-outline" class="w-4 h-4" />
      </div>
      <div class="h-px flex-1 bg-gradient-to-l from-transparent via-zinc-800 to-secondary-500/30"></div>
    </div>

    <!-- ================================================================= -->
    <!-- SECTION 03: LEADERSHIP & PROCESS (#leadership)                    -->
    <!-- ================================================================= -->
    <section
      id="leadership"
      use:registerSection={"leadership"}
      class="relative pt-12 pb-16 scroll-mt-32"
    >
      <div
        class="pointer-events-none select-none hidden md:block absolute top-2 right-0 font-bold text-8xl lg:text-9xl leading-none tracking-tighter text-white/[0.025]"
        style:transform="translate3d(0, {(sectionOffsets.leadership ?? 0) * -36}px, 0)"
      >
        03 / IMPACT
      </div>

      <div
        class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-10 transition-all duration-700 ease-[cubic-bezier(0.22,1,0.36,1)] {revealed.leadership
          ? 'opacity-100 translate-y-0'
          : 'opacity-0 translate-y-6'}"
      >
        <div>
          <div class="inline-flex items-center gap-2 text-xs font-mono uppercase tracking-widest text-primary-400 mb-2">
            <span class="w-6 h-px bg-primary-400/60"></span>
            <span>03 / Engineering Leadership</span>
          </div>
          <h2 class="text-3xl sm:text-4xl font-bold text-white tracking-tight">
            How I Lead Teams & Evolve Systems
          </h2>
        </div>
        <p class="text-sm sm:text-base text-[#a0a0a0] max-w-md">
          Pragmatic architecture, continuous mentorship, and AI-first team
          workflows that compound delivery speed.
        </p>
      </div>

      <div class="relative">
        <!-- Connecting Horizontal Blueprint Line across the 4 stages on Desktop -->
        <div
          class="hidden lg:block pointer-events-none absolute top-12 left-12 right-12 h-px bg-gradient-to-r from-primary-500/40 via-secondary-400/45 to-primary-500/40"
        ></div>

        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-5">
          {#each leadershipPillars as pillar, i}
            {@const isPrimary = pillar.accent === "primary"}
            <div
              style:transition-delay="{revealed.leadership ? 0 : i * 65}ms"
              class="group relative flex flex-col justify-between rounded-2xl bg-[#141418]/90 backdrop-blur-xl border border-zinc-800/90 p-6 transition-all duration-500 ease-[cubic-bezier(0.22,1,0.36,1)] hover:-translate-y-1.5 {isPrimary
                ? 'hover:border-primary-500/50 hover:shadow-[0_14px_34px_-10px_rgba(99,102,241,0.28)]'
                : 'hover:border-secondary-500/50 hover:shadow-[0_14px_34px_-10px_rgba(59,130,246,0.28)]'} {revealed.leadership
                ? 'opacity-100 translate-y-0'
                : 'opacity-0 translate-y-8'}"
            >
              <div>
                <div class="flex items-center justify-between mb-5">
                  <div
                    class="relative z-10 w-12 h-12 rounded-2xl flex items-center justify-center border transition-all duration-300 group-hover:scale-105 {isPrimary
                      ? 'bg-[#171722] border-primary-500/35 text-primary-400 shadow-[0_0_20px_rgba(99,102,241,0.18)]'
                      : 'bg-[#141c26] border-secondary-500/35 text-secondary-400 shadow-[0_0_20px_rgba(59,130,246,0.18)]'}"
                  >
                    <Icon icon={pillar.icon} class="w-6 h-6" />
                  </div>
                  <span
                    class="px-2.5 py-1 rounded-full text-xs font-mono font-semibold border {isPrimary
                      ? 'bg-primary-500/10 border-primary-500/25 text-primary-300'
                      : 'bg-secondary-500/10 border-secondary-500/25 text-secondary-300'}"
                  >
                    {pillar.metric}
                  </span>
                </div>

                <div class="text-[11px] font-mono uppercase tracking-widest text-zinc-500 mb-1">
                  Stage {pillar.step}
                </div>
                <h3 class="text-xl font-bold text-white mb-2.5 tracking-tight">
                  {pillar.title}
                </h3>
                <p class="text-sm text-[#a0a0a0] leading-relaxed mb-5">
                  {pillar.description}
                </p>
              </div>

              <div class="pt-3.5 border-t border-zinc-800/80 flex items-center justify-between gap-2">
                <span class="text-xs font-medium text-zinc-400 truncate">
                  {pillar.context}
                </span>
                <Icon
                  icon="material-symbols:check-circle-outline"
                  class="w-4 h-4 flex-shrink-0 {isPrimary
                    ? 'text-primary-400'
                    : 'text-secondary-400'}"
                />
              </div>
            </div>
          {/each}
        </div>
      </div>
    </section>

    <!-- Visual Section Connector -->
    <div class="flex items-center gap-4 py-4">
      <div class="h-px flex-1 bg-gradient-to-r from-transparent via-zinc-800 to-secondary-500/30"></div>
      <div class="w-8 h-8 rounded-full bg-[#141418] border border-zinc-800 flex items-center justify-center text-secondary-400">
        <Icon icon="mdi:radar" class="w-4 h-4" />
      </div>
      <div class="h-px flex-1 bg-gradient-to-l from-transparent via-zinc-800 to-primary-500/30"></div>
    </div>

    <!-- ================================================================= -->
    <!-- SECTION 04: TECH STACK & INTERACTIVE RADAR (#tools)               -->
    <!-- ================================================================= -->
    <section
      id="tools"
      use:registerSection={"tools"}
      class="relative pt-12 pb-16 scroll-mt-32"
    >
      <div
        class="pointer-events-none select-none hidden md:block absolute top-2 right-0 font-bold text-8xl lg:text-9xl leading-none tracking-tighter text-white/[0.025]"
        style:transform="translate3d(0, {(sectionOffsets.tools ?? 0) * -36}px, 0)"
      >
        04 / STACK
      </div>

      <div
        class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-8 transition-all duration-700 ease-[cubic-bezier(0.22,1,0.36,1)] {revealed.tools
          ? 'opacity-100 translate-y-0'
          : 'opacity-0 translate-y-6'}"
      >
        <div>
          <div class="inline-flex items-center gap-2 text-xs font-mono uppercase tracking-widest text-secondary-400 mb-2">
            <span class="w-6 h-px bg-secondary-400/60"></span>
            <span>04 / Interactive Tech Radar</span>
          </div>
          <h2 class="text-3xl sm:text-4xl font-bold text-white tracking-tight">
            Tools & Production Ecosystem
          </h2>
        </div>
        <p class="text-sm sm:text-base text-[#a0a0a0] max-w-md">
          Filter by engineering domain or hover any tool to inspect how it fits
          in my workflow.
        </p>
      </div>

      <div
        class="flex flex-col gap-5 transition-all duration-700 ease-[cubic-bezier(0.22,1,0.36,1)] {revealed.tools
          ? 'opacity-100 translate-y-0'
          : 'opacity-0 translate-y-8'}"
      >
        <!-- Category Filter Tabs + Search Input -->
        <div class="flex flex-col xl:flex-row xl:items-center justify-between gap-3">
          <div class="flex flex-wrap gap-2">
            {#each knowledgeCategories as cat}
              {@const isActive =
                !toolSearch.trim() && activeCategoryId === cat.id}
              <button
                type="button"
                onclick={() => selectCategory(cat.id)}
                class="cursor-pointer inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium border transition-all duration-200 {isActive
                  ? 'bg-primary-500/20 border-primary-400/50 text-white shadow-[0_0_20px_rgba(99,102,241,0.22)]'
                  : 'bg-[#141418]/80 border-zinc-800 text-zinc-400 hover:text-white hover:border-zinc-700'}"
              >
                <Icon
                  icon={cat.icon}
                  class="w-4 h-4 {isActive
                    ? 'text-primary-300'
                    : 'text-zinc-500'}"
                />
                <span>{cat.shortLabel}</span>
                <span
                  class="px-1.5 py-0.5 rounded-md text-[10px] font-mono {isActive
                    ? 'bg-primary-500/30 text-primary-200'
                    : 'bg-zinc-800/90 text-zinc-500'}"
                >
                  {cat.items.length}
                </span>
              </button>
            {/each}

            <button
              type="button"
              onclick={() => selectCategory("all")}
              class="cursor-pointer inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-medium border transition-all duration-200 {!toolSearch.trim() &&
              activeCategoryId === 'all'
                ? 'bg-secondary-500/20 border-secondary-400/50 text-white shadow-[0_0_20px_rgba(59,130,246,0.22)]'
                : 'bg-[#141418]/80 border-zinc-800 text-zinc-400 hover:text-white hover:border-zinc-700'}"
            >
              <Icon icon="mdi:apps" class="w-4 h-4" />
              <span>All</span>
              <span class="px-1.5 py-0.5 rounded-md text-[10px] font-mono bg-zinc-800/90 text-zinc-400">
                {items.length}
              </span>
            </button>
          </div>

          <!-- Search Filter -->
          <div class="relative w-full sm:w-72 xl:w-60 flex-shrink-0">
            <Icon
              icon="material-symbols:search"
              class="w-4 h-4 text-zinc-500 absolute left-3.5 top-1/2 -translate-y-1/2 pointer-events-none"
            />
            <input
              type="text"
              bind:value={toolSearch}
              placeholder="Search {items.length} tools..."
              aria-label="Search tools and technologies"
              class="w-full pl-9 pr-8 py-2 bg-[#121216] border border-zinc-800 rounded-xl text-xs sm:text-sm text-white placeholder:text-zinc-500 focus:outline-none focus:border-primary-400 focus:ring-2 focus:ring-primary-500/15 transition-all duration-200"
            />
            {#if toolSearch}
              <button
                type="button"
                onclick={() => (toolSearch = "")}
                aria-label="Clear search"
                class="cursor-pointer absolute right-2.5 top-1/2 -translate-y-1/2 text-zinc-500 hover:text-white"
              >
                <Icon icon="material-symbols:close" class="w-4 h-4" />
              </button>
            {/if}
          </div>
        </div>

        <!-- Grid + Sticky Live Spotlight Inspector -->
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
          <div class="lg:col-span-8 rounded-2xl bg-[#121216]/85 backdrop-blur-xl border border-zinc-800/90 p-4 sm:p-5">
            {#if !toolSearch.trim() && activeCategoryId !== "all"}
              <div class="flex items-center justify-between gap-2 pb-3.5 mb-3.5 border-b border-zinc-800/80">
                <p class="text-xs sm:text-sm text-zinc-400">
                  {activeCategory.description}
                </p>
                <span class="text-xs font-mono text-zinc-500 whitespace-nowrap">
                  {activeCategory.items.length} tools
                </span>
              </div>
            {/if}

            {#if visibleTools.length === 0}
              <div class="h-44 flex flex-col items-center justify-center text-center text-zinc-500">
                <Icon
                  icon="material-symbols:search-off"
                  class="w-8 h-8 mb-2 text-zinc-600"
                />
                <p class="text-sm">No tools matching "{toolSearch}"</p>
              </div>
            {:else}
              <div class="grid grid-cols-2 sm:grid-cols-3 md:grid-cols-4 gap-2.5">
                {#each visibleTools as tool (tool.name)}
                  {@const isSelected = selectedTool?.name === tool.name}
                  <button
                    type="button"
                    onmouseenter={() => (selectedTool = tool)}
                    onclick={() => (selectedTool = tool)}
                    class="cursor-pointer group flex items-center gap-2.5 p-2.5 rounded-xl border text-left transition-all duration-200 {isSelected
                      ? 'bg-primary-500/15 border-primary-400/50 shadow-[0_0_16px_rgba(99,102,241,0.18)] -translate-y-0.5'
                      : 'bg-[#18181d]/80 border-zinc-800/80 hover:border-zinc-700 hover:bg-zinc-800/60'}"
                  >
                    <div
                      class="flex-shrink-0 w-7 h-7 rounded-lg bg-zinc-100 text-zinc-900 flex items-center justify-center p-1 shadow-sm transition-transform duration-200 group-hover:scale-105"
                    >
                      <Icon icon={tool.icon} class="w-full h-full" />
                    </div>
                    <span
                      class="text-xs sm:text-sm font-medium truncate flex-1 {isSelected
                        ? 'text-white font-semibold'
                        : 'text-zinc-300 group-hover:text-white'}"
                    >
                      {tool.title}
                    </span>
                  </button>
                {/each}
              </div>
            {/if}
          </div>

          <!-- Sticky Tool Spotlight Card -->
          <div
            class="lg:col-span-4 lg:sticky lg:top-36 rounded-2xl bg-gradient-to-br from-[#161620] via-[#131318] to-[#111822] border border-zinc-800/90 p-6 flex flex-col justify-between relative overflow-hidden shadow-xl"
          >
            <div
              class="pointer-events-none absolute -top-16 -right-16 w-44 h-44 rounded-full bg-primary-500/15 blur-3xl"
            ></div>

            {#if selectedTool}
              <div class="relative z-10">
                <div class="flex items-start justify-between gap-3 mb-4">
                  <div class="flex items-center gap-3.5">
                    <div
                      class="w-12 h-12 rounded-2xl bg-zinc-100 text-zinc-900 p-2.5 flex items-center justify-center shadow-md flex-shrink-0"
                    >
                      <Icon icon={selectedTool.icon} class="w-full h-full" />
                    </div>
                    <div>
                      <span class="inline-block text-[11px] font-mono uppercase tracking-wider text-secondary-400 mb-0.5">
                        {getToolCategoryLabel(selectedTool.name)}
                      </span>
                      <h3 class="text-xl font-bold text-white leading-tight">
                        {selectedTool.title}
                      </h3>
                    </div>
                  </div>

                  {#if selectedTool.link}
                    <a
                      href={normalizeHref(selectedTool.link)}
                      target="_blank"
                      rel="noopener noreferrer"
                      aria-label="Open {selectedTool.title} website"
                      class="w-9 h-9 rounded-xl bg-white/5 hover:bg-primary-500/20 border border-white/10 hover:border-primary-400/40 flex items-center justify-center text-zinc-400 hover:text-primary-300 transition-all"
                    >
                      <Icon icon="mdi:open-in-new" class="w-4 h-4" />
                    </a>
                  {/if}
                </div>

                <p class="text-sm text-[#a0a0a0] leading-relaxed">
                  {descriptions[selectedTool.name] ??
                    `${selectedTool.title} is part of my production engineering toolkit for building modern, maintainable digital products.`}
                </p>
              </div>

              <div class="relative z-10 mt-6 pt-4 border-t border-white/5 flex items-center justify-between text-xs text-zinc-500">
                <span class="font-mono">
                  {toolSearch.trim()
                    ? `${visibleTools.length} matches`
                    : activeCategoryId === "all"
                      ? `All ${items.length} tools`
                      : `${activeCategory.items.length} in ${activeCategory.shortLabel}`}
                </span>
                {#if selectedTool.link}
                  <a
                    href={normalizeHref(selectedTool.link)}
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-flex items-center gap-1 text-primary-400 hover:text-primary-300 font-medium transition-colors"
                  >
                    <span>Official site</span>
                    <Icon icon="material-symbols:arrow-outward" class="w-3.5 h-3.5" />
                  </a>
                {/if}
              </div>
            {/if}
          </div>
        </div>
      </div>
    </section>

    <!-- Visual Section Connector -->
    <div class="flex items-center gap-4 py-4">
      <div class="h-px flex-1 bg-gradient-to-r from-transparent via-zinc-800 to-primary-500/30"></div>
      <div class="w-8 h-8 rounded-full bg-[#141418] border border-zinc-800 flex items-center justify-center text-primary-400">
        <Icon icon="mdi:verified" class="w-4 h-4" />
      </div>
      <div class="h-px flex-1 bg-gradient-to-l from-transparent via-zinc-800 to-secondary-500/30"></div>
    </div>

    <!-- ================================================================= -->
    <!-- SECTION 05: REFERENCES & CONTINUE EXPLORING (#references)         -->
    <!-- ================================================================= -->
    <section
      id="references"
      use:registerSection={"references"}
      class="relative pt-12 pb-8 scroll-mt-32"
    >
      <div
        class="pointer-events-none select-none hidden md:block absolute top-2 right-0 font-bold text-8xl lg:text-9xl leading-none tracking-tighter text-white/[0.025]"
        style:transform="translate3d(0, {(sectionOffsets.references ?? 0) * -36}px, 0)"
      >
        05 / PROOF
      </div>

      <div
        class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-10 transition-all duration-700 ease-[cubic-bezier(0.22,1,0.36,1)] {revealed.references
          ? 'opacity-100 translate-y-0'
          : 'opacity-0 translate-y-6'}"
      >
        <div>
          <div class="inline-flex items-center gap-2 text-xs font-mono uppercase tracking-widest text-primary-400 mb-2">
            <span class="w-6 h-px bg-primary-400/60"></span>
            <span>05 / Endorsements</span>
          </div>
          <h2 class="text-3xl sm:text-4xl font-bold text-white tracking-tight">
            References & Recommendations
          </h2>
        </div>
        <p class="text-sm sm:text-base text-[#a0a0a0] max-w-md">
          Direct reference letters from leadership teams across fintech, clean
          energy, and travel tech.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-3 gap-5 mb-10">
        {#each recommendations as rec, idx}
          <a
            href={rec.file}
            target="_blank"
            rel="noopener noreferrer"
            style:transition-delay="{revealed.references ? 0 : idx * 70}ms"
            class="group relative flex flex-col justify-between rounded-2xl bg-[#141418]/90 backdrop-blur-xl border border-zinc-800/90 p-6 transition-all duration-500 ease-[cubic-bezier(0.22,1,0.36,1)] hover:-translate-y-1.5 hover:border-primary-500/50 hover:shadow-[0_16px_36px_-10px_rgba(99,102,241,0.28)] overflow-hidden {revealed.references
              ? 'opacity-100 translate-y-0'
              : 'opacity-0 translate-y-8'}"
          >
            <div
              class="pointer-events-none absolute inset-x-0 top-0 h-0.5 bg-gradient-to-r {idx %
                2 ===
              0
                ? 'from-primary-500 via-secondary-400 to-transparent'
                : 'from-secondary-400 via-primary-500 to-transparent'} opacity-60 group-hover:opacity-100 transition-opacity"
            ></div>

            <div>
              <div class="flex items-center justify-between gap-3 mb-4">
                <div class="flex items-center gap-3.5">
                  <div
                    class="w-12 h-12 rounded-xl bg-zinc-900 border border-zinc-800 flex items-center justify-center overflow-hidden p-2 flex-shrink-0"
                  >
                    {#if rec.logo}
                      <img
                        src={rec.logo}
                        alt="{rec.company} logo"
                        class="w-full h-full object-contain"
                      />
                    {:else}
                      <Icon
                        icon="mdi:airplane-takeoff"
                        class="w-6 h-6 text-secondary-400"
                      />
                    {/if}
                  </div>
                  <div>
                    <h3 class="text-lg font-bold text-white leading-tight">
                      {rec.company}
                    </h3>
                    <p class="text-xs text-zinc-500 mt-0.5">{rec.role}</p>
                  </div>
                </div>

                <span
                  class="px-2.5 py-1 rounded-full text-[11px] font-mono font-medium bg-white/5 border border-white/10 text-zinc-300 whitespace-nowrap"
                >
                  {rec.badge}
                </span>
              </div>

              <p class="text-sm text-[#a0a0a0] leading-relaxed">
                {rec.description}
              </p>
            </div>

            <div class="mt-5 pt-4 border-t border-zinc-800/80 flex items-center justify-between">
              <span
                class="inline-flex items-center gap-1.5 text-xs font-semibold uppercase tracking-wider text-secondary-400 group-hover:text-primary-300 transition-colors"
              >
                <Icon
                  icon={rec.type === "pdf"
                    ? "mdi:file-pdf-box"
                    : "mdi:image-outline"}
                  class="w-4 h-4"
                />
                Open {rec.type === "pdf" ? "PDF Letter" : "Image Letter"}
              </span>
              <Icon
                icon="material-symbols:arrow-outward"
                class="w-4 h-4 text-zinc-500 group-hover:text-primary-400 group-hover:translate-x-0.5 group-hover:-translate-y-0.5 transition-all"
              />
            </div>
          </a>
        {/each}
      </div>

      <!-- Cohesive Next-Steps Bridge Card -->
      <div
        class="rounded-2xl bg-gradient-to-r from-primary-950/60 via-[#14141c] to-secondary-950/60 border border-primary-500/25 p-6 sm:p-8 flex flex-col lg:flex-row items-start lg:items-center justify-between gap-6 transition-all duration-700 ease-[cubic-bezier(0.22,1,0.36,1)] {revealed.references
          ? 'opacity-100 translate-y-0'
          : 'opacity-0 translate-y-8'}"
      >
        <div>
          <div class="inline-flex items-center gap-2 text-xs font-mono uppercase tracking-widest text-secondary-400 mb-1.5">
            <span class="w-2 h-2 rounded-full bg-secondary-400 animate-pulse"
            ></span>
            Continue Exploring
          </div>
          <h3 class="text-xl sm:text-2xl font-bold text-white tracking-tight">
            Ready to see these capabilities in production?
          </h3>
          <p class="text-sm text-zinc-400 mt-1">
            Browse shipped case studies, explore my interactive career timeline,
            or start a conversation.
          </p>
        </div>

        <div class="flex flex-wrap gap-3 flex-shrink-0">
          <a
            href="/projects"
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-primary-500 hover:bg-primary-600 text-white/95 text-sm font-semibold transition-all duration-300 hover:shadow-[0_0_22px_rgba(99,102,241,0.4)] hover:-translate-y-0.5"
          >
            <span>View Projects</span>
            <Icon icon="material-symbols:arrow-forward" class="w-4 h-4" />
          </a>
          <a
            href="/career"
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-white/5 hover:bg-white/10 border border-zinc-700 hover:border-zinc-500 text-white text-sm font-semibold transition-all duration-300"
          >
            <span>Career Timeline</span>
          </a>
          <a
            href="/contact"
            class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-secondary-500/15 hover:bg-secondary-500/25 border border-secondary-400/30 text-secondary-300 text-sm font-semibold transition-all duration-300"
          >
            <Icon icon="material-symbols:mail-outline" class="w-4 h-4" />
            <span>Get in Touch</span>
          </a>
        </div>
      </div>
    </section>
  </div>

  <!-- Unified Floating Glass Chapter Dock (Desktop & Mobile) -->
  <div class="fixed bottom-4 sm:bottom-5 inset-x-3 sm:inset-x-auto sm:left-1/2 sm:-translate-x-1/2 z-40 pointer-events-none flex justify-center">
    <nav
      aria-label="About page sections"
      class="pointer-events-auto flex items-center justify-between sm:justify-center gap-1 sm:gap-1.5 p-1.5 sm:px-2.5 sm:py-2 rounded-2xl sm:rounded-full bg-[#111116]/90 backdrop-blur-xl border border-zinc-800/90 shadow-[0_14px_40px_rgba(0,0,0,0.65)] overflow-x-auto max-w-full"
    >
      {#each chapters as chapter}
        {@const isCurrent = activeChapterId === chapter.id}
        <button
          type="button"
          onclick={() => scrollToChapter(chapter.id)}
          class="cursor-pointer whitespace-nowrap px-2.5 sm:px-4 py-1.5 rounded-xl sm:rounded-full text-[11px] sm:text-xs font-medium flex items-center justify-center gap-1.5 sm:gap-2 transition-all duration-300 {isCurrent
            ? 'bg-gradient-to-r from-primary-500 to-secondary-500 text-white shadow-[0_0_18px_rgba(99,102,241,0.45)]'
            : 'text-zinc-400 hover:text-white hover:bg-white/5'}"
        >
          <span class="hidden sm:inline font-mono text-[10px] opacity-75">{chapter.num}</span>
          <Icon icon={chapter.icon} class="sm:hidden w-3.5 h-3.5 flex-shrink-0" />
          <span>{chapter.label}</span>
        </button>
      {/each}

      <div class="hidden md:flex items-center pl-2.5 pr-2 border-l border-zinc-800">
        <span class="font-mono text-[11px] text-zinc-400 w-9 text-right">
          {Math.round(pageProgress.current * 100)}%
        </span>
      </div>
    </nav>
  </div>
</div>
