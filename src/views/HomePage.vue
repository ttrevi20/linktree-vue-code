<script setup>
import { ref } from 'vue'
import LinkCard from '@/components/LinkCard.vue'
const profile = ref({
  name: 'Tamisha Trevino',
  slogan: 'Tech Support and Student',
  avatar:
  'https://api.dicebear.com/9.x/lorelei/svg?backgroundType=gradientLinear&backgroundRotation=0,360,-10,-20,-30,-40,-50,-60,40,50,70&beard[]&eyebrows=variant02,variant03,variant04,variant05,variant06,variant07,variant08,variant09,variant10,variant11,variant12,variant13&eyes=variant02,variant04,variant06,variant08,variant09,variant10,variant11,variant12,variant14,variant17,variant20,variant21,variant23,variant24&glasses=variant01,variant03,variant04,variant05&glassesProbability=50&hair=variant13,variant14,variant18,variant21,variant23,variant24,variant26,variant31,variant35,variant38,variant42,variant45,variant46&mouth=happy01,happy02,happy03,happy04,happy05,happy06,happy14,happy18,sad01&nose=variant02,variant03,variant04,variant05,variant06,variant01&backgroundColor=c0aede,ffd5dc,b6e3f4,d1d4f9&seed=Brooklynn',
  link: [
    {
      id: 1,
      title: 'GitHub',
      url: 'https://github.com/ttrevi20',
      icon: 'code',
      description: 'Check out my projects',
    },
    {
      id: 2,
      title: 'Linkedin',
      url: 'https://www.linkedin.com/in/tamisha-t-a80678134/',
      icon: 'briefcase',
      description: 'Connect with me professionally',
    },
    {
      id: 3,
      title: 'Expense Splitter',
      url: 'https://expense-splitter-vue.5500.workers.dev/',
      icon: 'receipt',
      description: 'Need to split you Check with Friends',
    },
    {
      id: 4,
      title: 'Anime Roulette Machine',
      url: 'https://anime-roulette-machine.5500.workers.dev/',
      icon: 'roulette',
      description: 'Check out my Anime spinner to find random animes to watch',
    }
  ]
})

</script>

<template>
  <main class="flex min-h-screen flex-col items-center px-4 py-8">
    <!--Profile Header-->
    <div class="mb-8 flex flex-col items-center text-center">
      <div class="mb-4 h-24 w-24 overflow-hidden rounded-full border-4 border-indigo-400 shadow-lg shadow-purple-500/20">
        <img
          :src="profile.avatar"
          :alt="profile.name"
          class="h-full w-full object-cover"
        />
      </div>
      <h1 class="font-display mb-2 text-2xl font-bold text-blue-300"> 🌸{{ profile.name }}🌸 </h1>
      <p class="max-w-xs text-purple-300 sm:text-lg">💻{{ profile.slogan }}📖</p>
    </div>

      <!--Link List-->
      <div class="flex w-full max-w-md flex-col gap-4">
        <LinkCard 
        v-for="link in profile.link" 
        :key="link.id"
        :title="link.title"
        :url="link.url"
        :description="link.description"
        :icon="link.icon"
        />
        </div>

        <!--Navigate to Info-->
        <RouterLink 
        to="/info"
        class="mt-8 text-sm text-rose-300 underline-offset-4 hover:underline-offset-4 transition-colors duration-200 hover:text-pink-100 hover:underline"
        >
          About Me!
        </RouterLink>
  </main>
</template>