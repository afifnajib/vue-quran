<script setup>
import { RouterLink, RouterView } from "vue-router";
</script>
<template>
  <div>
    <nav
      class="w-full z-50 flex shrink-0 grow-0 justify-around gap-2 sm:gap-4 border-t border-gray-200 bg-white/80 p-2 sm:p-2.5 shadow-2xl backdrop-blur-xl dark:border-gray-200 dark:bg-white/80 fixed bottom-0 min-h-[auto] min-w-[64px] rounded-t-2xl"
    >
      <RouterLink
        to="/"
        class="flex aspect-square min-h-[32px] w-14 sm:w-16 flex-col items-center justify-center gap-1 rounded-xl p-1.5 color-custom-1 hover:bg-custom-4/50 dark:color-custom-1 dark:hover:bg-custom-4/50 transition-all duration-300"
      >
        <!-- HeroIcon - User -->
        <svg
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
          stroke-width="1.5"
          stroke="currentColor"
          class="w-5 h-5 sm:w-6 sm:h-6 shrink-0"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M15.75 6a3.75 3.75 0 11-7.5 0 3.75 3.75 0 017.5 0zM4.501 20.118a7.5 7.5 0 0114.998 0A17.933 17.933 0 0112 21.75c-2.676 0-5.216-.584-7.499-1.632z"
          />
        </svg>

        <small class="text-center text-[10px] sm:text-xs font-medium"> Profile </small>
      </RouterLink>

      <RouterLink
        to="/surah"
        class="flex aspect-square min-h-[32px] w-14 sm:w-16 flex-col items-center justify-center gap-1 rounded-xl p-1.5 color-custom-1 hover:bg-custom-4/50 dark:color-custom-1 dark:hover:bg-custom-4/50 transition-all duration-300"
      >
        <!-- HeroIcon - Chart Bar -->
        <svg
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
          stroke-width="1.5"
          stroke="currentColor"
          class="w-5 h-5 sm:w-6 sm:h-6 shrink-0"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M3 13.125C3 12.504 3.504 12 4.125 12h2.25c.621 0 1.125.504 1.125 1.125v6.75C7.5 20.496 6.996 21 6.375 21h-2.25A1.125 1.125 0 013 19.875v-6.75zM9.75 8.625c0-.621.504-1.125 1.125-1.125h2.25c.621 0 1.125.504 1.125 1.125v11.25c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V8.625zM16.5 4.125c0-.621.504-1.125 1.125-1.125h2.25C20.496 3 21 3.504 21 4.125v15.75c0 .621-.504 1.125-1.125 1.125h-2.25a1.125 1.125 0 01-1.125-1.125V4.125z"
          />
        </svg>

        <small class="text-center text-[10px] sm:text-xs font-medium"> Surah </small>
      </RouterLink>

      <a
        href="#settings"
        class="flex aspect-square min-h-[32px] w-14 sm:w-16 flex-col items-center justify-center gap-1 rounded-xl p-1.5 text-gray-700 hover:bg-gray-100/50 dark:text-gray-400 dark:hover:bg-slate-800/50 transition-all duration-300"
      >
        <!-- HeroIcon - Cog-6-tooth -->
        <svg
          xmlns="http://www.w3.org/2000/svg"
          fill="none"
          viewBox="0 0 24 24"
          stroke-width="1.5"
          stroke="currentColor"
          class="w-5 h-5 sm:w-6 sm:h-6 shrink-0"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M9.594 3.94c.09-.542.56-.94 1.11-.94h2.593c.55 0 1.02.398 1.11.94l.213 1.281c.063.374.313.686.645.87.074.04.147.083.22.127.324.196.72.257 1.075.124l1.217-.456a1.125 1.125 0 011.37.49l1.296 2.247a1.125 1.125 0 01-.26 1.431l-1.003.827c-.293.24-.438.613-.431.992a6.759 6.759 0 010 .255c-.007.378.138.75.43.99l1.005.828c.424.35.534.954.26 1.43l-1.298 2.247a1.125 1.125 0 01-1.369.491l-1.217-.456c-.355-.133-.75-.072-1.076.124a6.57 6.57 0 01-.22.128c-.331.183-.581.495-.644.869l-.213 1.28c-.09.543-.56.941-1.11.941h-2.594c-.55 0-1.02-.398-1.11-.94l-.213-1.281c-.062-.374-.312-.686-.644-.87a6.52 6.52 0 01-.22-.127c-.325-.196-.72-.257-1.076-.124l-1.217.456a1.125 1.125 0 01-1.369-.49l-1.297-2.247a1.125 1.125 0 01.26-1.431l1.004-.827c.292-.24.437-.613.43-.992a6.932 6.932 0 010-.255c.007-.378-.138-.75-.43-.99l-1.004-.828a1.125 1.125 0 01-.26-1.43l1.297-2.247a1.125 1.125 0 011.37-.491l1.216.456c.356.133.751.072 1.076-.124.072-.044.146-.087.22-.128.332-.183.582-.495.644-.869l.214-1.281z"
          />
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"
          />
        </svg>

        <small class="text-center text-[10px] sm:text-xs font-medium"> Settings </small>
      </a>
    </nav>
    <RouterView />
  </div>
</template>
<style scoped>
nav a.router-link-exact-active {
  background: linear-gradient(135deg, #4a55a2 0%, #655DBB 100%) !important;
  color: #ffffff !important;
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(74, 85, 162, 0.3);
}

nav a.router-link-exact-active:hover {
  background: linear-gradient(135deg, #655DBB 0%, #4a55a2 100%) !important;
  color: #ffffff !important;
  transform: translateY(-4px);
}
</style>
