<script setup lang="ts">
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { defineLocalBusiness, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Types
interface Address {
  street?: string
  city?: string
  state?: string
  postal_code?: string
  country?: string
  borough?: string
}

interface Review {
  review_id?: string
  Name?: string
  ProfilePicture?: string
  Rating?: number
  rating_float?: number
  Description?: string
  text_original?: string
  text_translated?: string
  Images?: string[] | null
  When?: string
  published_at?: string
  author_url?: string
}

interface BusinessData {
  title?: string
  category?: string
  categories?: string[]
  description?: string
  address?: string
  complete_address?: Address
  latitude?: number
  longitude?: number
  longtitude?: number
  phone?: string
  web_site?: string
  emails?: string[] | null
  open_hours?: Record<string, string[]>
  timezone?: string
  review_count?: number
  review_rating?: number
  reviews_per_rating?: Record<string, number>
  user_reviews?: Review[]
  user_reviews_extended?: Review[]
  thumbnail?: string
  images?: string[]
  link?: string
  place_id?: string
}

// Embedded Fallback Business Data
const fallbackData: BusinessData = {
  longitude: 73.0307397,
  link: "https://www.google.com/maps/place/Zain+Dental+Clinic/data=!4m7!3m6!1s0x38dfbf3ba0bb6e53:0x9c1e38eba8425bf1!8m2!3d33.6902332!4d73.0307397!16s%2Fg%2F11ndwcv8ww!19sChIJU267oDu_3zgR8VtCqOs4Hpw?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  title: "Zain Dental Clinic",
  categories: ["Dental clinic"],
  category: "Dental clinic",
  address: "M2RJ+483 Zain Dental Clinic, Rohtas Rd, below D watson Karachi company Bus stop g9 markaz, G-9 Markaz G 9 Markaz G-9, Islamabad, Pakistan",
  open_hours: {
    Friday: ["3–9 PM"],
    Monday: ["10 AM–10 PM"],
    Saturday: ["10 AM–10 PM"],
    Sunday: ["11 AM–10 PM"],
    Thursday: ["10 AM–10 PM"],
    Tuesday: ["10 AM–10 PM"],
    Wednesday: ["10 AM–10 PM"]
  },
  web_site: "",
  phone: "+92 314 5477439",
  review_count: 65,
  review_rating: 4.8,
  reviews_per_rating: {
    "1": 2,
    "2": 1,
    "3": 1,
    "4": 2,
    "5": 59
  },
  latitude: 33.6902332,
  longtitude: 73.0307397,
  description: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLcK8cdFsmvn38j1tEGF-aIDydDYhOgSJfIatqYwx5NKiOX14uAtaDWPaEtNPcnwaR7HQge8RM0Wg-QfZCDuwkfOF3JWxfcEctRG_i9gWbuawV2_J4Bk-DaFf8fxgjXveFkkvL4RaDQxlVD_=w408-h544-k-no",
  timezone: "Asia/Karachi",
  place_id: "ChIJU267oDu_3zgR8VtCqOs4Hpw",
  images: [],
  complete_address: {
    borough: "G-9 Markaz G 9 Markaz G-9",
    street: "M2RJ+483, Rohtas Rd, below D watson Karachi company Bus stop g9 markaz",
    city: "Islamabad",
    postal_code: "",
    state: "",
    country: "PK"
  },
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
      published_at: "2026-05-12T19:15:38.192744Z",
      text_original: "Just visited today for SCALING and polishing, such a clean and aesthetic clinic moreover the staff is so professional, will visit again INSHALLAH ❤️"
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
      published_at: "2026-08-06T11:17:37.472476Z",
      text_original: "The clinic very good and the doctor Iqra was very experienced and i prefer to visit clinic ."
    },
    {
      Name: "Shoaib Hussain",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIo8dibSs9fcpc7S9WGUqVUEmX3BGEWKnnH-Nun4_1sVBd2Ug=s120-c-rp-mo-br100",
      Rating: 4,
      Description: "I had scaling and polishing done by Dr laiba, she is very hard working and skilled dentist she diagnosed my problem accurately and gave me right treatment. I am satisfied by my treatment .",
      Images: null,
      When: "5 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21GTk9YaGlOMlU1YVhoV01UY3hRbVJLZW5KaGFsRRAB",
      published_at: "2026-06-15T09:07:04.230119Z",
      text_original: "I had scaling and polishing done by Dr laiba, she is very hard working and skilled dentist she diagnosed my problem accurately and gave me right treatment. I am satisfied by my treatment ."
    },
    {
      Name: "Hira Fiaz",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWMHBkRVHuco7xwFqWFzFydBisKkVJ1KtNnoHR7yzwcLu-7df0_=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I always appreciate how they are on time, the hygienists are professional and friendly, great work done, and Dr. Iqra takes the time to answer my questions. Specifically today she spent extra time discussing new approaches\n\"Super caring, gentle, and they have a way to make your visit a little more relaxing\"",
      Images: null,
      When: "7 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xoVmNIWnhPR2RaTlRGaGJHNXJUVU5rT1ZOSVkxRRAB",
      published_at: "2026-04-24T12:15:36.415461Z",
      text_original: "I always appreciate how they are on time, the hygienists are professional and friendly, great work done, and Dr. Iqra takes the time to answer my questions. Specifically today she spent extra time discussing new approaches\n\"Super caring, gentle, and they have a way to make your visit a little more relaxing\""
    },
    {
      Name: "Aurangzeb Qureshi",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJAk7XYncadBeZkQrzs00R4K3phYf4y6TkyzkjIlV5SuEYf9w=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Aoa I had a great experience at Zain dental clinic . I have done my scaling polishing and crowing am very happy and satisfied for the treatment .Dr iqra explained everything clearly .The treatment was smooth and painfree and the clinic was clean and modern .Highly recommended for the quality and dental care .",
      Images: null,
      When: "7 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT201RU9IcE9URkJpV2xGeVdYZEpPR1V5YzNKcWJWRRAB",
      published_at: "2026-04-29T17:04:22.261363Z",
      text_original: "Aoa I had a great experience at Zain dental clinic . I have done my scaling polishing and crowing am very happy and satisfied for the treatment .Dr iqra explained everything clearly .The treatment was smooth and painfree and the clinic was clean and modern .Highly recommended for the quality and dental care ."
    }
  ]
}

// Data fetching with defensive fallback
const { data: fetchedData } = await useFetch<BusinessData>('/api/info.json', {
  default: () => null
})

const b = computed<BusinessData>(() => fetchedData.value || fallbackData)

// Helper Normalization Functions
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]) : []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

