<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

// Embedded fallback business data
const embeddedData = {
  longitude: 73.0307397,
  input_id: "18727e5f-a6e1-4c26-a87f-c43b0f5b8866",
  link: "https://www.google.com/maps/place/Zain+Dental+Clinic/data=!4m7!3m6!1s0x38dfbf3ba0bb6e53:0x9c1e38eba8425bf1!8m2!3d33.6902332!4d73.0307397!16s%2Fg%2F11ndwcv8ww!19sChIJU267oDu_3zgR8VtCqOs4Hpw?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  cid: "11249491504009468913",
  title: "Zain Dental Clinic",
  categories: ["Dental clinic"],
  category: "Dental clinic",
  address: "M2RJ+483 Zain Dental Clinic, Rohtas Rd, below D watson Karachi company Bus stop g9 markaz, G-9 Markaz G 9 Markaz G-9, Islamabad, Pakistan",
  open_hours: {
    Friday: ["3–9 PM"],
    Monday: ["10 AM–10 PM"],
    Saturday: ["10 AM–10 PM"],
    Sunday: ["11 AM–10 PM"],
    Thursday: ["10 AM–10 PM"],
    Tuesday: ["10 AM–10 PM"],
    Wednesday: ["10 AM–10 PM"]
  },
  popular_times: {},
  web_site: "",
  phone: "+92 314 5477439",
  plus_code: "",
  review_count: 65,
  review_rating: 4.8,
  reviews_per_rating: { "1": 2, "2": 1, "3": 1, "4": 2, "5": 59 },
  latitude: 33.6902332,
  longtitude: 73.0307397,
  status: "",
  description: "",
  reviews_link: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcK8cdFsmvn38j1tEGF-aIDydDYhOgSJfIatqYwx5NKiOX14uAtaDWPaEtNPcnwaR7HQge8RM0Wg-QfZCDuwkfOF3JWxfcEctRG_i9gWbuawV2_J4Bk-DaFf8fxgjXveFkkvL4RaDQxlVD_=w408-h544-k-no",
  timezone: "Asia/Karachi",
  price_range: "",
  data_id: "0x38dfbf3ba0bb6e53:0x9c1e38eba8425bf1",
  street_view_url": "",
  place_id: "ChIJU267oDu_3zgR8VtCqOs4Hpw",
  images: [],
  reservations: null,
  order_online: null,
  menu: { link: "", source: "" },
  complete_address: {
    borough: "G-9 Markaz G 9 Markaz G-9",
    street: "M2RJ+483, Rohtas Rd, below D watson Karachi company Bus stop g9 markaz",
    city: "Islamabad",
    postal_code: "",
    state: "",
    country: "PK"
  },
  credit_cards_accepted: null,
  about: null,
  user_reviews: [
    {
      Name: "Zeeshan Malik",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVf-HZFHPtkoGYMNP7fN_FCuadrGh5HZIV8LXbKIppVd2t_0IaM=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Just visited today for SCALING and polishing, such a clean and aesthetic clinic moreover the staff is so professional, will visit again INSHALLAH ❤️",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeQx6zIjqQ26mpSv_Wdy9jCLCPmoAIl3cGiPah_5UnusosgV4QIk66-NgmcNunF1jVPbLPcR_kFJ0V9MzQXMjM6frsz0DX2C7r2bFDYrfD3RjDx4L0lF64Syl8Cl0zTXQKexJOTgpRwiH4=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLd_iBGBhlC7S7VYWe7O6tVqf_uEz-4potqSj6XSHNNiGBWDEg__iTf3QkOKg-j8mYD8qjt0YAJGWdq0q01vQuBdoFa4kWAC8sM1mmQ5lW_-4ts9xx2dChdys7HPh_99U3aoqxSQ75edGOA=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLd32MWGrDsDhSyKpfh6l3qRkz5JVWWqmkGDo0iMwP4AnwVY2_6I9FZeOfF6ZMx4gwmM19ZEjYcGoabVb6PqlcXTmBabXoq8JgIYwPQ6GV6AAD6fXKrVwROERsut0eia6OnI81UHlP4iQAcU=k-no"
      ],
      When: "6 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT25aWk5XMWxYMGhWTW1GNGIwUkdNSGcxVm1nM1owRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/115617283509986190927/reviews?hl=en-US",
      published_at: "2026-05-12T19:15:38.192744Z"
    },
    {
      Name: "faris nasibovi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKzvtEfTtOy4z3f2bM0-ut7sU1cR_QqXEY3fpVCvnA0l4JiqQ=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "The clinic very good and the doctor Iqra was very experienced and i prefer to visit clinic .",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcK8cdFsmvn38j1tEGF-aIDydDYhOgSJfIatqYwx5NKiOX14uAtaDWPaEtNPcnwaR7HQge8RM0Wg-QfZCDuwkfOF3JWxfcEctRG_i9gWbuawV2_J4Bk-DaFf8fxgjXveFkkvL4RaDQxlVD_=k-no"
      ],
      When: "4 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT214YU1FTTNZelZrVEhabVZ6ZFlORzF4ZDNKRWFrRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/106399564953282686179/reviews?hl=en-US",
      published_at: "2026-08-06T11:17:37.472476Z"
    },
    {
      Name: "Shoaib Hussain",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIo8dibSs9fcpc7S9WGUqVUEmX3BGEWKnnH-Nun4_1sVBd2Ug=s120-c-rp-mo-br100",
      Rating: 4,
      Description: "I had scaling and polishing done by Dr laiba, she is very hard working and skilled dentist she diagnosed my problem accurately and gave me right treatment. I am satisfied by my treatment .",
      Images: null,
      When: "5 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21GTk9YaGlOMlU1YVhoV01UY3hRbVJLZW5KaGFsRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 4,
      author_url: "https://www.google.com/maps/contrib/105354938256606530618/reviews?hl=en-US",
      published_at: "2026-06-15T09:07:04.230119Z"
    },
    {
      Name: "Hira Fiaz",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWMHBkRVHuco7xwFqWFzFydBisKkVJ1KtNnoHR7yzwcLu-7df0_=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I always appreciate how they are on time, the hygienists are professional and friendly, great work done, and Dr. Iqra takes the time to answer my questions. Specifically today she spent extra time discussing new approaches\n\"Super caring, gentle, and they have a way to make your visit a little more relaxing\"",
      Images: null,
      When: "7 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xoVmNIWnhPR2RaTlRGaGJHNXJUVU5rT1ZOSVkxRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/103781877581582787625/reviews?hl=en-US",
      published_at: "2026-04-24T12:15:36.415461Z"
    },
    {
      Name: "Aurangzeb Qureshi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJAk7XYncadBeZkQrzs00R4K3phYf4y6TkyzkjIlV5SuEYf9w=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Aoa I had a great experience at Zain dental clinic . I have done my scaling polishing and crowning am very happy and satisfied for the treatment .Dr iqra explained everything clearly .The treatment was smooth and painfree and the clinic was clean and modern .Highly recommended for the quality and dental care .",
      Images: null,
      When: "7 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT201RU9IcE9URkJpV2xGeVdYZEpPR1V5YzNKcWJWRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/103248711985199010299/reviews?hl=en-US",
      published_at: "2026-04-29T17:04:22.261363Z"
    }
  ],
  user_reviews_extended: null,
  emails: null
}

