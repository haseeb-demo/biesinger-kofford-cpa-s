<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

// Single source of truth for business data verbatim
const business = {
  title: "Biesinger & Kofford CPA's",
  category: "Accountant",
  categories: [
    "Accountant",
    "Bookkeeping service",
    "Certified public accountant",
    "Consultant",
    "Tax preparation service"
  ],
  address: "4778 N 300 W #200, Provo, UT 84604",
  complete_address: {
    borough: "River Bottoms",
    street: "4778 N 300 W #200",
    city: "Provo",
    postal_code: "84604",
    state: "Utah",
    country: "US"
  },
  phone: "(801) 802-9100",
  plus_code: "78WQ+Q2 Provo, Utah",
  review_count: 13,
  review_rating: 4.7,
  reviews_per_rating: {
    "1": 1,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 12
  },
  latitude: 40.2969858,
  longitude: -111.66243109999999,
  status: "",
  description: "",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfqCSsJJsW5-6nY4yG3LjR5_3OOXQbKQwkvzKoWki2dzzPQDli2bPrHNQYgLMgxy5fQq-0pWkP38EL7jgnIe6vok2a1D0sPaYbidRD967SfOYxl0J8SmrFPOJ7AAZvG6__KTlg=w1200-k-no",
  timezone: "America/Denver",
  place_id: "ChIJL-U0pguQTYcRopdmELVLsrI",
  link: "https://www.google.com/maps/place/Biesinger+%26+Kofford+CPA%27s/data=!4m7!3m6!1s0x874d900ba634e52f:0xb2b24bb5106697a2!8m2!3d40.2969858!4d-111.6624311!16s%2Fg%2F1tdy4ysp!19sChIJL-U0pguQTYcRopdmELVLsrI?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  open_hours: {
    "Monday": ["9 AM–5 PM"],
    "Tuesday": ["9 AM–5 PM"],
    "Wednesday": ["9 AM–5 PM"],
    "Thursday": ["9 AM–5 PM"],
    "Friday": ["9 AM–5 PM"],
    "Saturday": ["Closed"],
    "Sunday": ["Closed"]
  },
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true },
        { name: "Wheelchair accessible restroom", enabled: true }
      ]
    }
  ],
  user_reviews: [
    {
      Name: "Craig Thompson",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLBv_FfgZVgDwfJ3u-1w33fdrr1moTppo6r19zDRquZ173BCQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "In getting to know Phillip Swan I can tell you he knows taxes and accounting.  Not only is he excellent at what he does, he will keep his promises and deadlines.   He also has a good sense of humor which comes in handy when dealing with the government.  I highly recommend Phillip as your personal CPA.",
      text_original: "In getting to know Phillip Swan I can tell you he knows taxes and accounting.  Not only is he excellent at what he does, he will keep his promises and deadlines.   He also has a good sense of humor which comes in handy when dealing with the government.  I highly recommend Phillip as your personal CPA.",
      published_at: "2018-01-05T00:05:55.303Z",
      language: "en"
    },
    {
      Name: "Ryan Scott",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUEe3xH3rjS1DTYGtoP_yqYPT0sriB7rNe_1gMia8BY9d-HDoWF=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Phillip Swan is very easy to work with. He will do everything in his power to meet his deadlines and to make sure the work is done right. He is very knowledgeable and can explain things plainly if you need clarification. I would for sure work with him again should the need arise.",
      text_original: "Phillip Swan is very easy to work with. He will do everything in his power to meet his deadlines and to make sure the work is done right. He is very knowledgeable and can explain things plainly if you need clarification. I would for sure work with him again should the need arise.",
      published_at: "2017-12-19T18:54:43.332Z",
      language: "en"
    },
    {
      Name: "Brian Arthur",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocIbsW5Ba3q0VwdxtPOzCvNIArplyE98KKKahGXPt29VHTfNVz0=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "My experience with B&K and Phillip Swan have been fantastic. Phillip has been very helpful in tax planning and ideas. He has pointed out things my previous accountant missed. They have gone above and beyond my expectations.",
      text_original: "My experience with B&K and Phillip Swan have been fantastic. Phillip has been very helpful in tax planning and ideas. He has pointed out things my previous accountant missed. They have gone above and beyond my expectations.",
      published_at: "2018-01-10T23:53:53.208Z",
      language: "en"
    },
    {
      Name: "Jared Barfuss",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjWfTKgKARxFh1TvPsT8dLUxRPjpaHPlqQJzWqV6tXz9BcWu-Lf1=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I love the B&K team! They keep my taxes and payroll organized and on schedule. Ken is sharp and knows his craft. Good rates too. I'm glad I was referred to Ken, and I recommend him to others.",
      text_original: "I love the B&K team! They keep my taxes and payroll organized and on schedule. Ken is sharp and knows his craft. Good rates too. I'm glad I was referred to Ken, and I recommend him to others.",
      published_at: "2020-01-22T22:42:20.234468Z",
      language: "en"
    },
    {
      Name: "Roy Alame",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocK4ZSYZqhHk7xDs8_ocIwHy1_SODUpjmkDe87lZmxy2ADUCJg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Brian cleaned up 7 years of another CPA's mistakes and saved me over 100k.  The operation that him and Ken have going is wonderful!\n\nUpdate: They wrote the IRS a letter and got my bill dropped another $9,500!! These guys are rock stars!",
      text_original: "Brian cleaned up 7 years of another CPA's mistakes and saved me over 100k.  The operation that him and Ken have going is wonderful!\n\nUpdate: They wrote the IRS a letter and got my bill dropped another $9,500!! These guys are rock stars!",
      published_at: "2017-03-13T21:34:39.03Z",
      language: "en"
    }
  ]
}

