`<script setup lang="ts">
import { defineLocalBusiness, defineWebPage, defineWebSite, useSchemaOrg } from '#imports'

definePageMeta({
  colorMode: 'light'
})

// Defensive utility functions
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

function formatDate(isoString?: string, fallbackWhen?: string): string {
  if (isoString) {
    try {
      const date = new Date(isoString)
      if (!isNaN(date.getTime())) {
        return date.toLocaleDateString('en-US', {
          year: 'numeric',
          month: 'short',
          day: 'numeric'
        })
      }
    } catch {
      // Fall through to fallback
    }
  }
  return cleanString(fallbackWhen) || 'Verified Client'
}

// Embedded business data source
const EMBEDDED_DATA = {
  longitude: 74.3128155,
  latitude: 31.560852899999997,
  title: "Divorce, family, guardian ,criminal and cyber crime harassment lawyer",
  category: "Legal services",
  categories: ["Legal services"],
  address: "4-A, Divorce, family, guardian ,criminal and cyber crime harassment lawyer, Mozang Rd, Mozang Chungi, Lahore, 54000, Pakistan",
  complete_address: {
    street: "4-A, Mozang Rd",
    borough: "Mozang Chungi",
    city: "Lahore",
    postal_code: "54000",
    state: "",
    country: "PK"
  },
  phone: "+92 303 9586071",
  plus_code: "H867+84 Lahore, Pakistan",
  review_count: 105,
  review_rating: 5,
  reviews_per_rating: {
    "1": 1,
    "2": 0,
    "3": 0,
    "4": 1,
    "5": 103
  },
  timezone: "Asia/Karachi",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLdZ9LDz3bGoCXHBsOhgqOweucuaDwsa9zU7nBhUNR2zDQ339SK9jhigMFACwTZ6IMM1ImEa5SdNANrXEHlwR41lhG3D5steF-ELFR9ZR-FRIu3aPMSaveOhPCQ2FLPoapDDrUdUmg=w408-h269-k-no",
  images: [
    {
      title: "All",
      image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9QIBaFP1wdthso5XN9E3Ks_QXjEU1r25V_EfIlE2IT9M73Cb61rLdcvDvudHDm5x6ojNtnCeSdzoRs-O-HePjFYAhzh2tTsOAZlbAADdd9AigQZJEqMeORyopS5do_oZ2BBXlrWnQ=w450-h298-k-no"
    },
    {
      title: "Inside",
      image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9TIa6zMWaVQhc0uhbH4Q-ht-nt72tadIC-_4zEjlHGjfJkTO72GWMxavhwJTZIKmOTazR6Zm6Sf30FdGzRfB5YlUEgZBxkErbmWsYqYF-RRPLf3kIUrkDg3Sk0qrg-qrlDjRwjC=w397-h298-k-no"
    },
    {
      title: "By owner",
      image: "https://lh3.googleusercontent.com/gps-cs-s/ANWiy9T8iYmm5P3QmI40nQtFqDtXe5I_9Lxxod6leZRCcR-XgB76QdL8Y-BM7LApML3r08coSu2ZDZDGx0ajrUYEgRLdAJAGCD6YPS_JA0Pkqg7iHw3xbMhNRwM-SROmDB7ztXwA3Xr3=w541-h298-k-no"
    }
  ],
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Zain Mehar",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJidw91zQMdW9cY7qVodG5YJGCwCTMCMaZwlFFDa-TUQFo2yA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Thanks sir for your time. I strongly recommend people to visit your office for any kind of legal issue. ALLAH BLESS YOU.",
      When: "a month ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT2xKQmJHOTBjMFZZWldSeVVuSlJkelpUWW1waU1tYxAB",
      published_at: "2026-11-05T17:05:59.652322Z"
    },
    {
      Name: "Bilal Ahmed",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUde7jm30MIEP02HR54qbr06GNQwxoSiJAMHc4ku-hJP3zesYI=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I am afraid my case.but I am very thank full to you and recommended all the people to visit your office. ALLAH BLEES YOU WITH HEALTH AND WEALTH.",
      When: "7 months ago",
      review_id: "Ci9DQUlRQUNvZENodHljRjlvT21RMk16Qk5lSEpYTFV4cmREZGlNMDlOVmpGMGRIYxAB",
      published_at: "2026-04-25T08:54:24.483818Z"
    },
    {
      Name: "Usman Butt",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocK7A_fPzX807tYn21C3SDw6H2kJeL8kVLfAlTNUiNjGPQ8UrA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Thanks brother for your time you save my home.ALLAH BLESS YOU WITH HELATH AND WEALTH. I STRONGLY RECOMENDED PEOPLE TO VISIT YOUR OFFICE. GOOD FIRM FOR ALL KIND OF CASES.",
      When: "a year ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnTURRakx5NFdBEAE",
      published_at: "2025-03-09T09:55:46.615341Z"
    },
    {
      Name: "Asad Great",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjVkd3OHfAczwPoUVMFlcQQ0TQmUa1-WO1oz34x1EIUgv66nGQs=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Thanks bro for your time. All the work done under one roof this is the best quality of your firm.ALLAH BLESS YOU.",
      When: "a year ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnTURvZ2JIT1FBEAE",
      published_at: "2025-04-25T14:21:31.957288Z"
    },
    {
      Name: "Ahmed Subhani",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjX32E8-Nwbiw0yuI8qC-fVp7cRomWPiSRnnPMFhy43n7werACIE=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Sir thanks for your time. Strongly recommend people to visit your office.ALLAH BLESS YOU WITH HEALTH AND WEALTH.",
      When: "a year ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnTURwNEtHUXFBRRAB",
      published_at: "2025-03-22T17:25:37.013985Z"
    },
    {
      Name: "Babar Jugnu",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocKn7i-O2hYzKFwNe03jsBlLt1ufzUBO0_cFaiJVeZ_abzH-Dg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Thanks sir for your time.and I highly recommend people to visit your office and get the views on case.thanks ALLAH BLEES YOU.",
      When: "a year ago",
      review_id: "ChZDSUhNMG9nS0VJQ0FnTUNBb3NYLVBnEAE",
      published_at: "2025-01-30T11:20:05.295987Z"
    }
  ]
}

// Fetch live data with fallback to static info
const { data: liveData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => liveData.value || EMBEDDED_DATA)

// Computed Data & Properties
const title = computed(() => cleanString(b.value?.title) || 'Legal Representation & Advocates')
const category = computed(() => cleanString(b.value?.category) || 'Legal Services')
const city = computed(() => cleanString(b.value?.complete_address?.city) || 'Lahore')
const borough = computed(() => cleanString(b.value?.complete_address?.borough) || 'Mozang Chungi')
const addressFormatted = computed(() => {
  const parts = [
    cleanString(b.value?.complete_address?.street),
    cleanString(b.value?.complete_address?.borough),
    cleanString(b.value?.complete_address?.city),
    cleanString(b.value?.complete_address?.postal_code),
    cleanString(b.value?.complete_address?.country)
  ].filter(Boolean)
  return parts.length > 0 ? parts.join(', ') : cleanString(b.value?.address) || 'Mozang Rd, Lahore, Pakistan'
})

const phone = computed(() => cleanString(b.value?.phone) || '+92 303 9586071')
const telHref = computed(() => `tel:${phone.value.replace(/[^+\d]/g, '')}`)

const rating = computed(() => safeNumber(b.value?.review_rating) || 5)
const reviewCount = computed(() => safeNumber(b.value?.review_count) || 105)

const latitude = computed(() => safeNumber(b.value?.latitude))
const longitude = computed(() => safeNumber(b.value?.longitude) ?? safeNumber(b.value?.longtitude))

const mapsUrl = computed(() => {
  const link = cleanString(b.value?.link)
  if (link && (link.startsWith('http://') || link.startsWith('https://'))) {
    return link
  }
  if (latitude.value && longitude.value) {
    return `https://www.google.com/maps/search/?api=1&query=${latitude.value},${longitude.value}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addressFormatted.value)}`
})

