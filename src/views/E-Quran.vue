<template>
  <div class="min-h-screen bg-gradient-to-br from-color-1 via-color-d to-color-a-4">
    <top-nav />
    <side-nav class="smc:hidden md:block" />
    
    <div class="p-4 md:ml-32 lg:ml-64 pb-20">
      <div class="w-full max-w-7xl mx-auto">
        <!-- Header Section -->
        <div class="mb-8 text-center">
          <h1 class="text-3xl md:text-4xl font-bold text-color-4 mb-2">Al-Quran Al-Karim</h1>
          <p class="text-color-3 text-sm md:text-base">Read and listen to the Holy Quran</p>
        </div>
        
        <!-- Search Bar -->
        <div class="mb-6 max-w-2xl mx-auto">
          <vue3-simple-typeahead
            id="typeahead_id"
            placeholder="Search Surah by name..."
            :items="searchName"
            :minInputLength="1"
            :itemProjection="itemProjectionFunction"
            :selectOnTab="true"
            class="shadow-lg rounded-xl"
            @submit="(e) => {
              // console.log('test')
            }"
          ></vue3-simple-typeahead>
        </div>
        
        <!-- Audio Player Control -->
        <div v-if="currentAudio" class="fixed bottom-20 md:bottom-6 left-0 right-0 mx-auto w-full max-w-md px-4 z-30">
          <div class="bg-white/95 backdrop-blur-md shadow-2xl rounded-2xl p-4 border border-color-a-2">
            <div class="flex items-center justify-between mb-2">
              <div class="flex items-center gap-3">
                <button 
                  @click="togglePlay" 
                  class="w-10 h-10 bg-color-a-1 hover:bg-color-a-2 text-white rounded-full flex items-center justify-center transition-all duration-300 transform hover:scale-105"
                >
                  <svg v-if="!isPlaying" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-5 h-5 ml-0.5">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M5.25 5.653c0-.856.917-1.398 1.667-.986l11.54 6.348a1.125 1.125 0 010 1.971l-11.54 6.347a1.125 1.125 0 01-1.667-.985V5.653z" />
                  </svg>
                  <svg v-else xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-5 h-5">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M15.75 5.25v13.5m-7.5-13.5v13.5" />
                  </svg>
                </button>
                <div class="flex-1 min-w-0">
                  <p class="text-sm font-semibold text-color-4 truncate">{{ currentSurahName }}</p>
                  <p class="text-xs text-color-3">Recitation</p>
                </div>
              </div>
              <button 
                @click="closeAudio" 
                class="text-gray-400 hover:text-gray-600 transition-colors"
              >
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-5 h-5">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
                </svg>
              </button>
            </div>
            <div class="relative">
              <input 
                type="range" 
                min="0" 
                :max="audioDuration" 
                v-model="audioProgress"
                @input="seekAudio"
                class="w-full h-1 bg-color-a-3 rounded-lg appearance-none cursor-pointer accent-color-a-1"
              />
              <div class="flex justify-between text-xs text-color-3 mt-1">
                <span>{{ formatTime(audioProgress) }}</span>
                <span>{{ formatTime(audioDuration) }}</span>
              </div>
            </div>
          </div>
        </div>
        
        <!-- Surah Cards Grid -->
        <dl class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4 md:gap-6">
          <div 
            v-for="surah in quran" 
            :key="surah.id"
            class="group bg-white/80 backdrop-blur-sm cursor-pointer shadow-md hover:shadow-xl rounded-2xl px-5 py-6 text-center border border-color-a-4/30 hover:border-color-a-1 transition-all duration-300 transform hover:-translate-y-1"
          >
            <div @click="doLink(surah.number)">
              <!-- Revelation Type Badge -->
              <div class="flex justify-center mb-3">
                <span 
                  class="inline-flex items-center px-3 py-1 rounded-full text-xs font-medium"
                  :class="surah.revelationType === 'Meccan' ? 'bg-purple-100 text-purple-700 ring-1 ring-inset ring-purple-600/20' : 'bg-green-100 text-green-700 ring-1 ring-inset ring-green-600/20'"
                >
                  {{ surah.revelationType }}
                </span>
              </div>
              
              <!-- Arabic Name -->
              <dt class="text-3xl md:text-4xl font-medium text-color-4 font-arab mb-2 group-hover:text-color-a-1 transition-colors duration-300">
                {{ surah.name }}
              </dt>
              
              <!-- English Name & Ayat Count -->
              <dt class="text-base md:text-lg font-semibold text-color-4 font-serif mb-1">
                {{ surah.englishName }}
              </dt>
              <p class="text-sm text-color-3 mb-2">
                {{ surah.numberOfAyahs }} Ayahs
              </p>
              
              <!-- Translation -->
              <dd class="text-sm text-color-3 italic">
                {{ surah.englishNameTranslation }}
              </dd>
              
              <!-- Audio Play Button (appears on hover) -->
              <button 
                @click.stop="playSurahAudio(surah)"
                class="mt-4 opacity-0 group-hover:opacity-100 transition-opacity duration-300 w-10 h-10 bg-color-a-1 hover:bg-color-a-2 text-white rounded-full flex items-center justify-center mx-auto transform hover:scale-110"
              >
                <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor" class="w-5 h-5 ml-0.5">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M5.25 5.653c0-.856.917-1.398 1.667-.986l11.54 6.348a1.125 1.125 0 010 1.971l-11.54 6.347a1.125 1.125 0 01-1.667-.985V5.653z" />
                </svg>
              </button>
            </div>
          </div>
        </dl>
      </div>
    </div>
    
    <bottom-nav class="md:hidden sm:block" />
  </div>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Noto+Naskh+Arabic:wght@400;700&display=swap');

