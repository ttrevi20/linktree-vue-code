<script setup>
import { ref } from 'vue'
import LinkCard from '@/components/LinkCard.vue'
const profile = ref({
  name: 'Rodolfo Roman',
  slogan: 'Full Stack Developer and Teacher',
  avater:
  'https://api.dicebear.com/9.x/bottts-neutral/svg?scale=100'
})

</script>

<template>
  <main class="flex min-h-screen flex-col items-center px-4 py-8">
    <!--Profile Header-->>
    <div class="mb-8 flex flex-col items-center text-center">
      <div class="mb-4 h-24 w-24 overflow rounded-full border-4 boarder-green-400 shadow-lg shodow-green-500/20">
      <img 
      :src="profile,avatar" 
      :alt="profile.name"
      class="h-full w-full object-cover"
      />
      </div>
      <h1 class ="font-display mb-2 text-2xl font-bold text-white"> {{profile.name}} </h1>
      <p class="max-w-xs text-gray-300 sm:text-lg">{{ profile.slogan }}</p>
      </div>
  </main>
</template>
