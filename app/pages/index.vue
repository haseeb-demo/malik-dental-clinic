<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Standard OG image
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

// Square WhatsApp image
defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Schema
useSeoMeta({
  title: `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`,
  description: 'Professional dental clinic services in Garden West, Karachi. Offering comprehensive dental care with a focus on patient comfort and quality treatments.',
  ogTitle: b.value?.title || 'MALIK Dental Clinic',
  ogDescription: 'Professional dental clinic services in Garden West, Karachi.',
  twitterTitle: b.value?.title || 'MALIK Dental Clinic',
  twitterDescription: 'Professional dental clinic services in Garden West, Karachi.',
  twitterCard: 'summary_large_image'
})

useSchemaOrg([
  defineWebSite({ name: b.value?.title || 'MALIK Dental Clinic' }),
  defineLocalBusiness({
    name: b.value?.title || 'MALIK Dental Clinic',
    address: b.value?.address || '31 Badshah Rd, Karachi',
    telephone: b.value?.phone || '',
    geo: { latitude: b.value?.latitude || 0, longitude: b.value?.longitude || 0 },
    aggregateRating: {
      ratingValue: b.value?.review_rating || 0,
      reviewCount: b.value?.review_count || 0
    }
  })
])

// Helpers
function cleanString(val: unknown) { return typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '' }

const isMobileMenuOpen = ref(false)

const reviews = computed(() => {
  const list = Array.isArray(b.value?.user_reviews) ? b.value.user_reviews : []
  return list.filter(r => cleanString(r.text_original || r.Description)).slice(0, 6)
})

