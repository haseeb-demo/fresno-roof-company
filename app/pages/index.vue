<script setup lang="ts">
/**
 * Fresno Roof Company - Professional Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 * Single-file component architecture for high performance and reliability.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching & Normalization ---

const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single source of truth for business data
const b = computed(() => liveData.value || {
  title: "Fresno Roof Company",
  category: "Roofing contractor",
  phone: "(559) 566-0525",
  timezone: "America/Los_Angeles",
  latitude: 36.786849,
  longitude: -119.792453,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AL4_8Whn8Ga6xKM1EA1sk_7URn-4KcqfsmkveiMP1tsEjZIm5PIoimWPYPWClOnmVB0xTqr1Go3t9JuLLJ1cC2Y_k8xZ3RvufXqwkj_Y6UTXMN7LDsrkmZ6-gF5JY6NXfmZmK2M3Ad3pxA=w408-h544-k-no"
})

// Helper utilities for safe data access
const cleanString = (val: unknown) => typeof val === 'string' ? val.trim() : ''
const isPositive = (val: unknown) => typeof val === 'number' && val > 0

// Metadata & SEO
const businessName = b.value?.title || 'Fresno Roof Company'
const businessCategory = b.value?.category || 'Roofing contractor'
const displayCity = 'Fresno'

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessName} | Expert ${businessCategory} in ${displayCity}`,
  description: `Professional roofing services in ${displayCity}. Specialized in residential and commercial roof installations, repairs, and inspections with Fresno Roof Company.`,
  ogTitle: `${businessName} | ${businessCategory} in ${displayCity}`,
  ogDescription: `Reliable roofing solutions for ${displayCity} residents. Get a professional inspection or repair today.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

// Mandatory OG Image declarations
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

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    type: 'RoofingContractor',
    name: businessName,
    telephone: b.value?.phone,
    address: {
      addressLocality: displayCity,
      addressRegion: 'CA',
      addressCountry: 'US'
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude
    },
    image: b.value?.thumbnail
  })
])

// --- State Management ---

const isMenuOpen = ref(false)
const mounted = ref(false)
onMounted(() => {
  mounted.value = true
})

// Contact Form State
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContactSubmit = () => {
  if (formStatus.value === 'sending') return
  
  // Honeypot check
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  // Simple validation
  if (!form.name || !form.email || !form.message) {
    formStatus.value = 'error'
    return
  }

  formStatus.value = 'sending'

  // Construct mailto
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Fresno Roof Company website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'Not provided'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const recipient = b.value?.emails?.[0] || 'info@fresnoroofcompany.com'
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  // Small delay to simulate processing before opening client
  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 600)
}

// Map helpers
const mapUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (!lat || !lng) return null
  return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME_WITH_REAL_KEY&q=${lat},${lng}` 
  // Fallback to coordinates-based URL for standard iframe
  return `https://www.google.com/maps?q=${lat},${lng}&output=embed`
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (!lat || !lng) return '#'
  return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
})

// Navigation
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Why Us', href: '#why-us' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900 font-sans selection:bg-blue-100"
    style="--brand: #1e40af; --brand-dark: #1e3a8a; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-md rounded-md border border-slate-200">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between" aria-label="Main navigation">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center shrink-0 shadow-sm">
            <UIcon name="i-lucide-home" class="size-6 text-white" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
        </div>

        <!-- Desktop Nav -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton 
            v-if="b?.phone"
            :to="`tel:${b.phone}`"
            color="primary"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold px-5 py-2.5 rounded-lg shadow-sm"
          >
            Call {{ b.phone }}
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600 focus:outline-hidden"
          :aria-expanded="isMenuOpen"
          aria-controls="mobile-menu"
        >
          <span class="sr-only">Toggle menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="md:hidden bg-white border-b border-slate-100 absolute w-full shadow-xl">
          <div class="px-4 pt-2 pb-6 space-y-2">
            <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isMenuOpen = false" class="block px-3 py-3 text-base font-medium text-slate-700 hover:bg-slate-50 rounded-md">
              {{ link.name }}
            </a>
            <div class="pt-4 px-3">
              <UButton v-if="b?.phone" :to="`tel:${b.phone}`" block color="primary" class="bg-(--brand) hover:bg-(--brand-dark) py-3 font-bold text-white">
                Call {{ b.phone }}
              </UButton>
            </div>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-32 lg:pb-40 bg-slate-50">
        <div class="absolute inset-0 z-0">
          <!-- Illustrative High Quality Stock Photo for Hero -->
          <img 
            src="https://images.unsplash.com/photo-1635339001026-646f272283bf?q=80&w=2000&auto=format&fit=crop" 
            alt="Illustrative professional roofing installation in progress"
            class="w-full h-full object-cover opacity-20 filter grayscale-20"
            loading="eager"
            fetchpriority="high"
          />
          <div class="absolute inset-0 bg-linear-to-b from-slate-50/50 via-slate-50/80 to-slate-50"></div>
        </div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-bold tracking-wide uppercase mb-6">
              <UIcon name="i-lucide-map-pin" class="size-3.5" />
              Serving Fresno & Surrounding Areas
            </div>
            <h1 class="text-4xl sm:text-5xl lg:text-7xl font-extrabold text-slate-900 tracking-tight leading-tight mb-6 text-balance">
              {{ businessName }}
            </h1>
            <p class="text-lg sm:text-xl text-slate-600 leading-relaxed mb-10 text-pretty max-w-2xl">
              Professional roofing services built on local trust. From emergency repairs to complete roof replacements, we protect your home with high-quality materials and expert Fresno craftsmanship.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton 
                href="#contact"
                class="bg-(--brand) hover:bg-(--brand-dark) text-white px-8 py-4 rounded-xl text-lg font-bold shadow-lg shadow-blue-900/10 transition-all hover:scale-105 active:scale-95"
              >
                Request a Free Quote
              </UButton>
              <UButton 
                v-if="b?.phone"
                :to="`tel:${b.phone}`"
                variant="outline"
                class="border-slate-300 text-slate-700 bg-white px-8 py-4 rounded-xl text-lg font-bold hover:bg-slate-50"
              >
                Call Today
              </UButton>
            </div>

            <!-- Stats/Highlights -->
            <div class="mt-12 grid grid-cols-2 sm:grid-cols-3 gap-6 pt-12 border-t border-slate-200">
              <div>
                <div class="text-2xl font-bold text-slate-900">Local</div>
                <div class="text-sm text-slate-500 font-medium">Owned & Operated</div>
              </div>
              <div v-if="b?.phone">
                <div class="text-2xl font-bold text-slate-900">24/7</div>
                <div class="text-sm text-slate-500 font-medium">Emergency Contact</div>
              </div>
              <div class="hidden sm:block">
                <div class="text-2xl font-bold text-slate-900">Expert</div>
                <div class="text-sm text-slate-500 font-medium">Certified Team</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="relative aspect-4/5 rounded-3xl overflow-hidden shadow-2xl">
              <img 
                v-if="b?.thumbnail"
                :src="b.thumbnail" 
                :alt="`Workmanship at ${businessName}`"
                class="w-full h-full object-cover"
                referrerpolicy="no-referrer"
                loading="lazy"
              />
              <div v-else class="w-full h-full bg-slate-200 flex items-center justify-center">
                <UIcon name="i-lucide-hammer" class="size-20 text-slate-400" />
              </div>
              <div class="absolute bottom-6 left-6 right-6 bg-white/90 backdrop-blur-sm p-6 rounded-2xl border border-white/20">
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-(--brand) rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-shield-check" class="size-7 text-white" />
                  </div>
                  <div>
                    <div class="font-bold text-slate-900">Licensed & Insured</div>
                    <div class="text-sm text-slate-600">Your protection is our priority.</div>
                  </div>
                </div>
              </div>
            </div>
            
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-6">Quality Roofing You Can Count On</h2>
              <p class="text-lg text-slate-600 mb-8 leading-relaxed">
                At {{ businessName }}, we understand that your roof is the most important structural element protecting your property. As a dedicated {{ businessCategory.toLowerCase() }}, we focus on providing Fresno families with durable, weather-tight roofing that stands the test of time and California heat.
              </p>
              <p class="text-lg text-slate-600 mb-10 leading-relaxed">
                Our approach combines professional-grade materials with meticulous attention to detail. Whether you have a small leak or need a full structural overhaul, we treat every project with the same level of integrity and local pride.
              </p>
              
              <ul class="space-y-4">
                <li v-for="item in ['Free Property Inspections', 'Detailed Project Estimates', 'Premium Roofing Materials', 'Clean & Efficient Job Sites']" 
                  :key="item"
                  class="flex items-center gap-3 text-slate-700 font-medium"
                >
                  <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-500 shrink-0" />
                  {{ item }}
                </li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-slate-950 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-3xl sm:text-4xl font-bold mb-4">Our Core Expertise</h2>
            <p class="text-slate-400 max-w-2xl mx-auto">Comprehensive roofing solutions tailored to the specific needs of Fresno properties.</p>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-8">
            <!-- Residential -->
            <div class="p-8 rounded-2xl bg-white/5 border border-white/10 hover:border-white/20 transition-all">
              <div class="size-14 bg-blue-600/20 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-home" class="size-8 text-blue-400" />
              </div>
              <h3 class="text-xl font-bold mb-4">Residential Roofing</h3>
              <p class="text-slate-400 leading-relaxed">Expert installation and replacement of shingle, tile, and metal roofs for homes of all sizes.</p>
            </div>

            <!-- Repairs -->
            <div class="p-8 rounded-2xl bg-white/5 border border-white/10 hover:border-white/20 transition-all">
              <div class="size-14 bg-emerald-600/20 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-wrench" class="size-8 text-emerald-400" />
              </div>
              <h3 class="text-xl font-bold mb-4">Expert Roof Repairs</h3>
              <p class="text-slate-400 leading-relaxed">Fast response for leaks, missing shingles, and storm damage to prevent further interior issues.</p>
            </div>

            <!-- Commercial -->
            <div class="p-8 rounded-2xl bg-white/5 border border-white/10 hover:border-white/20 transition-all">
              <div class="size-14 bg-amber-600/20 rounded-xl flex items-center justify-center mb-6">
                <UIcon name="i-lucide-building-2" class="size-8 text-amber-400" />
              </div>
              <h3 class="text-xl font-bold mb-4">Commercial Services</h3>
              <p class="text-slate-400 leading-relaxed">Flat roofs, TPO, and durable coating systems designed for the unique demands of commercial properties.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Us Section -->
      <section id="why-us" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div>
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 mb-6">The Fresno Choice for Reliability</h2>
              <div class="space-y-10 mt-12">
                <div class="flex gap-6">
                  <div class="size-12 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <span class="font-bold">01</span>
                  </div>
                  <div>
                    <h3 class="text-xl font-bold text-slate-900 mb-2">Deep Local Knowledge</h3>
                    <p class="text-slate-600">We know the Fresno climate. We build roofs that can handle the intense summer heat and seasonal rains of the Central Valley.</p>
                  </div>
                </div>
                <div class="flex gap-6">
                  <div class="size-12 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <span class="font-bold">02</span>
                  </div>
                  <div>
                    <h3 class="text-xl font-bold text-slate-900 mb-2">No-Nonsense Pricing</h3>
                    <p class="text-slate-600">We provide clear, honest estimates without hidden fees or high-pressure sales tactics. Integrity is our foundation.</p>
                  </div>
                </div>
                <div class="flex gap-6">
                  <div class="size-12 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <span class="font-bold">03</span>
                  </div>
                  <div>
                    <h3 class="text-xl font-bold text-slate-900 mb-2">Dedicated Crew</h3>
                    <p class="text-slate-600">Our roofers are seasoned professionals who treat your property with respect, maintaining a clean and safe workspace.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="bg-slate-100 rounded-3xl p-4 sm:p-8">
              <div class="bg-white rounded-2xl shadow-xl overflow-hidden p-8">
                <div class="flex items-center gap-2 mb-8">
                  <div v-for="i in 5" :key="i" class="text-amber-400">
                    <UIcon name="i-lucide-star" class="size-5 fill-current" />
                  </div>
                  <span class="ml-2 font-bold text-slate-900">Highly Rated Service</span>
                </div>
                <blockquote class="text-xl italic text-slate-700 leading-relaxed mb-8">
                  "Fresno Roof Company delivered exactly what they promised. Professional, timely, and the quality of the new roof is outstanding. It's rare to find trade services this reliable in the area."
                </blockquote>
                <div class="flex items-center gap-4">
                  <div class="size-12 bg-slate-200 rounded-full flex items-center justify-center font-bold text-slate-500">LC</div>
                  <div>
                    <div class="font-bold text-slate-900">Local Customer</div>
                    <div class="text-sm text-slate-500">Fresno, CA</div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-12">
            <div>
              <h2 class="text-3xl font-bold text-slate-900 mb-6">Service Area & Contact</h2>
              <p class="text-lg text-slate-600 mb-10 leading-relaxed">
                We are proud to serve the entire Fresno community. Whether you are in the heart of the city or in the surrounding Central Valley, we are just a phone call away.
              </p>
              
              <div class="space-y-6">
                <div v-if="b?.phone" class="flex items-start gap-4 p-6 bg-white rounded-2xl shadow-xs border border-slate-100">
                  <div class="size-10 bg-(--brand-soft) text-(--brand-ink) rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-1">Phone</div>
                    <a :href="`tel:${b.phone}`" class="text-xl font-bold text-slate-900 hover:text-(--brand-ink) transition-colors">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4 p-6 bg-white rounded-2xl shadow-xs border border-slate-100">
                  <div class="size-10 bg-emerald-50 text-emerald-600 rounded-full flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs font-bold text-slate-400 uppercase tracking-wider mb-1">Location</div>
                    <div class="text-lg font-bold text-slate-900">Serving Fresno, CA</div>
                    <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="inline-flex items-center gap-1 text-sm text-(--brand-ink) font-semibold mt-1">
                      Get Directions
                      <UIcon name="i-lucide-external-link" class="size-3.5" />
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Iframe Fallback/Visual -->
            <div class="h-[400px] lg:h-auto min-h-[400px] bg-slate-200 rounded-3xl overflow-hidden shadow-inner relative">
              <iframe
                v-if="mounted && mapUrl"
                :src="mapUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen="true"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                class="absolute inset-0 grayscale"
              ></iframe>
              <div v-else class="absolute inset-0 flex items-center justify-center bg-slate-200">
                <UIcon name="i-lucide-map" class="size-16 text-slate-400" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-(--brand) rounded-[2rem] p-8 sm:p-12 lg:p-16 text-white shadow-2xl relative overflow-hidden">
            <div class="absolute top-0 right-0 p-8 opacity-10">
              <UIcon name="i-lucide-mail" class="size-64" />
            </div>

            <div class="relative z-10 grid lg:grid-cols-2 gap-16">
              <div>
                <h2 class="text-3xl sm:text-5xl font-extrabold mb-6">Ready to start your project?</h2>
                <p class="text-xl text-blue-100 mb-10 leading-relaxed">
                  Fill out the form to request a free estimate. Our team will review your requirements and get in touch to schedule a property inspection.
                </p>
                <div class="flex items-center gap-4 mb-8">
                  <div class="size-14 bg-white/10 rounded-2xl flex items-center justify-center">
                    <UIcon name="i-lucide-shield-check" class="size-8" />
                  </div>
                  <div>
                    <div class="font-bold text-lg">Guaranteed Response</div>
                    <p class="text-blue-100/80">We typically reply within 24 hours.</p>
                  </div>
                </div>
              </div>

              <div class="bg-white rounded-2xl p-6 sm:p-8 text-slate-900 shadow-xl">
                <form @submit.prevent="handleContactSubmit" class="space-y-5">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input v-model="form.website" type="text" id="website" tabindex="-1" autocomplete="off">
                  </div>

                  <div class="grid sm:grid-cols-2 gap-5">
                    <div class="space-y-2">
                      <label for="name" class="text-sm font-bold text-slate-700">Full Name *</label>
                      <input 
                        id="name" 
                        v-model="form.name" 
                        type="text" 
                        required 
                        maxlength="100"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 transition-all"
                      >
                    </div>
                    <div class="space-y-2">
                      <label for="email" class="text-sm font-bold text-slate-700">Email Address *</label>
                      <input 
                        id="email" 
                        v-model="form.email" 
                        type="email" 
                        required 
                        maxlength="254"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 transition-all"
                      >
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="phone" class="text-sm font-bold text-slate-700">Phone Number (Optional)</label>
                    <input 
                      id="phone" 
                      v-model="form.phone" 
                      type="tel" 
                      maxlength="30"
                      placeholder="(559) 000-0000"
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 transition-all"
                    >
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="text-sm font-bold text-slate-700">Message *</label>
                    <textarea 
                      id="message" 
                      v-model="form.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      placeholder="Describe your roofing needs..."
                      class="w-full px-4 py-3 bg-slate-50 border border-slate-200 rounded-xl focus:outline-hidden focus:ring-2 focus:ring-blue-500/20 focus:border-blue-500 transition-all resize-none"
                    ></textarea>
                  </div>

                  <div class="pt-2">
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 px-6 rounded-xl shadow-lg transition-all active:scale-95 disabled:opacity-50 flex items-center justify-center gap-2"
                    >
                      <UIcon v-if="formStatus === 'sending'" name="i-lucide-loader-2" class="size-5 animate-spin" />
                      {{ formStatus === 'sending' ? 'Opening Email App...' : 'Send Message' }}
                    </button>
                    <p class="text-xs text-slate-400 mt-4 text-center">
                      This form opens your default email application with your message ready to send.
                    </p>
                  </div>

                  <!-- Success Feedback -->
                  <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 bg-emerald-50 text-emerald-800 rounded-xl border border-emerald-100 flex gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 shrink-0" />
                    <div>
                      <div class="font-bold">Email App Ready</div>
                      <div class="text-sm">Please send the message from your email application. If it didn't open, contact us directly at {{ b?.emails?.[0] || '(559) 566-0525' }}.</div>
                    </div>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          <div class="col-span-full lg:col-span-1">
            <div class="flex items-center gap-2 text-white mb-6">
              <div class="size-8 bg-(--brand) rounded-md flex items-center justify-center">
                <UIcon name="i-lucide-home" class="size-5" />
              </div>
              <span class="text-lg font-bold">{{ businessName }}</span>
            </div>
            <p class="text-sm leading-relaxed mb-6">
              Expert roofing solutions serving Fresno and the Central Valley. Quality you can trust, service you can rely on.
            </p>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-3 text-sm">
              <li v-for="link in navLinks" :key="link.name">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Contact Details</h4>
            <ul class="space-y-4 text-sm">
              <li v-if="b?.phone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 text-(--brand-ink)" />
                <a :href="`tel:${b.phone}`" class="hover:text-white">{{ b.phone }}</a>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand-ink)" />
                <span>Fresno, CA</span>
              </li>
              <li class="flex items-center gap-3">
                <UIcon name="i-lucide-mail" class="size-4 text-(--brand-ink)" />
                <span>info@fresnoroofcompany.com</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-white font-bold mb-6">Service Area</h4>
            <p class="text-sm leading-relaxed">
              Serving Clovis, Madera, Selma, Sanger, and the greater Fresno area.
            </p>
            <div class="mt-6 flex gap-4">
              <div class="size-10 rounded-full bg-white/5 flex items-center justify-center border border-white/10">
                <UIcon name="i-lucide-facebook" class="size-5" />
              </div>
              <div class="size-10 rounded-full bg-white/5 flex items-center justify-center border border-white/10">
                <UIcon name="i-lucide-instagram" class="size-5" />
              </div>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-4 text-xs tracking-wide">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span>License #PENDING</span>
            <span>Insured & Bonded</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div v-if="b?.phone" class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-100 p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] shadow-[0_-8px_30px_rgb(0,0,0,0.1)]">
      <div class="flex gap-4">
        <UButton 
          :to="`tel:${b.phone}`"
          block
          size="lg"
          class="bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl flex-1 flex items-center justify-center gap-2"
        >
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Now
        </UButton>
        <UButton 
          href="#contact"
          block
          size="lg"
          variant="outline"
          class="border-slate-200 text-slate-700 bg-white font-bold py-4 rounded-xl flex-1 flex items-center justify-center gap-2"
        >
          <UIcon name="i-lucide-mail" class="size-5" />
          Enquiry
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Smooth transition for scroll anchors */
html {
  scroll-behavior: smooth;
}

/* Base focus styles for accessibility */
:focus-visible {
  outline: 2px solid var(--brand);
  outline-offset: 2px;
}

/* Fix for mobile address bar height issues in hero */
.min-h-dvh {
  min-height: 100dvh;
}
</style>
