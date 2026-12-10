<script setup lang="ts">
/**
 * Zain Dental Clinic - Professional Landing Page
 * Built with Nuxt 4, Nuxt UI, and Tailwind CSS v4.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---

const { data: infoData } = await useFetch('/api/info.json', {
  default: () => null
})

// --- Defensive Data Normalization ---

const b = computed(() => {
  const data = infoData.value || {}
  
  const clean = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
  const isValid = (val: string) => val && val.toLowerCase() !== 'n/a'
  const getClean = (val: unknown) => {
    const s = clean(val)
    return isValid(s) ? s : ''
  }

  // Deduplicate and clean reviews
  const rawReviews = [...(data.user_reviews || []), ...(data.user_reviews_extended || [])]
  const seenIds = new Set()
  const reviews = rawReviews.filter(r => {
    if (!r || !r.review_id || seenIds.has(r.review_id)) return false
    seenIds.add(r.review_id)
    return !!(r.Description || r.text_original || r.text_translated)
  }).slice(0, 6)

  // Extract Gallery
  const reviewImages = reviews.flatMap(r => Array.isArray(r.Images) ? r.Images : [])
  const gallery = [...new Set([...(data.images || []), ...reviewImages])].slice(0, 9)

  return {
    title: getClean(data.title) || 'Zain Dental Clinic',
    category: getClean(data.category) || 'Dental Clinic',
    description: getClean(data.description),
    phone: getClean(data.phone),
    address: getClean(data.address),
    city: getClean(data.complete_address?.city) || 'Islamabad',
    borough: getClean(data.complete_address?.borough),
    rating: Number.isFinite(data.review_rating) ? data.review_rating : null,
    reviewCount: Number.isFinite(data.review_count) ? data.review_count : null,
    hours: data.open_hours || null,
    timezone: data.timezone || 'Asia/Karachi',
    lat: Number.isFinite(data.latitude) ? data.latitude : null,
    lng: Number.isFinite(data.longitude || data.longtitude) ? (data.longitude || data.longtitude) : null,
    thumbnail: data.thumbnail,
    reviews,
    gallery,
    links: {
      maps: data.link,
      website: getClean(data.web_site),
    }
  }
})

// --- SEO & Meta ---

const pageTitle = `${b.value.title} | ${b.value.category} in ${b.value.city}`
const seoDescription = b.value.description || `Visit ${b.value.title} in ${b.value.city} for professional dental services. Rated ${b.value.rating}/5 by ${b.value.reviewCount} patients.`

useSeoMeta({
  title: pageTitle,
  description: seoDescription,
  ogTitle: pageTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// --- Structured Data ---

useSchemaOrg([
  defineLocalBusiness({
    type: 'Dentist',
    name: b.value.title,
    address: {
      addressLocality: b.value.city,
      addressCountry: 'PK',
      streetAddress: b.value.address
    },
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    ratingValue: b.value.rating,
    reviewCount: b.value.reviewCount,
    image: b.value.thumbnail
  })
])

// --- OG Images (Mandatory) ---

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

// --- State & Logic ---

const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// --- Form Logic ---

const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

function validateForm() {
  let valid = true
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email is required' : ''
  formErrors.message = !form.message.trim() ? 'Message is required' : ''
  
  if (formErrors.name || formErrors.email || formErrors.message) valid = false
  return valid
}

function handleContactSubmit() {
  if (form.website) { // Honeypot
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name.trim()} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name.trim()}\n` +
    `Email: ${form.email.trim()}\n` +
    `Phone: ${form.phone.trim() || 'Not provided'}\n\n` +
    `Message:\n${form.message.trim()}`
  )
  
  const mailtoUrl = `mailto:zaindentalclinic@example.com?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  formStatus.value = 'success'
}

// --- Helpers ---

const formatPhoneUrl = (p: string) => `tel:${p.replace(/\s+/g, '')}`
const handleImageError = (e: Event) => {
  (e.target as HTMLImageElement).style.display = 'none'
}
</script>

<template>
  <div 
    class="min-h-screen bg-white font-sans text-gray-900 selection:bg-teal-100 selection:text-teal-900"
    style="
      --brand: #0d9488;
      --brand-dark: #0f766e;
      --brand-soft: #f0fdfa;
      --brand-ink: #134e4a;
    "
  >
    <!-- Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-md focus:bg-white focus:px-4 focus:py-2 focus:shadow-lg">
      Skip to content
    </a>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 w-full border-b border-gray-100 bg-white/90 backdrop-blur-md">
      <div class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <div class="flex items-center gap-2">
          <span class="text-xl font-bold tracking-tight text-(--brand-ink)">
            {{ b.title }}
          </span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex md:items-center md:gap-8">
          <a href="#about" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink)">About</a>
          <a href="#services" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink)">Services</a>
          <a href="#reviews" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink)">Reviews</a>
          <a href="#contact" class="text-sm font-medium text-gray-600 hover:text-(--brand-ink)">Contact</a>
          <UButton 
            v-if="b.phone" 
            :to="formatPhoneUrl(b.phone)" 
            color="teal" 
            variant="solid" 
            class="bg-(--brand) hover:bg-(--brand-dark)"
          >
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          class="flex size-10 items-center justify-center rounded-md md:hidden"
          @click="isMenuOpen = !isMenuOpen"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav Overlay -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="absolute inset-x-0 top-16 bg-white p-4 shadow-xl md:hidden">
          <nav class="flex flex-col gap-4">
            <a href="#about" @click="isMenuOpen = false" class="py-2 text-lg font-medium">About</a>
            <a href="#services" @click="isMenuOpen = false" class="py-2 text-lg font-medium">Services</a>
            <a href="#reviews" @click="isMenuOpen = false" class="py-2 text-lg font-medium">Reviews</a>
            <a href="#contact" @click="isMenuOpen = false" class="py-2 text-lg font-medium">Contact</a>
            <UButton v-if="b.phone" :to="formatPhoneUrl(b.phone)" block color="teal" size="lg" class="bg-(--brand)">
              Call {{ b.phone }}
            </UButton>
          </nav>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-white py-16 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid items-center gap-12 lg:grid-cols-2">
            <div class="max-w-2xl">
              <UBadge v-if="b.category" variant="soft" color="teal" class="mb-4 bg-(--brand-soft) text-(--brand-ink)">
                {{ b.category }}
              </UBadge>
              <h1 class="text-4xl font-extrabold tracking-tight text-gray-900 sm:text-6xl text-balance">
                Professional Dental Care at {{ b.title }}
              </h1>
              <p class="mt-6 text-lg text-gray-600 text-pretty">
                Experience high-quality dentistry in the heart of {{ b.borough || b.city }}. We combine modern technology with gentle care to give you the smile you deserve.
              </p>
              
              <div class="mt-10 flex flex-wrap gap-4">
                <UButton size="xl" href="#contact" color="teal" class="bg-(--brand) hover:bg-(--brand-dark) px-8">
                  Book an Appointment
                </UButton>
                <UButton v-if="b.phone" size="xl" variant="outline" :to="formatPhoneUrl(b.phone)" color="teal" class="border-teal-600 text-teal-600">
                  Call {{ b.phone }}
                </UButton>
              </div>

              <div v-if="b.rating" class="mt-8 flex items-center gap-4 border-t border-gray-100 pt-8">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(b.rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-5 fill-current" />
                </div>
                <p class="text-sm font-medium text-gray-600">
                  <span class="text-gray-900">{{ b.rating }} Rating</span> from {{ b.reviewCount }} Patients
                </p>
              </div>
            </div>

            <div class="relative lg:block">
              <div class="aspect-4/5 overflow-hidden rounded-2xl shadow-2xl bg-teal-50">
                <img 
                  v-if="b.thumbnail"
                  :src="b.thumbnail" 
                  :alt="b.title"
                  class="h-full w-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                  @error="handleImageError"
                >
                <div v-else class="flex h-full items-center justify-center">
                  <UIcon name="i-lucide-hospital" class="size-24 text-teal-200" />
                </div>
              </div>
              <!-- Floating Card -->
              <div class="absolute -bottom-6 -left-6 hidden rounded-xl bg-white p-6 shadow-xl sm:block border border-gray-50">
                <div class="flex items-center gap-4">
                  <div class="rounded-full bg-(--brand-soft) p-3">
                    <UIcon name="i-lucide-check-circle" class="size-6 text-(--brand-ink)" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-gray-900">Modern Facilities</p>
                    <p class="text-xs text-gray-500">Sterilized & Professional</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="border-y border-gray-100 bg-gray-50/50 py-12">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-8 md:grid-cols-4">
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">{{ b.rating || '4.8' }}</p>
              <p class="mt-1 text-sm text-gray-500 uppercase tracking-wide">Patient Rating</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">{{ b.reviewCount || '60+' }}</p>
              <p class="mt-1 text-sm text-gray-500 uppercase tracking-wide">Happy Patients</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">Expert</p>
              <p class="mt-1 text-sm text-gray-500 uppercase tracking-wide">Dental Team</p>
            </div>
            <div class="text-center">
              <p class="text-3xl font-bold text-(--brand-ink)">Pain-Free</p>
              <p class="mt-1 text-sm text-gray-500 uppercase tracking-wide">Treatment</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">
                Dedicated to Your Oral Health
              </h2>
              <p class="mt-6 text-lg leading-relaxed text-gray-600 text-pretty">
                Located in the heart of G-9 Markaz, Islamabad, {{ b.title }} provides a comprehensive range of dental treatments. Our clinic is recognized by patients for its clean environment, professional staff, and aesthetic results.
              </p>
              <p class="mt-4 text-lg leading-relaxed text-gray-600">
                Our team, including experts like Dr. Iqra and Dr. Laiba, is committed to providing a painless and comfortable experience. Whether you need a routine checkup or complex restorative work, we ensure every patient leaves with a confident smile.
              </p>
              
              <ul class="mt-10 space-y-4">
                <li v-for="item in ['Sterilized Equipment', 'Expert Consultation', 'Aesthetic & Clean Clinic', 'Professional Dental Surgeons']" :key="item" class="flex items-center gap-3">
                  <UIcon name="i-lucide-check" class="size-5 text-teal-600" />
                  <span class="font-medium text-gray-700">{{ item }}</span>
                </li>
              </ul>
            </div>
            
            <div class="grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-12">
                <div class="aspect-square rounded-2xl bg-teal-100 overflow-hidden">
                   <img v-if="b.gallery[0]" :src="b.gallery[0]" alt="Clinic Interior" class="h-full w-full object-cover" loading="lazy" @error="handleImageError" />
                </div>
                <div class="aspect-square rounded-2xl bg-gray-100 overflow-hidden">
                   <img v-if="b.gallery[1]" :src="b.gallery[1]" alt="Patient Care" class="h-full w-full object-cover" loading="lazy" @error="handleImageError" />
                </div>
              </div>
              <div class="space-y-4">
                <div class="aspect-square rounded-2xl bg-gray-100 overflow-hidden">
                   <img v-if="b.gallery[2]" :src="b.gallery[2]" alt="Modern Equipment" class="h-full w-full object-cover" loading="lazy" @error="handleImageError" />
                </div>
                <div class="aspect-square rounded-2xl bg-teal-600 p-8 flex items-center justify-center text-white text-center">
                  <div>
                    <p class="text-2xl font-bold">100%</p>
                    <p class="text-xs uppercase">Hygiene Standard</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 bg-gray-50 py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Our Dental Services</h2>
            <p class="mx-auto mt-4 max-w-2xl text-lg text-gray-600">
              We offer a wide range of professional services to ensure your teeth stay healthy and strong.
            </p>
          </div>

          <div class="mt-16 grid gap-8 sm:grid-cols-2 lg:grid-cols-3">
            <div v-for="service in [
              { title: 'Scaling & Polishing', desc: 'Remove plaque and tartar for a brighter, healthier smile.', icon: 'i-lucide-sparkles' },
              { title: 'Dental Crowns', desc: 'Custom-made crowns to restore strength and appearance to damaged teeth.', icon: 'i-lucide-shield-check' },
              { title: 'Tooth Extraction', desc: 'Safe and painless removal of problematic or wisdom teeth.', icon: 'i-lucide-scissors' },
              { title: 'Dental Fillings', desc: 'High-quality restorations for cavities using durable materials.', icon: 'i-lucide-layers' },
              { title: 'General Checkups', desc: 'Comprehensive examinations to catch and prevent dental issues early.', icon: 'i-lucide-clipboard-list' },
              { title: 'Teeth Whitening', desc: 'Professional aesthetic treatments to brighten your natural smile.', icon: 'i-lucide-sun' }
            ]" :key="service.title" class="group relative rounded-2xl bg-white p-8 shadow-sm transition-all hover:-translate-y-1 hover:shadow-md">
              <div class="inline-flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink) mb-6 group-hover:bg-(--brand) group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-gray-900">{{ service.title }}</h3>
              <p class="mt-3 text-gray-600 leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col items-center justify-between gap-8 md:flex-row">
            <div>
              <h2 class="text-3xl font-bold tracking-tight text-gray-900 sm:text-4xl">Patient Stories</h2>
              <p class="mt-4 text-lg text-gray-600">See what our patients say about their experience at {{ b.title }}.</p>
            </div>
            <div v-if="b.rating" class="flex items-center gap-4 rounded-2xl bg-teal-50 px-6 py-4 border border-teal-100">
               <div class="text-center">
                 <p class="text-3xl font-bold text-(--brand-ink)">{{ b.rating }}</p>
                 <div class="flex text-amber-400">
                   <UIcon v-for="i in 5" :key="i" :name="i <= Math.round(b.rating) ? 'i-lucide-star' : 'i-lucide-star-half'" class="size-4 fill-current" />
                 </div>
               </div>
               <div class="h-10 w-px bg-teal-200"></div>
               <p class="text-sm font-medium text-(--brand-ink)">Verified Patient Reviews</p>
            </div>
          </div>

          <div class="mt-16 grid gap-8 md:grid-cols-2 lg:grid-cols-3">
            <div v-for="review in b.reviews" :key="review.review_id" class="flex flex-col rounded-2xl bg-white p-8 shadow-sm border border-gray-100">
              <div class="flex items-center gap-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <p class="font-bold text-gray-900">{{ review.Name || 'Anonymous' }}</p>
                  <p class="text-xs text-gray-500">{{ review.When }}</p>
                </div>
              </div>
              <div class="mt-4 flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" :name="i <= review.Rating ? 'i-lucide-star' : 'i-lucide-star-off'" class="size-4 fill-current" />
              </div>
              <blockquote class="mt-6 flex-grow text-gray-700 leading-relaxed text-pretty italic">
                "{{ review.Description || review.text_original }}"
              </blockquote>
              <div v-if="review.Images?.length" class="mt-6 flex gap-2 overflow-hidden">
                <img 
                  v-for="(img, idx) in review.Images.slice(0, 3)" 
                  :key="idx" 
                  :src="img" 
                  class="size-12 rounded-md object-cover"
                  loading="lazy"
                  @error="handleImageError"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours & Location -->
      <section class="bg-gray-900 py-20 text-white lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid gap-16 lg:grid-cols-2">
            <div>
              <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">Visit the Clinic</h2>
              <p class="mt-6 text-lg text-gray-400">
                We are conveniently located in G-9 Markaz, Islamabad. Drop by during our working hours or give us a call to book your slot.
              </p>
              
              <div class="mt-10 space-y-8">
                <div class="flex gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-white/10">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-teal-400" />
                  </div>
                  <div>
                    <p class="text-lg font-bold">Address</p>
                    <p class="text-gray-400">{{ b.address }}</p>
                    <a :href="b.links.maps" target="_blank" rel="noopener noreferrer" class="mt-2 inline-flex items-center gap-2 text-sm font-medium text-teal-400 hover:underline">
                      Get Directions <UIcon name="i-lucide-external-link" class="size-3" />
                    </a>
                  </div>
                </div>

                <div class="flex gap-4">
                  <div class="flex size-12 shrink-0 items-center justify-center rounded-xl bg-white/10">
                    <UIcon name="i-lucide-phone" class="size-6 text-teal-400" />
                  </div>
                  <div>
                    <p class="text-lg font-bold">Call Us</p>
                    <p class="text-gray-400">{{ b.phone }}</p>
                  </div>
                </div>
              </div>
            </div>

            <div class="rounded-2xl bg-white/5 p-8 backdrop-blur-sm border border-white/10">
              <h3 class="flex items-center gap-3 text-xl font-bold mb-8">
                <UIcon name="i-lucide-clock" class="text-teal-400" />
                Opening Hours
              </h3>
              <div class="space-y-4">
                <div 
                  v-for="(ranges, day) in b.hours" 
                  :key="day" 
                  class="flex items-center justify-between pb-4 border-b border-white/5 last:border-0"
                  :class="{ 'text-teal-400 font-bold': todayDay === day }"
                >
                  <span class="text-sm uppercase tracking-wider">{{ day }}</span>
                  <div class="text-right">
                    <p v-for="range in ranges" :key="range" class="text-sm">{{ range }}</p>
                  </div>
                </div>
              </div>
              <p class="mt-8 text-xs text-gray-500 italic">
                * Note: Hours may differ on public holidays.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="scroll-mt-24 py-20 lg:py-32">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="rounded-3xl bg-teal-50 p-8 md:p-16 lg:flex lg:items-center lg:gap-16">
            <div class="lg:max-w-md">
              <h2 class="text-3xl font-bold tracking-tight text-teal-900 sm:text-4xl">Send us an Enquiry</h2>
              <p class="mt-6 text-lg text-teal-800/80">
                Have a question about a treatment or want to book a specific time? Fill out the form and we'll get your message ready.
              </p>
              
              <div class="mt-10 space-y-6">
                <div class="flex items-center gap-4">
                  <div class="size-10 flex items-center justify-center rounded-full bg-teal-100 text-teal-900">
                    <UIcon name="i-lucide-mail" class="size-5" />
                  </div>
                  <p class="font-medium text-teal-900">Direct support: zaindental@example.com</p>
                </div>
              </div>
            </div>

            <div class="mt-12 w-full max-w-xl lg:mt-0">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                <!-- Honeypot -->
                <div class="sr-only">
                  <label for="website">Website</label>
                  <input id="website" v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid gap-6 sm:grid-cols-2">
                  <div class="space-y-2">
                    <label for="name" class="text-sm font-bold text-teal-900">Your Name *</label>
                    <input 
                      id="name" 
                      v-model="form.name" 
                      type="text" 
                      required
                      maxlength="100"
                      class="w-full rounded-xl border border-teal-200 bg-white px-4 py-3 text-gray-900 focus:border-teal-500 focus:outline-hidden focus:ring-2 focus:ring-teal-200 transition-all"
                      :aria-invalid="!!formErrors.name"
                      placeholder="John Doe"
                    />
                    <p v-if="formErrors.name" class="text-xs text-red-500">{{ formErrors.name }}</p>
                  </div>
                  <div class="space-y-2">
                    <label for="email" class="text-sm font-bold text-teal-900">Email Address *</label>
                    <input 
                      id="email" 
                      v-model="form.email" 
                      type="email" 
                      required
                      maxlength="254"
                      class="w-full rounded-xl border border-teal-200 bg-white px-4 py-3 text-gray-900 focus:border-teal-500 focus:outline-hidden focus:ring-2 focus:ring-teal-200 transition-all"
                      placeholder="john@example.com"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="phone" class="text-sm font-bold text-teal-900">Phone Number</label>
                  <input 
                    id="phone" 
                    v-model="form.phone" 
                    type="tel" 
                    maxlength="30"
                    class="w-full rounded-xl border border-teal-200 bg-white px-4 py-3 text-gray-900 focus:border-teal-500 focus:outline-hidden focus:ring-2 focus:ring-teal-200 transition-all"
                    placeholder="+92 000 0000000"
                  />
                </div>

                <div class="space-y-2">
                  <label for="message" class="text-sm font-bold text-teal-900">Message *</label>
                  <textarea 
                    id="message" 
                    v-model="form.message" 
                    rows="4" 
                    required
                    maxlength="2000"
                    class="w-full rounded-xl border border-teal-200 bg-white px-4 py-3 text-gray-900 focus:border-teal-500 focus:outline-hidden focus:ring-2 focus:ring-teal-200 transition-all"
                    placeholder="Tell us about your requirements..."
                  ></textarea>
                </div>

                <div class="flex flex-col gap-4">
                  <UButton 
                    type="submit" 
                    size="xl" 
                    block 
                    color="teal" 
                    :loading="formStatus === 'sending'"
                    class="bg-(--brand) hover:bg-(--brand-dark) py-4"
                  >
                    Open Email Application
                  </UButton>
                  <p class="text-xs text-teal-700/60 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="formStatus === 'success'" class="rounded-xl bg-teal-100 p-4 text-teal-900 text-sm font-medium" aria-live="polite">
                  Your email app should have opened. If it didn't, please email us directly at zaindental@example.com.
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-32">
        <div class="mx-auto max-w-3xl px-4 sm:px-6 lg:px-8">
          <h2 class="text-center text-3xl font-bold tracking-tight text-gray-900">Frequently Asked Questions</h2>
          <div class="mt-12 space-y-4">
            <UAccordion
              multiple
              variant="ghost"
              color="teal"
              :items="[
                { label: 'Where is Zain Dental Clinic located?', content: `We are located in G-9 Markaz, Islamabad. Specifically at Rohtas Rd, below D Watson Karachi Company Bus Stop.` },
                { label: 'What are your Friday hours?', content: 'On Fridays, we are open in the evening from 3:00 PM to 9:00 PM.' },
                { label: 'How can I book an appointment?', content: 'You can book by calling us at ' + b.phone + ' or by visiting the clinic during our opening hours.' },
                { label: 'Do you offer scaling and polishing?', content: 'Yes, scaling and polishing is one of our most frequent services and is highly rated by our patients.' }
              ]"
            />
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-50 border-t border-gray-100 py-12 md:py-20">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid gap-12 md:grid-cols-2 lg:grid-cols-4">
          <div class="col-span-full lg:col-span-1">
            <span class="text-xl font-bold text-(--brand-ink)">{{ b.title }}</span>
            <p class="mt-4 text-sm text-gray-500 leading-relaxed">
              Professional dental services in G-9 Markaz, Islamabad. Committed to excellence in oral health and patient care.
            </p>
          </div>
          
          <div>
            <h4 class="text-sm font-bold text-gray-900 uppercase tracking-widest">Quick Links</h4>
            <ul class="mt-6 space-y-4 text-sm text-gray-600">
              <li><a href="#about" class="hover:text-teal-600">About Clinic</a></li>
              <li><a href="#services" class="hover:text-teal-600">Dental Services</a></li>
              <li><a href="#reviews" class="hover:text-teal-600">Patient Reviews</a></li>
              <li><a href="#contact" class="hover:text-teal-600">Contact Us</a></li>
            </ul>
          </div>

          <div>
            <h4 class="text-sm font-bold text-gray-900 uppercase tracking-widest">Contact</h4>
            <ul class="mt-6 space-y-4 text-sm text-gray-600">
              <li class="flex items-start gap-3">
                <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-teal-600" />
                <span>{{ b.address }}</span>
              </li>
              <li v-if="b.phone" class="flex items-center gap-3">
                <UIcon name="i-lucide-phone" class="size-4 shrink-0 text-teal-600" />
                <span>{{ b.phone }}</span>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-sm font-bold text-gray-900 uppercase tracking-widest">Legal</h4>
            <p class="mt-6 text-sm text-gray-500">
              &copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.
            </p>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="fixed bottom-0 left-0 z-50 w-full border-t border-gray-100 bg-white p-4 pb-[calc(1rem+env(safe-area-inset-bottom))] md:hidden">
      <div class="flex gap-4">
        <UButton 
          v-if="b.phone" 
          :to="formatPhoneUrl(b.phone)" 
          size="lg" 
          block 
          color="teal" 
          class="bg-(--brand)"
          icon="i-lucide-phone"
        >
          Call
        </UButton>
        <UButton 
          v-if="b.links.maps" 
          :to="b.links.maps" 
          target="_blank" 
          size="lg" 
          block 
          variant="outline" 
          color="teal"
          icon="i-lucide-map"
        >
          Directions
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
/* Custom Brand Colors for Tailwind */
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #134e4a;
}

.text-pretty {
  text-wrap: pretty;
}

.text-balance {
  text-wrap: balance;
}
</style>