// Inferred Content & SEO
const metaTitle = `${business.title} | Certified Public Accountant in Provo, UT`
const metaDescription = `Biesinger & Kofford CPA's provides professional accounting, tax preparation, bookkeeping, tax planning, and payroll services in Provo, Utah.`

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
  twitterDescription: metaDescription,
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

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.state,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

// Dynamic Styling (Classic CPA Corporate Navy Palette)
const brandStyle = {
  '--brand': '#1e3a8a',
  '--brand-dark': '#1e293b',
  '--brand-soft': '#eff6ff',
  '--brand-ink': '#1d4ed8'
} as Record<string, string>

// Navigation State
const isMobileMenuOpen = ref(false)
const imageError = ref(false)
const expandedReviews = ref<Record<number, boolean>>({})

const toggleReview = (index: number) => {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

// Client-only Hydration Safe Date/Time
const todayWeekday = ref<string | null>(null)

onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone || 'America/Denver'
    })
    todayWeekday.value = formatter.format(new Date())
  } catch {
    todayWeekday.value = null
  }

  const handleEscape = (e: KeyboardEvent) => {
    if (e.key === 'Escape') isMobileMenuOpen.value = false
  }
  window.addEventListener('keydown', handleEscape)
})

// Derived Data & Helpers
const cleanedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.city,
    `${business.complete_address.state} ${business.complete_address.postal_code}`
  ].filter(Boolean)
  return parts.length ? parts.join(', ') : business.address.replace(/\|/g, '').trim()
})

const telLink = computed(() => `tel:${business.phone.replace(/[^0-9+]/g, '')}`)

const directionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
    if (business.place_id) {
      url += `&destination_place_id=${business.place_id}`
    }
    return url
  }
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(cleanedAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return null
})

const enabledAboutOptions = computed(() => {
  const options: string[] = []
  for (const group of business.about || []) {
    for (const opt of group.options || []) {
      if (opt.enabled) {
        options.push(opt.name)
      }
    }
  }
  return options
})

const daysOrder = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const formattedHoursList = computed(() => {
  return daysOrder.map((day) => {
    const hours = business.open_hours[day as keyof typeof business.open_hours]
    const timeText = hours && hours.length ? hours.join(', ') : 'Closed'
    return {
      day,
      hours: timeText,
      isToday: todayWeekday.value === day
    }
  })
})

const services = [
  {
    title: 'Tax Preparation & Filing',
    description: 'Accurate tax return preparation for individuals, businesses, and estates to ensure compliance and maximize tax strategies.',
    icon: 'i-lucide-file-text'
  },
  {
    title: 'Certified Public Accounting',
    description: 'Professional accounting advice, oversight, and financial guidance from certified public accountants.',
    icon: 'i-lucide-award'
  },
  {
    title: 'Bookkeeping & Payroll',
    description: 'Structured bookkeeping and payroll management to keep your business financial operations on schedule.',
    icon: 'i-lucide-calculator'
  },
  {
    title: 'Tax Planning & IRS Resolution',
    description: 'Proactive tax planning, audit defense guidance, and resolution letters to handle complex tax matters.',
    icon: 'i-lucide-shield-check'
  },
  {
    title: 'Business Advisory & Consulting',
    description: 'Strategic consultations tailored to business growth, entity structure, and long-term financial health.',
    icon: 'i-lucide-trending-up'
  }
]