// Runtime Fetch with local fallback
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

// Single data source
const b = computed(() => {
  const source = (liveData.value && typeof liveData.value === 'object' && Object.keys(liveData.value).length > 0)
    ? liveData.value
    : embeddedData
  return source as Record<string, any>
})

// Defensive Helpers
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return trimmed.toLowerCase() === 'n/a' ? '' : trimmed
}

function safeArray<T = unknown>(val: unknown): T[] {
  return Array.isArray(val) ? (val as T[]) : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const num = Number(val)
  return Number.isFinite(num) ? num : null
}

// Business derived facts
const businessTitle = computed(() => cleanString(b.value?.title) || 'Zain Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental clinic')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 314 5477439')
const phoneTelUri = computed(() => `tel:${businessPhone.value.replace(/\s+/g, '')}`)
const businessAddress = computed(() => cleanString(b.value?.address))
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Islamabad')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'G-9 Markaz')
const rating = computed(() => safeNumber(b.value?.review_rating) || 4.8)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 65)
const mapsUrl = computed(() => cleanString(b.value?.link) || `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessTitle.value + ' ' + city.value)}`)
const rawLat = computed(() => safeNumber(b.value?.latitude))
const rawLng = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const mapIframeUrl = computed(() => {
  if (rawLat.value !== null && rawLng.value !== null) {
    return `https://maps.google.com/maps?q=${rawLat.value},${rawLng.value}&z=16&output=embed`
  }
  if (businessAddress.value) {
    return `https://maps.google.com/maps?q=${encodeURIComponent(businessAddress.value)}&z=15&output=embed`
  }
  return ''
})

// Images Extraction
const thumbnailImg = computed(() => cleanString(b.value?.thumbnail))
const imageErrors = ref<Record<string, boolean>>({})

function handleImageError(key: string) {
  imageErrors.value[key] = true
}

const allGalleryImages = computed(() => {
  const images: Array<{ url: string; source: string; alt: string }> = []
  
  if (thumbnailImg.value && !imageErrors.value['thumb']) {
    images.push({
      url: thumbnailImg.value,
      source: 'Clinic Exterior & Interior',
      alt: `${businessTitle.value} modern treatment facility`
    })
  }

  const reviews = safeArray<Record<string, any>>(b.value?.user_reviews)
  reviews.forEach((rev, idx) => {
    const revImgs = safeArray<string>(rev?.Images)
    revImgs.forEach((imgUrl, imgIdx) => {
      const cleaned = cleanString(imgUrl)
      const key = `rev-${idx}-${imgIdx}`
      if (cleaned && !imageErrors.value[key] && !images.some(i => i.url === cleaned)) {
        images.push({
          url: cleaned,
          source: `Shared by patient ${cleanString(rev?.Name) || ''}`,
          alt: `Dental treatment result shared by patient at ${businessTitle.value}`
        })
      }
    })
  })

  return images.slice(0, 9)
})

// Selected Reviews
const selectedReviews = computed(() => {
  const rawList = safeArray<Record<string, any>>(b.value?.user_reviews)
  return rawList
    .map((rev) => {
      const text = cleanString(rev?.text_original) || cleanString(rev?.text_translated) || cleanString(rev?.Description)
      return {
        id: cleanString(rev?.review_id) || Math.random().toString(),
        name: cleanString(rev?.Name) || 'Patient',
        picture: cleanString(rev?.ProfilePicture),
        rating: safeNumber(rev?.Rating) || 5,
        text,
        when: cleanString(rev?.When) || 'Recently',
        date: cleanString(rev?.published_at),
        images: safeArray<string>(rev?.Images).map(cleanString).filter(Boolean)
      }
    })
    .filter(r => r.text.length > 0)
    .slice(0, 6)
})

// Expanded Review Cards
const expandedReviews = ref<Record<string, boolean>>({})
function toggleExpandReview(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Operating Hours
const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const openHoursObj = computed(() => {
  const raw = b.value?.open_hours
  return typeof raw === 'object' && raw !== null ? raw : {}
})

const hoursList = computed(() => {
  return daysOrder.map(day => {
    const times = safeArray<string>(openHoursObj.value[day])
    const timeStr = times.map(cleanString).filter(Boolean).join(', ')
    return {
      day,
      hours: timeStr || 'Closed'
    }
  })
})

const currentDayName = ref<string>('')
onMounted(() => {
  try {
    const now = new Date()
    const dayFormatter = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: 'Asia/Karachi' })
    currentDayName.value = dayFormatter.format(now)
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    currentDayName.value = days[new Date().getDay()] || ''
  }
})

// Services derived from authentic patient reviews & category
const services = [
  {
    icon: 'i-lucide-sparkles',
    title: 'Dental Scaling & Polishing',
    desc: 'Professional deep cleaning and stain removal treatment to maintain healthy gums and restore your natural, bright smile.'
  },
  {
    icon: 'i-lucide-crown',
    title: 'Dental Crowning & Restorations',
    desc: 'Custom-fitted, high-durability dental crowns designed to protect damaged teeth, restore strength, and ensure natural aesthetics.'
  },
  {
    icon: 'i-lucide-shield-check',
    title: 'Comprehensive Examinations',
    desc: 'Detailed oral health checkups and accurate diagnostic consultations with experienced dental specialists.'
  },
  {
    icon: 'i-lucide-smile',
    title: 'Preventive Oral Hygiene',
    desc: 'Gentle, patient-focused preventive care strategies and personalized oral hygiene recommendations.'
  }
]

