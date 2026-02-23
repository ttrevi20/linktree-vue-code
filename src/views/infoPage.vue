<script setup>
import { ref } from 'vue'

  const bio = ref({
  name: 'Tamisha Trevino',
  avatar: 'https://api.dicebear.com/9.x/lorelei/svg?backgroundType=gradientLinear&backgroundRotation=0,360,-10,-20,-30,-40,-50,-60,40,50,70&beard[]&eyebrows=variant02,variant03,variant04,variant05,variant06,variant07,variant08,variant09,variant10,variant11,variant12,variant13&eyes=variant02,variant04,variant06,variant08,variant09,variant10,variant11,variant12,variant14,variant17,variant20,variant21,variant23,variant24&glasses=variant01,variant03,variant04,variant05&glassesProbability=50&hair=variant13,variant14,variant18,variant21,variant23,variant24,variant26,variant31,variant35,variant38,variant42,variant45,variant46&mouth=happy01,happy02,happy03,happy04,happy05,happy06,happy14,happy18,sad01&nose=variant02,variant03,variant04,variant05,variant06,variant01&backgroundColor=c0aede,ffd5dc,b6e3f4,d1d4f9&seed=Brooklynn',
  about: `I am work with Mcallen ISD as a Tech Support for a High School. I am also in college working on my Bachalor's in Data and Information Technology.`,
  skills:['C++','Creative Skills','Communication Skills','Bilingual'],
  email: 'ttrevi20@stu.southtexascollege.edu',
  location: 'Mission, TX',

})
</script>

  <template>
    <main class="flex min-h-screen flex-col items-center px-8 sm:py-12">
          <RouterLink 
          to="/" 
          class="my-8 self-start text-sm text-pink-300 underline-offset-4 hover:underline-offset-4 transition-colors duration-200 hover:text-pink-100 hover:underline">
            Back to Links
          </RouterLink>

          <!-- Profile Card -->
          <div class=" w-full max-w-lg rounded-2xl border border-grey-800 bg-gray-900 p-6 shadow-xl shadow-purple-900/50 sm:p-8">
        
            <!-- Header -->
            <div 
            class=" mb-6 flex flex-col items-center text-center sm:flex-row sm:text-left">
              
                <div 
                class="mb-4 h-20 w-20 shrink-0 overflow-hidden rounded-full border-4 border-blue-400 sm:mr-6 sm:mb-0">
              
                <img 
                :src="bio.avatar"
                :alt="bio.name"
                class=" h-full w-full object-cover"
                />
                </div>

                  <div>
                  <h1 class="mb-1 font-display text-2xl font-bold text-purple-300">{{ bio.name }}</h1>
                  <p class="text-sm text-rose-200">📍{{ bio.location }}</p>
                
                  </div>

              </div>

                <!-- About Section -->
                <div>
                <h2 class="mb-3 text-lg font-semibold text-blue-200">About</h2>
                <p class="Leading-relaxed text-pink-100">{{ bio.about }}</p>
                </div>

                <!-- Skills Section -->
                 <div class="mb-6">
                  <h2 class="mb-3 text-lg font-semibold text-fuchsia-300">Skills</h2>
                  <div class="flex flex-wrap gap-2">
                  <span 
                  v-for="skill in bio.skills"
                  :key="skill"
                  class="rounded-full bg-purple-900/50 px-1 py-.1 text-sm text-purple-300">
                  {{ skill }}
                  </span>
                  </div>
                 </div>

                 <!-- Contact -->
                  <div>
                    <h2 class="mb-3 text-lg font-semibold text-rose-400">Get in Touch</h2>
                    <a 
                      :href="`mailto:${bio.email}`"
                      class="group inline-flex items-center gap-2 rounded-xl bg-indigo-500 px-6 py-3 font-medium text-indigo-200 shadow-lg shadow-blue-500/30 transition-all duration-200 hover:scale-105 hover:bg-cyan-600 hover:shadow-xl hover:shadow-blue-500/40 active:scale-95"
                      >

                      <svg 
                        data-slot="icon" 
                        fill="none" 
                        stroke-width="1.5" 
                        stroke="currentColor" 
                        viewBox="0 0 24 24" 
                        xmlns="http://www.w3.org/2000/svg" 
                        aria-hidden="true"
                        class="h-5 w-5 transition-transform duration-200 group-hover:rotate-12"
                     >

                      <path 
                        stroke-linecap="round" 
                        stroke-linejoin="round" 
                        d="M21.75 6.75v10.5a2.25 2.25 0 0 1-2.25 2.25h-15a2.25 2.25 0 0 1-2.25-2.25V6.75m19.5 0A2.25 2.25 0 0 0 19.5 4.5h-15a2.25 2.25 0 0 0-2.25 2.25m19.5 0v.243a2.25 2.25 0 0 1-1.07 1.916l-7.5 4.615a2.25 2.25 0 0 1-2.36 0L3.32 8.91a2.25 2.25 0 0 1-1.07-1.916V6.75">
                      </path>
                      </svg> 
                    Send an Email
                    </a>
                  </div>
          </div>
    </main>
  </template>