const whyChoosePoints = [
  {
    title: 'Reliable Deadlines & Direct Communication',
    description: 'Clients praise Phillip Swan and the team for fulfilling promises, keeping work on schedule, and explaining complex tax details clearly.',
    quote: '"He will do everything in his power to meet his deadlines and to make sure the work is done right."'
  },
  {
    title: 'Thorough Tax Planning & Strategy',
    description: 'Uncovering overlooked opportunities and implementing strategic tax planning tailored to your exact situation.',
    quote: '"He has pointed out things my previous accountant missed. They have gone above and beyond my expectations."'
  },
  {
    title: 'Tax Resolution & Dispute Support',
    description: 'Proven experience resolving past filing mistakes and corresponding directly with tax authorities.',
    quote: '"Brian cleaned up 7 years of another CPA\'s mistakes and saved me over 100k... wrote the IRS a letter and got my bill dropped another $9,500!"'
  }
]

const formatDate = (isoString: string) => {
  if (!isoString) return ''
  try {
    const date = new Date(isoString)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(date)
  } catch {
    return ''
  }
}

const getInitials = (name: string) => {
  return name.split(' ').map(n => n[0]).join('').slice(0, 2).toUpperCase()
}

const getRatingBarWidth = (ratingKey: string) => {
  const count = business.reviews_per_rating[ratingKey as keyof typeof business.reviews_per_rating] || 0
  if (!business.review_count) return '0%'
  return `${Math.round((count / business.review_count) * 100)}%`
}

const navLinks = [
  { label: 'About', href: '#about' },
  { label: 'Services', href: '#services' },
  { label: 'Why Choose Us', href: '#why-us' },
  { label: 'Reviews', href: '#reviews' },
  { label: 'Hours', href: '#hours' },
  { label: 'Location & Contact', href: '#location' }
]
</script>

