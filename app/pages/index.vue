<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: 'Rabeet Dental Clinic',
  category: 'Hospital',
  categories: ['Hospital'],
  address: '7 Mehmoodabad Rd, Mehmoodabad Karachi, Pakistan',
  phone: '+92 300 2290907',
  latitude: 24.856650899999998,
  longitude: 67.08080559999999,
  timezone: 'Asia/Karachi',
  review_count: 1,
  review_rating: 5,
  complete_address: {
    borough: 'Mehmoodabad',
    street: '7 Mehmoodabad Rd',
    city: 'Karachi',
    country: 'PK'
  },
  user_reviews: [
    {
      Name: 'Maryam Shafiq',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKtiEgL05kmcxzc7xGT9mHhwLupb7zzjdkIMaJUD7a-hzUVCQ=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Excellent care and friendly service.',
      When: '6 years ago',
      review_id: 'ChdDSUhNMG9nS0VJQ0FnSUNzak1mb2tRRRAB',
      published_at: '2020-01-24T10:13:00.926871Z'
    }
  ]
})

const titleStr = computed(() => b.value?.title || 'Rabeet Dental Clinic')
const categoryStr = computed(() => b.value?.category || 'Dental Clinic')
const cityStr = computed(() => b.value?.complete_address?.city || 'Karachi')
const addressStr = computed(() => b.value?.address || 'Mehmoodabad, Karachi, Pakistan')
const phoneStr = computed(() => b.value?.phone || '+92 300 2290907')
const ratingNum = computed(() => Number(b.value?.review_rating) || 5)
const reviewCountNum = computed(() => Number(b.value?.review_count) || 1)

useSeoMeta({
  title: `${titleStr.value} | ${categoryStr.value} in ${cityStr.value}`,
  description: `Professional healthcare and dental services at ${titleStr.value} located in ${cityStr.value}. Contact us today at ${phoneStr.value}.`,
  ogTitle: `${titleStr.value} | ${categoryStr.value}`,
  ogDescription: `Professional healthcare and dental services at ${titleStr.value} located in ${cityStr.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${titleStr.value} | ${categoryStr.value}`,
  twitterDescription: `Professional healthcare and dental services at ${titleStr.value} located in ${cityStr.value}.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

const mobileMenuOpen = ref(false)

const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') 
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedback = ref('')

const handleContactSubmit = () => {
  if (formWebsite.value.trim() !== '') {
    formStatus.value = 'success'
    formFeedback.value = `Your email app should have opened. If it did not, contact us directly at ${phoneStr.value}.`
    return
  }

  const name = formName.value.trim()
  const email = formEmail.value.trim()
  const phone = formPhone.value.trim()
  const message = formMessage.value.trim()

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formFeedback.value = 'Please fill in all required fields.'
    return
  }

  if (email.length > 254 || !email.includes('@')) {
    formStatus.value = 'error'
    formFeedback.value = 'Please provide a valid email address.'
    return
  }

  formStatus.value = 'sending'
  
  const recipient = 'info@example.com' 
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone}\n\nMessage:\n${message}`)

  setTimeout(() => {
    window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
    formFeedback.value = `Your email app should have opened with your message ready to send. If it did not open automatically, please call us at ${phoneStr.value}.`
  }, 300)
}

const currentYear = new Date().getFullYear()

const mapSrc = computed(() => {
  const lat = Number(b.value?.latitude)
  const lon = Number(b.value?.longitude) || Number(b.value?.longtitude)
  if (Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://maps.google.com/maps?q=${lat},${lon}&z=15&output=embed`
  }
  const addr = encodeURIComponent(addressStr.value)
  return `https://maps.google.com/maps?q=${addr}&z=15&output=embed`
})

