<template>
  <!-- Navbar Utama -->
  <nav
    class="fixed top-0 w-full z-50 bg-surface/10 backdrop-blur-sm border-b border-outline-variant/10 transition-all duration-300"
  >
    <!-- Perubahan di class: md:justify-center dan justify-between -->
    <div
      class="flex justify-between md:justify-center items-center gap-16 px-gutter py-4 max-w-[1200px] mx-auto w-full"
    >
      <!-- Logo (Otomatis di kiri saat HP karena justify-between) -->
      <button
        class="font-display-lg cursor-pointer"
        @click="emit('navigate', 'home')"
      >
        <NuxtImg
          src="/images/logos/logo.webp"
          alt="My Logo"
          class="w-10 h-10 object-contain"
        />
      </button>

      <!-- Menu Desktop (Tetap tersembunyi di HP) -->
      <div class="hidden md:flex space-x-8">
        <button
          v-for="item in navItems"
          :key="item.view"
          :class="[
            'font-label-md text-label-md transition-all pb-1 border-b-2 cursor-pointer',
            activeView === item.view
              ? 'text-primary border-primary scale-110'
              : 'text-on-surface-variant border-transparent hover:text-primary hover:border-primary'
          ]"
          @click="emit('navigate', item.view)"
        >
          {{ item.label }}
        </button>
      </div>
      <div class="hidden md:block relative">
        <button
          class="flex items-center gap-3 border-2 border-primary/50 rounded-full backdrop-blur-sm hover:border-primary transition-all duration-300 overflow-hidden bg-surface-container/50 cursor-pointer"
          @click="toggleDropdown"
        >
          <div class="w-10 h-10 rounded-full overflow-hidden flex-shrink-0">
            <NuxtImg
              src="/images/profile/foto2.webp"
              alt="Profile"
              class="w-full h-full object-cover"
            />
          </div>
          <span class="text-sm font-semibold text-on-surface pr-4">Robby Azwan</span>
        </button>

        <!-- Dropdown Menu -->
        <Transition name="dropdown">
          <div
            v-if="isDropdownOpen"
            class="absolute right-0 mt-3 w-64 bg-surface-container border border-outline-variant/30 rounded-2xl shadow-lg backdrop-blur-md overflow-hidden z-50"
          >
            <div class="p-2 space-y-1">
              <!-- My CV -->
              <NuxtLink
                to="/cv/CV_Robby.pdf"
                target="_blank"
                class="flex items-center gap-3 px-4 py-3 rounded-xl text-on-surface hover:bg-surface-container-high transition-all duration-200 group"
                @click="isDropdownOpen = false"
              >
                <span class="material-symbols-outlined text-primary group-hover:scale-110 transition-transform">description</span>
                <span class="font-medium text-sm">My CV</span>
              </NuxtLink>

              <!-- WhatsApp -->
              <a
                :href="whatsappLink"
                target="_blank"
                class="flex items-center gap-3 px-4 py-3 rounded-xl text-on-surface hover:bg-surface-container-high transition-all duration-200 group"
                @click="isDropdownOpen = false"
              >
                <span class="material-symbols-outlined text-green-500 group-hover:scale-110 transition-transform">chat</span>
                <span class="font-medium text-sm">WhatsApp Me</span>
              </a>

              <!-- Divider -->
              <div class="h-px bg-outline-variant/20 my-1" />

              <!-- Close Tab -->
              <button
                class="w-full flex items-center gap-3 px-4 py-3 rounded-xl text-on-surface hover:bg-surface-container-high transition-all duration-200 group"
                @click="closeTab"
              >
                <span class="material-symbols-outlined text-error group-hover:scale-110 transition-transform">close</span>
                <span class="font-medium text-sm">Close Tab</span>
              </button>
            </div>
          </div>
        </Transition>
      </div>

      <!-- Tombol Hamburger (Otomatis di kanan saat HP, ditambahkan event click) -->
      <button
        class="md:hidden text-on-surface cursor-pointer flex items-center justify-center p-1"
        @click="isOpen = true"
      >
        <span class="material-symbols-outlined">menu</span>
      </button>
    </div>
  </nav>

  <!-- Backdrop Gelap saat Menu HP Terbuka -->
  <div
    v-if="isOpen"
    class="fixed inset-0 bg-black/50 z-50 md:hidden backdrop-blur-sm transition-opacity"
    @click="isOpen = false"
  />

  <!-- Aside Navigation Menu untuk HP -->
  <aside
    :class="[
      'fixed top-0 right-0 h-full w-[250px] bg-surface z-50 p-6 shadow-2xl transform transition-transform duration-300 md:hidden flex flex-col',
      isOpen ? 'translate-x-0' : 'translate-x-full'
    ]"
  >
    <!-- Tombol Close di dalam Aside -->
    <div class="flex justify-end mb-8">
      <button
        class="text-on-surface cursor-pointer"
        @click="isOpen = false"
      >
        <span class="material-symbols-outlined">close</span>
      </button>
    </div>

    <!-- Daftar Menu Link untuk HP -->
    <div class="flex flex-col space-y-6">
      <button
        v-for="item in navItems"
        :key="item.view"
        :class="[
          'text-left font-label-md text-lg py-2 border-b transition-all cursor-pointer',
          activeView === item.view
            ? 'text-primary border-primary pl-2'
            : 'text-on-surface-variant border-transparent hover:text-primary'
        ]"
        @click="handleMobileNavigate(item.view)"
      >
        {{ item.label }}
      </button>
    </div>
    <!-- Resume button di mobile — tambahkan ini setelah div menu -->
    <div class="mt-auto pt-6 border-t border-outline-variant/20">
      <NuxtLink
        to="/cv/CV_Robby.pdf"
        target="_blank"
        class="flex items-center justify-center gap-2 w-full bg-gradient-to-r from-primary to-secondary text-on-primary px-6 py-3 rounded-full font-label-md text-label-md hover:opacity-80 transition-opacity"
        @click="isOpen = false"
      >
        <span class="material-symbols-outlined text-[18px]">description</span>
        CV
      </NuxtLink>
    </div>
  </aside>
