<script setup lang="ts">
/**
 * Fresno Roof Company - Professional Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

// 1. Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source for business facts
const b = computed(() => live.value)

// 2. SEO & Metadata
const businessName = computed(() => b.value?.title || 'Fresno Roof Company')
const category = computed(() => b.value?.category || 'Roofing contractor')
const city = computed(() => b.value?.complete_address?.city || 'Fresno')
const phone = computed(() => b.value?.phone || '(559) 566-0525')

useSeoMeta({
  title: `${businessName.value} | Professional ${category.value} in ${city.value}`,
  description: `Looking for a reliable ${category.value} in ${city.value}? ${businessName.value} provides expert roofing solutions. Contact us today at ${phone.value} for professional service.`,
  ogTitle: `${businessName.value} | Roofing Services in ${city.value}`,
  ogDescription: `Expert ${category.value} serving ${city.value}. Professional quality and reliable service for all your roofing needs.`,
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

// 3. Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'RoofingContractor',
    name: businessName.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || '',
      addressLocality: b.value?.complete_address?.city || 'Fresno',
      addressRegion: b.value?.complete_address?.state || 'CA',
      postalCode: b.value?.complete_address?.postal_code || '',
      addressCountry: b.value?.complete_address?.country || 'US'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 36.786849,
      longitude: b.value?.longtitude || b.value?.longitude || -119.792453
    },
    telephone: phone.value,
    url: b.value?.web_site || '',
    image: b.value?.thumbnail || ''
  })
])

// 4. State & Helpers
const isMenuOpen = ref(false)
const currentYear = new Date().getFullYear()

function toggleMenu() {
  isMenuOpen.value = !isMenuOpen.value
}

function closeMenu() {
  isMenuOpen.value = false
}

// Contact Form State
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const submitEnquiry = async () => {
  if (form.website) {
    // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${form.name} via the website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone || 'Not provided'}\n\nMessage:\n${form.message}`
  )
  
  const recipient = b.value?.emails?.[0] || 'contact@fresnoroofcompany.com'
  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  // Simulate a slight delay for better UX feel
  await new Promise(resolve => setTimeout(resolve, 500))
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// 5. Computed Attributes & Assets
const heroImage = computed(() => {
  return b.value?.thumbnail || 'https://images.unsplash.com/photo-1632759145351-1d592919f522?auto=format&fit=crop&q=80&w=1200'
})

const hasLocation = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longtitude || b.value?.longitude
  return typeof lat === 'number' && typeof lng === 'number'
})

const mapsUrl = computed(() => {
  if (hasLocation.value) {
    const lat = b.value?.latitude
    const lng = b.value?.longtitude || b.value?.longitude
    return `https://www.google.com/maps/embed/v1/place?key=REPLACE_ME&q=${lat},${lng}`
  }
  return ''
})

const directionsUrl = computed(() => {
  if (hasLocation.value) {
    const lat = b.value?.latitude
    const lng = b.value?.longtitude || b.value?.longitude
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  return b.value?.link || '#'
})

// 6. Navigation items
const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Contact', href: '#contact' }
]

definePageMeta({
  colorMode: 'light'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})
</script>

<template>
  <div class="min-h-dvh bg-white font-sans text-neutral-900 isolate selection:bg-(--brand-soft) selection:text-(--brand-ink)" 
       style="--brand: #2563eb; --brand-dark: #1d4ed8; --brand-soft: #eff6ff; --brand-ink: #1e40af;">
    
    <!-- Header -->
    <header class="fixed top-0 z-50 w-full border-b border-neutral-100 bg-white/90 backdrop-blur-md">
      <nav class="mx-auto flex max-w-7xl items-center justify-between px-4 py-4 sm:px-6 lg:px-8">
        <a href="#" class="group flex items-center gap-2 text-xl font-bold tracking-tight text-neutral-900 transition-colors hover:text-(--brand-ink)">
          <UIcon name="i-lucide-square-dashed-bottom-code" class="size-6 text-(--brand)" />
          <span>{{ businessName }}</span>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden items-center gap-8 md:flex">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" 
             class="text-sm font-medium text-neutral-600 transition-colors hover:text-(--brand-ink)">
            {{ link.label }}
          </a>
          <a :href="`tel:${phone}`" 
             class="inline-flex items-center justify-center rounded-full bg-(--brand) px-5 py-2 text-sm font-semibold text-white shadow-sm transition-all hover:bg-(--brand-dark) focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-(--brand)">
            {{ phone }}
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button type="button" @click="toggleMenu" class="rounded-md p-2 text-neutral-600 md:hidden" 
                :aria-expanded="isMenuOpen" aria-controls="mobile-menu">
          <span class="sr-only">Open main menu</span>
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </nav>

      <!-- Mobile Menu -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="translate-y-1 opacity-0"
        enter-to-class="translate-y-0 opacity-100"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="translate-y-0 opacity-100"
        leave-to-class="translate-y-1 opacity-0"
      >
        <div v-if="isMenuOpen" id="mobile-menu" class="absolute inset-x-0 top-full bg-white px-4 py-6 shadow-xl md:hidden">
          <div class="flex flex-col gap-4">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" @click="closeMenu"
               class="text-lg font-medium text-neutral-900">
              {{ link.label }}
            </a>
            <hr class="border-neutral-100" />
            <a :href="`tel:${phone}`" class="flex items-center gap-2 text-lg font-bold text-(--brand-ink)">
              <UIcon name="i-lucide-phone" class="size-5" />
              {{ phone }}
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main>
      <!-- Hero Section -->
      <section class="relative flex min-h-[85dvh] items-center overflow-hidden pt-20">
        <div class="mx-auto grid max-w-7xl items-center gap-12 px-4 sm:px-6 lg:grid-cols-2 lg:px-8">
          <div class="relative z-10 space-y-8 py-12">
            <div class="inline-flex items-center gap-2 rounded-full bg-(--brand-soft) px-3 py-1 text-xs font-bold tracking-wide uppercase text-(--brand-ink)">
              <UIcon name="i-lucide-shield-check" class="size-3.5" />
              Certified Roofing Contractor
            </div>
            <h1 class="text-balance text-5xl font-extrabold tracking-tight text-neutral-900 sm:text-6xl">
              Expert Roofing Services in <span class="text-(--brand)">{{ city }}</span>
            </h1>
            <p class="max-w-xl text-pretty text-lg leading-relaxed text-neutral-600">
              {{ businessName }} provides professional roof installation, repair, and inspection services. We protect your home with durable materials and expert craftsmanship.
            </p>
            <div class="flex flex-wrap gap-4">
              <a href="#contact" class="inline-flex h-12 items-center justify-center rounded-xl bg-(--brand) px-8 text-base font-bold text-white shadow-md transition-all hover:bg-(--brand-dark) hover:shadow-lg">
                Get a Free Quote
              </a>
              <a :href="`tel:${phone}`" class="inline-flex h-12 items-center justify-center rounded-xl border-2 border-neutral-200 bg-white px-8 text-base font-bold text-neutral-900 transition-all hover:border-(--brand) hover:text-(--brand-ink)">
                Call Now
              </a>
            </div>
            <div class="flex items-center gap-6 pt-4">
              <div class="flex flex-col">
                <span class="text-2xl font-bold text-neutral-900">Professional</span>
                <span class="text-xs font-medium text-neutral-500 uppercase tracking-wider">Quality Standard</span>
              </div>
              <div class="h-10 w-px bg-neutral-200"></div>
              <div class="flex flex-col">
                <span class="text-2xl font-bold text-neutral-900">{{ city }}</span>
                <span class="text-xs font-medium text-neutral-500 uppercase tracking-wider">Local Experts</span>
              </div>
            </div>
          </div>
          <div class="relative lg:h-[600px]">
            <div class="absolute -right-24 -top-24 size-[500px] rounded-full bg-(--brand-soft)/50 blur-3xl"></div>
            <div class="relative h-full overflow-hidden rounded-3xl shadow-2xl">
              <img :src="heroImage" 
                   :alt="`${businessName} Roofing Work`" 
                   class="h-full w-full object-cover" 
                   fetchpriority="high"
                   loading="eager"
                   referrerpolicy="no-referrer"
                   decoding="async" />
              <div class="absolute inset-0 bg-linear-to-t from-black/40 to-transparent"></div>
              <div class="absolute bottom-6 left-6 right-6 rounded-2xl bg-white/90 p-4 backdrop-blur-sm">
                <div class="flex items-center gap-3">
                  <div class="flex size-10 items-center justify-center rounded-full bg-(--brand) text-white">
                    <UIcon name="i-lucide-house" class="size-5" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-neutral-900">Your Local Roofers</p>
                    <p class="text-xs text-neutral-600">Serving {{ city }} & Surrounding Areas</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-neutral-100 bg-neutral-50">
        <div class="mx-auto max-w-7xl px-4 py-12 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-award" class="size-8 text-(--brand) mb-3" />
              <span class="text-sm font-bold text-neutral-900">Expert Team</span>
              <span class="text-xs text-neutral-500">Skilled Contractors</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-clock" class="size-8 text-(--brand) mb-3" />
              <span class="text-sm font-bold text-neutral-900">Reliable</span>
              <span class="text-xs text-neutral-500">Timely Solutions</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-check-circle" class="size-8 text-(--brand) mb-3" />
              <span class="text-sm font-bold text-neutral-900">Guaranteed</span>
              <span class="text-xs text-neutral-500">Quality Materials</span>
            </div>
            <div class="flex flex-col items-center text-center">
              <UIcon name="i-lucide-map-pin" class="size-8 text-(--brand) mb-3" />
              <span class="text-sm font-bold text-neutral-900">Local</span>
              <span class="text-xs text-neutral-500">Fresno Community</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">
                Reliable Roofing Solutions for Your Peace of Mind
              </h2>
              <div class="mt-8 space-y-6 text-lg leading-relaxed text-neutral-600">
                <p>
                  At {{ businessName }}, we understand that your roof is the most important part of your property's structure. As a dedicated {{ category }}, we provide comprehensive services tailored to the specific needs of {{ city }} residents.
                </p>
                <p>
                  From minor leaks to complete roof replacements, our approach is built on transparency, quality, and durability. We use industry-standard materials to ensure your roof stands the test of time and weather.
                </p>
                <ul class="space-y-4">
                  <li v-for="item in ['Residential & Commercial', 'Detailed Inspections', 'Emergency Repairs', 'Energy-Efficient Options']" :key="item" class="flex items-center gap-3">
                    <UIcon name="i-lucide-check" class="size-5 text-(--brand)" />
                    <span class="font-medium text-neutral-900">{{ item }}</span>
                  </li>
                </ul>
              </div>
            </div>
            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-12">
                <div class="aspect-square rounded-2xl bg-neutral-100 overflow-hidden shadow-sm">
                  <img src="https://images.unsplash.com/photo-1504307651254-35680f356dfd?auto=format&fit=crop&q=80&w=400" alt="Roofing detail" class="h-full w-full object-cover" loading="lazy" />
                </div>
                <div class="aspect-video rounded-2xl bg-(--brand) p-6 text-white flex flex-col justify-end">
                  <p class="text-4xl font-bold">100%</p>
                  <p class="text-sm font-medium opacity-90 uppercase tracking-widest">Commitment</p>
                </div>
              </div>
              <div class="space-y-4">
                <div class="aspect-video rounded-2xl bg-neutral-900 p-6 text-white flex flex-col justify-end">
                  <UIcon name="i-lucide-construction" class="size-8 mb-2" />
                  <p class="font-bold">Built to Last</p>
                </div>
                <div class="aspect-square rounded-2xl bg-neutral-100 overflow-hidden shadow-sm">
                  <img src="https://images.unsplash.com/photo-1581094794329-c8112a89af12?auto=format&fit=crop&q=80&w=400" alt="Professional worker" class="h-full w-full object-cover" loading="lazy" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 bg-neutral-50 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="mb-16 text-center">
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">What We Do</h2>
            <p class="mt-4 text-lg text-neutral-600">Professional roofing services for every need.</p>
          </div>
          <div class="grid gap-8 md:grid-cols-3">
            <div v-for="service in [
              { title: 'Roof Installation', desc: 'Expert replacement and new roof installs using premium shingles and materials.', icon: 'i-lucide-hammer' },
              { title: 'Repair & Maintenance', desc: 'Quick fixes for leaks, storm damage, and preventative care to extend your roof\'s life.', icon: 'i-lucide-wrench' },
              { title: 'Inspection', desc: 'Detailed assessments of your roof\'s condition for peace of mind or real estate needs.', icon: 'i-lucide-search' }
            ]" :key="service.title" class="group rounded-3xl bg-white p-8 shadow-sm transition-all hover:-translate-y-1 hover:shadow-md">
              <div class="mb-6 inline-flex size-14 items-center justify-center rounded-2xl bg-(--brand-soft) text-(--brand) transition-colors group-hover:bg-(--brand) group-hover:text-white">
                <UIcon :name="service.icon" class="size-7" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900">{{ service.title }}</h3>
              <p class="mt-4 leading-relaxed text-neutral-600">
                {{ service.desc }}
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="relative overflow-hidden rounded-3xl bg-neutral-900 px-8 py-16 text-center text-white shadow-2xl">
            <div class="absolute -left-12 -top-12 size-64 rounded-full bg-(--brand) opacity-20 blur-3xl"></div>
            <div class="relative z-10 mx-auto max-w-2xl">
              <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">Ready to protect your home?</h2>
              <p class="mt-6 text-lg opacity-80">
                Get a professional assessment from {{ businessName }}. We're here to help you choose the best roofing solution for your needs.
              </p>
              <div class="mt-10 flex flex-wrap justify-center gap-4">
                <a href="#contact" class="inline-flex h-12 items-center justify-center rounded-xl bg-(--brand) px-8 text-base font-bold text-white shadow-md transition-all hover:bg-(--brand-dark)">
                  Request a Quote
                </a>
                <a :href="`tel:${phone}`" class="inline-flex h-12 items-center justify-center rounded-xl bg-white/10 px-8 text-base font-bold text-white backdrop-blur-sm transition-all hover:bg-white/20">
                  Call {{ phone }}
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="scroll-mt-24 py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <!-- Info Column -->
            <div class="space-y-12">
              <div>
                <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">Get in Touch</h2>
                <p class="mt-4 text-lg text-neutral-600">
                  Have questions or need an estimate? Contact {{ businessName }} today.
                </p>
              </div>

              <div class="grid gap-8">
                <div class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-neutral-900 uppercase tracking-widest">Phone</p>
                    <a :href="`tel:${phone}`" class="mt-1 block text-xl font-medium text-neutral-600 hover:text-(--brand)">{{ phone }}</a>
                  </div>
                </div>
                <div class="flex items-start gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand)">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-neutral-900 uppercase tracking-widest">Location</p>
                    <p class="mt-1 text-xl font-medium text-neutral-600">{{ city }}, CA</p>
                    <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="mt-2 inline-flex items-center gap-1 text-sm font-bold text-(--brand) hover:underline">
                      Get Directions <UIcon name="i-lucide-external-link" class="size-3.5" />
                    </a>
                  </div>
                </div>
              </div>

              <!-- Mini Map / Image -->
              <div class="overflow-hidden rounded-3xl border border-neutral-100 shadow-sm">
                <div v-if="hasLocation" class="aspect-video w-full bg-neutral-100">
                   <!-- Fallback to image if maps API not functional, following prompt guidelines -->
                   <img :src="`https://maps.googleapis.com/maps/api/staticmap?center=${b.value?.latitude},${b.value?.longtitude || b.value?.longitude}&zoom=14&size=600x300&key=REPLACE_ME`" 
                        class="h-full w-full object-cover" 
                        @error="(e) => (e.target as HTMLImageElement).src = 'https://images.unsplash.com/photo-1510519133417-24076cf9ad30?auto=format&fit=crop&q=80&w=600'" 
                        alt="Location Map" />
                </div>
                <div v-else class="aspect-video w-full bg-neutral-100 flex items-center justify-center p-8 text-center">
                  <p class="text-neutral-500 italic">Serving all of {{ city }} and surrounding communities.</p>
                </div>
              </div>
            </div>

            <!-- Form Column -->
            <div class="rounded-3xl border border-neutral-100 bg-white p-8 shadow-xl">
              <h3 class="text-2xl font-bold text-neutral-900">Send an Enquiry</h3>
              <p class="mt-2 text-neutral-600">We'll get back to you as soon as possible.</p>

              <form v-if="formStatus !== 'success'" @submit.prevent="submitEnquiry" class="mt-8 space-y-6">
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="space-y-2">
                  <label for="name" class="text-sm font-bold text-neutral-900 uppercase tracking-widest">Full Name</label>
                  <input id="name" v-model="form.name" type="text" required maxlength="100"
                         class="block w-full rounded-xl border-2 border-neutral-100 bg-neutral-50 px-4 py-3 text-neutral-900 transition-colors focus:border-(--brand) focus:bg-white focus:outline-hidden"
                         placeholder="John Doe" />
                </div>

                <div class="grid gap-6 md:grid-cols-2">
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-neutral-900 uppercase tracking-widest">Email Address</label>
                    <input id="email" v-model="form.email" type="email" required maxlength="254"
                           class="block w-full rounded-xl border-2 border-neutral-100 bg-neutral-50 px-4 py-3 text-neutral-900 transition-colors focus:border-(--brand) focus:bg-white focus:outline-hidden"
                           placeholder="john@example.com" />
                  </div>
                  <div class="space-y-2">
                    <label for="tel" class="text-sm font-bold text-neutral-900 uppercase tracking-widest">Phone Number</label>
                    <input id="tel" v-model="form.phone" type="tel" maxlength="30"
                           class="block w-full rounded-xl border-2 border-neutral-100 bg-neutral-50 px-4 py-3 text-neutral-900 transition-colors focus:border-(--brand) focus:bg-white focus:outline-hidden"
                           placeholder="(555) 000-0000" />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-neutral-900 uppercase tracking-widest">Message</label>
                  <textarea id="message" v-model="form.message" required maxlength="2000" rows="4"
                            class="block w-full rounded-xl border-2 border-neutral-100 bg-neutral-50 px-4 py-3 text-neutral-900 transition-colors focus:border-(--brand) focus:bg-white focus:outline-hidden"
                            placeholder="Tell us about your project..."></textarea>
                </div>

                <div class="space-y-4">
                  <button type="submit" :disabled="formStatus === 'sending'"
                          class="inline-flex w-full h-12 items-center justify-center rounded-xl bg-(--brand) px-8 text-base font-bold text-white shadow-md transition-all hover:bg-(--brand-dark) disabled:opacity-50">
                    <span v-if="formStatus === 'sending'">
                      <UIcon name="i-lucide-loader-2" class="mr-2 size-4 animate-spin" />
                      Processing...
                    </span>
                    <span v-else>Open Email Application</span>
                  </button>
                  <p class="text-xs text-center text-neutral-500 italic">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>
              </form>

              <div v-else class="flex flex-col items-center justify-center py-12 text-center" aria-live="polite">
                <div class="mb-4 flex size-16 items-center justify-center rounded-full bg-green-100 text-green-600">
                  <UIcon name="i-lucide-check" class="size-8" />
                </div>
                <h3 class="text-xl font-bold text-neutral-900">Enquiry Ready!</h3>
                <p class="mt-2 text-neutral-600">
                  Your email app should have opened. If it did not, contact us directly at <span class="font-bold">{{ b?.emails?.[0] || 'contact@fresnoroofcompany.com' }}</span>.
                </p>
                <button @click="formStatus = 'idle'" class="mt-8 text-sm font-bold text-(--brand) hover:underline">Send another message</button>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="bg-neutral-50 py-24">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <div class="mb-12 text-center">
            <h2 class="text-3xl font-bold tracking-tight text-neutral-900 sm:text-4xl">Common Questions</h2>
          </div>
          <div class="space-y-4">
            <details v-for="faq in [
              { q: 'What services do you provide?', a: `We specialize in ${category.value} services, including roof installation, repairs, and inspections in the ${city.value} area.` },
              { q: 'How can I get an estimate?', a: 'You can call us directly or use our contact form to request a quote. We provide detailed assessments for all projects.' },
              { q: 'Are you locally owned?', a: `Yes, ${businessName.value} is proud to serve the ${city.value} community and surrounding areas.` },
              { q: 'Do you offer emergency repairs?', a: 'We handle urgent roofing repairs. Contact us as soon as possible if you have a leak or storm damage.' }
            ]" :key="faq.q" class="group rounded-2xl border border-neutral-100 bg-white">
              <summary class="flex cursor-pointer items-center justify-between p-6 text-lg font-bold text-neutral-900 select-none">
                {{ faq.q }}
                <UIcon name="i-lucide-chevron-down" class="size-5 transition-transform group-open:rotate-180" />
              </summary>
              <div class="px-6 pb-6 text-neutral-600 leading-relaxed">
                {{ faq.a }}
              </div>
            </details>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-950 px-4 py-16 text-white sm:px-6 lg:px-8">
      <div class="mx-auto max-w-7xl">
        <div class="grid gap-12 lg:grid-cols-3">
          <div class="space-y-6">
            <a href="#" class="flex items-center gap-2 text-2xl font-bold tracking-tight">
              <UIcon name="i-lucide-square-dashed-bottom-code" class="size-8 text-(--brand)" />
              {{ businessName }}
            </a>
            <p class="max-w-xs text-neutral-400">
              Professional {{ category }} serving {{ city }} with quality craftsmanship and reliable service.
            </p>
            <div class="flex gap-4">
              <a v-if="b?.link" :href="b.link" target="_blank" rel="noopener noreferrer" class="flex size-10 items-center justify-center rounded-full bg-white/10 transition-colors hover:bg-(--brand)">
                <UIcon name="i-lucide-map" class="size-5" />
              </a>
            </div>
          </div>
          
          <div class="grid grid-cols-2 gap-8 lg:col-span-2">
            <div>
              <p class="text-sm font-bold uppercase tracking-widest text-(--brand)">Quick Links</p>
              <ul class="mt-6 space-y-4 text-neutral-400">
                <li v-for="link in navLinks" :key="link.href">
                  <a :href="link.href" class="transition-colors hover:text-white">{{ link.label }}</a>
                </li>
              </ul>
            </div>
            <div>
              <p class="text-sm font-bold uppercase tracking-widest text-(--brand)">Contact Info</p>
              <ul class="mt-6 space-y-4 text-neutral-400">
                <li class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 shrink-0 text-neutral-500" />
                  <a :href="`tel:${phone}`" class="hover:text-white">{{ phone }}</a>
                </li>
                <li class="flex items-center gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-neutral-500" />
                  <span>{{ city }}, CA</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
        
        <hr class="my-12 border-white/10" />
        
        <div class="flex flex-wrap items-center justify-between gap-4 text-sm text-neutral-500">
          <p>© {{ currentYear }} {{ businessName }}. All rights reserved.</p>
          <div class="flex gap-8">
            <span>{{ category }}</span>
            <span>Fresno, California</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 z-40 w-full border-t border-neutral-100 bg-white/95 px-4 py-3 shadow-2xl backdrop-blur-md md:hidden pb-[env(safe-area-inset-bottom)]">
      <div class="flex gap-3">
        <a :href="`tel:${phone}`" class="flex flex-1 items-center justify-center gap-2 rounded-xl bg-(--brand) py-3 font-bold text-white shadow-sm transition-all active:scale-95">
          <UIcon name="i-lucide-phone" class="size-5" />
          Call Now
        </a>
        <a :href="directionsUrl" target="_blank" rel="noopener noreferrer" class="flex flex-1 items-center justify-center gap-2 rounded-xl border-2 border-neutral-100 py-3 font-bold text-neutral-900 transition-all active:scale-95">
          <UIcon name="i-lucide-map-pin" class="size-5" />
          Directions
        </a>
      </div>
    </div>

    <!-- Skip Link -->
    <a href="#about" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-[100] focus:rounded-lg focus:bg-white focus:px-4 focus:py-2 focus:font-bold focus:text-(--brand) focus:shadow-xl focus:outline-2 focus:outline-(--brand)">
      Skip to content
    </a>
  </div>
</template>

<style>
/* Custom utility for the brand color if needed, but Tailwind v4 handles the variables well */
:root {
  --brand: #2563eb;
  --brand-dark: #1d4ed8;
  --brand-soft: #eff6ff;
  --brand-ink: #1e40af;
}

@keyframes entrance {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

main > section {
  animation: entrance 0.8s ease-out forwards;
}

@media (prefers-reduced-motion: reduce) {
  main > section {
    animation: none;
  }
  .scroll-smooth {
    scroll-behavior: auto !important;
  }
}
</style>