<template>
  <div :style="brandStyle" class="min-h-dvh bg-slate-50 font-sans text-slate-800 antialiased selection:bg-blue-100 selection:text-slate-900">
    <!-- Skip to main content -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:rounded-sm focus:bg-white focus:px-4 focus:py-2 focus:text-slate-900 focus:shadow-md focus:outline-hidden focus:ring-2 focus:ring-slate-900"
    >
      Skip to main content
    </a>

    <!-- Sticky Header -->
    <header class="sticky top-0 z-40 border-b border-slate-200 bg-white/95 backdrop-blur-xs transition-colors">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-3 sm:px-6 lg:px-8">
        <a href="#" class="flex items-center gap-2 text-lg font-bold tracking-tight text-slate-900 hover:text-blue-900 focus-visible:rounded-xs focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-blue-900">
          <UIcon name="i-lucide-building-2" class="size-6 text-(--brand-ink)" />
          <span>{{ business.title }}</span>
        </a>

        <!-- Desktop Navigation -->
        <nav class="hidden items-center gap-6 lg:flex" aria-label="Main Navigation">
          <a
            v-for="link in navLinks"
            :key="link.href"
            :href="link.href"
            class="text-sm font-medium text-slate-600 transition-colors hover:text-slate-900 focus-visible:rounded-xs focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-slate-900"
          >
            {{ link.label }}
          </a>
        </nav>

        <!-- Desktop Action Button -->
        <div class="hidden lg:block">
          <a
            :href="telLink"
            class="inline-flex items-center gap-2 rounded-sm bg-(--brand) px-4 py-2 text-sm font-semibold text-white shadow-xs transition-colors hover:bg-(--brand-dark) focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-slate-900 focus-visible:ring-offset-2"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <div class="lg:hidden">
          <button
            type="button"
            class="inline-flex size-10 items-center justify-center rounded-sm text-slate-700 hover:bg-slate-100 hover:text-slate-900 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-slate-900"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle navigation menu"
            @click="isMobileMenuOpen = !isMobileMenuOpen"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Navigation Drawer -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="border-b border-slate-200 bg-white px-4 pt-2 pb-6 lg:hidden"
      >
        <nav class="flex flex-col gap-3" aria-label="Mobile Navigation">
          <a
            v-for="link in navLinks"
            :key="link.href"
            :href="link.href"
            class="rounded-sm px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-slate-900"
            @click="isMobileMenuOpen = false"
          >
            {{ link.label }}
          </a>
          <a
            :href="telLink"
            class="mt-2 flex w-full items-center justify-center gap-2 rounded-sm bg-(--brand) py-3 text-base font-semibold text-white shadow-xs hover:bg-(--brand-dark) focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-slate-900"
            @click="isMobileMenuOpen = false"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ business.phone }}</span>
          </a>
        </nav>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden border-b border-slate-200 bg-white py-12 sm:py-16 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 items-center gap-12 lg:grid-cols-12">
            <div class="lg:col-span-7">
              <div class="inline-flex items-center gap-2 rounded-full border border-blue-100 bg-(--brand-soft) px-3 py-1 text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">
                <UIcon name="i-lucide-shield-check" class="size-3.5" />
                <span>{{ business.category }} &amp; CPA Firm</span>
              </div>
              <h1 class="mt-4 text-balance text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl lg:text-6xl">
                {{ business.title }}
              </h1>
              <p class="mt-4 text-pretty text-lg text-slate-600 sm:text-xl">
                Certified Public Accountants based in {{ business.complete_address.borough }}, {{ business.complete_address.city }}. Providing clear tax preparation, reliable bookkeeping, payroll management, and proactive accounting strategies.
              </p>

              <!-- Ratings Badge -->
              <div class="mt-6 flex flex-wrap items-center gap-3">
                <div class="flex items-center gap-1 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" />
                </div>
                <span class="text-sm font-bold text-slate-900">{{ business.review_rating }} out of 5</span>
                <span class="text-sm text-slate-500">•</span>
                <span class="text-sm font-medium text-slate-600">Based on {{ business.review_count }} client reviews</span>
              </div>

              <!-- Hero CTAs -->
              <div class="mt-8 flex flex-col gap-4 sm:flex-row sm:items-center">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center gap-2.5 rounded-sm bg-(--brand) px-6 py-3.5 text-base font-semibold text-white shadow-sm transition-colors hover:bg-(--brand-dark) focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-slate-900 focus-visible:ring-offset-2"
                >
                  <UIcon name="i-lucide-phone" class="size-5" />
                  <span>Call {{ business.phone }}</span>
                </a>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 rounded-sm border border-slate-300 bg-white px-6 py-3.5 text-base font-semibold text-slate-700 shadow-xs transition-colors hover:bg-slate-50 hover:text-slate-900 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-slate-900"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-slate-500" />
                  <span>Get Directions</span>
                </a>
              </div>

              <!-- Location Bullet -->
              <div class="mt-6 flex items-center gap-2 text-xs text-slate-500">
                <UIcon name="i-lucide-building" class="size-4 shrink-0 text-slate-400" />
                <span>Located at {{ cleanedAddress }}</span>
              </div>
            </div>

            <!-- Hero Image / Office Photo -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md overflow-hidden rounded-md border border-slate-200 bg-slate-100 shadow-md lg:max-w-none">
                <img
                  v-if="business.thumbnail && !imageError"
                  :src="business.thumbnail"
                  :alt="`${business.title} Office in ${business.complete_address.city}`"
                  width="1200"
                  height="900"
                  decoding="async"
                  loading="eager"
                  fetchpriority="high"
                  class="h-72 w-full object-cover sm:h-96"
                  @error="imageError = true"
                />
                <div v-else class="flex h-72 w-full flex-col items-center justify-center bg-slate-900 p-8 text-white sm:h-96">
                  <UIcon name="i-lucide-calculator" class="size-16 text-blue-300" />
                  <span class="mt-4 text-center text-xl font-bold tracking-tight">{{ business.title }}</span>
                  <span class="mt-1 text-center text-sm text-slate-400">Certified Public Accountants</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-b border-slate-200 bg-slate-100 py-6">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-4 sm:grid-cols-4 lg:grid-cols-5">
            <div class="flex flex-col rounded-sm border border-slate-200 bg-white p-4 shadow-xs">
              <span class="text-xs font-semibold text-slate-500 uppercase">Rating</span>
              <span class="mt-1 flex items-center gap-1 text-lg font-bold text-slate-900">
                <UIcon name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                {{ business.review_rating }} / 5
              </span>
              <span class="text-xs text-slate-500">{{ business.review_count }} Google Reviews</span>
            </div>

            <div class="flex flex-col rounded-sm border border-slate-200 bg-white p-4 shadow-xs">
              <span class="text-xs font-semibold text-slate-500 uppercase">Location</span>
              <span class="mt-1 text-base font-bold text-slate-900 truncate">{{ business.complete_address.city }}, UT</span>
              <span class="text-xs text-slate-500">{{ business.complete_address.borough }}</span>
            </div>

            <div class="flex flex-col rounded-sm border border-slate-200 bg-white p-4 shadow-xs">
              <span class="text-xs font-semibold text-slate-500 uppercase">Hours</span>
              <span class="mt-1 text-base font-bold text-slate-900">Mon – Fri</span>
              <span class="text-xs text-slate-500">9:00 AM – 5:00 PM</span>
            </div>

            <div class="flex flex-col rounded-sm border border-slate-200 bg-white p-4 shadow-xs">
              <span class="text-xs font-semibold text-slate-500 uppercase">Phone</span>
              <span class="mt-1 text-base font-bold text-slate-900">{{ business.phone }}</span>
              <span class="text-xs text-slate-500">Call for Consult</span>
            </div>

            <div class="col-span-2 flex flex-col rounded-sm border border-slate-200 bg-white p-4 shadow-xs sm:col-span-4 lg:col-span-1">
              <span class="text-xs font-semibold text-slate-500 uppercase">Accessibility</span>
              <span class="mt-1 text-sm font-bold text-slate-900">Wheelchair Accessible</span>
              <span class="text-xs text-slate-500">Entrance &amp; Parking</span>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 border-b border-slate-200 bg-white py-16 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-12 lg:grid-cols-12 lg:items-center">
            <div class="lg:col-span-6">
              <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Dedicated CPA &amp; Accounting Services in Provo
              </h2>
              <p class="mt-4 text-base leading-relaxed text-slate-600 sm:text-lg">
                At {{ business.title }}, we provide comprehensive financial support designed to keep your taxes, payroll, and accounting organized and fully compliant. Serving individuals and business owners throughout Provo and Utah County, our practice focuses on meeting strict deadlines, preventing tax missteps, and delivering clear answers.
              </p>
              <p class="mt-4 text-base leading-relaxed text-slate-600 sm:text-lg">
                Whether you need assistance preparing complex tax filings, resolving past IRS discrepancies, or establishing structured bookkeeping routines, our certified team handles your financial matters with precision and care.
              </p>

              <!-- Verified Features -->
              <div v-if="enabledAboutOptions.length" class="mt-8 border-t border-slate-100 pt-6">
                <h3 class="text-xs font-bold uppercase tracking-wider text-slate-500">Office Accessibility &amp; Amenities</h3>
                <ul class="mt-4 grid grid-cols-1 gap-3 sm:grid-cols-2" role="list">
                  <li v-for="item in enabledAboutOptions" :key="item" class="flex items-center gap-2.5 text-sm font-medium text-slate-700">
                    <UIcon name="i-lucide-check-circle-2" class="size-5 shrink-0 text-emerald-600" />
                    <span>{{ item }}</span>
                  </li>
                </ul>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="rounded-md border border-slate-200 bg-slate-50 p-6 sm:p-8 shadow-xs">
                <h3 class="text-xl font-bold tracking-tight text-slate-900">Primary Practice Areas</h3>
                <div class="mt-6 space-y-4">
                  <div v-for="cat in business.categories" :key="cat" class="flex items-start gap-3 rounded-sm border border-slate-200 bg-white p-4 shadow-xs">
                    <UIcon name="i-lucide-badge-check" class="mt-0.5 size-5 shrink-0 text-(--brand-ink)" />
                    <div>
                      <h4 class="font-semibold text-slate-900">{{ cat }}</h4>
                      <p class="mt-0.5 text-xs text-slate-500">Tailored solutions for individuals and local businesses.</p>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="scroll-mt-24 border-b border-slate-200 bg-slate-50 py-16 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Accounting &amp; Financial Services
            </h2>
            <p class="mx-auto mt-4 max-w-2xl text-base text-slate-600 sm:text-lg">
              Full-service accounting support tailored to your personal or business financial requirements.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <div
              v-for="service in services"
              :key="service.title"
              class="flex flex-col justify-between rounded-md border border-slate-200 bg-white p-6 shadow-xs transition-shadow hover:shadow-md"
            >
              <div>
                <div class="inline-flex size-12 items-center justify-center rounded-sm bg-(--brand-soft) text-(--brand-ink)">
                  <UIcon :name="service.icon" class="size-6" />
                </div>
                <h3 class="mt-4 text-xl font-bold text-slate-900">{{ service.title }}</h3>
                <p class="mt-2 text-sm leading-relaxed text-slate-600">
                  {{ service.description }}
                </p>
              </div>
              <div class="mt-6 border-t border-slate-100 pt-4">
                <a
                  :href="telLink"
                  class="inline-flex items-center gap-1.5 text-sm font-semibold text-(--brand-ink) hover:underline focus-visible:outline-hidden"
                >
                  <span>Inquire about service</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us (Attributed Evidence Section) -->
      <section id="why-us" class="scroll-mt-24 border-b border-slate-200 bg-white py-16 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Why Clients Rely On Biesinger &amp; Kofford
            </h2>
            <p class="mx-auto mt-4 max-w-2xl text-base text-slate-600 sm:text-lg">
              Proven accuracy, deadline compliance, and personalized care as shared by our client community.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 gap-8 lg:grid-cols-3">
            <div
              v-for="point in whyChoosePoints"
              :key="point.title"
              class="flex flex-col justify-between rounded-md border border-slate-200 bg-slate-50 p-6 shadow-xs"
            >
              <div>
                <div class="flex items-center gap-2 text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                </div>
                <h3 class="mt-4 text-lg font-bold text-slate-900">{{ point.title }}</h3>
                <p class="mt-2 text-sm text-slate-600 leading-relaxed">{{ point.description }}</p>
              </div>

              <div class="mt-6 border-t border-slate-200 pt-4">
                <p class="italic text-xs text-slate-700 leading-relaxed">{{ point.quote }}</p>
                <span class="mt-2 block text-xs font-semibold text-slate-500">— Reviewer Feedback</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="scroll-mt-24 border-b border-slate-200 bg-slate-50 py-16 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Selected Client Feedback
            </h2>
            <p class="mx-auto mt-4 max-w-xl text-base text-slate-600 sm:text-lg">
              Read authentic feedback from individuals and business owners working with our accounting firm.
            </p>
          </div>

          <!-- Overall Rating Dashboard -->
          <div class="mt-12 rounded-md border border-slate-200 bg-white p-6 sm:p-8 shadow-xs">
            <div class="grid grid-cols-1 gap-8 lg:grid-cols-12 lg:items-center">
              <div class="text-center lg:col-span-4 lg:border-r lg:border-slate-200 lg:pr-8 lg:text-left">
                <span class="text-5xl font-extrabold text-slate-900">{{ business.review_rating }}</span>
                <div class="mt-2 flex justify-center gap-1 text-amber-400 lg:justify-start">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-amber-400 text-amber-400" />
                </div>
                <p class="mt-2 text-sm font-medium text-slate-600">Average rating out of 5</p>
                <p class="mt-1 text-xs text-slate-500">{{ business.review_count }} verified Google reviews</p>
              </div>

              <!-- Star Distribution Bar Chart -->
              <div class="space-y-2.5 lg:col-span-8 lg:pl-4">
                <div v-for="star in [5, 4, 3, 2, 1]" :key="star" class="flex items-center gap-3 text-xs sm:text-sm">
                  <span class="w-12 font-semibold text-slate-700">{{ star }} stars</span>
                  <div class="h-3 grow overflow-hidden rounded-full bg-slate-100">
                    <div
                      class="h-full bg-amber-400 transition-all duration-500"
                      :style="{ width: getRatingBarWidth(star.toString()) }"
                    ></div>
                  </div>
                  <span class="w-8 text-right font-medium text-slate-500">
                    {{ business.reviews_per_rating[star.toString() as keyof typeof business.reviews_per_rating] || 0 }}
                  </span>
                </div>
              </div>
            </div>
          </div>

          <!-- Review List -->
          <div class="mt-8 grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">
            <div
              v-for="(review, index) in business.user_reviews"
              :key="review.Name + index"
              class="flex flex-col justify-between rounded-md border border-slate-200 bg-white p-6 shadow-xs"
            >
              <div>
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-400">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-4 fill-amber-400 text-amber-400" />
                  </div>
                  <span class="text-xs text-slate-400">{{ formatDate(review.published_at) }}</span>
                </div>

                <p
                  class="mt-4 text-sm leading-relaxed text-slate-700 whitespace-pre-line"
                  :class="{ 'line-clamp-4': !expandedReviews[index] }"
                >
                  {{ review.text_original || review.Description }}
                </p>

                <button
                  v-if="(review.text_original || review.Description).length > 180"
                  type="button"
                  class="mt-2 text-xs font-semibold text-(--brand-ink) hover:underline focus-visible:outline-hidden"
                  @click="toggleReview(index)"
                >
                  {{ expandedReviews[index] ? 'Show less' : 'Read full review' }}
                </button>
              </div>

              <div class="mt-6 flex items-center gap-3 border-t border-slate-100 pt-4">
                <img
                  v-if="review.ProfilePicture"
                  :src="review.ProfilePicture"
                  :alt="review.Name"
                  width="40"
                  height="40"
                  decoding="async"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  class="size-10 rounded-full object-cover"
                />
                <div v-else class="flex size-10 items-center justify-center rounded-full bg-slate-200 text-xs font-bold text-slate-700">
                  {{ getInitials(review.Name) }}
                </div>
                <div>
                  <h3 class="text-sm font-semibold text-slate-900">{{ review.Name }}</h3>
                  <span class="text-xs text-slate-500">Google Reviewer</span>
                </div>
              </div>
            </div>
          </div>

          <!-- Google Maps Review Link -->
          <div class="mt-10 text-center">
            <a
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 rounded-sm border border-slate-300 bg-white px-5 py-2.5 text-sm font-semibold text-slate-700 shadow-xs hover:bg-slate-50 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-slate-900"
            >
              <UIcon name="i-lucide-external-link" class="size-4" />
              <span>Read all reviews on Google Maps</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 border-b border-slate-200 bg-white py-16 lg:py-24">
        <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
              Office Hours
            </h2>
            <p class="mt-4 text-base text-slate-600 sm:text-lg">
              Visit or contact our office during regular operating hours.
            </p>
          </div>

          <div class="mt-8 overflow-hidden rounded-md border border-slate-200 bg-white shadow-xs">
            <div class="divide-y divide-slate-100">
              <div
                v-for="item in formattedHoursList"
                :key="item.day"
                class="flex items-center justify-between px-6 py-4 transition-colors"
                :class="{ 'bg-blue-50/70 font-semibold': item.isToday }"
              >
                <div class="flex items-center gap-3">
                  <UIcon name="i-lucide-clock" class="size-4 text-slate-400" :class="{ 'text-(--brand-ink)': item.isToday }" />
                  <span class="text-sm sm:text-base" :class="item.isToday ? 'text-(--brand-ink)' : 'text-slate-900'">
                    {{ item.day }}
                  </span>
                  <span v-if="item.isToday" class="rounded-full bg-blue-100 px-2.5 py-0.5 text-xs font-bold text-(--brand-ink)">
                    Today
                  </span>
                </div>
                <span
                  class="text-sm font-medium sm:text-base"
                  :class="item.hours === 'Closed' ? 'text-slate-400' : 'text-slate-700'"
                >
                  {{ item.hours }}
                </span>
              </div>
            </div>
          </div>
          <p class="mt-4 text-center text-xs text-slate-500">
            Timezone: {{ business.timezone }}
          </p>
        </div>
      </section>

      <!-- Visit Us / Location Section -->
      <section id="location" class="scroll-mt-24 border-b border-slate-200 bg-slate-50 py-16 lg:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-12 lg:grid-cols-12 lg:items-center">
            <div class="lg:col-span-5">
              <h2 class="text-3xl font-extrabold tracking-tight text-slate-900 sm:text-4xl">
                Location &amp; Contact Information
              </h2>
              <p class="mt-4 text-base text-slate-600 sm:text-lg">
                Our office is located in the {{ business.complete_address.borough }} district of Provo.
              </p>

              <div class="mt-8 space-y-6">
                <div class="flex items-start gap-3.5">
                  <div class="mt-1 flex size-10 shrink-0 items-center justify-center rounded-sm bg-white shadow-xs">
                    <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Address</h3>
                    <p class="mt-1 text-base text-slate-700 leading-relaxed">{{ cleanedAddress }}</p>
                    <a
                      :href="directionsUrl"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="mt-2 inline-flex items-center gap-1.5 text-sm font-semibold text-(--brand-ink) hover:underline"
                    >
                      <span>Get Directions on Google Maps</span>
                      <UIcon name="i-lucide-external-link" class="size-4" />
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3.5">
                  <div class="mt-1 flex size-10 shrink-0 items-center justify-center rounded-sm bg-white shadow-xs">
                    <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Telephone</h3>
                    <p class="mt-1 text-base text-slate-700">{{ business.phone }}</p>
                    <a :href="telLink" class="mt-1 inline-block text-sm font-semibold text-(--brand-ink) hover:underline">
                      Click to Call
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3.5">
                  <div class="mt-1 flex size-10 shrink-0 items-center justify-center rounded-sm bg-white shadow-xs">
                    <UIcon name="i-lucide-compass" class="size-5 text-(--brand-ink)" />
                  </div>
                  <div>
                    <h3 class="text-sm font-bold text-slate-900 uppercase tracking-wider">Plus Code</h3>
                    <p class="mt-1 text-base text-slate-700">{{ business.plus_code }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Embedded Map -->
            <div class="lg:col-span-7">
              <div class="h-96 overflow-hidden rounded-md border border-slate-200 bg-slate-200 shadow-xs">
                <iframe
                  v-if="mapEmbedUrl"
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing location of ${business.title}`"
                  class="size-full"
                ></iframe>
                <div v-else class="flex size-full flex-col items-center justify-center p-6 text-center text-slate-600">
                  <UIcon name="i-lucide-map" class="size-12 text-slate-400" />
                  <p class="mt-2 text-base font-semibold">{{ cleanedAddress }}</p>
                  <a
                    :href="business.link"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="mt-4 rounded-sm bg-(--brand) px-4 py-2 text-sm font-semibold text-white"
                  >
                    View on Google Maps
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Final Call to Action -->
      <section class="bg-(--brand) py-16 text-white sm:py-20">
        <div class="mx-auto max-w-7xl px-4 text-center sm:px-6 lg:px-8">
          <h2 class="text-3xl font-extrabold tracking-tight sm:text-4xl">
            Get Your Accounting &amp; Tax Needs Organized
          </h2>
          <p class="mx-auto mt-4 max-w-2xl text-lg text-blue-100">
            Contact Biesinger &amp; Kofford CPA's today to speak directly with our team in Provo.
          </p>
          <div class="mt-8 flex flex-col items-center justify-center gap-4 sm:flex-row">
            <a
              :href="telLink"
              class="inline-flex items-center gap-2.5 rounded-sm bg-white px-6 py-3.5 text-base font-semibold text-slate-900 shadow-sm transition-colors hover:bg-slate-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-white focus-visible:ring-offset-2 focus-visible:ring-offset-blue-900"
            >
              <UIcon name="i-lucide-phone" class="size-5 text-(--brand-ink)" />
              <span>Call {{ business.phone }}</span>
            </a>
            <a
              :href="directionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 rounded-sm border border-white/30 bg-white/10 px-6 py-3.5 text-base font-semibold text-white transition-colors hover:bg-white/20 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-white"
            >
              <UIcon name="i-lucide-navigation" class="size-5" />
              <span>Get Directions</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-200 bg-slate-900 py-12 text-slate-400">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-4">
          <div>
            <h3 class="text-base font-bold text-white">{{ business.title }}</h3>
            <p class="mt-2 text-xs text-slate-400 leading-relaxed">
              Certified Public Accountant practice providing tax preparation, bookkeeping, and consulting in Provo, UT.
            </p>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-300">Quick Links</h4>
            <ul class="mt-3 space-y-2 text-sm" role="list">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="hover:text-white transition-colors">{{ link.label }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-300">Office Location</h4>
            <p class="mt-3 text-sm text-slate-400 leading-relaxed">{{ cleanedAddress }}</p>
            <p class="mt-2 text-sm font-medium text-slate-300">Phone: {{ business.phone }}</p>
          </div>

          <div>
            <h4 class="text-xs font-bold uppercase tracking-wider text-slate-300">Business Hours</h4>
            <p class="mt-3 text-sm text-slate-400">Monday – Friday: 9:00 AM – 5:00 PM</p>
            <p class="mt-1 text-sm text-slate-400">Saturday &amp; Sunday: Closed</p>
          </div>
        </div>

        <div class="mt-12 border-t border-slate-800 pt-8 text-center text-xs text-slate-500">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
