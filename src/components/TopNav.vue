<script setup>
import { RouterLink, RouterView } from "vue-router";
</script>
<template>
  <div>
    <nav
      class="bg-gradient-to-r from-color-a-1 to-color-a-2 shadow-lg border-gray-200 px-4 sm:px-6 py-4 sticky top-0 z-50 backdrop-blur-sm bg-opacity-95"
    >
      <div
        class="container flex flex-wrap items-center justify-between mx-auto"
      >
        <RouterLink to="/" class="flex items-center group">
          <!-- Logo Icon -->
          <div class="w-10 h-10 bg-white/20 rounded-xl flex items-center justify-center mr-3 group-hover:bg-white/30 transition-all duration-300">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-6 h-6 text-color-2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.042A8.967 8.967 0 006 3.75c-1.052 0-2.062.18-3 .512v14.25A8.987 8.987 0 016 18c2.305 0 4.408.867 6 2.292m0-14.25a8.966 8.966 0 016-2.292c1.052 0 2.062.18 3 .512v14.25A8.987 8.987 0 0018 18a8.967 8.967 0 00-6 2.292m0-14.25v14.25" />
            </svg>
          </div>
          <div>
            <span
              class="self-center text-lg sm:text-xl font-bold whitespace-nowrap text-color-2 tracking-tight"
              >E-Quran Lite</span>
            <p class="text-xs text-color-2/80 hidden sm:block">Read & Listen</p>
          </div>
        </RouterLink>
        
        <!-- Right side actions -->
        <div class="flex items-center gap-2 sm:gap-4">
          <button class="w-9 h-9 sm:w-10 sm:h-10 bg-white/20 hover:bg-white/30 rounded-xl flex items-center justify-center transition-all duration-300">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-5 h-5 text-color-2">
              <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-5.197-5.197m0 0A7.5 7.5 0 105.196 5.196a7.5 7.5 0 0010.607 10.607z" />
            </svg>
          </button>
        </div>
      </div>
    </nav>
  </div>
</template>

<style scoped>
nav a.router-link-exact-active {
  color: #fff;
}
</style>