// State for contact form
const form = ref({ name: '', email: '', phone: '', message: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function handleSubmit() {
  if (!form.value.name || !form.value.email || !form.value.message) return
  status.value = 'sending'
  
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@malikdentalclinic.com'}?subject=${encodeURIComponent('Enquiry from ' + form.value.name + ' via the website')}&body=${encodeURIComponent('Name: ' + form.value.name + '\nEmail: ' + form.value.email + '\nPhone: ' + form.value.phone + '\nMessage: ' + form.value.message)}`
  
  window.location.href = mailto
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-dvh bg-white text-gray-900 font-sans" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0c4a6e;">
    <a href="#main" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 bg-white">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <span class="font-bold text-xl text-(--brand)">{{ b?.title || 'Dental Clinic' }}</span>
        
        <div class="hidden md:flex gap-6 items-center">
          <a href="#about" class="text-sm font-medium hover:text-(--brand)">About</a>
          <a href="#reviews" class="text-sm font-medium hover:text-(--brand)">Reviews</a>
          <a href="#contact" class="text-sm font-medium hover:text-(--brand)">Contact</a>
          <a :href="`tel:${b?.phone}`" class="px-4 py-2 bg-(--brand) text-white rounded-md text-sm font-semibold hover:bg-(--brand-dark)">Call Now</a>
        </div>
        
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Menu" aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
      
      <div v-if="isMobileMenuOpen" class="md:hidden bg-white border-b border-gray-100 p-4 flex flex-col gap-4">
        <a href="#about" @click="isMobileMenuOpen = false">About</a>
        <a href="#reviews" @click="isMobileMenuOpen = false">Reviews</a>
        <a href="#contact" @click="isMobileMenuOpen = false">Contact</a>
      </div>
    </header>

    <main id="main">
      <!-- Hero -->
      <section class="py-16 sm:py-24 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 grid md:grid-cols-2 gap-12 items-center">
          <div>
            <h1 class="text-4xl sm:text-5xl font-extrabold tracking-tight text-gray-900 mb-6">{{ b?.title }}</h1>
            <p class="text-lg text-gray-600 mb-8">Professional dental care in Karachi. Dedicated to your smile and oral health.</p>
            <div class="flex flex-wrap gap-4">
              <a :href="`tel:${b?.phone}`" class="px-6 py-3 bg-(--brand) text-white rounded-lg font-semibold hover:bg-(--brand-dark)">Call {{ b?.phone }}</a>
              <a href="#contact" class="px-6 py-3 bg-white border border-gray-200 rounded-lg font-semibold hover:bg-gray-50">Send Enquiry</a>
            </div>
          </div>
          <div v-if="b?.thumbnail" class="rounded-2xl overflow-hidden shadow-xl aspect-video">
            <img :src="b.thumbnail" alt="Dental Clinic" class="w-full h-full object-cover" loading="eager" referrerpolicy="no-referrer" />
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-16 max-w-4xl mx-auto px-4">
        <h2 class="text-3xl font-bold mb-6">About Us</h2>
        <p class="text-lg text-gray-600 leading-relaxed">MALIK Dental Clinic provides high-quality dental services in the heart of Karachi. We prioritize patient comfort and use modern techniques to ensure excellent oral health outcomes for our community.</p>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-16 bg-gray-50">
        <div class="max-w-5xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-8">Selected Reviews</h2>
          <div class="grid sm:grid-cols-2 gap-6">
            <div v-for="r in reviews" :key="r.review_id" class="bg-white p-6 rounded-xl border border-gray-100 shadow-sm">
              <div class="flex items-center gap-2 mb-3">
                <UAvatar :src="r.ProfilePicture" :alt="r.Name" />
                <div>
                  <div class="font-semibold text-sm">{{ r.Name }}</div>
                  <div class="text-yellow-500 text-xs">{{ '★'.repeat(r.Rating) }}</div>
                </div>
              </div>
              <p class="text-gray-600 text-sm italic">{{ r.text_original || r.Description }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-16 max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12">
        <div>
          <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
          <div class="space-y-4 text-gray-600">
            <p><strong>Address:</strong> {{ b?.address }}</p>
            <p><strong>Phone:</strong> <a :href="`tel:${b?.phone}`" class="text-(--brand) font-semibold">{{ b?.phone }}</a></p>
          </div>
        </div>
        
        <form @submit.prevent="handleSubmit" class="space-y-4 bg-gray-50 p-6 rounded-xl">
          <input type="hidden" name="website" tabindex="-1" autocomplete="off" aria-hidden="true" />
          <div>
            <label class="block text-sm font-medium mb-1">Name</label>
            <input v-model="form.name" required class="w-full p-2 border border-gray-300 rounded-md" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Email</label>
            <input v-model="form.email" type="email" required class="w-full p-2 border border-gray-300 rounded-md" />
          </div>
          <div>
            <label class="block text-sm font-medium mb-1">Message</label>
            <textarea v-model="form.message" required class="w-full p-2 border border-gray-300 rounded-md h-24"></textarea>
          </div>
          <button type="submit" class="w-full py-3 bg-(--brand) text-white rounded-md font-semibold">Send via Email</button>
          <p class="text-xs text-gray-500 mt-2">This form opens your email app with your message ready to send.</p>
        </form>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12">
      <div class="max-w-7xl mx-auto px-4 text-center">
        <p class="font-bold text-lg mb-2">{{ b?.title }}</p>
        <p class="text-gray-400 text-sm">&copy; {{ new Date().getFullYear() }} All rights reserved.</p>
      </div>
    </footer>
    
    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 bg-white border-t p-2 flex gap-2 pb-[env(safe-area-inset-bottom)] z-50">
      <a :href="`tel:${b?.phone}`" class="flex-1 flex items-center justify-center gap-2 py-3 bg-(--brand) text-white rounded-lg font-semibold">
        <UIcon name="i-lucide-phone" /> Call
      </a>
      <a :href="b?.link" target="_blank" class="flex-1 flex items-center justify-center gap-2 py-3 bg-gray-100 text-gray-900 rounded-lg font-semibold">
        <UIcon name="i-lucide-map-pin" /> Directions
      </a>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