const mapEmbedIframeUrl = computed(() => {
  if (latitude.value && longitude.value) {
    return `https://maps.google.com/maps?q=${latitude.value},${longitude.value}&z=16&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(addressFormatted.value)}&z=16&output=embed`
})

// Gallery Images
const validImages = computed(() => {
  const rawList: { image?: string; title?: string }[] = safeArray(b.value?.images)
  const list = rawList
    .map(item => ({
      url: cleanString(item?.image),
      title: cleanString(item?.title) || 'Office Preview'
    }))
    .filter(item => item.url.startsWith('http://') || item.url.startsWith('https://'))

  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && (thumb.startsWith('http://') || thumb.startsWith('https://'))) {
    if (!list.some(i => i.url === thumb)) {
      list.unshift({ url: thumb, title: 'Office Location' })
    }
  }

  // Deduplicate
  const seen = new Set<string>()
  return list.filter(item => {
    if (seen.has(item.url)) return false
    seen.add(item.url)
    return true
  })
})

// Enabled Attributes
const enabledAttributes = computed(() => {
  const results: string[] = []
  const aboutGroups = safeArray<{ options?: { name?: string; enabled?: boolean }[] }>(b.value?.about)
  aboutGroups.forEach(group => {
    const options = safeArray<{ name?: string; enabled?: boolean }>(group?.options)
    options.forEach(opt => {
      if (opt?.enabled && opt?.name) {
        const cleaned = cleanString(opt.name)
        if (cleaned) results.push(cleaned)
      }
    })
  })
  return results
})

// Client Reviews
const reviewsList = computed(() => {
  const raw = safeArray<Record<string, unknown>>(b.value?.user_reviews)
  return raw
    .map(r => ({
      id: cleanString(r?.review_id) || Math.random().toString(),
      name: cleanString(r?.Name) || 'Anonymous Client',
      picture: cleanString(r?.ProfilePicture),
      rating: safeNumber(r?.Rating) || 5,
      text: cleanString(r?.text_original) || cleanString(r?.text_translated) || cleanString(r?.Description),
      date: formatDate(cleanString(r?.published_at), cleanString(r?.When))
    }))
    .filter(r => r.text.length > 0)
    .slice(0, 6)
})

// Practice Areas Data
const practiceAreas = [
  {
    icon: 'i-lucide-users',
    title: 'Divorce & Family Law',
    description: 'Expert litigation and peaceful dispute resolution for khula, divorce proceedings, alimony, division of assets, and marriage dissolution under family laws.'
  },
  {
    icon: 'i-lucide-shield-check',
    title: 'Child Custody & Guardianship',
    description: 'Protecting the best interests of minors in guardianship petitions, visitation schedule negotiations, maintenance allowance, and custody rights.'
  },
  {
    icon: 'i-lucide-scale',
    title: 'Criminal Defense & Bail',
    description: 'Vigorous legal defense in magistrate and sessions courts for criminal proceedings, pre-arrest and post-arrest bail applications, and trial representation.'
  },
  {
    icon: 'i-lucide-lock',
    title: 'Cyber Crime & Harassment Defense',
    description: 'Specialized legal assistance for victims of online harassment, FIA cyber crime complaints, defamation, blackmail, and breach of privacy.'
  },
  {
    icon: 'i-lucide-file-text',
    title: 'Legal Consultation & Documentation',
    description: 'Comprehensive legal opinion, drafting of contracts, legal notices, court affidavits, and strategic legal counsel under one roof.'
  }
]

// FAQ Items
const faqList = computed(() => [
  {
    question: 'What legal services does the firm specialize in?',
    answer: `We provide comprehensive legal representation in ${city.value}, focusing on Family & Divorce Law, Child Custody & Guardianship matters, Criminal Defense, and FIA Cyber Crime Harassment complaints.`
  },
  {
    question: 'Are legal consultations available 24/7?',
    answer: 'Yes. Our legal office is available 24 hours a day, 7 days a week for urgent legal emergencies, bail matters, and consultations.'
  },
  {
    question: 'Where is your law office located in Lahore?',
    answer: `Our office is located at ${addressFormatted.value}, situated in ${borough.value}, making it conveniently accessible for clients across ${city.value}.`
  },
  {
    question: 'Is your legal office wheelchair accessible?',
    answer: 'Yes, our office features both a wheelchair accessible entrance and accessible parking space for our clients.'
  },
  {
    question: 'How can I schedule a consultation or legal assistance?',
    answer: `You can reach out directly by calling ${phone.value} or by sending an enquiry message through the contact form on this page.`
  }
])