</template>

<script setup>
import { ref, computed } from 'vue'

defineProps({
  activeView: { type: String, default: 'home' }
})

const emit = defineEmits(['navigate'])

const navItems = [
  { label: 'Home', view: 'home' },
  { label: 'Experiences', view: 'experiences' },
  { label: 'Projects', view: 'projects' },
  { label: 'Contact', view: 'contact' }
]

// State tambahan untuk mengontrol buka/tutup menu HP
const isOpen = ref(false)

// Dropdown state
const isDropdownOpen = ref(false)

// WhatsApp link
const whatsappLink = computed(() => {
  const phone = '6281384310179'
  const message = encodeURIComponent('Halo, saya ingin berdiskusi lebih lanjut terkait suatu project dengan Anda, apakah Anda memiliki waktu luang?')
  return `https://wa.me/${phone}?text=${message}`
})

// Toggle dropdown
const toggleDropdown = () => {
  isDropdownOpen.value = !isDropdownOpen.value
}

// Close tab function
const closeTab = () => {
  window.close()
  // Jika window.close() tidak bekerja (tab dibuka manual), tampilkan pesan
  setTimeout(() => {
    if (!window.closed) {
      alert('Please close this tab manually using Ctrl+W or Cmd+W')
    }
  }, 100)
}

// Fungsi untuk navigasi di HP (pindah halaman sekaligus menutup aside)
const handleMobileNavigate = (view) => {
  emit('navigate', view)
  isOpen.value = false
}
</script>

<style scoped>
.dropdown-enter-active,
.dropdown-leave-active {
  transition: all 0.3s ease;
}

.dropdown-enter-from {
  opacity: 0;
  transform: translateY(-10px);
}

.dropdown-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