// Derived Computed Properties
const businessTitle = computed(() => cleanString(b.value?.title) || 'Zain Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const businessPhone = computed(() => cleanString(b.value?.phone) || '+92 314 5477439')
const cleanPhoneLink = computed(() => `tel:${businessPhone.value.replace(/[^+\d]/g, '')}`)

const fullAddress = computed(() => {
  const addr = cleanString(b.value?.address)
  if (addr) return addr
  const parts = [
    cleanString(b.value?.complete_address?.street),
    cleanString(b.value?.complete_address?.borough),
    cleanString(b.value?.complete_address?.city),
    cleanString(b.value?.complete_address?.country)
  ].filter(Boolean)
  return parts.join(', ') || 'G-9 Markaz, Islamabad, Pakistan'
})

const cityLocation = computed(() => {
  const city = cleanString(b.value?.complete_address?.city)
  const borough = cleanString(b.value?.complete_address?.borough)
  if (borough && city) return `${borough}, ${city}`
  return city || 'Islamabad'
})

const mapLat = computed(() => safeNumber(b.value?.latitude))
const mapLng = computed(() => safeNumber(b.value?.longitude ?? b.value?.longtitude))

const mapsUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (link && (link.startsWith('http://') || link.startsWith('https://'))) return link
  if (mapLat.value !== null && mapLng.value !== null) {
    return `https://www.google.com/maps/search/?api=1&query=${mapLat.value},${mapLng.value}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  if (mapLat.value !== null && mapLng.value !== null) {
    return `https://maps.google.com/maps?q=${mapLat.value},${mapLng.value}&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&z=16&output=embed`
})

const ratingValue = computed(() => safeNumber(b.value?.review_rating) ?? 4.8)
const reviewCount = computed(() => safeNumber(b.value?.review_count) ?? 65)
const ratingDistribution = computed(() => b.value?.reviews_per_rating || { "5": 59, "4": 2, "3": 1, "2": 1, "1": 2 })

// Reviews formatting & deduplication
const processedReviews = computed(() => {
  const rawList = [
    ...safeArray<Review>(b.value?.user_reviews),
    ...safeArray<Review>(b.value?.user_reviews_extended)
  ]
  const seen = new Set<string>()
  const result: (Review & { text: string; authorName: string; formattedDate: string })[] = []

  for (const item of rawList) {
    if (!item || typeof item !== 'object') continue
    const id = cleanString(item.review_id) || cleanString(item.Name) + cleanString(item.published_at)
    if (seen.has(id)) continue
    seen.add(id)

    const text = cleanString(item.text_original) || cleanString(item.text_translated) || cleanString(item.Description)
    if (!text) continue

    const authorName = cleanString(item.Name) || 'Patient'
    let formattedDate = cleanString(item.When) || 'Recent visit'
    if (item.published_at) {
      try {
        const d = new Date(item.published_at)
        if (!isNaN(d.getTime())) {
          formattedDate = d.toLocaleDateString('en-US', { month: 'short', year: 'numeric' })
        }
      } catch {
        // Fallback to item.When
      }
    }

    result.push({
      ...item,
      text,
      authorName,
      formattedDate
    })
    if (result.length >= 6) break
  }
  return result
})

// Gallery Images
const galleryImages = computed(() => {
  const list: { url: string; alt: string; source: string }[] = []
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb) {
    list.push({ url: thumb, alt: `${businessTitle.value} Clinic Exterior`, source: 'Clinic Photo' })
  }
  const rawImages = safeArray<string>(b.value?.images)
  for (const img of rawImages) {
    const u = cleanString(img)
    if (u && !list.some(i => i.url === u)) {
      list.push({ url: u, alt: `${businessTitle.value} Facility`, source: 'Clinic Photo' })
    }
  }
  // Add customer photos if needed
  const reviews = safeArray<Review>(b.value?.user_reviews)
  for (const r of reviews) {
    const imgs = safeArray<string>(r?.Images)
    for (const imgUrl of imgs) {
      const u = cleanString(imgUrl)
      if (u && !list.some(i => i.url === u)) {
        list.push({
          url: u,
          alt: `Patient treatment photo by ${cleanString(r?.Name) || 'Patient'}`,
          source: 'Patient Review Photo'
        })
      }
    }
  }
  return list.slice(0, 8)
})

const brokenImages = ref<Record<string, boolean>>({})
function handleImageError(url: string) {
  brokenImages.value[url] = true
}

// Hours Processing & Client Today Highlight
const daysOfWeek = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
const todayDayName = ref<string | null>(null)

onMounted(() => {
  const todayIdx = new Date().getDay()
  todayDayName.value = daysOfWeek[todayIdx]
})

const formattedHours = computed(() => {
  const hoursMap = b.value?.open_hours || {}
  const order = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  return order.map(day => {
    const times = safeArray<string>(hoursMap[day])
    const cleanTimes = times.map(cleanString).filter(Boolean)
    return {
      day,
      time: cleanTimes.length > 0 ? cleanTimes.join(', ') : 'Closed',
      isToday: todayDayName.value === day
    }
  })
})

// Expanded Review State
const expandedReviews = ref<Record<string, boolean>>({})
function toggleReviewExpand(id: string) {
  expandedReviews.value[id] = !expandedReviews.value[id]
}

// Mobile Menu State & Keyboard Handler
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(e: KeyboardEvent) {
  if (e.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
})
onUnmounted(() => {
  window.removeEventListener('keydown', handleKeyDown)
})

// Contact Form State
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formFeedbackMessage = ref('')

function validateForm(): boolean {
  let isValid = true
  formErrors.value = { name: '', email: '', message: '' }

  const trimmedName = cleanString(form.value.name)
  if (!trimmedName) {
    formErrors.value.name = 'Please enter your full name.'
    isValid = false
  } else if (trimmedName.length > 100) {
    formErrors.value.name = 'Name cannot exceed 100 characters.'
    isValid = false
  }

  const trimmedEmail = cleanString(form.value.email)
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!trimmedEmail) {
    formErrors.value.email = 'Please enter your email address.'
    isValid = false
  } else if (!emailRegex.test(trimmedEmail)) {
    formErrors.value.email = 'Please enter a valid email address.'
    isValid = false
  } else if (trimmedEmail.length > 254) {
    formErrors.value.email = 'Email address is too long.'
    isValid = false
  }

  const trimmedMessage = cleanString(form.value.message)
  if (!trimmedMessage) {
    formErrors.value.message = 'Please enter your message or inquiry.'
    isValid = false
  } else if (trimmedMessage.length > 2000) {
    formErrors.value.message = 'Message cannot exceed 2000 characters.'
    isValid = false
  }

  return isValid
}

