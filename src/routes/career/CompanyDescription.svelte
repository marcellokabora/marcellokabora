<script lang="ts">
  let { company }: { company: { name: string } } = $props();

  const linkClass =
    "text-secondary-400 hover:text-primary-300 font-medium underline decoration-secondary-400/40 hover:decoration-primary-300 underline-offset-4 transition-colors duration-200";
</script>

{#if company.name === "Pasiona"}
  <p class="text-zinc-300 text-sm md:text-base leading-relaxed">
    Starting 23 November 2026, my focus at Pasiona is making Design Systems
    accessible to AI coding assistants. The role includes building MCP servers,
    creating reusable AI instructions, packaging developer tools, and helping
    teams improve their workflows through documentation and feedback.
  </p>
{:else if company.name === "Eva Global"}
  <p class="text-zinc-300 text-sm md:text-base leading-relaxed">
    As Senior Frontend Developer at
    <a
      href="https://evaglobal.com"
      target="_blank"
      rel="noopener noreferrer"
      class={linkClass}>Eva Global</a
    >, I owned the Angular Material UI library architecture for an eMobility
    platform managing electric vehicle charger infrastructure across multiple
    product teams. I built and maintained the shared UI component library with
    Storybook, driving UX improvements including the
    <a href="/project/heatmap/" class={linkClass}>Heatmap</a>
    and
    <a href="/project/monitoring/" class={linkClass}>Monitoring</a> features — establishing
    reusable patterns adopted across teams and accelerating feature delivery.
  </p>
{:else if company.name === "Fast Track"}
  <p class="text-zinc-300 text-sm md:text-base leading-relaxed">
    As Frontend AI Leader at Fast Track, I led a team of 3 in unifying a
    fragmented Vue, Nuxt, and Svelte codebase into a
    <strong class="font-semibold text-white">Turborepo</strong>
    monorepo, while defining AI agent protocols for team-wide GitHub Copilot adoption
    and establishing the Design System documentation. I architected the Figma-to-code
    pipeline for the
    <a href="/project/ticket-monorepo/" class={linkClass}>Ticket App</a>,
    implemented MCP protocols for frontend-backend connectivity, and set the AI
    integration guidelines the team continues to use.
  </p>
{:else if company.name.toLowerCase() === "fit-m8"}
  <p class="text-zinc-300 text-sm md:text-base leading-relaxed">
    <a
      href="https://plyrpro.com"
      target="_blank"
      rel="noopener noreferrer"
      class={linkClass}>FIT-M8</a
    >
    eliminates the friction of discovering local workout buddies, personal trainers,
    and sports-minded matches through a hyper-filtered, location-based social app.
    Explore the
    <a
      href="https://plyrpro.com/pitch"
      target="_blank"
      rel="noopener noreferrer"
      class={linkClass}>pitch</a
    >.
  </p>
{:else if company.name === "7echno"}
  <p class="text-zinc-300 text-sm md:text-base leading-relaxed">
    <a
      href="https://7echno.com"
      target="_blank"
      rel="noopener noreferrer"
      class={linkClass}>7echno</a
    >
    is an AI-powered streaming platform that acts as a dynamic ecosystem for artists,
    venues, and labels in the techno music scene. It uses AI for intelligent matching,
    personalized recommendations, and data-driven insights, fostering connection,
    collaboration, and growth within the community. Explore the
    <a
      href="https://7echno.com/pitch"
      target="_blank"
      rel="noopener noreferrer"
      class={linkClass}>pitch</a
    >
    or follow the latest updates on the
    <a
      href="https://7echno.com/changelog"
      target="_blank"
      rel="noopener noreferrer"
      class={linkClass}>changelog</a
    >.
  </p>
{:else if company.name === "Linus"}
  <p class="text-zinc-300 text-sm md:text-base leading-relaxed">
    <a
      href="https://linus-finance.com"
      target="_blank"
      rel="noopener noreferrer"
      class={linkClass}>LINUS Finance</a
    >
    is one of the leaders in Real Estate in Germany, combining technology and expertise
    to give co-investors access to high-quality investments through a digital platform.
    I worked with the core team rebuilding the new UI, built the main
    <a href="/project/linus-product" class={linkClass}>Product</a>
    templates using Builder.io and React.js, and delivered high-converting landing
    pages for the
    <a href="/project/linus-marketing" class={linkClass}>Marketing</a>
    team.
  </p>
{:else if company.name === "Buildingminds"}
  <p class="text-zinc-300 text-sm md:text-base leading-relaxed">
    At
    <a
      href="https://buildingminds.com"
      target="_blank"
      rel="noopener noreferrer"
      class={linkClass}>BuildingMinds</a
    >, I drove frontend standardization across an enterprise Angular platform
    built on Microsoft Azure. Leading a team of 3, I migrated legacy UI into a
    shared
    <a href="/project/uicomponents" class={linkClass}>UI Library</a> and built
    the
    <a href="/project/appmanager" class={linkClass}>App Management</a> module. I mentored
    2 developers on Angular architecture, Redux state management, and Jest testing
    — unifying frontend patterns across multiple teams and reducing code duplication.
  </p>
{:else if company.name === "Yukkalab"}
  <p class="text-zinc-300 text-sm md:text-base leading-relaxed">
    As frontend owner at
    <a
      href="https://yukkalab.com"
      target="_blank"
      rel="noopener noreferrer"
      class={linkClass}>YUKKALab</a
    >, I led the migration to Angular with Material Design and owned the data
    visualization architecture for a news analytics platform surfacing market
    sentiment ahead of stock movements. I designed and built advanced
    interactive visualizations using
    <strong class="font-semibold text-white">D3.js</strong>
    and
    <strong class="font-semibold text-white">Highcharts</strong> — including the
    <a href="/project/chartmap" class={linkClass}>Chartmap</a>,
    <a href="/project/network" class={linkClass}>Network</a>, and
    <a href="/project/signals" class={linkClass}>Signals</a> modules — translating
    complex algorithmic data into actionable financial insights.
  </p>
{:else if company.name === "Smava"}
  <p class="text-zinc-300 text-sm md:text-base leading-relaxed">
    <a
      href="https://www.smava.de/"
      target="_blank"
      rel="noopener noreferrer"
      class={linkClass}>Smava</a
    >
    provides one of Germany's leading online credit comparison platforms across more
    than 50 partner banks. As Frontend Developer, I helped build the new
    <a href="/project/smava" class={linkClass}>Homepage</a>, converting designs
    into a responsive production web application with HTML, CSS, JavaScript,
    interactive animations, and responsive marketing email campaign templates.
  </p>
{:else if company.name === "Tang Lang"}
  <p class="text-zinc-300 text-sm md:text-base leading-relaxed">
    <a
      href="http://www.tanglangviaggi.it/"
      target="_blank"
      rel="noopener noreferrer"
      class={linkClass}>Tang Lang Viaggi</a
    >
    organizes bus travel to major European festivals and events across 50+ destinations.
    As Full Stack Developer, I built 6 tailored event websites featuring multi-step
    traveler, pickup, and payment booking flows — including
    <a href="/project/oktoberfest" class={linkClass}>Oktoberfest</a>,
    <a href="/project/iaa" class={linkClass}>IAA</a>, and
    <a href="/project/christmas" class={linkClass}>Christmas Markets</a> — working
    both on-site in Italy and remotely from Berlin.
  </p>
{:else if company.name === "Maggiolino"}
  <p class="text-zinc-300 text-sm md:text-base leading-relaxed">
    <a
      href="http://libreriamaggiolino.com/"
      target="_blank"
      rel="noopener noreferrer"
      class={linkClass}>Maggiolino</a
    >
    was an online bookstore built from scratch using Bootstrap, PHP, MySQL, jQuery,
    and PayPal checkout, featuring an expandable catalog browser inspired by Google
    Images.
  </p>
{:else if company.name === "Annunci Animali"}
  <p class="text-zinc-300 text-sm md:text-base leading-relaxed">
    <a
      href="https://www.annuncianimali.it/"
      target="_blank"
      rel="noopener noreferrer"
      class={linkClass}>Annunci Animali</a
    >
    is one of Italy's largest pet adoption and marketplace platforms. As Frontend
    Designer for over a year, I designed the homepage, core landing pages, and brand
    marketing collateral.
  </p>
{:else if company.name === "Airesis"}
  <p class="text-zinc-300 text-sm md:text-base leading-relaxed">
    <a href="/project/airesis" class={linkClass}>Airesis</a>
    is an open-source e-democracy platform enabling communities to deliberate, propose
    initiatives, and vote transparently. As UI/UX Designer, I designed the navigation
    system and discussion dashboard layouts to surface key civic information and deadlines
    clearly.
  </p>
{/if}