// Opening Hours Schedule
const scheduleDays = [
  { key: 'Monday', label: 'Monday' },
  { key: 'Tuesday', label: 'Tuesday' },
  { key: 'Wednesday', label: 'Wednesday' },
  { key: 'Thursday', label: 'Thursday' },
  { key: 'Friday', label: 'Friday' },
  { key: 'Saturday', label: 'Saturday' },
  { key: 'Sunday', label: 'Sunday' }
]

const todayName = ref<string | null>(null)
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayName.value = days[new Date().getDay()]
})

// Mobile Menu State
const mobileMenuOpen = ref(false)
function toggleMobileMenu() {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

function handleKeydown(e: KeyboardEvent) {
  if (e.key === 'Escape' && mobileMenuOpen.value) {
    closeMobileMenu()
  }
}

onMounted(() => {
  window.addEventListener('keydown', handleKeydown)
})

onUnmounted(() => {
  window.removeEventListener('keydown', handleKeydown)
})

// Contact Form Reactive State
const formState = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot field
})

const formErrors = reactive({
  name: '',
  email: '',
  message: ''
})

const isSubmitting = ref(false)
const formSubmitted = ref(false)

function validateEmail(val: string): boolean {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(val)
}

function handleFormSubmit() {
  // Clear previous errors
  formErrors.name = ''
  formErrors.email = ''
  formErrors.message = ''

  // Honeypot check
  if (formState.website.trim().length > 0) {
    formSubmitted.value = true
    return
  }

  const cleanName = formState.name.trim()
  const cleanEmail = formState.email.trim()
  const cleanPhone = formState.phone.trim()
  const cleanMsg = formState.message.trim()

  let isValid = true

  if (!cleanName) {
    formErrors.name = 'Full Name is required.'
    isValid = false
  } else if (cleanName.length > 100) {
    formErrors.name = 'Name cannot exceed 100 characters.'
    isValid = false
  }

  if (!cleanEmail) {
    formErrors.email = 'Email Address is required.'
    isValid = false
  } else if (!validateEmail(cleanEmail)) {
    formErrors.email = 'Please provide a valid email address.'
    isValid = false
  } else if (cleanEmail.length > 254) {
    formErrors.email = 'Email is too long.'
    isValid = false
  }

  if (!cleanMsg) {
    formErrors.message = 'Please enter your message or legal case detail.'
    isValid = false
  } else if (cleanMsg.length > 2000) {
    formErrors.message = 'Message cannot exceed 2000 characters.'
    isValid = false
  }

  if (!isValid) return

  isSubmitting.value = true

  // Construct mailto link
  const recipient = 'legal.consultation@example.com' // Fallback representation
  const subject = `Legal Enquiry from ${cleanName} via Website`
  const bodyLines = [
    `Sender Name: ${cleanName}`,
    `Sender Email: ${cleanEmail}`,
    cleanPhone ? `Phone Number: ${cleanPhone}` : '',
    '',
    'Case Details / Message:',
    cleanMsg
  ].filter(line => line !== undefined)

  const bodyText = bodyLines.join('\n')
  const mailtoUrl = `mailto:${recipient}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(bodyText)}`

  // Trigger client email app
  window.location.href = mailtoUrl

  setTimeout(() => {
    isSubmitting.value = false
    formSubmitted.value = true
  }, 300)
}

// SEO & Metadata Configuration
const metaTitle = `${title.value} | Lawyer in ${city.value}`
const metaDescription = `Dedicated legal counsel in ${city.value} specializing in Divorce, Family Law, Child Guardianship, Criminal Defense, and Cyber Crime Harassment cases. Available 24/7.`

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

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

// Mandatory Open Graph Image Declarations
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
  defineWebSite({
    name: title.value
  }),
  defineWebPage({
    name: metaTitle
  }),
  defineLocalBusiness({
    '@type': 'LegalService',
    name: title.value,
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: cleanString(b.value?.complete_address?.street) || '4-A, Mozang Rd',
      addressLocality: city.value,
      postalCode: cleanString(b.value?.complete_address?.postal_code) || '54000',
      addressCountry: 'PK'
    },
    geo: latitude.value && longitude.value ? {
      '@type': 'GeoCoordinates',
      latitude: latitude.value,
      longitude: longitude.value
    } : undefined,
    aggregateRating: {
      '@type': 'AggregateRating',
      ratingValue: rating.value,
      reviewCount: reviewCount.value
    },
    openingHoursSpecification: [
      {
        '@type': 'OpeningHoursSpecification',
        dayOfWeek: ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'],
        opens: '00:00',
        closes: '23:59'
      }
    ]
  })
])

// Image Load Error Handler
function handleImgError(event: Event) {
  const target = event.target as HTMLElement | null
  if (target) {
    target.style.display = 'none'
  }
}
</script>