.font-arabic {
  font-family: 'Noto Naskh Arabic', serif;
}

@font-face {
  font-family: "Kitab";
  src: local("Kitab"),
   url(../assets/font/Kitab-Regular.ttf) format("truetype");
}

.font-arab {
  font-family: "kitab", sans-serif;
}

/* Smooth transitions for all interactive elements */
* {
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
}

/* Custom scrollbar for webkit */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: rgba(255, 255, 255, 0.1);
}

::-webkit-scrollbar-thumb {
  background: #3E54AC;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: #655DBB;
}
</style>

<script>
import BottomNav from "../components/BottomNav.vue"
import TopNav from "../components/TopNav.vue"
import SideNav from "../components/SideNav.vue"

export default {
  props: {
    items: {
      type: Array,
      required: true,
    }
  },
  name: 'E-Quran',
  components: {
    BottomNav, 
    TopNav, 
    SideNav,
  },
  data() {
    return {
      quran: [],
      route: null,
      searchName: [],
      filter: {
        quran_id:
          typeof this.$route.query.model !== "undefined"
            ? this.$route.query.model_cloth_id
            : null,
      },
      // Audio player state
      currentAudio: null,
      isPlaying: false,
      audioProgress: 0,
      audioDuration: 0,
      currentSurahName: '',
      audioInterval: null,
    }
  },
  async mounted() {
    const resp = await this.$axios.get('/surah')
    .then(resp => {
      this.quran = resp.data.data
      // console.log(this.limit ? this.quran.slice(0,this.limit) : this.quran);
    })
    .catch(e => {
      console.log(e);
    });
    this.getItem()
  },
  beforeUnmount() {
    this.cleanupAudio()
  },
  methods: {
   doLink(surah){
      for (let i = 0; i < this.quran.length; i++) {
         this.quran[i].number = surah;
      }
      this.$router.push('/e-quran/'+ surah)
      this.route = this.$router.push('/e-quran/'+ surah)
   },
   getItem() {
      this.searchName = this.quran.map((e) => {
         // return {value: e.number, text: e.englishName}
         return e.englishName
      })
      console.log(this.$route.query)
      // var test =this.searchName.map((d) => {
      //    return d
      // })
   },
   
   // Audio player methods
   async playSurahAudio(surah) {
     try {
       // Stop any currently playing audio
       this.cleanupAudio()
       
       this.currentSurahName = `${surah.englishName} - ${surah.name}`
       
       // Using Alafasy recitation (you can change the reciter)
       const audioUrl = `https://cdn.islamic.network/quran/audio-surah/128/ar.alafasy/${String(surah.number).padStart(3, '0')}.mp3`
       
       this.currentAudio = new Audio(audioUrl)
       
       // Load audio metadata
       await new Promise((resolve) => {
         this.currentAudio.addEventListener('loadedmetadata', () => {
           this.audioDuration = this.currentAudio.duration
           resolve()
         })
         this.currentAudio.load()
       })
       
       // Play audio
       await this.currentAudio.play()
       this.isPlaying = true
       
       // Update progress
       this.startProgressTracking()
       
       // Handle audio end
       this.currentAudio.addEventListener('ended', () => {
         this.isPlaying = false
         this.audioProgress = 0
       })
       
       // Handle errors
       this.currentAudio.addEventListener('error', (e) => {
         console.error('Audio error:', e)
         this.cleanupAudio()
       })
       
     } catch (error) {
       console.error('Error loading audio:', error)
     }
   },
   
   togglePlay() {
     if (!this.currentAudio) return
     
     if (this.isPlaying) {
       this.currentAudio.pause()
       this.isPlaying = false
     } else {
       this.currentAudio.play()
       this.isPlaying = true
     }
   },
   
   closeAudio() {
     this.cleanupAudio()
     this.currentAudio = null
     this.currentSurahName = ''
     this.audioProgress = 0
     this.audioDuration = 0
   },
   
   cleanupAudio() {
     if (this.audioInterval) {
       clearInterval(this.audioInterval)
       this.audioInterval = null
     }
     if (this.currentAudio) {
       this.currentAudio.pause()
       this.currentAudio = null
     }
     this.isPlaying = false
   },
   
   startProgressTracking() {
     this.audioInterval = setInterval(() => {
       if (this.currentAudio) {
         this.audioProgress = this.currentAudio.currentTime
       }
     }, 500)
   },
   
   seekAudio(event) {
     if (this.currentAudio) {
       this.currentAudio.currentTime = event.target.value
     }
   },
   
   formatTime(seconds) {
     if (!seconds || isNaN(seconds)) return '0:00'
     const mins = Math.floor(seconds / 60)
     const secs = Math.floor(seconds % 60)
     return `${mins}:${secs.toString().padStart(2, '0')}`
   },
   
   itemProjectionFunction(item) {
     return item
   }
  }
}
</script>