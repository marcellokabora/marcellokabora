<script lang="ts">
  import { signInWithEmailAndPassword, signOut, type User } from "firebase/auth";
  import { auth } from "$lib/config/firebase";
  import { onMount } from "svelte";
  import { fade, fly } from "svelte/transition";
  import { cubicOut } from "svelte/easing";
  import Icon from "@iconify/svelte";
  import MetaTags from "$lib/components/MetaTags.svelte";

  let email = $state("");
  let password = $state("");
  let showPassword = $state(false);
  let loading = $state(false);
  let authReady = $state(false);
  let error = $state("");
  let user = $state<User | null>(null);

  onMount(() => {
    const unsubscribe = auth.onAuthStateChanged((firebaseUser) => {
      user = firebaseUser;
      authReady = true;
    });

    return unsubscribe;
  });

  async function handleLogin(event: SubmitEvent) {
    event.preventDefault();
    if (!email.trim() || !password) {
      error = "Please enter both email and password.";
      return;
    }

    loading = true;
    error = "";

    try {
      await signInWithEmailAndPassword(auth, email.trim(), password);
      password = "";
    } catch {
      error = "Invalid email or password. Please try again.";
    } finally {
      loading = false;
    }
  }

  async function handleSignOut() {
    try {
      await signOut(auth);
    } catch (err: any) {
      error = err?.message || "Could not sign out.";
    }
  }
</script>

<MetaTags
  title="Admin Sign In | Marcello Annicchiarico"
  url="https://marcellokabora.com/login"
/>

<section
  class="relative min-h-screen flex items-center justify-center overflow-hidden bg-neutral-950 px-4 pt-28 pb-16 sm:px-6"