function handleFormSubmit() {
  // Honeypot silent rejection
  if (form.value.website) {
    formStatus.value = 'success'
    formFeedbackMessage.value = 'Your message has been processed. Our clinic staff will review it shortly.'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'

  const nameVal = cleanString(form.value.name)
  const emailVal = cleanString(form.value.email)
  const phoneVal = cleanString(form.value.phone)
  const msgVal = form.value.message.trim()

  const subject = encodeURIComponent(`Appointment Inquiry from ${nameVal} via Website`)
  const body = encodeURIComponent(
    `Name: ${nameVal}\nEmail: ${emailVal}\nPhone: ${phoneVal || 'Not provided'}\n\nMessage:\n${msgVal}`
  )

  // Recipient email check: use target if available, or direct user to open mail app
  const targetEmail = cleanString(b.value?.emails?.[0]) || ''
  const mailtoUrl = targetEmail ? `mailto:${targetEmail}?subject=${subject}&body=${body}` : `mailto:?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
    formFeedbackMessage.value = targetEmail
      ? `Your email application has been opened. If it did not open automatically, please call us directly at ${businessPhone.value}.`
      : `Your email client has opened with your inquiry text ready to send to Zain Dental Clinic (${businessPhone.value}).`
  } catch {
    formStatus.value = 'error'
    formFeedbackMessage.value = `Unable to open email client. Please call us directly at ${businessPhone.value}.`
  }
}

// Services Data derived strictly from Clinic Category & Customer Reviews
const clinicServices = [
  {
    icon: 'i-lucide-sparkles',
    title: 'Dental Scaling & Polishing',
    description: 'Deep professional cleaning to remove stubborn plaque, tartar, and surface stains, restoring a refreshed, healthy tooth surface.',
    highlight: 'Frequented & recommended by patients for thoroughness'
  },
  {
    icon: 'i-lucide-shield-check',
    title: 'Teeth Crowning & Restoration',
    description: 'Custom-fit dental crowns and durable restorative care designed to strengthen damaged teeth and rebuild natural smile aesthetics.',
    highlight: 'Smooth, precise & pain-free procedures'
  },
  {
    icon: 'i-lucide-stethoscope',
    title: 'Comprehensive Oral Diagnosis',
    description: 'Detailed oral examinations and clear treatment explanations by experienced dentists to address your specific dental concerns.',
    highlight: 'Clear diagnosis & personalized care plans'
  },
  {
    icon: 'i-lucide-smile',
    title: 'Routine Preventive & Hygenic Care',
    description: 'Gentle hygiene checkups, patient education, and ongoing care maintenance to preserve long-term gum and tooth health.',
    highlight: 'Caring, patient & relaxing environment'
  }
]

// FAQ Data supported by JSON facts
const faqList = [
  {
    q: 'What are the operating hours at Zain Dental Clinic?',
    a: 'We are open Monday through Thursday from 10 AM to 10 PM, Friday from 3 PM to 9 PM, Saturday from 10 AM to 10 PM, and Sunday from 11 AM to 10 PM.'
  },
  {
    q: 'Where is the clinic located in Islamabad?',
    a: 'Zain Dental Clinic is located at Rohtas Road, below the D Watson Karachi Company Bus Stop in G-9 Markaz, Islamabad, Pakistan.'
  },
  {
    q: 'What specific treatments do patients frequently review?',
    a: 'Patients frequently highlight our professional scaling, teeth polishing, and crowning treatments for their clean results and pain-free execution.'
  },
  {
    q: 'How can I schedule an appointment or inquiry?',
    a: 'You can call our clinic directly at +92 314 5477439 or submit an inquiry using our online contact form to open your email client.'
  },
  {
    q: 'Do I need to prepare before visiting for scaling and polishing?',
    a: 'No special preparation is necessary. Our experienced doctors will perform a thorough examination before beginning your treatment.'
  }
]

// SEO Metadata Setup
const metaTitle = `${businessTitle.value} | ${businessCategory.value} in ${cityLocation.value}`
const metaDescription = `Zain Dental Clinic in G-9 Markaz, Islamabad offers scaling, polishing, crowning, and professional dental care. Rated 4.8★ by 65 patients. Call +92 314 5477439.`

useSeoMeta({
  title: metaTitle,
  description: metaDescription,
  ogTitle: metaTitle,
  ogDescription: metaDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: metaTitle,
  twitterDescription: metaDescription
})

// Mandatory Open Graph Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    '@type': 'Dentist',
    name: businessTitle.value,
    telephone: businessPhone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || 'Rohtas Rd, below D watson Karachi company Bus stop g9 markaz',
      addressLocality: cleanString(b.value?.complete_address?.city) || 'Islamabad',
      addressRegion: cleanString(b.value?.complete_address?.borough) || 'G-9 Markaz',
      addressCountry: cleanString(b.value?.complete_address?.country) || 'PK'
    },
    geo: mapLat.value !== null && mapLng.value !== null ? {
      '@type': 'GeoCoordinates',
      latitude: mapLat.value,
      longitude: mapLng.value
    } : undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: ratingValue.value,
      reviewCount: reviewCount.value
    },
    image: cleanString(b.value?.thumbnail) || undefined,
    url: mapsUrl.value
  })
])

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})
</script>

<template>
  <div 
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased"
    style="--brand: #0f766e; --brand-dark: #115e59; --brand-soft: #f0fdfa; --brand-ink: #0f766e;"
  >
    <!-- Skip to content link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:text-teal-800 focus:shadow-md focus:rounded-md focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Announcement Bar -->
    <div class="bg-teal-900 text-teal-100 text-xs sm:text-sm py-2 px-4 text-center border-b border-teal-800">
      <div class="max-w-7xl mx-auto flex items-center justify-center gap-2 flex-wrap">
        <span class="inline-flex items-center gap-1 font-medium text-amber-300">
          <UIcon name="i-lucide-star" class="size-3.5 fill-amber-300" />
          <span>{{ ratingValue }} / 5.0 Rated</span>
        </span>
        <span class="hidden md:inline text-teal-400">•</span>
        <span>Based on {{ reviewCount }} Verified Patient Reviews</span>
        <span class="hidden md:inline text-teal-400">•</span>
        <a :href="cleanPhoneLink" class="font-semibold underline hover:text-white transition-colors">
          Call Now: {{ businessPhone }}
        </a>
      </div>
    </div>

    <!-- Sticky Navigation Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Title -->
        <a href="#" class="flex items-center gap-3 group focus:outline-hidden focus:ring-2 focus:ring-teal-600 rounded-lg p-1">
          <div class="size-11 rounded-xl bg-(--brand) text-white flex items-center justify-center shadow-xs group-hover:bg-(--brand-dark) transition-colors">
            <UIcon name="i-lucide-stethoscope" class="size-6" />
          </div>
          <div>
            <span class="block font-bold text-xl text-slate-900 tracking-tight leading-none">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-slate-500 font-medium tracking-wide">
              {{ businessCategory }} • {{ cityLocation }}
            </span>
          </div>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-700">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors">Services</a>
          <a href="#gallery" class="hover:text-(--brand-ink) transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand-ink) transition-colors">FAQ</a>
        </nav>

        <!-- Desktop CTA -->
        <div class="hidden md:flex items-center gap-3">
          <a 
            :href="cleanPhoneLink" 
            class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-(--brand) text-white text-sm font-semibold shadow-xs hover:bg-(--brand-dark) transition-colors focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call Clinic</span>
          </a>
        </div>

        <!-- Mobile Menu Button -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-600"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div 
        id="mobile-menu" 
        v-show="isMobileMenuOpen"
        class="md:hidden border-t border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3 shadow-lg"
      >
        <a 
          href="#about" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-teal-700 border-b border-slate-100"
          @click="closeMobileMenu"
        >About Clinic</a>
        <a 
          href="#services" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-teal-700 border-b border-slate-100"
          @click="closeMobileMenu"
        >Dental Treatments</a>
        <a 
          href="#gallery" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-teal-700 border-b border-slate-100"
          @click="closeMobileMenu"
        >Clinic Gallery</a>
        <a 
          href="#reviews" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-teal-700 border-b border-slate-100"
          @click="closeMobileMenu"
        >Patient Reviews</a>
        <a 
          href="#hours" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-teal-700 border-b border-slate-100"
          @click="closeMobileMenu"
        >Opening Hours</a>
        <a 
          href="#location" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-teal-700 border-b border-slate-100"
          @click="closeMobileMenu"
        >Location & Directions</a>
        <a 
          href="#contact" 
          class="block py-2 text-base font-medium text-slate-800 hover:text-teal-700"
          @click="closeMobileMenu"
        >Contact & Appointments</a>
        <div class="pt-2">
          <a 
            :href="cleanPhoneLink" 
            class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-(--brand) text-white font-semibold text-center"
            @click="closeMobileMenu"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ businessPhone }}</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-linear-to-b from-teal-900 via-teal-800 to-slate-900 text-white overflow-hidden py-16 lg:py-24">
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#ffffff_1px,transparent_1px)] [background-size:16px_16px]"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Hero Content Column -->
            <div class="lg:col-span-7 space-y-6">
              <!-- Rating Pill -->
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/10 backdrop-blur-md border border-white/20 text-xs sm:text-sm font-medium">
                <div class="flex items-center text-amber-400">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <span class="font-bold text-white">{{ ratingValue }} Rating</span>
                <span class="text-teal-200">•</span>
                <span class="text-teal-100">{{ reviewCount }} Verified Patient Reviews</span>
              </div>

              <!-- H1 Heading -->
              <h1 class="text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight text-white text-balance leading-tight">
                Modern, Aesthetic & Gentle Dental Care in {{ cityLocation }}
              </h1>

              <!-- Hero Supporting Copy -->
              <p class="text-base sm:text-lg text-teal-100 max-w-2xl text-pretty leading-relaxed">
                Experience comfortable, high-quality dental treatments at {{ businessTitle }}. Located at G-9 Markaz, our skilled team provides thorough scaling, polishing, crowns, and hygienic care in a spotless, modern clinic environment.
              </p>

              <!-- Key Attributes Badges -->
              <div class="flex flex-wrap items-center gap-3 pt-1">
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-lg bg-teal-950/60 border border-teal-700/50 text-xs font-medium text-teal-200">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-teal-400" /> Clean & Aesthetic Clinic
                </span>
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-lg bg-teal-950/60 border border-teal-700/50 text-xs font-medium text-teal-200">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-teal-400" /> Experienced Female Dentists
                </span>
                <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-lg bg-teal-950/60 border border-teal-700/50 text-xs font-medium text-teal-200">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-teal-400" /> Pain-Free & Careful Treatments
                </span>
              </div>

              <!-- CTAs -->
              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-4">
                <a 
                  :href="cleanPhoneLink" 
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-xl bg-teal-400 text-teal-950 font-bold text-base hover:bg-teal-300 transition-colors shadow-lg focus:outline-hidden focus:ring-2 focus:ring-white"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call {{ businessPhone }}</span>
                </a>
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-xl bg-white/10 hover:bg-white/20 text-white border border-white/20 font-semibold text-base transition-colors focus:outline-hidden focus:ring-2 focus:ring-white"
                >
                  <UIcon name="i-lucide-calendar" class="size-5" />
                  <span>Book / Send Inquiry</span>
                </a>
              </div>
            </div>

            <!-- Hero Visual Card -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl p-2 bg-white/10 backdrop-blur-md border border-white/20 shadow-2xl">
                <div class="overflow-hidden rounded-xl bg-slate-800 aspect-4/3 relative">
                  <img
                    v-if="b?.thumbnail && !brokenImages[b.thumbnail]"
                    :src="b.thumbnail"
                    :alt="`${businessTitle} Exterior`"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    @error="handleImageError(b.thumbnail)"
                  />
                  <!-- Fallback Visual Graphic if Thumbnail fails -->
                  <div v-else class="w-full h-full bg-linear-to-br from-teal-800 to-slate-900 flex flex-col items-center justify-center p-6 text-center text-white">
                    <UIcon name="i-lucide-sparkles" class="size-16 text-teal-300 mb-3" />
                    <span class="font-bold text-xl">{{ businessTitle }}</span>
                    <span class="text-sm text-teal-200 mt-1">G-9 Markaz, Islamabad</span>
                  </div>
                  <div class="absolute bottom-0 inset-x-0 p-4 bg-linear-to-t from-slate-950/90 to-transparent text-white">
                    <p class="text-xs font-semibold uppercase tracking-wider text-teal-300">Clinic Location</p>
                    <p class="text-sm font-medium text-slate-100 truncate">Rohtas Rd, below D Watson Karachi Co., G-9 Markaz</p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-white border-b border-slate-200 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-3 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-(--brand-ink)">4.8 ★</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">65 Patient Reviews</div>
            </div>
            <div class="p-3 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-(--brand-ink)">G-9 Markaz</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Islamabad, Pakistan</div>
            </div>
            <div class="p-3 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-(--brand-ink)">Clean & Modern</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Aesthetic Environment</div>
            </div>
            <div class="p-3 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-2xl sm:text-3xl font-extrabold text-(--brand-ink)">7 Days Open</div>
              <div class="text-xs sm:text-sm font-medium text-slate-600 mt-1">Flexible Daily Hours</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT CLINIC SECTION -->
      <section id="about" class="py-16 lg:py-24 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs uppercase tracking-wider">
                About Our Dental Practice
              </div>
              <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 tracking-tight text-balance">
                Professional, Transparent & Patient-Centered Care in Islamabad
              </h2>
              <p class="text-slate-600 leading-relaxed">
                Located conveniently below the D Watson Karachi Company Bus Stop in G-9 Markaz, {{ businessTitle }} is dedicated to providing high-quality oral healthcare in a welcoming and pristine clinical environment.
              </p>
              <p class="text-slate-600 leading-relaxed">
                Our clinic is widely appreciated by patients for our patient-first approach. Experienced dentists like Dr. Iqra and Dr. Laiba take the time to thoroughly diagnose dental concerns, explain treatment plans clearly, and ensure that every procedure—from routine scaling to tooth crowning—is executed with precision and care.
              </p>

              <!-- Highlights list -->
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="flex items-start gap-3 p-3 rounded-xl bg-white border border-slate-200/80 shadow-2xs">
                  <UIcon name="i-lucide-check" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <span class="block font-semibold text-sm text-slate-900">Patient-Centered Diagnoses</span>
                    <span class="text-xs text-slate-500">Clear explanations with no rushed consultations</span>
                  </div>
                </div>
                <div class="flex items-start gap-3 p-3 rounded-xl bg-white border border-slate-200/80 shadow-2xs">
                  <UIcon name="i-lucide-check" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <span class="block font-semibold text-sm text-slate-900">Modern Sterilization</span>
                    <span class="text-xs text-slate-500">Clean, comfortable & hygienic environment</span>
                  </div>
                </div>
                <div class="flex items-start gap-3 p-3 rounded-xl bg-white border border-slate-200/80 shadow-2xs">
                  <UIcon name="i-lucide-check" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <span class="block font-semibold text-sm text-slate-900">Gentle Procedure Technique</span>
                    <span class="text-xs text-slate-500">Minimizing discomfort for relaxing visits</span>
                  </div>
                </div>
                <div class="flex items-start gap-3 p-3 rounded-xl bg-white border border-slate-200/80 shadow-2xs">
                  <UIcon name="i-lucide-check" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <span class="block font-semibold text-sm text-slate-900">Convenient Location</span>
                    <span class="text-xs text-slate-500">Easy accessibility in G-9 Markaz</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- About Image / Attribute Box -->
            <div class="lg:col-span-6">
              <div class="relative rounded-2xl overflow-hidden bg-white border border-slate-200 shadow-md p-6 space-y-6">
                <div class="flex items-center gap-4 border-b border-slate-100 pb-4">
                  <div class="size-14 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-heart-handshake" class="size-8" />
                  </div>
                  <div>
                    <h3 class="font-bold text-lg text-slate-900">Patient Feedback Highlights</h3>
                    <p class="text-xs text-slate-500">What visitors repeatedly state in reviews</p>
                  </div>
                </div>

                <blockquote class="italic text-slate-700 bg-slate-50 p-4 rounded-xl border-l-4 border-(--brand-ink) text-sm leading-relaxed">
                  "Super caring, gentle, and they have a way to make your visit a little more relaxing. Clean and aesthetic clinic with professional staff."
                </blockquote>

                <div class="space-y-3">
                  <div class="flex justify-between items-center text-xs font-semibold text-slate-700">
                    <span>Overall Rating</span>
                    <span class="text-teal-700 font-bold">4.8 / 5.0 (65 Reviews)</span>
                  </div>
                  <div class="w-full bg-slate-100 h-2.5 rounded-full overflow-hidden flex">
                    <div class="bg-teal-600 h-full" style="width: 90%;"></div>
                    <div class="bg-teal-400 h-full" style="width: 7%;"></div>
                    <div class="bg-amber-400 h-full" style="width: 3%;"></div>
                  </div>
                  <div class="flex justify-between text-[11px] text-slate-500">
                    <span>59 Five-Star Reviews</span>
                    <span>91%+ 5-Star Satisfaction</span>
                  </div>
                </div>

                <div class="pt-2 border-t border-slate-100 flex items-center justify-between text-xs text-slate-600">
                  <span class="flex items-center gap-1.5 font-medium">
                    <UIcon name="i-lucide-map-pin" class="size-4 text-teal-600" />
                    Rohtas Rd, G-9 Markaz
                  </span>
                  <a href="#location" class="text-(--brand-ink) font-semibold hover:underline">View Map</a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES / TREATMENTS SECTION -->
      <section id="services" class="py-16 lg:py-24 bg-white border-t border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs uppercase tracking-wider">
              Treatments & Dental Care
            </div>
            <h2 class="text-2xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
              Services Offered at Zain Dental Clinic
            </h2>
            <p class="text-slate-600 text-base">
              We provide essential dental procedures with a focus on hygiene, patient comfort, and accurate diagnosis.
            </p>
          </div>

          <!-- Services Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div 
              v-for="(service, idx) in clinicServices" 
              :key="idx"
              class="p-8 rounded-2xl bg-slate-50 border border-slate-200/90 shadow-2xs hover:shadow-md transition-shadow flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-slate-900">
                  {{ service.title }}
                </h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  {{ service.description }}
                </p>
              </div>

              <div class="mt-6 pt-4 border-t border-slate-200/60 flex items-center gap-2 text-xs font-semibold text-teal-800">
                <UIcon name="i-lucide-check-circle" class="size-4 shrink-0 text-teal-600" />
                <span>{{ service.highlight }}</span>
              </div>
            </div>
          </div>

          <!-- Treatments CTA banner -->
          <div class="mt-12 p-8 rounded-2xl bg-linear-to-r from-teal-900 to-slate-900 text-white flex flex-col md:flex-row items-center justify-between gap-6">
            <div class="space-y-2 text-center md:text-left">
              <h3 class="text-xl font-bold">Need a Dental Cleaning or Consultation?</h3>
              <p class="text-teal-200 text-sm">Call us or visit our clinic in G-9 Markaz, Islamabad.</p>
            </div>
            <a 
              :href="cleanPhoneLink" 
              class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-teal-400 text-teal-950 font-bold hover:bg-teal-300 transition-colors shrink-0"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ businessPhone }}</span>
            </a>
          </div>

        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section id="gallery" v-if="galleryImages.length >= 2" class="py-16 lg:py-24 bg-slate-50 border-t border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs uppercase tracking-wider">
              Clinic & Patient Photos
            </div>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 tracking-tight">
              A Look Inside Our Clinic
            </h2>
            <p class="text-slate-600 text-sm">
              Take a glance at our clean facility and photos shared by our patients.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="group relative rounded-2xl overflow-hidden bg-slate-200 border border-slate-300/80 aspect-4/3 shadow-2xs hover:shadow-lg transition-all"
            >
              <img
                v-if="!brokenImages[img.url]"
                :src="img.url"
                :alt="img.alt"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                @error="handleImageError(img.url)"
              />
              <div v-else class="w-full h-full bg-slate-100 flex items-center justify-center p-4 text-slate-400 text-xs text-center">
                Photo Unavailable
              </div>
              <div class="absolute inset-0 bg-linear-to-t from-slate-950/80 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity p-4 flex flex-col justify-end text-white text-xs">
                <span class="font-bold">{{ img.source }}</span>
                <span class="text-slate-200 text-[11px] truncate">{{ img.alt }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-16 lg:py-24 bg-white border-t border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs uppercase tracking-wider">
              Selected Reviews
            </div>
            <h2 class="text-2xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
              What Our Patients Say
            </h2>
            <p class="text-slate-600 text-base">
              Real reviews submitted by patients who visited {{ businessTitle }}.
            </p>
          </div>

          <!-- Overall Rating Breakdown Card -->
          <div class="max-w-4xl mx-auto bg-slate-50 border border-slate-200 rounded-2xl p-6 mb-12 shadow-2xs">
            <div class="grid grid-cols-1 md:grid-cols-12 gap-8 items-center">
              <div class="md:col-span-4 text-center border-b md:border-b-0 md:border-r border-slate-200 pb-6 md:pb-0 md:pr-6">
                <div class="text-5xl font-black text-slate-900">{{ ratingValue }}</div>
                <div class="flex justify-center text-amber-400 my-2">
                  <UIcon v-for="star in 5" :key="star" name="i-lucide-star" class="size-5 fill-amber-400" />
                </div>
                <div class="text-sm font-medium text-slate-600">
                  Based on {{ reviewCount }} Google Reviews
                </div>
              </div>

              <!-- Rating Bar chart -->
              <div class="md:col-span-8 space-y-2">
                <div v-for="starRating in [5, 4, 3, 2, 1]" :key="starRating" class="flex items-center gap-3 text-xs">
                  <span class="w-12 font-semibold text-slate-700 flex items-center gap-1">
                    {{ starRating }} <UIcon name="i-lucide-star" class="size-3 fill-slate-400 text-slate-400" />
                  </span>
                  <div class="grow bg-slate-200 h-2.5 rounded-full overflow-hidden">
                    <div 
                      class="bg-teal-600 h-full rounded-full" 
                      :style="{ width: `${((ratingDistribution[String(starRating)] || 0) / reviewCount) * 100}%` }"
                    ></div>
                  </div>
                  <span class="w-8 text-right font-medium text-slate-500">
                    {{ ratingDistribution[String(starRating)] || 0 }}
                  </span>
                </div>
              </div>
            </div>
          </div>

          <!-- Review Cards Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="rev in processedReviews" 
              :key="rev.review_id || rev.authorName"
              class="p-6 rounded-2xl bg-white border border-slate-200 shadow-2xs flex flex-col justify-between space-y-4 hover:border-slate-300 transition-colors"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <!-- User Avatar & Name -->
                  <div class="flex items-center gap-3">
                    <img
                      v-if="rev.ProfilePicture && !brokenImages[rev.ProfilePicture]"
                      :src="rev.ProfilePicture"
                      :alt="rev.authorName"
                      class="size-10 rounded-full object-cover border border-slate-200"
                      loading="lazy"
                      decoding="async"
                      referrerpolicy="no-referrer"
                      @error="handleImageError(rev.ProfilePicture)"
                    />
                    <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                      {{ rev.authorName.charAt(0).toUpperCase() }}
                    </div>
                    <div>
                      <span class="block font-bold text-sm text-slate-900 leading-tight">
                        {{ rev.authorName }}
                      </span>
                      <span class="text-xs text-slate-500">
                        {{ rev.formattedDate }}
                      </span>
                    </div>
                  </div>

                  <!-- Stars -->
                  <div class="flex text-amber-400">
                    <UIcon 
                      v-for="star in (rev.Rating || 5)" 
                      :key="star" 
                      name="i-lucide-star" 
                      class="size-4 fill-amber-400" 
                    />
                  </div>
                </div>

                <!-- Review Text -->
                <p 
                  class="text-slate-700 text-sm leading-relaxed"
                  :class="{ 'line-clamp-4': !expandedReviews[rev.review_id || rev.authorName] && rev.text.length > 180 }"
                >
                  "{{ rev.text }}"
                </p>
                <button
                  v-if="rev.text.length > 180"
                  type="button"
                  class="text-xs font-semibold text-(--brand-ink) hover:underline focus:outline-hidden"
                  @click="toggleReviewExpand(rev.review_id || rev.authorName)"
                >
                  {{ expandedReviews[rev.review_id || rev.authorName] ? 'Show less' : 'Read full review' }}
                </button>
              </div>

              <div class="pt-3 border-t border-slate-100 flex items-center justify-between text-xs text-slate-400">
                <span class="inline-flex items-center gap-1 text-slate-500 font-medium">
                  <UIcon name="i-lucide-check-circle-2" class="size-3.5 text-teal-600" />
                  Verified Patient
                </span>
                <span>Google Review</span>
              </div>
            </div>
          </div>

          <!-- Maps Link for all reviews -->
          <div class="text-center mt-10">
            <a 
              :href="mapsUrl" 
              target="_blank" 
              rel="noopener noreferrer" 
              class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline"
            >
              <span>Read all {{ reviewCount }} reviews on Google Maps</span>
              <UIcon name="i-lucide-external-link" class="size-4" />
            </a>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-16 lg:py-24 bg-slate-50 border-t border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-4xl mx-auto grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-4">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs uppercase tracking-wider">
                Clinic Timings
              </div>
              <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 tracking-tight">
                Opening Hours
              </h2>
              <p class="text-slate-600 text-sm leading-relaxed">
                We are open 7 days a week to accommodate your schedule. Please call ahead if you have an urgent inquiry or wish to schedule a consultation.
              </p>
              <div class="p-4 rounded-xl bg-white border border-slate-200 text-xs space-y-2">
                <div class="flex items-center gap-2 text-teal-800 font-semibold">
                  <UIcon name="i-lucide-clock" class="size-4 text-teal-600" />
                  <span>Timezone: {{ b?.timezone || 'Asia/Karachi' }}</span>
                </div>
                <p class="text-slate-500">Friday schedules feature afternoon to evening hours (3:00 PM – 9:00 PM).</p>
              </div>
            </div>

            <!-- Hours Table Card -->
            <div class="lg:col-span-7">
              <div class="bg-white rounded-2xl border border-slate-200 shadow-xs overflow-hidden">
                <div class="px-6 py-4 bg-slate-900 text-white font-bold text-sm flex items-center justify-between">
                  <span>Day of the Week</span>
                  <span>Operating Hours</span>
                </div>
                <ul class="divide-y divide-slate-100 text-sm">
                  <li 
                    v-for="item in formattedHours" 
                    :key="item.day"
                    class="px-6 py-3.5 flex items-center justify-between transition-colors"
                    :class="{ 'bg-teal-50/80 font-bold text-teal-900': item.isToday, 'hover:bg-slate-50': !item.isToday }"
                  >
                    <span class="flex items-center gap-2 text-slate-800">
                      {{ item.day }}
                      <span v-if="item.isToday" class="px-2 py-0.5 rounded-md bg-teal-600 text-white text-[10px] uppercase tracking-wide">
                        Today
                      </span>
                    </span>
                    <span :class="item.isToday ? 'text-teal-900 font-bold' : 'text-slate-600 font-medium'">
                      {{ item.time }}
                    </span>
                  </li>
                </ul>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- LOCATION & MAP SECTION -->
      <section id="location" class="py-16 lg:py-24 bg-white border-t border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-12">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs uppercase tracking-wider">
              Location & Accessibility
            </div>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 tracking-tight">
              Visit Zain Dental Clinic in G-9 Markaz
            </h2>
            <p class="text-slate-600 text-sm">
              Conveniently located on Rohtas Road, right below the D Watson Karachi Company Bus Stop.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
            <!-- Address details -->
            <div class="lg:col-span-5 space-y-6">
              <div class="p-6 rounded-2xl bg-slate-50 border border-slate-200 space-y-4">
                <div class="flex items-start gap-4">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div class="space-y-1">
                    <h3 class="font-bold text-slate-900 text-base">Full Address</h3>
                    <p class="text-sm text-slate-600 leading-relaxed">
                      {{ fullAddress }}
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4 pt-3 border-t border-slate-200">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div class="space-y-1">
                    <h3 class="font-bold text-slate-900 text-base">Phone Number</h3>
                    <p class="text-sm text-slate-600">
                      <a :href="cleanPhoneLink" class="font-semibold text-(--brand-ink) hover:underline">
                        {{ businessPhone }}
                      </a>
                    </p>
                  </div>
                </div>

                <div class="flex items-start gap-4 pt-3 border-t border-slate-200">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-bus" class="size-6" />
                  </div>
                  <div class="space-y-1">
                    <h3 class="font-bold text-slate-900 text-base">Landmark</h3>
                    <p class="text-sm text-slate-600">
                      Below D Watson, Karachi Company Bus Stop, Rohtas Rd, G-9 Markaz.
                    </p>
                  </div>
                </div>
              </div>

              <div class="flex flex-col sm:flex-row gap-4">
                <a 
                  :href="mapsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer" 
                  class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors text-center"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Google Directions</span>
                </a>
                <a 
                  :href="cleanPhoneLink" 
                  class="flex-1 inline-flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-900 text-white font-semibold text-sm hover:bg-slate-800 transition-colors text-center"
                >
                  <UIcon name="i-lucide-phone-call" class="size-4" />
                  <span>Call {{ businessPhone }}</span>
                </a>
              </div>
            </div>

            <!-- Map Iframe embed -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-xs bg-slate-100 aspect-16/10 relative">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Zain Dental Clinic Location Map"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="py-16 lg:py-24 bg-slate-50 border-t border-slate-200 scroll-mt-20">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto space-y-3 mb-12">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs uppercase tracking-wider">
              Frequently Asked Questions
            </div>
            <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 tracking-tight">
              Patient Questions & Information
            </h2>
          </div>

          <div class="space-y-4">
            <details 
              v-for="(item, idx) in faqList" 
              :key="idx" 
              class="group rounded-2xl bg-white border border-slate-200 p-6 [&_summary::-webkit-details-marker]:hidden cursor-pointer"
            >
              <summary class="flex items-center justify-between font-bold text-base text-slate-900 list-none">
                <span>{{ item.q }}</span>
                <span class="ml-4 transition group-open:-rotate-180 text-teal-700">
                  <UIcon name="i-lucide-chevron-down" class="size-5" />
                </span>
              </summary>
              <p class="mt-4 text-sm text-slate-600 leading-relaxed border-t border-slate-100 pt-3">
                {{ item.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="py-16 lg:py-24 bg-white border-t border-slate-200 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto space-y-3 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) font-semibold text-xs uppercase tracking-wider">
              Contact Us
            </div>
            <h2 class="text-2xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
              Get in Touch or Send an Inquiry
            </h2>
            <p class="text-slate-600 text-base">
              Reach out directly to schedule a dental checkup or ask a question.
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <!-- Direct Contact Info Column -->
            <div class="lg:col-span-5 space-y-6">
              <div class="bg-slate-900 text-white rounded-2xl p-8 space-y-6">
                <h3 class="text-xl font-bold border-b border-slate-800 pb-4">
                  Direct Clinic Contacts
                </h3>

                <div class="space-y-4">
                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-teal-800 text-teal-200 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs text-slate-400">Call Us Directly</span>
                      <a :href="cleanPhoneLink" class="text-lg font-bold text-white hover:text-teal-300 transition-colors">
                        {{ businessPhone }}
                      </a>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-teal-800 text-teal-200 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs text-slate-400">Clinic Address</span>
                      <p class="text-sm font-medium text-slate-200 leading-snug">
                        {{ fullAddress }}
                      </p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="size-10 rounded-xl bg-teal-800 text-teal-200 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <span class="block text-xs text-slate-400">Clinic Hours</span>
                      <p class="text-sm font-medium text-slate-200">
                        Mon–Thu, Sat: 10AM–10PM<br />
                        Fri: 3PM–9PM | Sun: 11AM–10PM
                      </p>
                    </div>
                  </div>
                </div>

                <div class="pt-4 border-t border-slate-800">
                  <a 
                    :href="cleanPhoneLink" 
                    class="w-full inline-flex items-center justify-center gap-2 py-3 rounded-xl bg-teal-400 text-teal-950 font-bold hover:bg-teal-300 transition-colors"
                  >
                    <UIcon name="i-lucide-phone-call" class="size-5" />
                    <span>Call Clinic Now</span>
                  </a>
                </div>
              </div>
            </div>

            <!-- Native HTML Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-slate-50 rounded-2xl border border-slate-200 p-8 shadow-xs">
                <h3 class="text-xl font-bold text-slate-900 mb-2">
                  Send a Message or Inquiry
                </h3>
                <p class="text-xs text-slate-500 mb-6">
                  Fill out the details below. This form opens your default email client with your inquiry ready to send.
                </p>

                <form @submit.prevent="handleFormSubmit" class="space-y-4" novalidate>
                  <!-- Honeypot Field -->
                  <div class="sr-only" aria-hidden="true">
                    <label for="website">Website</label>
                    <input 
                      type="text" 
                      id="website" 
                      v-model="form.website" 
                      tabindex="-1" 
                      autocomplete="off" 
                    />
                  </div>

                  <!-- Name -->
                  <div>
                    <label for="form-name" class="block text-xs font-semibold text-slate-700 uppercase tracking-wide mb-1">
                      Full Name <span class="text-red-500">*</span>
                    </label>
                    <input
                      id="form-name"
                      v-model="form.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="e.g. Zeeshan Ahmad"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-sm text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'err-name' : undefined"
                    />
                    <p v-if="formErrors.name" id="err-name" class="mt-1 text-xs text-red-600 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email & Phone Grid -->
                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div>
                      <label for="form-email" class="block text-xs font-semibold text-slate-700 uppercase tracking-wide mb-1">
                        Email Address <span class="text-red-500">*</span>
                      </label>
                      <input
                        id="form-email"
                        v-model="form.email"
                        type="email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="yourname@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-sm text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600"
                        :aria-invalid="!!formErrors.email"
                        :aria-describedby="formErrors.email ? 'err-email' : undefined"
                      />
                      <p v-if="formErrors.email" id="err-email" class="mt-1 text-xs text-red-600 font-medium">
                        {{ formErrors.email }}
                      </p>
                    </div>

                    <div>
                      <label for="form-phone" class="block text-xs font-semibold text-slate-700 uppercase tracking-wide mb-1">
                        Phone Number (Optional)
                      </label>
                      <input
                        id="form-phone"
                        v-model="form.phone"
                        type="tel"
                        maxlength="30"
                        autocomplete="tel"
                        placeholder="+92 300 0000000"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-sm text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600"
                      />
                    </div>
                  </div>

                  <!-- Message -->
                  <div>
                    <label for="form-message" class="block text-xs font-semibold text-slate-700 uppercase tracking-wide mb-1">
                      Inquiry / Message <span class="text-red-500">*</span>
                    </label>
                    <textarea
                      id="form-message"
                      v-model="form.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="Please describe your treatment inquiry or preferred timing..."
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 bg-white text-sm text-slate-900 focus:outline-hidden focus:ring-2 focus:ring-teal-600 focus:border-teal-600"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'err-message' : undefined"
                    ></textarea>
                    <p v-if="formErrors.message" id="err-message" class="mt-1 text-xs text-red-600 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Explanatory note -->
                  <p class="text-xs text-slate-500 italic">
                    This form opens your email app with your message ready to send.
                  </p>

                  <!-- Feedback Alert -->
                  <div 
                    v-if="formFeedbackMessage" 
                    class="p-4 rounded-xl text-xs font-medium"
                    :class="formStatus === 'error' ? 'bg-red-50 text-red-800 border border-red-200' : 'bg-teal-50 text-teal-900 border border-teal-200'"
                    aria-live="polite"
                  >
                    {{ formFeedbackMessage }}
                  </div>

                  <!-- Submit Button -->
                  <button
                    type="submit"
                    :disabled="formStatus === 'sending'"
                    class="w-full py-3.5 px-6 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-bold text-base transition-colors shadow-xs flex items-center justify-center gap-2 disabled:opacity-50"
                  >
                    <UIcon name="i-lucide-send" class="size-5" />
                    <span>Open Email Client & Send</span>
                  </button>
                </form>
              </div>
            </div>

          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-950 text-slate-400 py-12 border-t border-slate-800 text-sm">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <!-- Col 1: Clinic Title -->
          <div class="space-y-3">
            <span class="block font-bold text-lg text-white">
              {{ businessTitle }}
            </span>
            <p class="text-xs text-slate-400 leading-relaxed">
              Clean, modern, and aesthetic dental practice located in G-9 Markaz, Islamabad.
            </p>
            <div class="text-xs text-teal-400 font-semibold">
              ★ {{ ratingValue }} / 5.0 ({{ reviewCount }} Google Reviews)
            </div>
          </div>

          <!-- Col 2: Navigation Anchors -->
          <div class="space-y-2">
            <span class="block text-xs font-bold uppercase tracking-wider text-slate-200">Navigation</span>
            <ul class="space-y-1.5 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Dental Treatments</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Clinic Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Patient Reviews</a></li>
            </ul>
          </div>

          <!-- Col 3: Hours Summary -->
          <div class="space-y-2">
            <span class="block text-xs font-bold uppercase tracking-wider text-slate-200">Clinic Hours</span>
            <p class="text-xs leading-relaxed text-slate-400">
              Mon – Thu: 10:00 AM – 10:00 PM<br />
              Friday: 3:00 PM – 9:00 PM<br />
              Saturday: 10:00 AM – 10:00 PM<br />
              Sunday: 11:00 AM – 10:00 PM
            </p>
          </div>

          <!-- Col 4: Location & Phone -->
          <div class="space-y-2">
            <span class="block text-xs font-bold uppercase tracking-wider text-slate-200">Address & Call</span>
            <p class="text-xs text-slate-400 leading-relaxed">
              {{ fullAddress }}
            </p>
            <a :href="cleanPhoneLink" class="inline-block text-xs font-bold text-teal-400 hover:underline">
              {{ businessPhone }}
            </a>
          </div>
        </div>

        <!-- Copyright -->
        <div class="pt-8 border-t border-slate-900 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.</p>
          <p>{{ businessCategory }} in {{ cityLocation }}</p>
        </div>

      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 inset-x-0 z-50 bg-white/95 backdrop-blur-md border-t border-slate-200 px-4 py-3 shadow-lg pb-[calc(0.75rem+env(safe-area-inset-bottom))]">
      <div class="grid grid-cols-2 gap-3">
        <a 
          :href="cleanPhoneLink" 
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-(--brand) text-white font-bold text-sm shadow-xs active:bg-(--brand-dark)"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Now</span>
        </a>
        <a 
          :href="mapsUrl" 
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-xl bg-slate-900 text-white font-bold text-sm shadow-xs active:bg-slate-800"
        >
          <UIcon name="i-lucide-navigation" class="size-4" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