// FAQ Items
const faqList = [
  {
    q: 'What dental services are provided at Zain Dental Clinic?',
    a: `Zain Dental Clinic provides specialized services including dental scaling and polishing, crowning, oral health examinations, and general dental care treatments in ${borough.value}, ${city.value}.`
  },
  {
    q: 'Where is Zain Dental Clinic located in Islamabad?',
    a: `The clinic is situated at Rohtas Rd, below D Watson Karachi Company Bus Stop in G-9 Markaz, ${city.value}, Pakistan.`
  },
  {
    q: 'What are the clinic\'s working hours?',
    a: 'We are open Monday through Thursday and Saturday from 10:00 AM to 10:00 PM, Sunday from 11:00 AM to 10:00 PM, and Friday from 3:00 PM to 9:00 PM.'
  },
  {
    q: 'How can I schedule an appointment or consultation?',
    a: `You can reach out directly by calling our phone line at ${businessPhone.value} or by sending an enquiry through our online contact form.`
  },
  {
    q: 'Is parking or public transit available near the clinic?',
    a: 'Yes, the clinic is conveniently located right below the D Watson Karachi Company Bus Stop in G-9 Markaz, making it easily accessible via public transport and local taxis.'
  }
]

// Mobile Navigation State
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

// Contact Form State & Mailto Handler
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  honeypot: ''
})

const formErrors = ref<Record<string, string>>({})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMsg = ref('')

function validateForm(): boolean {
  formErrors.value = {}
  let valid = true

  const nameVal = form.value.name.trim()
  if (!nameVal) {
    formErrors.value.name = 'Full name is required.'
    valid = false
  } else if (nameVal.length > 100) {
    formErrors.value.name = 'Name must be 100 characters or fewer.'
    valid = false
  }

  const emailVal = form.value.email.trim()
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!emailVal) {
    formErrors.value.email = 'Email address is required.'
    valid = false
  } else if (!emailRegex.test(emailVal) || emailVal.length > 254) {
    formErrors.value.email = 'Please provide a valid email address.'
    valid = false
  }

  if (form.value.phone.trim().length > 30) {
    formErrors.value.phone = 'Phone number is too long.'
    valid = false
  }

  const msgVal = form.value.message.trim()
  if (!msgVal) {
    formErrors.value.message = 'Please enter your message.'
    valid = false
  } else if (msgVal.length > 2000) {
    formErrors.value.message = 'Message must be 2000 characters or fewer.'
    valid = false
  }

  return valid
}