<template>
  <div
    class="min-h-dvh bg-slate-50 text-slate-900 font-sans antialiased selection:bg-slate-200"
    style="--brand: #1e3a8a; --brand-dark: #172554; --brand-soft: #eff6ff; --brand-ink: #1e40af;"
  >
    <!-- Skip to main content -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-(--brand) text-white px-4 py-2 rounded-md shadow-md focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Top Emergency Announcement Bar -->
    <div class="bg-slate-900 text-slate-200 text-xs sm:text-sm py-2 px-4 border-b border-slate-800">
      <div class="max-w-7xl mx-auto flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2">
          <span class="inline-block size-2 rounded-full bg-emerald-400 animate-pulse" />
          <span class="font-medium">24/7 Urgent Legal Representation & Consultation Available</span>
        </div>
        <div class="flex items-center gap-4">
          <a :href="telHref" class="hover:text-white transition-colors flex items-center gap-1.5 font-semibold">
            <UIcon name="i-lucide-phone" class="size-3.5" />
            <span>{{ phone }}</span>
          </a>
        </div>
      </div>
    </div>

    <!-- Header & Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-slate-200/80 shadow-xs">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex items-center justify-between h-20">
          <!-- Business Logo / Name -->
          <a href="#" class="flex items-center gap-3 group focus:outline-hidden">
            <div class="size-11 rounded-lg bg-(--brand) text-white flex items-center justify-center font-serif font-bold text-xl shadow-xs group-hover:bg-(--brand-dark) transition-colors shrink-0">
              <UIcon name="i-lucide-scale" class="size-6" />
            </div>
            <div class="flex flex-col">
              <span class="font-serif font-bold text-slate-900 text-lg leading-tight tracking-tight">Advocate & Associates</span>
              <span class="text-xs text-slate-5-00 font-medium tracking-wide text-slate-500">Divorce, Criminal & Cyber Law Firm</span>
            </div>
          </a>

          <!-- Desktop Navigation Anchors -->
          <nav class="hidden lg:flex items-center gap-7 text-sm font-medium text-slate-700">
            <a href="#about" class="hover:text-(--brand-ink) transition-colors py-1">About Firm</a>
            <a href="#services" class="hover:text-(--brand-ink) transition-colors py-1">Practice Areas</a>
            <a href="#reviews" class="hover:text-(--brand-ink) transition-colors py-1">Client Reviews</a>
            <a href="#hours" class="hover:text-(--brand-ink) transition-colors py-1">Hours</a>
            <a href="#location" class="hover:text-(--brand-ink) transition-colors py-1">Location</a>
            <a href="#faq" class="hover:text-(--brand-ink) transition-colors py-1">FAQ</a>
            <a href="#contact" class="hover:text-(--brand-ink) transition-colors py-1">Contact Us</a>
          </nav>

          <!-- Desktop Action CTA -->
          <div class="hidden md:flex items-center gap-3">
            <a
              :href="telHref"
              class="inline-flex items-center justify-center gap-2 px-5 py-2.5 rounded-lg bg-(--brand) text-white text-sm font-semibold hover:bg-(--brand-dark) transition-all shadow-xs focus:ring-2 focus:ring-slate-900 focus:outline-hidden"
            >
              <UIcon name="i-lucide-phone-call" class="size-4" />
              <span>Call Now</span>
            </a>
          </div>

          <!-- Mobile Menu Button -->
          <button
            type="button"
            class="lg:hidden p-2 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-slate-900"
            :aria-expanded="mobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle Navigation Menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <div
          v-if="mobileMenuOpen"
          id="mobile-menu"
          class="lg:hidden border-b border-slate-200 bg-white px-4 pt-3 pb-6 space-y-3 shadow-lg"
        >
          <a
            href="#about"
            class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100"
            @click="closeMobileMenu"
          >
            About Firm
          </a>
          <a
            href="#services"
            class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100"
            @click="closeMobileMenu"
          >
            Practice Areas
          </a>
          <a
            href="#reviews"
            class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100"
            @click="closeMobileMenu"
          >
            Client Reviews
          </a>
          <a
            href="#hours"
            class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100"
            @click="closeMobileMenu"
          >
            Opening Hours
          </a>
          <a
            href="#location"
            class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100"
            @click="closeMobileMenu"
          >
            Office Location
          </a>
          <a
            href="#faq"
            class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100"
            @click="closeMobileMenu"
          >
            FAQ
          </a>
          <a
            href="#contact"
            class="block px-3 py-2 rounded-md text-base font-medium text-slate-800 hover:bg-slate-100"
            @click="closeMobileMenu"
          >
            Contact
          </a>
          <div class="pt-2 border-t border-slate-100">
            <a
              :href="telHref"
              class="w-full flex items-center justify-center gap-2 px-4 py-3 rounded-lg bg-(--brand) text-white font-semibold text-center"
              @click="closeMobileMenu"
            >
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>Call {{ phone }}</span>
            </a>
          </div>
        </div>
      </Transition>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-slate-900 text-white overflow-hidden py-16 sm:py-24 lg:py-28">
        <!-- Subtle Pattern Backdrop -->
        <div class="absolute inset-0 opacity-10 bg-[radial-gradient(#94a3b8_1px,transparent_1px)] [background-size:16px_16px]" />
        
        <div class="relative max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <!-- Left Hero Content -->
            <div class="lg:col-span-7 space-y-6">
              <!-- Rating Pill -->
              <div class="inline-flex items-center gap-2.5 px-3.5 py-1.5 rounded-full bg-slate-800/90 border border-slate-700 text-xs sm:text-sm text-slate-200">
                <div class="flex items-center text-amber-400">
                  <UIcon name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <span class="font-semibold text-white">{{ rating }}.0 / 5.0 Rating</span>
                <span class="text-slate-400">•</span>
                <span class="text-slate-300">{{ reviewCount }}+ Verified Reviews</span>
              </div>

              <!-- Main Heading -->
              <h1 class="font-serif text-3xl sm:text-4xl lg:text-5xl font-extrabold tracking-tight text-white text-balance leading-tight">
                {{ title }}
              </h1>

              <!-- Hero Supporting Copy -->
              <p class="text-slate-300 text-base sm:text-lg text-pretty max-w-2xl leading-relaxed">
                Dedicated advocate legal practice in {{ city }} specializing in sensitive family disputes, divorce, child guardianship, criminal defense trials, and urgent cyber crime harassment protection.
              </p>

              <!-- Highlights Badges -->
              <div class="flex flex-wrap items-center gap-y-2 gap-x-6 text-sm text-slate-300 font-medium">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-400 shrink-0" />
                  <span>24 Hours Available</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-400 shrink-0" />
                  <span>Comprehensive Legal Firm</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-emerald-400 shrink-0" />
                  <span>Confidential Advice</span>
                </div>
              </div>

              <!-- Call to Action Buttons -->
              <div class="pt-2 flex flex-col sm:flex-row items-stretch sm:items-center gap-4">
                <a
                  :href="telHref"
                  class="inline-flex items-center justify-center gap-2.5 px-7 py-3.5 rounded-lg bg-emerald-600 text-white font-semibold text-base hover:bg-emerald-500 transition-all shadow-md focus:ring-2 focus:ring-emerald-400 focus:outline-hidden"
                >
                  <UIcon name="i-lucide-phone-call" class="size-5" />
                  <span>Call Advocate Now</span>
                </a>
                <a
                  href="#contact"
                  class="inline-flex items-center justify-center gap-2 px-7 py-3.5 rounded-lg bg-slate-800 text-white font-semibold text-base hover:bg-slate-700 border border-slate-700 transition-all focus:ring-2 focus:ring-slate-500 focus:outline-hidden"
                >
                  <UIcon name="i-lucide-mail" class="size-5" />
                  <span>Request Consultation</span>
                </a>
              </div>
            </div>

            <!-- Right Hero Card / Visual -->
            <div class="lg:col-span-5">
              <div class="bg-slate-800/80 backdrop-blur-sm border border-slate-700 rounded-2xl p-6 sm:p-8 shadow-2xl space-y-6">
                <div class="flex items-start justify-between border-b border-slate-700 pb-5">
                  <div>
                    <h2 class="text-xl font-bold font-serif text-white">Law Office Information</h2>
                    <p class="text-xs text-slate-400 mt-1">{{ borough }}, {{ city }}</p>
                  </div>
                  <span class="inline-flex items-center px-2.5 py-1 rounded-full text-xs font-semibold bg-emerald-500/10 text-emerald-400 border border-emerald-500/20">
                    Open 24/7
                  </span>
                </div>

                <div class="space-y-4 text-sm text-slate-300">
                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-slate-400 shrink-0 mt-0.5" />
                    <div>
                      <p class="font-medium text-white">Office Address</p>
                      <p class="text-xs text-slate-400 leading-relaxed mt-0.5">{{ addressFormatted }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-phone" class="size-5 text-slate-400 shrink-0 mt-0.5" />
                    <div>
                      <p class="font-medium text-white">Direct Line</p>
                      <p class="text-xs text-slate-400 mt-0.5">{{ phone }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <UIcon name="i-lucide-shield-alert" class="size-5 text-slate-400 shrink-0 mt-0.5" />
                    <div>
                      <p class="font-medium text-white">Urgent Matters Covered</p>
                      <p class="text-xs text-slate-400 mt-0.5">Bails, Harassment Protection, Restraining Orders</p>
                    </div>
                  </div>
                </div>

                <div class="pt-2 border-t border-slate-700">
                  <a
                    :href="mapsUrl"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="w-full inline-flex items-center justify-center gap-2 py-2.5 px-4 rounded-lg bg-slate-700 hover:bg-slate-600 text-white text-xs font-semibold transition-colors"
                  >
                    <UIcon name="i-lucide-navigation" class="size-4" />
                    <span>Get Directions on Google Maps</span>
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS BAR -->
      <section class="bg-white border-b border-slate-200 py-8 shadow-xs">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">100%</p>
              <p class="text-xs sm:text-sm text-slate-600 font-medium">Dedicated Representation</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">5.0 ★</p>
              <p class="text-xs sm:text-sm text-slate-600 font-medium">105 Google Reviews</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">24 / 7</p>
              <p class="text-xs sm:text-sm text-slate-600 font-medium">Round-the-Clock Support</p>
            </div>
            <div class="space-y-1">
              <p class="text-2xl sm:text-3xl font-serif font-bold text-slate-900">Full Scope</p>
              <p class="text-xs sm:text-sm text-slate-600 font-medium">Family, Criminal & Cyber Law</p>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <!-- Left Editorial Text -->
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-md bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>Professional Legal Counsel</span>
              </div>
              
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900 leading-tight">
                Vigorous Legal Protection & Guidance in {{ city }}
              </h2>

              <p class="text-slate-700 text-base leading-relaxed">
                Navigating legal challenges—whether regarding personal family matters, guardianship rights, unexpected criminal charges, or online harassment—requires experienced and clear-headed advocacy.
              </p>

              <p class="text-slate-700 text-base leading-relaxed">
                Our practice is centered on offering practical, decisive, and confidential legal advice to clients in {{ city }} and surrounding areas. Clients frequently note that all their legal procedures are addressed efficiently under one roof.
              </p>

              <!-- Supported Features / Attributes -->
              <div v-if="enabledAttributes.length > 0" class="pt-4 border-t border-slate-200">
                <p class="text-xs font-semibold text-slate-500 uppercase tracking-wider mb-3">Office Facilities & Accessibility</p>
                <div class="flex flex-wrap gap-3">
                  <span
                    v-for="(attr, idx) in enabledAttributes"
                    :key="idx"
                    class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg bg-white border border-slate-200 text-xs font-medium text-slate-700 shadow-xs"
                  >
                    <UIcon name="i-lucide-check text-emerald-600" class="size-4" />
                    <span>{{ attr }}</span>
                  </span>
                </div>
              </div>
            </div>

            <!-- Right Visual Image / Card -->
            <div class="lg:col-span-5">
              <div class="relative rounded-2xl overflow-hidden shadow-xl border border-slate-200 bg-white">
                <img
                  v-if="validImages.length > 0"
                  :src="validImages[0].url"
                  :alt="validImages[0].title || 'Law Office Entrance'"
                  class="w-full h-80 object-cover"
                  loading="lazy"
                  decoding="async"
                  @error="handleImgError"
                />
                <div v-else class="w-full h-80 bg-slate-900 text-slate-100 flex flex-col items-center justify-center p-6 text-center space-y-3">
                  <UIcon name="i-lucide-scale" class="size-16 text-slate-400" />
                  <p class="font-serif text-lg font-bold">Law Office in {{ city }}</p>
                  <p class="text-xs text-slate-400 max-w-xs">{{ addressFormatted }}</p>
                </div>
                <div class="p-6 bg-white space-y-3">
                  <h3 class="font-bold text-slate-900 text-base font-serif">Comprehensive Client Service</h3>
                  <p class="text-xs text-slate-600 leading-relaxed">
                    Client satisfaction and trust remain our priority. Reviewers highlight prompt assistance, personalized legal focus, and dedicated representation.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- SERVICES / PRACTICE AREAS SECTION -->
      <section id="services" class="scroll-mt-24 py-16 sm:py-24 bg-white border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">
              Core Practice Areas
            </h2>
            <p class="text-slate-600 text-base">
              Specialized legal defense, court litigation, and advisory services tailored to safeguard your family, freedom, and digital identity.
            </p>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div
              v-for="(area, idx) in practiceAreas"
              :key="idx"
              class="bg-slate-50 rounded-xl p-8 border border-slate-200 hover:border-slate-300 transition-all flex flex-col justify-between space-y-4 shadow-xs"
            >
              <div class="space-y-4">
                <div class="size-12 rounded-lg bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon :name="area.icon" class="size-6" />
                </div>
                <h3 class="font-serif font-bold text-xl text-slate-900">{{ area.title }}</h3>
                <p class="text-slate-600 text-sm leading-relaxed">{{ area.description }}</p>
              </div>

              <div class="pt-4 border-t border-slate-200/60">
                <a href="#contact" class="inline-flex items-center gap-1.5 text-xs font-semibold text-(--brand-ink) hover:underline">
                  <span>Consult regarding this service</span>
                  <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- GALLERY SECTION -->
      <section v-if="validImages.length >= 2" class="py-16 bg-slate-50 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row md:items-end justify-between mb-10 gap-4">
            <div>
              <h2 class="font-serif text-2xl sm:text-3xl font-bold text-slate-900">Office & Facility Gallery</h2>
              <p class="text-slate-600 text-sm mt-1">Inside views and environment of our law office</p>
            </div>
            <a href="#contact" class="text-xs font-semibold text-(--brand-ink) hover:underline">Schedule an Office Visit &rarr;</a>
          </div>

          <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in validImages"
              :key="idx"
              class="rounded-xl overflow-hidden bg-white border border-slate-200 shadow-xs group"
            >
              <div class="aspect-4/3 overflow-hidden bg-slate-100">
                <img
                  :src="img.url"
                  :alt="img.title"
                  class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
                  loading="lazy"
                  decoding="async"
                  @error="handleImgError"
                />
              </div>
              <div class="p-3 text-center border-t border-slate-100">
                <span class="text-xs font-medium text-slate-600">{{ img.title }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US SECTION -->
      <section class="py-16 sm:py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="font-serif text-3xl font-bold text-slate-900">Why Clients Trust Our Firm</h2>
            <p class="text-slate-600 text-sm sm:text-base">Based on verified feedback from individuals whom we have represented in local courts.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 space-y-3">
              <div class="size-10 rounded-full bg-emerald-100 text-emerald-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <h3 class="font-serif font-bold text-lg text-slate-900">24/7 Responsiveness</h3>
              <p class="text-slate-600 text-xs sm:text-sm leading-relaxed">
                Legal crises do not adhere to traditional business hours. Reviewers value our immediate availability during urgent legal situations.
              </p>
            </div>

            <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 space-y-3">
              <div class="size-10 rounded-full bg-blue-100 text-blue-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-layers" class="size-5" />
              </div>
              <h3 class="font-serif font-bold text-lg text-slate-900">All Solutions Under One Roof</h3>
              <p class="text-slate-600 text-xs sm:text-sm leading-relaxed">
                From drafting legal notices to litigation in criminal courts and family tribunals, clients appreciate our comprehensive case management.
              </p>
            </div>

            <div class="p-6 rounded-xl bg-slate-50 border border-slate-200 space-y-3">
              <div class="size-10 rounded-full bg-amber-100 text-amber-800 flex items-center justify-center font-bold">
                <UIcon name="i-lucide-thumbs-up" class="size-5" />
              </div>
              <h3 class="font-serif font-bold text-lg text-slate-900">Proven Review Record</h3>
              <p class="text-slate-600 text-xs sm:text-sm leading-relaxed">
                With a 5.0 rating across 100+ client evaluations, our practice is built on legal advocacy and genuine client support.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- MID-PAGE CALL TO ACTION BANNER -->
      <section class="bg-slate-900 text-white py-14">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="font-serif text-2xl sm:text-3xl font-bold text-white max-w-2xl mx-auto leading-tight">
            Facing an Immediate Legal Conflict or Court Case?
          </h2>
          <p class="text-slate-300 text-sm sm:text-base max-w-xl mx-auto">
            Speak directly with a legal advocate today for legal guidance regarding family, criminal, or cyber harassment matters.
          </p>
          <div class="pt-2 flex flex-wrap justify-center gap-4">
            <a
              :href="telHref"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-lg bg-emerald-600 text-white font-semibold text-sm hover:bg-emerald-500 transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-4" />
              <span>Call {{ phone }}</span>
            </a>
            <a
              href="#contact"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-lg bg-slate-800 text-white font-semibold text-sm hover:bg-slate-700 border border-slate-700 transition-colors"
            >
              <UIcon name="i-lucide-file-text" class="size-4" />
              <span>Send Message</span>
            </a>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-b border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row items-start md:items-end justify-between mb-12 gap-6">
            <div>
              <div class="flex items-center gap-2 text-amber-500 mb-2">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400" />
                <span class="text-slate-900 font-bold ml-2 text-lg">{{ rating }}.0</span>
              </div>
              <h2 class="font-serif text-3xl font-bold text-slate-900">Selected Client Testimonials</h2>
              <p class="text-slate-600 text-sm mt-1">Based on {{ reviewCount }} verified client reviews on Google</p>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="rev in reviewsList"
              :key="rev.id"
              class="bg-white rounded-xl p-6 border border-slate-200 shadow-xs flex flex-col justify-between space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="s in rev.rating" :key="s" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <p class="text-slate-700 text-sm leading-relaxed italic">
                  "{{ rev.text }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-slate-100">
                <img
                  v-if="rev.picture"
                  :src="rev.picture"
                  :alt="rev.name"
                  class="size-10 rounded-full object-cover shrink-0 bg-slate-100"
                  loading="lazy"
                  decoding="async"
                  @error="handleImgError"
                />
                <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center shrink-0 text-sm">
                  {{ rev.name.charAt(0) }}
                </div>
                <div>
                  <h3 class="text-sm font-semibold text-slate-900">{{ rev.name }}</h3>
                  <p class="text-xs text-slate-400">{{ rev.date }}</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="scroll-mt-24 py-16 bg-white border-b border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-3 mb-10">
            <h2 class="font-serif text-3xl font-bold text-slate-900">Opening Hours</h2>
            <p class="text-slate-600 text-sm">Our legal staff is accessible round the clock for urgent case consultations.</p>
          </div>

          <div class="bg-slate-50 rounded-2xl p-6 sm:p-8 border border-slate-200 shadow-xs space-y-4">
            <div class="flex items-center justify-between pb-4 border-b border-slate-200">
              <span class="font-bold text-slate-900 text-base">Regular & Emergency Hours</span>
              <span class="px-3 py-1 rounded-full bg-emerald-100 text-emerald-800 text-xs font-semibold">Open 24 Hours</span>
            </div>

            <div class="divide-y divide-slate-200/60">
              <div
                v-for="day in scheduleDays"
                :key="day.key"
                class="py-3 flex items-center justify-between text-sm"
                :class="todayName === day.key ? 'font-bold text-(--brand-ink) bg-blue-50/50 px-3 rounded-md' : 'text-slate-700'"
              >
                <span class="flex items-center gap-2">
                  <span>{{ day.label }}</span>
                  <span v-if="todayName === day.key" class="text-xs bg-(--brand) text-white px-2 py-0.5 rounded-full font-normal">Today</span>
                </span>
                <span class="font-medium">Open 24 Hours</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- LOCATION SECTION -->
      <section id="location" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-10 items-start">
            <!-- Left Location Details -->
            <div class="lg:col-span-5 space-y-6">
              <div>
                <h2 class="font-serif text-3xl font-bold text-slate-900">Office Location</h2>
                <p class="text-slate-600 text-sm mt-1">Conveniently situated in {{ borough }}, {{ city }}</p>
              </div>

              <div class="bg-white p-6 rounded-xl border border-slate-200 shadow-xs space-y-5 text-sm text-slate-700">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-semibold text-slate-900">Address</h3>
                    <p class="mt-1 leading-relaxed text-slate-600">{{ addressFormatted }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-semibold text-slate-900">Telephone</h3>
                    <p class="mt-1 text-slate-600">{{ phone }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-accessibility" class="size-5 text-(--brand-ink) shrink-0 mt-0.5" />
                  <div>
                    <h3 class="font-semibold text-slate-900">Accessibility</h3>
                    <p class="mt-1 text-slate-600">Wheelchair accessible entrance and parking available.</p>
                  </div>
                </div>
              </div>

              <div>
                <a
                  :href="mapsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-lg bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  <span>Open in Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Right Embedded Map -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-slate-200 shadow-md bg-white aspect-4/3 sm:aspect-16/9 lg:aspect-auto lg:h-[420px]">
                <iframe
                  :src="mapEmbedIframeUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Google Maps Location"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ SECTION -->
      <section id="faq" class="scroll-mt-24 py-16 sm:py-24 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-3 mb-12">
            <h2 class="font-serif text-3xl font-bold text-slate-900">Frequently Asked Questions</h2>
            <p class="text-slate-600 text-sm">Common questions regarding our legal services and office inquiries</p>
          </div>

          <div class="space-y-4">
            <details
              v-for="(item, idx) in faqList"
              :key="idx"
              class="group bg-slate-50 border border-slate-200 rounded-xl p-5 [&_summary::-webkit-details-marker]:hidden"
            >
              <summary class="flex items-center justify-between font-serif font-semibold text-slate-900 cursor-pointer text-base focus:outline-hidden">
                <span>{{ item.question }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 transition-transform group-open:rotate-180 shrink-0" />
              </summary>
              <p class="mt-3 text-sm text-slate-600 leading-relaxed pt-2 border-t border-slate-200/60">
                {{ item.answer }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- CONTACT SECTION -->
      <section id="contact" class="scroll-mt-24 py-16 sm:py-24 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4 mb-16">
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-slate-900">Request Legal Consultation</h2>
            <p class="text-slate-600 text-base">Fill out the form below or contact us directly via telephone for immediate assistance.</p>
          </div>

          <div class="grid lg:grid-cols-12 gap-12 items-start">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 space-y-8">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-xs space-y-6">
                <h3 class="font-serif font-bold text-xl text-slate-900">Direct Contact Details</h3>

                <div class="space-y-4 text-sm text-slate-700">
                  <div class="flex items-start gap-3">
                    <div class="size-9 rounded-lg bg-emerald-100 text-emerald-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-5" />
                    </div>
                    <div>
                      <p class="font-semibold text-slate-900">Telephone</p>
                      <a :href="telHref" class="text-slate-600 hover:text-(--brand-ink)">{{ phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="size-9 rounded-lg bg-blue-100 text-blue-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-5" />
                    </div>
                    <div>
                      <p class="font-semibold text-slate-900">Office Location</p>
                      <p class="text-slate-600 leading-relaxed mt-0.5">{{ addressFormatted }}</p>
                    </div>
                  </div>

                  <div class="flex items-start gap-3">
                    <div class="size-9 rounded-lg bg-amber-100 text-amber-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-clock" class="size-5" />
                    </div>
                    <div>
                      <p class="font-semibold text-slate-900">Availability</p>
                      <p class="text-slate-600 mt-0.5">Open 24 hours a day, 7 days a week</p>
                    </div>
                  </div>
                </div>

                <div class="pt-4 border-t border-slate-100">
                  <p class="text-xs text-slate-500 leading-relaxed">
                    Note: Legal communications submitted through this form are strictly confidential.
                  </p>
                </div>
              </div>
            </div>

            <!-- Right Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 rounded-2xl border border-slate-200 shadow-md">
                <form @submit.prevent="handleFormSubmit" class="space-y-6" novalidate>
                  <!-- Honeypot Input -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-hp">Website</label>
                    <input
                      id="website-hp"
                      v-model="formState.website"
                      type="text"
                      name="website"
                      tabindex="-1"
                      autocomplete="off"
                    />
                  </div>

                  <!-- Name -->
                  <div>
                    <label for="full-name" class="block text-sm font-semibold text-slate-900 mb-2">
                      Full Name <span class="text-rose-600">*</span>
                    </label>
                    <input
                      id="full-name"
                      v-model="formState.name"
                      type="text"
                      name="name"
                      autocomplete="name"
                      maxlength="100"
                      required
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 text-slate-900 text-sm focus:ring-2 focus:ring-(--brand) focus:border-transparent focus:outline-hidden"
                      :aria-invalid="!!formErrors.name"
                      :aria-describedby="formErrors.name ? 'name-error' : undefined"
                    />
                    <p v-if="formErrors.name" id="name-error" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.name }}
                    </p>
                  </div>

                  <!-- Email -->
                  <div>
                    <label for="email-address" class="block text-sm font-semibold text-slate-900 mb-2">
                      Email Address <span class="text-rose-600">*</span>
                    </label>
                    <input
                      id="email-address"
                      v-model="formState.email"
                      type="email"
                      name="email"
                      autocomplete="email"
                      maxlength="254"
                      required
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 text-slate-900 text-sm focus:ring-2 focus:ring-(--brand) focus:border-transparent focus:outline-hidden"
                      :aria-invalid="!!formErrors.email"
                      :aria-describedby="formErrors.email ? 'email-error' : undefined"
                    />
                    <p v-if="formErrors.email" id="email-error" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.email }}
                    </p>
                  </div>

                  <!-- Phone -->
                  <div>
                    <label for="phone-number" class="block text-sm font-semibold text-slate-900 mb-2">
                      Phone Number <span class="text-slate-400 font-normal">(Optional)</span>
                    </label>
                    <input
                      id="phone-number"
                      v-model="formState.phone"
                      type="tel"
                      name="tel"
                      autocomplete="tel"
                      maxlength="30"
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 text-slate-900 text-sm focus:ring-2 focus:ring-(--brand) focus:border-transparent focus:outline-hidden"
                    />
                  </div>

                  <!-- Message -->
                  <div>
                    <label for="message-text" class="block text-sm font-semibold text-slate-900 mb-2">
                      Case Details or Enquiry <span class="text-rose-600">*</span>
                    </label>
                    <textarea
                      id="message-text"
                      v-model="formState.message"
                      name="message"
                      rows="4"
                      maxlength="2000"
                      required
                      class="w-full px-4 py-3 rounded-lg border border-slate-300 text-slate-900 text-sm focus:ring-2 focus:ring-(--brand) focus:border-transparent focus:outline-hidden"
                      :aria-invalid="!!formErrors.message"
                      :aria-describedby="formErrors.message ? 'msg-error' : undefined"
                      placeholder="Briefly describe your legal inquiry or case requirements..."
                    />
                    <p v-if="formErrors.message" id="msg-error" class="mt-1 text-xs text-rose-600 font-medium">
                      {{ formErrors.message }}
                    </p>
                  </div>

                  <!-- Honesty Notice -->
                  <p class="text-xs text-slate-500">
                    This form opens your email app with your message ready to send.
                  </p>

                  <!-- Submit Button -->
                  <button
                    type="submit"
                    :disabled="isSubmitting"
                    class="w-full min-h-[44px] py-3.5 px-6 rounded-lg bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm transition-colors shadow-xs focus:ring-2 focus:ring-slate-900 focus:outline-hidden disabled:opacity-50"
                  >
                    <span v-if="isSubmitting">Preparing Email...</span>
                    <span v-else>Prepare & Send Email Consultation</span>
                  </button>

                  <!-- Accessible Post-submission Message -->
                  <div
                    v-if="formSubmitted"
                    aria-live="polite"
                    class="p-4 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-900 text-sm space-y-1"
                  >
                    <p class="font-bold flex items-center gap-2">
                      <UIcon name="i-lucide-check-circle" class="size-5 text-emerald-600" />
                      <span>Email Client Application Triggered</span>
                    </p>
                    <p class="text-xs text-emerald-800">
                      Your default email application should have opened. If it did not open automatically, please reach us directly by calling <span class="font-semibold">{{ phone }}</span>.
                    </p>
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-slate-900 text-slate-400 py-12 text-sm border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
          <div class="md:col-span-2 space-y-3">
            <h3 class="font-serif font-bold text-lg text-white">{{ title }}</h3>
            <p class="text-slate-400 text-xs sm:text-sm leading-relaxed max-w-md">
              Legal practice in {{ city }}, providing professional counsel for divorce proceedings, child custody rights, criminal trials, and cyber crime harassment protection.
            </p>
            <p class="text-xs text-slate-500">{{ addressFormatted }}</p>
          </div>

          <div class="space-y-2">
            <h4 class="font-semibold text-white text-xs uppercase tracking-wider">Quick Navigation</h4>
            <ul class="space-y-1.5 text-xs">
              <li><a href="#about" class="hover:text-white">About Practice</a></li>
              <li><a href="#services" class="hover:text-white">Practice Areas</a></li>
              <li><a href="#reviews" class="hover:text-white">Client Reviews</a></li>
              <li><a href="#hours" class="hover:text-white">Hours & Schedule</a></li>
              <li><a href="#location" class="hover:text-white">Office Location</a></li>
              <li><a href="#contact" class="hover:text-white">Contact & Consult</a></li>
            </ul>
          </div>

          <div class="space-y-2">
            <h4 class="font-semibold text-white text-xs uppercase tracking-wider">Legal Notice</h4>
            <p class="text-xs text-slate-400 leading-relaxed">
              Available 24 hours for urgent legal representation.
            </p>
            <p class="text-xs font-semibold text-white pt-2">Phone: {{ phone }}</p>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <p>Legal Counsel & Advocacy Services in {{ city }}, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- MOBILE STICKY ACTION BAR -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-slate-900 border-t border-slate-800 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] shadow-2xl">
      <div class="grid grid-cols-2 gap-3">
        <a
          :href="telHref"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-lg bg-emerald-600 text-white font-semibold text-xs text-center"
        >
          <UIcon name="i-lucide-phone" class="size-4" />
          <span>Call Lawyer</span>
        </a>
        <a
          :href="mapsUrl"
          target="_blank"
          rel="noopener noreferrer"
          class="flex items-center justify-center gap-2 py-3 px-4 rounded-lg bg-slate-800 text-white border border-slate-700 font-semibold text-xs text-center"
        >
          <UIcon name="i-lucide-navigation" class="size-4" />
          <span>Directions</span>
        </a>
      </div>
    </div>
  </div>
</template>
`