>
  <!-- Ambient Background Layers -->
  <div
    class="pointer-events-none absolute -top-32 -left-24 w-[480px] h-[480px] rounded-full bg-primary-600/20 blur-[140px]"
  ></div>
  <div
    class="pointer-events-none absolute -bottom-32 -right-24 w-[520px] h-[520px] rounded-full bg-secondary-600/15 blur-[150px]"
  ></div>
  <div
    class="pointer-events-none absolute inset-0 opacity-[0.18]"
    style="background-image: radial-gradient(rgba(255,255,255,0.14) 1px, transparent 1px); background-size: 28px 28px; mask-image: radial-gradient(ellipse 65% 60% at 50% 45%, black 30%, transparent 100%);"
  ></div>

  <div
    in:fly={{ y: 24, duration: 600, easing: cubicOut }}
    class="relative z-10 w-full max-w-[420px]"
  >
    <!-- Glass Card -->
    <div
      class="relative overflow-hidden rounded-3xl bg-[#0e0e14]/85 backdrop-blur-2xl border border-white/[0.09] shadow-[0_24px_80px_rgba(0,0,0,0.7)]"
    >
      <!-- Top Accent Hairline -->
      <div
        class="pointer-events-none absolute inset-x-0 top-0 h-px bg-gradient-to-r from-transparent via-primary-400/60 to-transparent"
      ></div>
      <!-- Subtle Inner Top Glow -->
      <div
        class="pointer-events-none absolute -top-24 left-1/2 -translate-x-1/2 w-64 h-40 rounded-full bg-primary-500/15 blur-3xl"
      ></div>

      <div class="relative p-7 sm:p-9">
        <!-- Brand Header -->
        <div class="flex flex-col items-center text-center mb-8">
          <div
            class="mb-4 flex h-14 w-14 items-center justify-center rounded-2xl bg-black/80 border border-white/[0.12] shadow-[0_0_32px_rgba(99,102,241,0.22)]"
          >
            <img src="/icon/mk.svg" alt="MK" class="h-8 w-auto" />
          </div>

          <span
            class="inline-flex items-center gap-1.5 px-3 py-1 mb-3 rounded-full text-[11px] font-mono uppercase tracking-[0.18em] bg-primary-500/12 border border-primary-400/25 text-primary-300"
          >
            <Icon
              icon={user
                ? "material-symbols:verified-user-outline"
                : "material-symbols:lock-outline"}
              class="w-3.5 h-3.5"
            />
            {user ? "Session Active" : "Admin Portal"}
          </span>

          <h1
            class="text-2xl sm:text-3xl font-bold tracking-tight bg-clip-text text-transparent bg-gradient-to-b from-white via-zinc-100 to-zinc-400"
          >
            {user ? "Welcome back" : "Sign in"}
          </h1>
          <p class="mt-1.5 text-sm text-zinc-400 max-w-xs">
            {user
              ? "You have full access to manage projects and portfolio entries."
              : "Authenticate to create and edit portfolio projects."}
          </p>
        </div>

        {#if !authReady}
          <div class="flex flex-col items-center justify-center py-8 gap-3">
            <div
              class="w-7 h-7 rounded-full border-2 border-primary-400/30 border-t-primary-400 animate-spin"
            ></div>
            <span class="text-xs font-mono text-zinc-500 uppercase tracking-widest">
              Checking session
            </span>
          </div>
        {:else if user}
          <!-- Authenticated View -->
          <div in:fade={{ duration: 250 }} class="space-y-5">
            <div
              class="flex items-center gap-3.5 p-3.5 rounded-2xl bg-white/[0.03] border border-white/[0.08]"
            >
              <div
                class="flex h-10 w-10 shrink-0 items-center justify-center rounded-xl bg-emerald-500/15 border border-emerald-400/30 text-emerald-300"
              >
                <Icon icon="material-symbols:account-circle" class="w-5 h-5" />
              </div>
              <div class="min-w-0 flex-1">
                <div class="flex items-center gap-1.5">
                  <span class="h-1.5 w-1.5 rounded-full bg-emerald-400 animate-pulse"></span>
                  <span class="text-[11px] font-mono uppercase tracking-wider text-zinc-400">
                    Signed in as
                  </span>
                </div>
                <p class="text-sm font-medium text-white truncate mt-0.5">
                  {user.email}
                </p>
              </div>
            </div>

            <div class="grid grid-cols-2 gap-2.5">
              <a
                href="/projects"
                class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl text-sm font-medium text-white bg-white/[0.06] hover:bg-white/[0.11] border border-white/[0.1] transition-all duration-200"
              >
                <Icon icon="mdi:layers-triple-outline" class="w-4 h-4 text-primary-300" />
                <span>Projects</span>
              </a>
              <a
                href="/"
                class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl text-sm font-medium text-white bg-white/[0.06] hover:bg-white/[0.11] border border-white/[0.1] transition-all duration-200"
              >
                <Icon icon="mdi:home-variant-outline" class="w-4 h-4 text-secondary-400" />
                <span>Home</span>
              </a>
            </div>

            <button
              type="button"
              onclick={handleSignOut}
              class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-xl text-sm font-medium text-red-300 hover:text-red-200 bg-red-500/10 hover:bg-red-500/20 border border-red-500/25 hover:border-red-400/40 transition-all duration-200 active:scale-[0.99] cursor-pointer"
            >
              <Icon icon="material-symbols:logout" class="w-4 h-4" />
              <span>Sign Out</span>
            </button>
          </div>
        {:else}
          <!-- Login Form -->
          <form onsubmit={handleLogin} class="space-y-4">
            <div>
              <label
                for="email"
                class="block text-xs font-medium uppercase tracking-wider text-zinc-400 mb-2"
              >
                Email
              </label>
              <div class="relative group">
                <span
                  class="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-3.5 text-zinc-500 group-focus-within:text-primary-400 transition-colors"
                >
                  <Icon icon="material-symbols:mail-outline" class="w-4 h-4" />
                </span>
                <input
                  id="email"
                  type="email"
                  autocomplete="email"
                  bind:value={email}
                  required
                  placeholder="name@example.com"
                  class="w-full pl-10 pr-4 py-3 rounded-xl text-sm text-white placeholder:text-zinc-500 bg-white/[0.03] border border-white/[0.1] hover:border-white/[0.18] focus:bg-white/[0.05] focus:border-primary-400/70 focus:ring-2 focus:ring-primary-500/25 transition-all duration-200"
                />
              </div>
            </div>

            <div>
              <label
                for="password"
                class="block text-xs font-medium uppercase tracking-wider text-zinc-400 mb-2"
              >
                Password
              </label>
              <div class="relative group">
                <span
                  class="pointer-events-none absolute inset-y-0 left-0 flex items-center pl-3.5 text-zinc-500 group-focus-within:text-primary-400 transition-colors"
                >
                  <Icon icon="material-symbols:key-outline" class="w-4 h-4" />
                </span>
                <input
                  id="password"
                  type={showPassword ? "text" : "password"}
                  autocomplete="current-password"
                  bind:value={password}
                  required
                  placeholder="Enter your password"
                  class="w-full pl-10 pr-11 py-3 rounded-xl text-sm text-white placeholder:text-zinc-500 bg-white/[0.03] border border-white/[0.1] hover:border-white/[0.18] focus:bg-white/[0.05] focus:border-primary-400/70 focus:ring-2 focus:ring-primary-500/25 transition-all duration-200"
                />
                <button
                  type="button"
                  onclick={() => (showPassword = !showPassword)}
                  aria-label={showPassword ? "Hide password" : "Show password"}
                  class="absolute inset-y-0 right-0 flex items-center pr-3.5 text-zinc-500 hover:text-zinc-200 transition-colors cursor-pointer"
                >
                  <Icon
                    icon={showPassword
                      ? "material-symbols:visibility-off-outline"
                      : "material-symbols:visibility-outline"}
                    class="w-4 h-4"
                  />
                </button>
              </div>
            </div>

            {#if error}
              <div
                in:fade={{ duration: 180 }}
                role="alert"
                class="flex items-start gap-2.5 px-3.5 py-3 rounded-xl bg-red-500/10 border border-red-500/25 text-red-300 text-xs leading-relaxed"
              >
                <Icon
                  icon="material-symbols:error-outline"
                  class="w-4 h-4 shrink-0 mt-0.5 text-red-400"
                />
                <span>{error}</span>
              </div>
            {/if}

            <button
              type="submit"
              disabled={loading}
              class="mt-2 w-full inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl text-sm font-semibold text-white bg-gradient-to-r from-primary-500 to-primary-600 hover:from-primary-400 hover:to-primary-600 disabled:opacity-50 disabled:cursor-not-allowed shadow-[0_8px_28px_rgba(99,102,241,0.35)] hover:shadow-[0_12px_36px_rgba(99,102,241,0.5)] active:scale-[0.99] transition-all duration-200 cursor-pointer"
            >
              {#if loading}
                <span
                  class="w-4 h-4 rounded-full border-2 border-white/30 border-t-white animate-spin"
                ></span>
                <span>Signing in...</span>
              {:else}
                <span>Sign In</span>
                <Icon icon="material-symbols:arrow-forward" class="w-4 h-4" />
              {/if}
            </button>
          </form>
        {/if}
      </div>
    </div>

    <!-- Subtle Back Link -->
    <div class="mt-6 text-center">
      <a
        href="/"
        class="inline-flex items-center gap-1.5 text-xs font-medium text-zinc-500 hover:text-zinc-200 transition-colors duration-200"
      >
        <Icon icon="material-symbols:arrow-back" class="w-3.5 h-3.5" />
        <span>Back to portfolio</span>
      </a>
    </div>
  </div>
</section>