function handleContactSubmit() {
  formStatus.value = 'sending'
  formFeedbackMsg.value = ''

  // Honeypot spam protection check
  if (form.value.honeypot) {
    formStatus.value = 'success'
    formFeedbackMsg.value = 'Your message draft is ready.'
    return
  }

  if (!validateForm()) {
    formStatus.value = 'error'
    return
  }

  const nameClean = form.value.name.trim()
  const emailClean = form.value.email.trim()
  const phoneClean = form.value.phone.trim()
  const msgClean = form.value.message.trim()

  const subject = `Enquiry from ${nameClean} via Website`
  const body = `Name: ${nameClean}\nEmail: ${emailClean}\n${phoneClean ? `Phone: ${phoneClean}\n` : ''}\nMessage:\n${msgClean}`

  // Build mailto URI
  const mailtoUrl = `mailto:?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  try {
    if (typeof window !== 'undefined') {
      window.location.href = mailtoUrl
    }
    formStatus.value = 'success'
    formFeedbackMsg.value = `Your email application has been launched to send this enquiry. If it did not open automatically, please contact us directly at ${businessPhone.value}.`
  } catch {
    formStatus.value = 'error'
    formFeedbackMsg.value = `Unable to launch email application. Please reach us by phone at ${businessPhone.value}.`
  }
}

// SEO & Meta Configuration
useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${city.value}`,
  description: `${businessTitle.value} in ${borough.value}, ${city.value}. Professional dental scaling, polishing, crowning, and oral healthcare. Patient rating ${rating.value}/5 from ${reviewCount.value} reviews.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value} in ${city.value}`,
  ogDescription: `Top-rated dental care in G-9 Markaz, Islamabad. Experienced dentists offering gentle scaling, polishing, crowns, and oral health checkups.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value} | ${businessCategory.value} in ${city.value}`,
  twitterDescription: `Top-rated dental clinic in G-9 Markaz, Islamabad. Professional care and modern facilities.`
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Mandatory Open Graph Declarations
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

// Schema.org Structured Data
useSchemaOrg([
  defineWebSite({
    name: businessTitle.value
  }),
  defineWebPage({
    name: `${businessTitle.value} | ${businessCategory.value} in ${city.value}`
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    telephone: businessPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || businessAddress.value,
      addressLocality: city.value,
      addressCountry: 'PK'
    },
    geo: (rawLat.value !== null && rawLng.value !== null) ? {
      '@type': 'GeoCoordinates',
      latitude: rawLat.value,
      longitude: rawLng.value
    } : undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    },
    openingHoursSpecification: hoursList.value
      .filter(h => h.hours !== 'Closed')
      .map(h => ({
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: h.day,
        opens: h.hours.split('–')[0]?.trim() || '10:00',
        closes: h.hours.split('–')[1]?.trim() || '22:00'
      }))
  })
])
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-teal-100 selection:text-teal-900"
    style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #ccfbf1; --brand-ink: #115e59;"
  >
    <!-- Skip to Content -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-teal-700 focus:text-white focus:rounded-md focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Announcement Bar -->
    <div class="bg-teal-900 text-teal-100 text-xs sm:text-sm py-2 px-4 text-center font-medium border-b border-teal-800">
      <div class="max-w-7xl mx-auto flex items-center justify-between gap-4">
        <span class="flex items-center gap-2 mx-auto sm:mx-0">
          <UIcon name="i-lucide-map-pin" class="size-4 shrink-0 text-teal-300" aria-hidden="true" />
          <span>Located in {{ borough }}, {{ city }} — Near D Watson Bus Stop</span>
        </span>
        <div class="hidden sm:flex items-center gap-6">
          <a :href="phoneTelUri" class="flex items-center gap-1.5 hover:text-white transition-colors">
            <UIcon name="i-lucide-phone" class="size-3.5 text-teal-300" aria-hidden="true" />
            <span>{{ businessPhone }}</span>
          </a>
          <span class="flex items-center gap-1 text-teal-200">
            <UIcon name="i-lucide-star" class="size-3.5 fill-amber-400 text-amber-400" aria-hidden="true" />
            <span>{{ rating }} / 5.0 ({{ reviewCount }} Patient Reviews)</span>
          </span>
        </div>
      </div>
    </div>

    <!-- Main Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200 shadow-xs transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          <!-- Logo & Business Name -->
          <a href="#home" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2 rounded-lg p-1">
            <div class="size-11 rounded-xl bg-teal-600 flex items-center justify-center text-white shadow-md group-hover:bg-teal-700 transition-colors">
              <UIcon name="i-lucide-stethoscope" class="size-6" aria-hidden="true" />
            </div>
            <div>
              <span class="text-xl font-bold tracking-tight text-slate-900 block leading-tight">
                {{ businessTitle }}
              </span>
              <span class="text-xs font-medium text-teal-700 block tracking-wide">
                {{ businessCategory }} • {{ city }}
              </span>
            </div>
          </a>

          <!-- Desktop Navigation -->
          <nav class="hidden lg:flex items-center gap-8 text-sm font-medium text-slate-700" aria-label="Main Navigation">
            <a href="#about" class="hover:text-teal-700 transition-colors py-1">About Us</a>
            <a href="#services" class="hover:text-teal-700 transition-colors py-1">Services & Treatments</a>
            <a href="#reviews" class="hover:text-teal-700 transition-colors py-1">Patient Reviews</a>
            <a href="#hours" class="hover:text-teal-700 transition-colors py-1">Opening Hours</a>
            <a href="#location" class="hover:text-teal-700 transition-colors py-1">Location</a>
            <a href="#faq" class="hover:text-teal-700 transition-colors py-1">FAQ</a>
          </nav>

          <!-- Desktop Header Action CTA -->
          <div class="hidden sm:flex items-center gap-3">
            <a 
              :href="phoneTelUri"
              class="inline-flex items-center gap-2 px-5 py-2.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-medium text-sm shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
            >
              <UIcon name="i-lucide-phone-call" class="size-4" aria-hidden="true" />
              <span>Call Clinic</span>
            </a>
          </div>

          <!-- Mobile Menu Button -->
          <button
            type="button"
            class="lg:hidden p-2 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle Navigation Menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div 
        id="mobile-menu" 
        v-show="isMobileMenuOpen" 
        class="lg:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3 shadow-lg"
      >
        <nav class="flex flex-col space-y-2 text-base font-medium text-slate-800">
          <a href="#about" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100 hover:text-teal-700">About Us</a>
          <a href="#services" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100 hover:text-teal-700">Services & Treatments</a>
          <a href="#reviews" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100 hover:text-teal-700">Patient Reviews</a>
          <a href="#hours" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100 hover:text-teal-700">Opening Hours</a>
          <a href="#location" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100 hover:text-teal-700">Location & Directions</a>
          <a href="#faq" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100 hover:text-teal-700">Frequently Asked Questions</a>
          <a href="#contact" @click="closeMobileMenu" class="px-3 py-2 rounded-md hover:bg-slate-100 hover:text-teal-700">Contact & Appointments</a>
        </nav>
        <div class="pt-2 border-t border-slate-100 flex flex-col gap-2">
          <a 
            :href="phoneTelUri"
            class="w-full flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-teal-600 text-white font-medium text-center"
          >
            <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section id="home" class="relative bg-linear-to-b from-teal-50/70 via-slate-50 to-white py-16 sm:py-24 overflow-hidden border-b border-slate-200/60">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <!-- Left Copy Column -->
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-100 text-teal-800 text-xs sm:text-sm font-semibold tracking-wide">
                <UIcon name="i-lucide-award" class="size-4 text-teal-700" aria-hidden="true" />
                <span>Premier Dental Care in G-9 Markaz, Islamabad</span>
              </div>

              <h1 class="text-3xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-tight">
                {{ businessTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 font-normal leading-relaxed text-pretty">
                Providing gentle, gentle-touch dental scaling, polishing, crowns, and diagnostic oral healthcare in a modern, pristine environment.
              </p>

              <!-- Patient Rating Summary Badge -->
              <div class="inline-flex flex-wrap items-center justify-center lg:justify-start gap-4 p-3.5 rounded-2xl bg-white border border-slate-200/80 shadow-xs max-w-md mx-auto lg:mx-0">
                <div class="flex items-center gap-1">
                  <div class="flex text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
                  </div>
                  <span class="text-base font-bold text-slate-900 ml-1.5">{{ rating }}</span>
                  <span class="text-xs text-slate-500 font-medium">/ 5.0</span>
                </div>
                <div class="h-4 w-px bg-slate-200 hidden sm:block"></div>
                <span class="text-xs sm:text-sm text-slate-600 font-medium">
                  Based on <strong class="text-slate-900 font-semibold">{{ reviewCount }} verified patient reviews</strong>
                </span>
              </div>

              <!-- Action CTAs -->
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a 
                  :href="phoneTelUri"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-semibold text-base shadow-md hover:shadow-lg transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" aria-hidden="true" />
                  <span>Call for Appointment</span>
                </a>
                <a 
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="w-full sm:w-auto inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-xl bg-white hover:bg-slate-100 text-slate-800 border border-slate-300 font-semibold text-base shadow-xs transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-600"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-teal-600" aria-hidden="true" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Quick Highlights Bullet Row -->
              <div class="pt-4 grid grid-cols-2 sm:grid-cols-3 gap-3 text-xs sm:text-sm font-medium text-slate-600 max-w-xl mx-auto lg:mx-0">
                <div class="flex items-center justify-center lg:justify-start gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-teal-600 shrink-0" aria-hidden="true" />
                  <span>Aesthetic & Clean Clinic</span>
                </div>
                <div class="flex items-center justify-center lg:justify-start gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-teal-600 shrink-0" aria-hidden="true" />
                  <span>Pain-Free Procedures</span>
                </div>
                <div class="flex items-center justify-center lg:justify-start gap-2 col-span-2 sm:col-span-1">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-teal-600 shrink-0" aria-hidden="true" />
                  <span>Experienced Doctors</span>
                </div>
              </div>
            </div>

            <!-- Right Visual Column -->
            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <!-- Decorative Backdrop Blur Card -->
                <div class="absolute -inset-2 bg-gradient-to-r from-teal-500 to-cyan-500 rounded-3xl opacity-20 blur-xl"></div>
                
                <div class="relative rounded-2xl overflow-hidden bg-white border border-slate-200 shadow-xl">
                  <img 
                    v-if="thumbnailImg && !imageErrors['hero']"
                    :src="thumbnailImg" 
                    :alt="`${businessTitle} facility and treatment room`"
                    class="w-full h-80 sm:h-96 object-cover object-center"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    @error="handleImageError('hero')"
                  />
                  <!-- Fallback Graphic if image fails or missing -->
                  <div v-else class="w-full h-80 sm:h-96 bg-gradient-to-br from-teal-700 to-teal-900 p-8 flex flex-col justify-between text-white">
                    <div class="size-16 rounded-2xl bg-white/10 backdrop-blur-md flex items-center justify-center">
                      <UIcon name="i-lucide-sparkles" class="size-10 text-teal-200" aria-hidden="true" />
                    </div>
                    <div class="space-y-2">
                      <p class="text-2xl font-bold text-white">{{ businessTitle }}</p>
                      <p class="text-sm text-teal-100">Modern Dental Care & Oral Hygiene Specialists in Islamabad</p>
                    </div>
                  </div>

                  <!-- Overlay Badge on Image -->
                  <div class="p-4 bg-white border-t border-slate-100 flex items-center justify-between">
                    <div>
                      <span class="text-xs font-semibold uppercase tracking-wider text-teal-700 block">Location</span>
                      <span class="text-sm font-medium text-slate-900 block truncate max-w-[240px]">Rohtas Rd, G-9 Markaz, Islamabad</span>
                    </div>
                    <a 
                      :href="mapsUrl" 
                      target="_blank" 
                      rel="noopener noreferrer"
                      class="text-xs font-semibold text-teal-700 hover:text-teal-800 flex items-center gap-1"
                    >
                      <span>View Map</span>
                      <UIcon name="i-lucide-external-link" class="size-3.5" aria-hidden="true" />
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS / KEY METRICS BAR -->
      <section class="bg-white py-10 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 lg:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-700">4.8 / 5</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Average Patient Rating</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-700">65+</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Patient Reviews</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-700">G-9 Markaz</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Convenient Location</div>
            </div>

            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-teal-700">Full Week</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Open 7 Days a Week</div>
            </div>

          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-16 sm:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700">
                <UIcon name="i-lucide-info" class="size-4" aria-hidden="true" />
                <span>About Our Clinic</span>
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
                Dedicated Dental Care Built on Trust & Modern Standards
              </h2>

              <p class="text-base sm:text-lg text-slate-600 leading-relaxed">
                Situated conveniently in G-9 Markaz, Islamabad, <strong>{{ businessTitle }}</strong> offers high-quality dental care in a pristine, comfortable setting. Patient feedback consistently emphasizes our commitment to clean facilities, thorough consultations, and painless procedures.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-teal-100 text-teal-800 shrink-0 mt-1">
                    <UIcon name="i-lucide-shield-check" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-base font-semibold text-slate-900">Modern & Aesthetic Environment</h3>
                    <p class="text-sm text-slate-600">A clean, hygienic clinic environment structured to make every dental visit soothing and stress-free.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-teal-100 text-teal-800 shrink-0 mt-1">
                    <UIcon name="i-lucide-heart-handshake" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-base font-semibold text-slate-900">Attentive Dental Specialists</h3>
                    <p class="text-sm text-slate-600">Patients regularly commend our dentists, including Dr. Iqra and Dr. Laiba, for taking the time to answer questions and explain procedures clearly.</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="p-2 rounded-lg bg-teal-100 text-teal-800 shrink-0 mt-1">
                    <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-base font-semibold text-slate-900">Punctual & Convenient Appointments</h3>
                    <p class="text-sm text-slate-600">We respect your time with punctual schedules and extended opening hours until 10 PM on most days.</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Image / Card Display -->
            <div class="lg:col-span-6">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-md space-y-6">
                <div class="flex items-center gap-4 pb-6 border-b border-slate-100">
                  <div class="size-12 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center font-bold text-xl">
                    <UIcon name="i-lucide-map-pin" class="size-6" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-lg font-bold text-slate-900">Clinic Location & Accessibility</h3>
                    <p class="text-sm text-slate-600">G-9 Markaz, Islamabad</p>
                  </div>
                </div>

                <p class="text-sm text-slate-600 leading-relaxed">
                  Conveniently positioned below the D Watson Karachi Company Bus Stop on Rohtas Rd, our clinic is easily accessible for residents throughout Islamabad.
                </p>

                <div class="bg-teal-50/60 p-4 rounded-xl border border-teal-100 flex items-center justify-between">
                  <div class="space-y-0.5">
                    <span class="text-xs font-semibold text-teal-800 uppercase tracking-wide block">Need Direct Guidance?</span>
                    <span class="text-sm font-bold text-slate-900 block">{{ businessPhone }}</span>
                  </div>
                  <a 
                    :href="phoneTelUri" 
                    class="px-4 py-2 rounded-lg bg-teal-600 text-white font-medium text-xs hover:bg-teal-700 transition-colors"
                  >
                    Call Now
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES / OFFERINGS SECTION -->
      <section id="services" class="py-16 sm:py-24 bg-white border-y border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700">
              <UIcon name="i-lucide-sparkles" class="size-4" aria-hidden="true" />
              <span>Dental Services & Treatments</span>
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold text-slate-900 tracking-tight">
              Gentle, Comprehensive Dental Care Services
            </h2>
            <p class="text-slate-600 text-base sm:text-lg">
              Derived from authentic patient reviews and clinic consultations at Zain Dental Clinic.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 md:grid-cols-2 gap-8">
            <div 
              v-for="(service, idx) in services" 
              :key="idx" 
              class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80 hover:border-teal-300 hover:shadow-md transition-all group"
            >
              <div class="size-12 rounded-xl bg-teal-100 text-teal-700 flex items-center justify-center mb-6 group-hover:bg-teal-600 group-hover:text-white transition-colors">
                <UIcon :name="service.icon" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service.title }}</h3>
              <p class="text-slate-600 text-sm leading-relaxed">{{ service.desc }}</p>
            </div>
          </div>

          <div class="mt-12 text-center bg-teal-50 p-6 rounded-2xl border border-teal-100 max-w-3xl mx-auto">
            <p class="text-sm font-medium text-teal-900 mb-4">
              Looking for a specific dental procedure or diagnostic checkup? Contact our team directly to discuss your dental requirements.
            </p>
            <a 
              :href="phoneTelUri"
              class="inline-flex items-center gap-2 px-6 py-2.5 rounded-xl bg-teal-600 text-white text-sm font-semibold hover:bg-teal-700 transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
              <span>Inquire by Phone ({{ businessPhone }})</span>
            </a>
          </div>
        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section v-if="allGalleryImages.length > 0" id="gallery" class="py-16 sm:py-24 bg-slate-50 border-b border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700">
              <UIcon name="i-lucide-camera" class="size-4" aria-hidden="true" />
              <span>Clinic & Patient Gallery</span>
            </div>
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
              Real Photos from Our Clinic & Patients
            </h2>
            <p class="text-slate-600 text-sm">
              Visual glimpses of our facilities and treatment experiences shared by verified patients.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in allGalleryImages" 
              :key="idx" 
              class="group relative bg-white rounded-2xl overflow-hidden border border-slate-200 shadow-xs hover:shadow-md transition-all"
            >
              <img 
                :src="img.url" 
                :alt="img.alt"
                class="w-full h-64 object-cover object-center group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                @error="handleImageError(`gal-${idx}`)"
              />
              <div class="p-3 bg-white border-t border-slate-100">
                <span class="text-xs font-medium text-slate-500 block truncate">{{ img.source }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-16 sm:py-24 bg-white border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
              Why Patients Trust Zain Dental Clinic
            </h2>
            <p class="text-slate-600 text-sm">
              Key qualities highlighted by patient feedback and review testimonials.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200 text-center space-y-3">
              <div class="size-12 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center mx-auto">
                <UIcon name="i-lucide-sparkles" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Clean & Aesthetic Environment</h3>
              <p class="text-sm text-slate-600">Patients praise the clean, modern, and hygienic condition of our clinic for a relaxing dental experience.</p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200 text-center space-y-3">
              <div class="size-12 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center mx-auto">
                <UIcon name="i-lucide-heart-pulse" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Gentle & Pain-Free Care</h3>
              <p class="text-sm text-slate-600">Careful, gentle treatment techniques that make scaling, polishing, and restorative procedures smooth and pain-free.</p>
            </div>

            <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200 text-center space-y-3">
              <div class="size-12 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center mx-auto">
                <UIcon name="i-lucide-user-check" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="text-lg font-bold text-slate-900">Thorough Explanations</h3>
              <p class="text-sm text-slate-600">Our skilled dentists spend extra time answering patient questions and clearly diagnosing individual dental needs.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CTA BANNER -->
      <section class="py-16 bg-teal-900 text-white relative overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight max-w-2xl mx-auto text-balance">
            Ready for a Healthy, Brighter Smile?
          </h2>
          <p class="text-teal-200 text-base sm:text-lg max-w-xl mx-auto">
            Book your consultation or scaling session at Zain Dental Clinic in G-9 Markaz, Islamabad.
          </p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4 pt-2">
            <a 
              :href="phoneTelUri"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-xl bg-white text-teal-900 font-bold hover:bg-teal-50 transition-colors shadow-md"
            >
              <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
              <span>Call {{ businessPhone }}</span>
            </a>
            <a 
              href="#contact"
              class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-8 py-3.5 rounded-xl bg-teal-800 text-white font-semibold hover:bg-teal-700 transition-colors border border-teal-700"
            >
              <UIcon name="i-lucide-mail" class="size-5" aria-hidden="true" />
              <span>Send Online Enquiry</span>
            </a>
          </div>
        </div>
      </section>

      <!-- PATIENT REVIEWS SECTION -->
      <section id="reviews" class="py-16 sm:py-24 bg-slate-50 border-b border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700">
              <UIcon name="i-lucide-message-square" class="size-4" aria-hidden="true" />
              <span>Selected Patient Reviews</span>
            </div>
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
              What Our Patients Say About Us
            </h2>
            <p class="text-slate-600 text-sm">
              Verified reviews from patients who experienced dental scaling, crowning, and oral healthcare.
            </p>
          </div>

          <!-- Rating Breakdown Header -->
          <div class="bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-xs max-w-3xl mx-auto mb-12 grid grid-cols-1 sm:grid-cols-12 gap-6 items-center">
            <div class="sm:col-span-5 text-center sm:text-left space-y-1">
              <div class="text-4xl font-extrabold text-slate-900">{{ rating }}</div>
              <div class="flex justify-center sm:justify-start text-amber-400 my-1">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
              </div>
              <div class="text-xs text-slate-500 font-medium">Out of 5.0 based on {{ reviewCount }} reviews</div>
            </div>

            <div class="sm:col-span-7 space-y-2 border-t sm:border-t-0 sm:border-l border-slate-100 pt-4 sm:pt-0 sm:pl-6 text-xs text-slate-600">
              <div class="flex items-center gap-3">
                <span class="w-12 font-medium">5 Stars</span>
                <div class="grow h-2 rounded-full bg-slate-100 overflow-hidden">
                  <div class="h-full bg-amber-400" style="width: 90.7%;"></div>
                </div>
                <span class="w-8 text-right font-semibold">59</span>
              </div>
              <div class="flex items-center gap-3">
                <span class="w-12 font-medium">4 Stars</span>
                <div class="grow h-2 rounded-full bg-slate-100 overflow-hidden">
                  <div class="h-full bg-amber-400" style="width: 3.1%;"></div>
                </div>
                <span class="w-8 text-right font-semibold">2</span>
              </div>
              <div class="flex items-center gap-3">
                <span class="w-12 font-medium">3 Stars</span>
                <div class="grow h-2 rounded-full bg-slate-100 overflow-hidden">
                  <div class="h-full bg-amber-400" style="width: 1.5%;"></div>
                </div>
                <span class="w-8 text-right font-semibold">1</span>
              </div>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="rev in selectedReviews" 
              :key="rev.id"
              class="bg-white p-6 rounded-2xl border border-slate-200 shadow-xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between gap-4">
                  <div class="flex items-center gap-3">
                    <img 
                      v-if="rev.picture" 
                      :src="rev.picture" 
                      :alt="rev.name" 
                      class="size-10 rounded-full object-cover border border-slate-200"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                    />
                    <div v-else class="size-10 rounded-full bg-teal-100 text-teal-800 flex items-center justify-center font-bold text-sm">
                      {{ rev.name.charAt(0) }}
                    </div>
                    <div>
                      <span class="text-sm font-bold text-slate-900 block truncate max-w-[140px]">{{ rev.name }}</span>
                      <span class="text-xs text-slate-500 block">{{ rev.when }}</span>
                    </div>
                  </div>
                  <div class="flex text-amber-400 shrink-0">
                    <UIcon v-for="i in rev.rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  </div>
                </div>

                <p class="text-sm text-slate-700 leading-relaxed">
                  <span v-if="!expandedReviews[rev.id] && rev.text.length > 180">
                    "{{ rev.text.slice(0, 180) }}..."
                  </span>
                  <span v-else>
                    "{{ rev.text }}"
                  </span>
                </p>

                <button 
                  v-if="rev.text.length > 180" 
                  type="button" 
                  class="text-xs font-semibold text-teal-700 hover:text-teal-800"
                  @click="toggleExpandReview(rev.id)"
                >
                  {{ expandedReviews[rev.id] ? 'Show less' : 'Read full review' }}
                </button>

                <!-- Attached Review Image Thumbnail if any -->
                <div v-if="rev.images.length > 0" class="flex gap-2 pt-2">
                  <img 
                    v-for="(imgUrl, iIdx) in rev.images.slice(0, 3)" 
                    :key="iIdx" 
                    :src="imgUrl" 
                    alt="Patient treatment image"
                    class="size-14 rounded-lg object-cover border border-slate-200"
                    loading="lazy"
                    decoding="async"
                    referrerpolicy="no-referrer"
                  />
                </div>
              </div>

              <div class="pt-4 border-t border-slate-100 text-xs text-slate-400 flex items-center justify-between">
                <span>Verified Google Review</span>
                <UIcon name="i-lucide-check-circle-2" class="size-4 text-teal-600" aria-hidden="true" />
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 sm:py-24 bg-white border-b border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-4xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-4">
              <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700">
                <UIcon name="i-lucide-clock" class="size-4" aria-hidden="true" />
                <span>Operating Schedule</span>
              </div>
              <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
                Clinic Opening Hours
              </h2>
              <p class="text-slate-600 text-sm leading-relaxed">
                We are open 7 days a week to accommodate your dental health needs. Appointments and walk-in consultations are welcomed during business hours.
              </p>
              <div class="p-4 rounded-xl bg-teal-50 border border-teal-100 text-xs text-teal-900 flex items-center gap-3">
                <UIcon name="i-lucide-info" class="size-5 text-teal-700 shrink-0" aria-hidden="true" />
                <span>Timezone: Asia/Karachi (Islamabad Local Time)</span>
              </div>
            </div>

            <div class="lg:col-span-7 bg-slate-50 p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-xs space-y-3">
              <div 
                v-for="item in hoursList" 
                :key="item.day"
                class="flex items-center justify-between py-2.5 px-4 rounded-xl text-sm transition-colors"
                :class="currentDayName === item.day ? 'bg-teal-600 text-white font-bold shadow-xs' : 'bg-white text-slate-800 border border-slate-100'"
              >
                <div class="flex items-center gap-2">
                  <span>{{ item.day }}</span>
                  <span v-if="currentDayName === item.day" class="text-[10px] uppercase tracking-wider px-2 py-0.5 rounded-full bg-white/20 text-white">Today</span>
                </div>
                <span class="font-semibold">{{ item.hours }}</span>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-16 sm:py-24 bg-slate-50 border-b border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700">
              <UIcon name="i-lucide-map-pin" class="size-4" aria-hidden="true" />
              <span>Location & Directions</span>
            </div>
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
              Visit Us in G-9 Markaz, Islamabad
            </h2>
            <p class="text-slate-600 text-sm">
              Situated below the D Watson Karachi Company Bus Stop on Rohtas Road.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            
            <!-- Address Details Card -->
            <div class="lg:col-span-5 bg-white p-6 sm:p-8 rounded-2xl border border-slate-200 shadow-xs space-y-6">
              <div>
                <h3 class="text-xs font-bold uppercase tracking-wider text-teal-700 mb-2">Clinic Address</h3>
                <p class="text-base font-semibold text-slate-900 leading-snug">
                  {{ businessAddress }}
                </p>
              </div>

              <div class="pt-4 border-t border-slate-100 space-y-4 text-sm text-slate-700">
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-teal-600 shrink-0" aria-hidden="true" />
                  <div>
                    <span class="text-xs text-slate-500 block">Phone Line</span>
                    <a :href="phoneTelUri" class="font-bold text-slate-900 hover:text-teal-700">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-building" class="size-5 text-teal-600 shrink-0" aria-hidden="true" />
                  <div>
                    <span class="text-xs text-slate-500 block">Landmark</span>
                    <span class="font-medium text-slate-900">Below D Watson Karachi Company Bus Stop</span>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="w-full inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-medium text-sm transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7 bg-white rounded-2xl overflow-hidden border border-slate-200 shadow-xs h-96">
              <iframe
                v-if="mapIframeUrl"
                :src="mapIframeUrl"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="Zain Dental Clinic Google Maps location"
              ></iframe>
              <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center text-slate-500 text-sm">
                <span>Map view unavailable. Please use the Google Maps link.</span>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-16 sm:py-24 bg-white border-b border-slate-200 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700">
              <UIcon name="i-lucide-help-circle" class="size-4" aria-hidden="true" />
              <span>Common Questions</span>
            </div>
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
              Frequently Asked Questions
            </h2>
            <p class="text-slate-600 text-sm">
              Answers supported by verified clinic information.
            </p>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqList" 
              :key="idx" 
              class="group bg-slate-50 p-6 rounded-2xl border border-slate-200 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base sm:text-lg focus:outline-hidden focus:text-teal-700">
                <span>{{ item.q }}</span>
                <span class="ml-4 shrink-0 rounded-full bg-white p-1 text-slate-500 group-open:-rotate-180 transition-transform">
                  <UIcon name="i-lucide-chevron-down" class="size-5" aria-hidden="true" />
                </span>
              </summary>
              <p class="mt-4 text-sm sm:text-base text-slate-600 leading-relaxed border-t border-slate-200/60 pt-4">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT & APPOINTMENT FORM SECTION -->
      <section id="contact" class="py-16 sm:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <div class="inline-flex items-center gap-2 text-xs font-bold uppercase tracking-wider text-teal-700">
              <UIcon name="i-lucide-mail" class="size-4" aria-hidden="true" />
              <span>Get in Touch</span>
            </div>
            <h2 class="text-3xl font-bold text-slate-900 tracking-tight">
              Contact & Appointment Enquiry
            </h2>
            <p class="text-slate-600 text-sm">
              Send us a message or call us directly to inquire about consultations and procedures.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <!-- Left Info Column -->
            <div class="lg:col-span-5 bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-6">
              <h3 class="text-xl font-bold text-slate-900">Direct Contact Methods</h3>
              <p class="text-sm text-slate-600 leading-relaxed">
                We encourage calling directly for immediate scheduling or visit inquiries during operating hours.
              </p>

              <div class="space-y-4 pt-2">
                <a :href="phoneTelUri" class="flex items-center gap-4 p-4 rounded-xl bg-slate-50 border border-slate-200 hover:border-teal-300 transition-colors group">
                  <div class="size-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-500 block">Phone Line</span>
                    <span class="text-base font-bold text-slate-900 group-hover:text-teal-700">{{ businessPhone }}</span>
                  </div>
                </a>

                <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="flex items-center gap-4 p-4 rounded-xl bg-slate-50 border border-slate-200 hover:border-teal-300 transition-colors group">
                  <div class="size-10 rounded-lg bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <span class="text-xs text-slate-500 block">Address</span>
                    <span class="text-sm font-semibold text-slate-900 group-hover:text-teal-700">Rohtas Rd, G-9 Markaz, Islamabad</span>
                  </div>
                </a>
              </div>
            </div>

            <!-- Right Contact Form Column -->
            <div class="lg:col-span-7 bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-6">
              <div>
                <h3 class="text-xl font-bold text-slate-900">Send an Online Message</h3>
                <p class="text-xs text-slate-500 mt-1">This form prepares your message ready to send via your email application.</p>
              </div>

              <form @submit.prevent="handleContactSubmit" class="space-y-4" novalidate>
                <!-- Honeypot field -->
                <div class="sr-only" aria-hidden="true">
                  <label for="website-field">Leave this empty</label>
                  <input 
                    id="website-field" 
                    type="text" 
                    v-model="form.honeypot" 
                    tabindex="-1" 
                    autocomplete="off" 
                  />
                </div>

                <!-- Name Field -->
                <div>
                  <label for="contact-name" class="block text-sm font-medium text-slate-800 mb-1">
                    Full Name <span class="text-rose-600">*</span>
                  </label>
                  <input 
                    id="contact-name"
                    type="text"
                    v-model="form.name"
                    required
                    maxlength="100"
                    autocomplete="name"
                    class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-sm"
                    :aria-invalid="!!formErrors.name"
                    :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    placeholder="Your full name"
                  />
                  <p v-if="formErrors.name" id="name-error" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.name }}</p>
                </div>

                <!-- Email & Phone Grid -->
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                  <div>
                    <label for="contact-email" class="block text-sm font-medium text-slate-800 mb-1">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input 
                      id="contact-email"
                      type="email"
                      v-model="form.email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-sm"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                      placeholder="name@example.com"
                    />
                    <p v-if="formErrors.email" id="email-error" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.email }}</p>
                  </div>

                  <div>
                    <label for="contact-phone" class="block text-sm font-medium text-slate-800 mb-1">
                      Phone Number <span class="text-xs text-slate-500">(Optional)</span>
                    </label>
                    <input 
                      id="contact-phone"
                      type="tel"
                      v-model="form.phone"
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-sm"
                      :aria-invalid="!!formErrors.phone"
                      :aria-describedby="formErrors.phone ? 'phone-error' : undefined"
                      placeholder="+92 300 0000000"
                    />
                    <p v-if="formErrors.phone" id="phone-error" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.phone }}</p>
                  </div>
                </div>

                <!-- Message Field -->
                <div>
                  <label for="contact-message" class="block text-sm font-medium text-slate-800 mb-1">
                    Message / Inquiry Details <span class="text-rose-600">*</span>
                  </label>
                  <textarea 
                    id="contact-message"
                    rows="4"
                    v-model="form.message"
                    required
                    maxlength="2000"
                    class="w-full px-4 py-2.5 rounded-xl border border-slate-300 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600 text-sm"
                    :aria-invalid="!!formErrors.message"
                    :aria-describedby="formErrors.message ? 'message-error' : undefined"
                    placeholder="Describe your inquiry or requested appointment day..."
                  ></textarea>
                  <p v-if="formErrors.message" id="message-error" class="text-xs text-rose-600 mt-1 font-medium">{{ formErrors.message }}</p>
                </div>

                <!-- Submission Button -->
                <div>
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full min-h-[44px] py-3 px-6 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-bold text-sm transition-colors shadow-sm focus:outline-hidden focus:ring-2 focus:ring-teal-600 disabled:opacity-50"
                  >
                    <span v-if="formStatus === 'sending'">Preparing Email...</span>
                    <span v-else>Open Email Application to Send</span>
                  </button>
                </div>

                <!-- Accessible Status Feedback -->
                <div v-if="formFeedbackMsg" aria-live="polite" class="p-4 rounded-xl text-xs sm:text-sm font-medium" :class="formStatus === 'success' ? 'bg-emerald-50 text-emerald-800 border border-emerald-200' : 'bg-rose-50 text-rose-800 border border-rose-200'">
                  {{ formFeedbackMsg }}
                </div>
              </form>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-300 py-12 border-t border-slate-800 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-8 pb-8 border-b border-slate-800">
          
          <div class="md:col-span-5 space-y-3">
            <span class="text-xl font-bold text-white block">{{ businessTitle }}</span>
            <p class="text-slate-400 text-xs sm:text-sm leading-relaxed max-w-sm">
              Professional dental care, scaling, polishing, and oral healthcare in G-9 Markaz, Islamabad, Pakistan.
            </p>
            <div class="text-xs text-slate-500">
              Address: {{ businessAddress }}
            </div>
          </div>

          <div class="md:col-span-3 space-y-2">
            <span class="text-xs font-bold uppercase tracking-wider text-slate-200 block">Quick Navigation</span>
            <ul class="space-y-1.5 text-xs text-slate-400">
              <li><a href="#about" class="hover:text-white transition-colors">About Clinic</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services & Treatments</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Opening Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location & Map</a></li>
            </ul>
          </div>

          <div class="md:col-span-4 space-y-2">
            <span class="text-xs font-bold uppercase tracking-wider text-slate-200 block">Contact Info</span>
            <div class="text-xs text-slate-400 space-y-2">
              <p>Phone: <a :href="phoneTelUri" class="text-white font-semibold hover:underline">{{ businessPhone }}</a></p>
              <p>Opening Hours: Mon–Thu, Sat 10AM–10PM | Fri 3PM–9PM | Sun 11AM–10PM</p>
              <p>Location: Below D Watson Karachi Company Bus Stop, Rohtas Rd, Islamabad</p>
            </div>
          </div>

        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-500">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="hover:text-slate-300 transition-colors">
            View Google Business Profile
          </a>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-lg">
      <div class="grid grid-cols-2 gap-3 max-w-md mx-auto">
        <a 
          :href="phoneTelUri" 
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-teal-600 text-white font-bold text-xs shadow-xs"
        >
          <UIcon name="i-lucide-phone" class="size-4" aria-hidden="true" />
          <span>Call Now</span>
        </a>
        <a 
          :href="mapsUrl" 
          target="_blank" 
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-100 text-slate-900 border border-slate-300 font-bold text-xs"
        >
          <UIcon name="i-lucide-map-pin" class="size-4 text-teal-700" aria-hidden="true" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