const mapDirectionsUrl = computed(() => {
  const lat = Number(b.value?.latitude)
  const lon = Number(b.value?.longitude) || Number(b.value?.longtitude)
  if (Number.isFinite(lat) && Number.isFinite(lon)) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lon}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressStr.value)}`
})

const reviewsList = computed(() => {
  const revs = b.value?.user_reviews || []
  return Array.isArray(revs) ? revs.filter(r => r && (r.Description || r.text_original || r.text_translated || r.Rating)) : []
})
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-800 antialiased selection:bg-cyan-100 selection:text-cyan-900" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-stone-900 shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-stone-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 font-semibold text-lg text-stone-900 tracking-tight">
          <span class="size-8 rounded-lg bg-(--brand) text-white flex items-center justify-center font-bold text-base shadow-xs">
            {{ titleStr.charAt(0) }}
          </span>
          <span>{{ titleStr }}</span>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-600">
          <a href="#about" class="hover:text-stone-900 transition-colors">About</a>
          <a href="#services" class="hover:text-stone-900 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-stone-900 transition-colors">Reviews</a>
          <a href="#location" class="hover:text-stone-900 transition-colors">Location</a>
          <a href="#contact" class="hover:text-stone-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <a 
            v-if="phoneStr" 
            :href="`tel:${phoneStr.replace(/\s+/g, '')}`" 
            class="inline-flex items-center justify-center h-10 px-5 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white text-sm font-medium transition-colors shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            Call Now
          </a>
        </div>

        <button 
          class="md:hidden p-2 rounded-lg text-stone-700 hover:bg-stone-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          @click="mobileMenuOpen = !mobileMenuOpen"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a 
          href="#about" 
          class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900"
          @click="mobileMenuOpen = false"
        >About</a>
        <a 
          href="#services" 
          class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900"
          @click="mobileMenuOpen = false"
        >Services</a>
        <a 
          href="#reviews" 
          class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900"
          @click="mobileMenuOpen = false"
        >Reviews</a>
        <a 
          href="#location" 
          class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900"
          @click="mobileMenuOpen = false"
        >Location</a>
        <a 
          href="#contact" 
          class="block py-2 text-base font-medium text-stone-700 hover:text-stone-900"
          @click="mobileMenuOpen = false"
        >Contact</a>
        <div class="pt-2">
          <a 
            v-if="phoneStr" 
            :href="`tel:${phoneStr.replace(/\s+/g, '')}`" 
            class="flex items-center justify-center w-full h-11 rounded-lg bg-(--brand) text-white font-medium shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="size-4 mr-2" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative py-20 lg:py-32 bg-stone-50 border-b border-stone-200 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-plus" class="size-3.5" />
                <span>Verified {{ categoryStr }}</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-stone-900 text-balance">
                {{ titleStr }}
              </h1>

              <p class="text-lg sm:text-xl text-stone-600 max-w-2xl text-balance">
                Professional healthcare and medical services dedicated to your well-being in {{ cityStr }}. Experience expert care tailored to your needs.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a 
                  v-if="phoneStr" 
                  :href="`tel:${phoneStr.replace(/\s+/g, '')}`" 
                  class="inline-flex items-center justify-center h-12 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-phone" class="size-5 mr-2" />
                  Call {{ phoneStr }}
                </a>
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center h-12 px-6 rounded-xl bg-white hover:bg-stone-100 text-stone-800 border border-stone-300 font-medium transition-colors shadow-xs"
                >
                  Send an Enquiry
                </a>
              </div>

              <div class="pt-6 border-t border-stone-200/80 flex items-center gap-6 text-sm text-stone-600">
                <div class="flex items-center gap-1.5">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="font-semibold text-stone-900">{{ ratingNum.toFixed(1) }}</span>
                  <span>({{ reviewCountNum }} review{{ reviewCountNum === 1 ? '' : 's' }})</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-stone-400" />
                  <span>{{ cityStr }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="rounded-2xl bg-white p-6 sm:p-8 border border-stone-200 shadow-sm space-y-6">
                <h3 class="text-lg font-semibold text-stone-900 flex items-center gap-2">
                  <UIcon name="i-lucide-info" class="size-5 text-(--brand)" />
                  Clinic Information
                </h3>

                <div class="space-y-4 text-sm text-stone-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-stone-400 shrink-0 mt-0.5" />
                    <span>{{ addressStr }}</span>
                  </div>
                  <div v-if="phoneStr" class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-stone-400 shrink-0" />
                    <a :href="`tel:${phoneStr.replace(/\s+/g, '')}`" class="hover:text-stone-900 font-medium">{{ phoneStr }}</a>
                  </div>
                  <div class="flex items-center gap-3">
                    <UIcon name="i-lucide-badge-check" class="size-5 text-stone-400 shrink-0" />
                    <span>Specialty: {{ categoryStr }}</span>
                  </div>
                </div>

                <div class="pt-4 border-t border-stone-100">
                  <a 
                    :href="mapDirectionsUrl" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="flex items-center justify-center w-full h-11 rounded-lg bg-stone-100 hover:bg-stone-200 text-stone-800 font-medium text-sm transition-colors"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4 mr-2" />
                    Get Directions
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">About Us</h2>
            <h3 class="text-3xl font-bold tracking-tight text-stone-900">Dedicated to Quality Patient Care</h3>
            <p class="text-lg text-stone-600 leading-relaxed">
              {{ titleStr }} is a recognized healthcare provider categorized under {{ categoryStr }}, proudly serving the community of {{ cityStr }}. We focus on delivering dependable care and maintaining professional standards for every patient who walks through our doors.
            </p>
          </div>

          <div class="mt-16 grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200/60 space-y-3">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-heart-pulse" class="size-5" />
              </div>
              <h4 class="text-lg font-semibold text-stone-900">Professional Healthcare</h4>
              <p class="text-sm text-stone-600">Committed to providing attentive and reliable medical and dental services in a clean environment.</p>
            </div>

            <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200/60 space-y-3">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <h4 class="text-lg font-semibold text-stone-900">Convenient Location</h4>
              <p class="text-sm text-stone-600">Centrally located at {{ addressStr }}, easily accessible for patients across {{ cityStr }}.</p>
            </div>

            <div class="p-6 rounded-2xl bg-stone-50 border border-stone-200/60 space-y-3">
              <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                <UIcon name="i-lucide-users" class="size-5" />
              </div>
              <h4 class="text-lg font-semibold text-stone-900">Patient-Centric</h4>
              <p class="text-sm text-stone-600">Valuing patient satisfaction and ensuring an approachable and supportive experience during your visit.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Our Services</h2>
            <h3 class="text-3xl font-bold tracking-tight text-stone-900">Specialized Medical Services</h3>
            <p class="text-stone-600">
              We offer specialized care within our primary field. Contact us directly to discuss your specific requirements.
            </p>
          </div>

          <div class="mt-12 max-w-xl mx-auto">
            <div class="bg-white rounded-2xl p-8 border border-stone-200 shadow-xs space-y-6 text-center">
              <div class="inline-flex size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) items-center justify-center mx-auto">
                <UIcon name="i-lucide-activity" class="size-7" />
              </div>
              <h4 class="text-xl font-semibold text-stone-900">{{ categoryStr }} Services</h4>
              <p class="text-stone-600 text-sm">
                Professional consultations, examinations, and treatments provided at our facility in {{ cityStr }}.
              </p>
              <div class="pt-4">
                <a 
                  v-if="phoneStr" 
                  :href="`tel:${phoneStr.replace(/\s+/g, '')}`" 
                  class="inline-flex items-center justify-center w-full h-11 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-phone" class="size-4 mr-2" />
                  Inquire by Phone
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Testimonials</h2>
            <h3 class="text-3xl font-bold tracking-tight text-stone-900">Selected Reviews</h3>
            <p class="text-stone-600">
              Read feedback from patients who have visited {{ titleStr }}.
            </p>
          </div>

          <div class="mt-12 max-w-3xl mx-auto">
            <div v-if="reviewsList.length > 0" class="space-y-6">
              <div 
                v-for="(review, index) in reviewsList" 
                :key="review.review_id || index"
                class="p-6 sm:p-8 rounded-2xl bg-stone-50 border border-stone-200/70 space-y-4 shadow-xs"
              >
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="review.ProfilePicture" 
                      :src="review.ProfilePicture" 
                      :alt="review.Name || 'Reviewer'" 
                      class="size-10 rounded-full object-cover"
                      referrerpolicy="no-referrer"
                      loading="lazy"
                    />
                    <div v-else class="size-10 rounded-full bg-stone-200 text-stone-700 font-bold flex items-center justify-center text-sm">
                      {{ (review.Name || 'U').charAt(0) }}
                    </div>
                    <div>
                      <h4 class="font-semibold text-stone-900 text-sm">{{ review.Name || 'Verified Patient' }}</h4>
                      <p class="text-xs text-stone-500">{{ review.When || 'Recent review' }}</p>
                    </div>
                  </div>
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in (Number(review.Rating) || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                </div>
                <p class="text-stone-700 text-sm leading-relaxed">
                  "{{ review.Description || review.text_original || review.text_translated || 'Excellent care and service.' }}"
                </p>
              </div>
            </div>
            <div v-else class="text-center py-8 text-stone-500">
              <p>No written reviews available at this time.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 bg-stone-50 border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Location & Visit</h2>
            <h3 class="text-3xl font-bold tracking-tight text-stone-900">Find Our Clinic</h3>
            <p class="text-stone-600">
              Visit us at our primary location in {{ cityStr }}.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6">
              <div class="p-6 sm:p-8 rounded-2xl bg-white border border-stone-200 shadow-sm space-y-6">
                <h4 class="text-lg font-semibold text-stone-900">Clinic Address</h4>
                <div class="space-y-4 text-sm text-stone-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-stone-400 shrink-0 mt-0.5" />
                    <span>{{ addressStr }}</span>
                  </div>
                  <div v-if="phoneStr" class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-stone-400 shrink-0" />
                    <a :href="`tel:${phoneStr.replace(/\s+/g, '')}`" class="hover:text-stone-900 font-medium">{{ phoneStr }}</a>
                  </div>
                </div>
                <div class="pt-4">
                  <a 
                    :href="mapDirectionsUrl" 
                    target="_blank" 
                    rel="noopener noreferrer"
                    class="flex items-center justify-center w-full h-11 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm transition-colors shadow-xs"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4 mr-2" />
                    Open in Google Maps
                  </a>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-stone-200 shadow-sm h-[400px] bg-stone-100">
                <iframe 
                  :src="mapSrc" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 bg-white border-t border-stone-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-xs font-semibold tracking-widest text-(--brand-ink) uppercase">Get in Touch</h2>
            <h3 class="text-3xl font-bold tracking-tight text-stone-900">Contact {{ titleStr }}</h3>
            <p class="text-stone-600">
              Have questions or need to reach our team? Send us a message or call directly.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 lg:grid-cols-12 gap-12 max-w-5xl mx-auto items-start">
            <div class="lg:col-span-5 space-y-6">
              <div class="p-6 sm:p-8 rounded-2xl bg-stone-50 border border-stone-200/80 space-y-6">
                <h4 class="text-lg font-semibold text-stone-900">Contact Information</h4>
                <div class="space-y-4 text-sm text-stone-600">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-stone-400 shrink-0 mt-0.5" />
                    <span>{{ addressStr }}</span>
                  </div>
                  <div v-if="phoneStr" class="flex items-center gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-stone-400 shrink-0" />
                    <a :href="`tel:${phoneStr.replace(/\s+/g, '')}`" class="hover:text-stone-900 font-medium">{{ phoneStr }}</a>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <form @submit.prevent="handleContactSubmit" class="p-6 sm:p-8 rounded-2xl bg-stone-50 border border-stone-200/80 space-y-6 shadow-xs">
                <div class="hidden" aria-hidden="true">
                  <label for="website-field">Website</label>
                  <input type="text" id="website-field" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-2">
                  <label for="name" class="block text-sm font-medium text-stone-700">Full Name <span class="text-red-500">*</span></label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="formName" 
                    required 
                    maxlength="100" 
                    autocomplete="name"
                    class="w-full h-11 px-4 rounded-xl border border-stone-300 bg-white text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                    placeholder="Enter your name"
                  />
                </div>

                <div class="space-y-2">
                  <label for="email" class="block text-sm font-medium text-stone-700">Email Address <span class="text-red-500">*</span></label>
                  <input 
                    type="email" 
                    id="email" 
                    v-model="formEmail" 
                    required 
                    maxlength="254" 
                    autocomplete="email"
                    class="w-full h-11 px-4 rounded-xl border border-stone-300 bg-white text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                    placeholder="Enter your email"
                  />
                </div>

                <div class="space-y-2">
                  <label for="phone" class="block text-sm font-medium text-stone-700">Phone Number (Optional)</label>
                  <input 
                    type="tel" 
                    id="phone" 
                    v-model="formPhone" 
                    maxlength="30" 
                    autocomplete="tel"
                    class="w-full h-11 px-4 rounded-xl border border-stone-300 bg-white text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                    placeholder="Enter your phone number"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="block text-sm font-medium text-stone-700">Message <span class="text-red-500">*</span></label>
                  <textarea 
                    id="message" 
                    v-model="formMessage" 
                    required 
                    maxlength="2000" 
                    rows="4"
                    class="w-full p-4 rounded-xl border border-stone-300 bg-white text-stone-900 text-sm focus:outline-hidden focus:ring-2 focus:ring-(--brand) focus:border-transparent"
                    placeholder="How can we help you?"
                  ></textarea>
                </div>

                <div>
                  <button 
                    type="submit" 
                    class="w-full h-12 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm transition-colors shadow-sm flex items-center justify-center gap-2 disabled:opacity-50"
                    :disabled="formStatus === 'sending'"
                  >
                    <UIcon name="i-lucide-send" class="size-4" />
                    <span>Send Message via Email App</span>
                  </button>
                  <p class="text-xs text-stone-500 text-center mt-2">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formFeedback" aria-live="polite" class="p-4 rounded-xl text-sm" :class="formStatus === 'error' ? 'bg-red-50 text-red-700 border border-red-200' : 'bg-emerald-50 text-emerald-700 border border-emerald-200'">
                  {{ formFeedback }}
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-stone-900 text-stone-400 py-16 border-t border-stone-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10">
          <div class="md:col-span-2 space-y-4">
            <div class="flex items-center gap-2 font-semibold text-lg text-white">
              <span class="size-7 rounded-lg bg-(--brand) text-white flex items-center justify-center text-sm font-bold">
                {{ titleStr.charAt(0) }}
              </span>
              <span>{{ titleStr }}</span>
            </div>
            <p class="text-sm text-stone-400 max-w-sm">
              Professional {{ categoryStr }} services dedicated to patient care and well-being in {{ cityStr }}.
            </p>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-stone-200">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-stone-200">Contact Us</h4>
            <ul class="space-y-2 text-sm">
              <li v-if="phoneStr">
                <a :href="`tel:${phoneStr.replace(/\s+/g, '')}`" class="hover:text-white transition-colors">{{ phoneStr }}</a>
              </li>
              <li><span>{{ addressStr }}</span></li>
            </ul>
          </div>
        </div>

        <div class="mt-12 pt-8 border-t border-stone-800 flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500">
          <p>&copy; {{ currentYear }} {{ titleStr }}. All rights reserved.</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-stone-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <a 
        v-if="phoneStr" 
        :href="`tel:${phoneStr.replace(/\s+/g, '')}`" 
        class="flex-1 inline-flex items-center justify-center h-11 rounded-xl bg-(--brand) text-white font-medium text-sm shadow-xs"
      >
        <UIcon name="i-lucide-phone" class="size-4 mr-2" />
        Call Now
      </a>
      <a 
        :href="mapDirectionsUrl" 
        target="_blank" 
        rel="noopener noreferrer"
        class="flex-1 inline-flex items-center justify-center h-11 rounded-xl bg-stone-100 hover:bg-stone-200 text-stone-800 font-medium text-sm border border-stone-200"
      >
        <UIcon name="i-lucide-navigation" class="size-4 mr-2" />
        Directions
      </a>
    </div>
  </div>
</template>
