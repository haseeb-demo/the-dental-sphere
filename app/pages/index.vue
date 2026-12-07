<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

const fallbackData = {
  title: "The Dental Sphere",
  category: "Dental clinic",
  categories: ["Dental clinic"],
  address: "A 352, The Dental Sphere, Sardar Ali Sabri Rd, near Sir Syed University, Block 5 block 5 Gulshan-e-Iqbal, Karachi, 75300, Pakistan",
  open_hours: {
    Friday: ["4–10 PM"],
    Monday: ["2–10 PM"],
    Saturday: ["2–10 PM"],
    Sunday: ["Closed"],
    Thursday: ["2–10 PM"],
    Tuesday: ["2–10 PM"],
    Wednesday: ["2–10 PM"]
  },
  phone: "+92 332 7135550",
  review_count: 21,
  review_rating: 5,
  latitude: 24.9180966,
  longitude: 67.0914966,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfyV5D6kpYs45FMoH-X5ndhxXs9R7H6YYDVcyEVSnzPEHRagwJWzMJsHDtWorWDTrsi42Oa3CEvzIsBayr53M0dQhaIVm9Oi32hY45qJMAtir8bjqDYm_m2MF2ZjoGtNu5eMX-DQA=w408-h544-k-no",
  complete_address: {
    borough: "Block 5 Gulshan-e-Iqbal",
    street: "A 352, Sardar Ali Sabri Rd, near Sir Syed University",
    city: "Karachi",
    postal_code: "75300",
    country: "PK"
  },
  user_reviews: [
    {
      Name: "Muhammad Hozefa Haider",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUPrM-xHf5VOSskrRyTPELWnhxzVo-8JKMrqntIrpAB9P-rLmL6=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Had an amazing scaling experience with Dr Afreen. 10/10 recommended.",
      When: "6 days ago",
      published_at: "2026-11-30T13:11:40.302315Z"
    },
    {
      Name: "Maleeha Arif",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJvj7pmyZLJFY9vsxuiMb4S39wdejzrsH3vdYNLh-qsAt1uu6ir=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I got my orthodontic treatment done by Dr. Tahira and Dr. Hina and had a wonderful experience. The staff is extremely professional and ensures that you are fully satisfied with the services they provide. Highly recommended! 👏🏼❤️",
      When: "7 months ago",
      published_at: "2026-04-13T18:10:19.504313Z"
    },
    {
      Name: "Taha Raja",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLejDWab7WLKRimhnmsraR4mfWjfOTXTfYNy3NX23tn7l9rcA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "The experience was perfect. Had a very smooth process for my root canal. Even though i had heard it pains alot but still Doctor Afreen Masood was very professional and dealt with extreme care and professionalism. I highly recommend this clinic and especially doctor afreen masood",
      When: "10 months ago",
      published_at: "2026-01-27T14:27:35.831273Z"
    },
    {
      Name: "Kiran Nayab",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjV-yooz2ege5gFL4SY3uYEIdoSidITr_7c73fpJvNRfk4byjjMotg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "These guys are doing a really great job, my experience with braces was very good. The best part was the instalment plans they offer for braces which makes it super easy for people to get them! Huge shoutout to Dr. Hina for being an amazing orthodontist and listening to all my issues with so much patience, and Dr. Marium for being the best facilitator!",
      When: "a year ago",
      published_at: "2025-10-20T03:25:45.889365Z"
    }
  ]
}

const b = computed(() => live.value || fallbackData)

useSeoMeta({
  title: `${b.value?.title || 'The Dental Sphere'} | Dental Clinic in Karachi`,
  description: `Professional dental care in Gulshan-e-Iqbal, Karachi. Offering expert treatments including scaling, orthodontics, root canals, and crowns with a 5.0 star rating.`,
  ogTitle: `${b.value?.title || 'The Dental Sphere'} | Dental Clinic in Karachi`,
  ogDescription: `Professional dental care in Gulshan-e-Iqbal, Karachi. Offering expert treatments including scaling, orthodontics, root canals, and crowns.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${b.value?.title || 'The Dental Sphere'} | Dental Clinic`,
  twitterDescription: `Professional dental care in Gulshan-e-Iqbal, Karachi.`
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

const mobileMenuOpen = ref(false)
const todayName = ref('')

onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayName.value = days[new Date().getDay()]
})

// Contact Form State
const contactForm = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})
const contactStatus = ref<'idle' | 'sending' | 'success'>('idle')

function handleContactSubmit() {
  if (contactForm.website) {
    // Honeypot triggered
    contactStatus.value = 'success'
    return
  }
  if (!contactForm.name.trim() || !contactForm.email.trim() || !contactForm.message.trim()) {
    return
  }
  contactStatus.value = 'sending'
  
  const recipient = 'info@thedentalsphere.local' // fallback or general inquiry since email array is null
  const subject = encodeURIComponent(`Enquiry from ${contactForm.name.trim()} via website`)
  const body = encodeURIComponent(
    `Name: ${contactForm.name.trim()}\nEmail: ${contactForm.email.trim()}\nPhone: ${contactForm.phone.trim() || 'N/A'}\n\nMessage:\n${contactForm.message.trim()}`
  )
  
  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  
  setTimeout(() => {
    contactStatus.value = 'success'
  }, 600)
}

const currentYear = new Date().getFullYear()
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-cyan-100 selection:text-cyan-900 font-sans antialiased" style="--brand: #0284c7; --brand-dark: #0369a1; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    
    <!-- Skip to Content -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-sky-700">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-sky-50 flex items-center justify-center text-sky-600 font-bold text-xl group-hover:bg-sky-100 transition-colors">
            DS
          </div>
          <div>
            <span class="block font-semibold text-lg text-zinc-900 tracking-tight">{{ b?.title || 'The Dental Sphere' }}</span>
            <span class="block text-xs text-zinc-500 font-medium">{{ b?.category || 'Dental Clinic' }}</span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-sky-600 transition-colors">About</a>
          <a href="#services" class="hover:text-sky-600 transition-colors">Services</a>
          <a href="#reviews" class="hover:text-sky-600 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-sky-600 transition-colors">Hours</a>
          <a href="#location" class="hover:text-sky-600 transition-colors">Location</a>
          <a href="#faq" class="hover:text-sky-600 transition-colors">FAQ</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-zinc-800 hover:text-sky-600 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-sky-600" />
            <span>{{ b.phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-xs transition-colors">
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="md:hidden p-2 rounded-lg text-zinc-600 hover:bg-zinc-100 transition-colors"
          aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a @click="mobileMenuOpen = false" href="#about" class="block py-2 text-base font-medium text-zinc-700 hover:text-sky-600">About</a>
        <a @click="mobileMenuOpen = false" href="#services" class="block py-2 text-base font-medium text-zinc-700 hover:text-sky-600">Services</a>
        <a @click="mobileMenuOpen = false" href="#reviews" class="block py-2 text-base font-medium text-zinc-700 hover:text-sky-600">Reviews</a>
        <a @click="mobileMenuOpen = false" href="#hours" class="block py-2 text-base font-medium text-zinc-700 hover:text-sky-600">Hours</a>
        <a @click="mobileMenuOpen = false" href="#location" class="block py-2 text-base font-medium text-zinc-700 hover:text-sky-600">Location</a>
        <a @click="mobileMenuOpen = false" href="#faq" class="block py-2 text-base font-medium text-zinc-700 hover:text-sky-600">FAQ</a>
        <div class="pt-4 border-t border-zinc-100 flex flex-col gap-3">
          <a v-if="b?.phone" :href="`tel:${b.phone}`" class="flex items-center gap-2 text-sm font-semibold text-zinc-800">
            <UIcon name="i-lucide-phone" class="size-4 text-sky-600" />
            <span>{{ b.phone }}</span>
          </a>
          <a @click="mobileMenuOpen = false" href="#contact" class="flex items-center justify-center w-full py-3 rounded-xl bg-(--brand) text-white font-medium text-sm shadow-xs">
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-white text-sky-700 text-xs font-semibold shadow-xs border border-sky-100">
                <UIcon name="i-lucide-star" class="size-3.5 fill-sky-600 text-sky-600" />
                <span>{{ b?.review_rating || 5.0 }} Rating across {{ b?.review_count || 21 }} Google Reviews</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-zinc-900 text-balance">
                Advanced Dental Care with a Gentle Touch
              </h1>

              <p class="text-lg text-zinc-600 max-w-2xl text-pretty">
                Welcome to <strong class="font-semibold text-zinc-900">{{ b?.title || 'The Dental Sphere' }}</strong>, your trusted <span class="lowercase">{{ b?.category || 'dental clinic' }}</span> located in {{ b?.complete_address?.borough || 'Gulshan-e-Iqbal' }}, {{ b?.complete_address?.city || 'Karachi' }}. Dedicated professionals delivering exceptional oral health solutions.
              </p>

              <div class="flex flex-col sm:flex-row items-stretch sm:items-center gap-4 pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-sm transition-all">
                  Request an Appointment
                </a>
                <a v-if="b?.phone" :href="`tel:${b.phone}`" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-white hover:bg-zinc-50 text-zinc-800 font-semibold text-base border border-zinc-200 transition-all">
                  <UIcon name="i-lucide-phone-call" class="size-4 mr-2 text-sky-600" />
                  Call Clinic
                </a>
              </div>

              <div class="grid grid-cols-3 gap-4 pt-8 border-t border-sky-100/60">
                <div>
                  <span class="block text-2xl font-bold text-zinc-900">5.0</span>
                  <span class="block text-xs text-zinc-500 font-medium">Patient Satisfaction</span>
                </div>
                <div>
                  <span class="block text-2xl font-bold text-zinc-900">21+</span>
                  <span class="block text-xs text-zinc-500 font-medium">Verified Reviews</span>
                </div>
                <div>
                  <span class="block text-2xl font-bold text-zinc-900">Expert</span>
                  <span class="block text-xs text-zinc-500 font-medium">Dental Surgeons</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5 relative">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-2 rounded-3xl bg-gradient-to-tr from-sky-200 to-indigo-100 blur-xl opacity-70"></div>
                <div class="relative rounded-2xl overflow-hidden shadow-xl bg-white border border-zinc-100 aspect-[4/5]">
                  <img 
                    v-if="b?.thumbnail" 
                    :src="b.thumbnail" 
                    alt="The Dental Sphere clinic interior and care"
                    class="w-full h-full object-cover"
                    loading="eager"
                    fetchpriority="high"
                    referrerpolicy="no-referrer"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center bg-sky-50 text-sky-800 p-8 text-center">
                    <UIcon name="i-lucide-stethoscope" class="size-16 mb-4 text-sky-600" />
                    <span class="font-semibold text-lg">Professional Dental Care</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-y border-zinc-100 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="flex items-center gap-3 justify-center md:justify-start">
              <div class="size-10 rounded-xl bg-sky-50 flex items-center justify-center text-sky-600 shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <div>
                <span class="block text-xs text-zinc-500 font-medium">Location</span>
                <span class="block text-sm font-semibold text-zinc-800 truncate max-w-[200px]">{{ b?.complete_address?.borough || 'Gulshan-e-Iqbal, Karachi' }}</span>
              </div>
            </div>

            <div class="flex items-center gap-3 justify-center md:justify-start">
              <div class="size-10 rounded-xl bg-sky-50 flex items-center justify-center text-sky-600 shrink-0">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <div>
                <span class="block text-xs text-zinc-500 font-medium">Today's Hours</span>
                <span class="block text-sm font-semibold text-zinc-800">
                  {{ (todayName && b?.open_hours?.[todayName]) ? b.open_hours[todayName].join(', ') : 'View Schedule Below' }}
                </span>
              </div>
            </div>

            <div class="flex items-center gap-3 justify-center md:justify-start">
              <div class="size-10 rounded-xl bg-sky-50 flex items-center justify-center text-sky-600 shrink-0">
                <UIcon name="i-lucide-award" class="size-5" />
              </div>
              <div>
                <span class="block text-xs text-zinc-500 font-medium">Quality Rating</span>
                <span class="block text-sm font-semibold text-zinc-800">5.0 / 5.0 Rating</span>
              </div>
            </div>

            <div class="flex items-center gap-3 justify-center md:justify-start">
              <div class="size-10 rounded-xl bg-sky-50 flex items-center justify-center text-sky-600 shrink-0">
                <UIcon name="i-lucide-phone-incoming" class="size-5" />
              </div>
              <div>
                <span class="block text-xs text-zinc-500 font-medium">Direct Line</span>
                <span class="block text-sm font-semibold text-zinc-800">{{ b?.phone || 'Available' }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-50 text-sky-700 text-xs font-semibold">
                About The Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Dedicated to Healthy, Confident Smiles in Karachi
              </h2>
              <p class="text-zinc-600 leading-relaxed text-base">
                Located conveniently on Sardar Ali Sabri Road near Sir Syed University in Block 5, Gulshan-e-Iqbal, <strong class="text-zinc-900">{{ b?.title || 'The Dental Sphere' }}</strong> provides comprehensive dental treatments focused on patient comfort, professional excellence, and lasting oral health.
              </p>
              <p class="text-zinc-600 leading-relaxed text-base">
                Our patients frequently highlight our specialized care—ranging from expert orthodontic treatments and root canals to professional scaling and durable crown work. We ensure a smooth, comfortable experience in a professional clinical setting.
              </p>

              <div class="grid grid-cols-2 gap-4 pt-4">
                <div class="p-4 rounded-xl bg-zinc-50 border border-zinc-100">
                  <span class="block font-semibold text-zinc-900 mb-1">Professional Staff</span>
                  <span class="text-xs text-zinc-500">Experienced dental surgeons and specialists committed to care.</span>
                </div>
                <div class="p-4 rounded-xl bg-zinc-50 border border-zinc-100">
                  <span class="block font-semibold text-zinc-900 mb-1">Patient Comfort</span>
                  <span class="text-xs text-zinc-500">Gentle procedures designed to minimize discomfort and anxiety.</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="space-y-4">
                <div class="rounded-2xl overflow-hidden bg-zinc-100 shadow-sm aspect-[4/5] border border-zinc-100">
                  <img 
                    src="https://images.unsplash.com/photo-1629909613654-28e377c37b09?auto=format&fit=crop&q=80&w=600" 
                    alt="Dental care environment" 
                    class="w-full h-full object-cover"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                  />
                </div>
              </div>
              <div class="space-y-4 pt-8">
                <div class="rounded-2xl overflow-hidden bg-zinc-100 shadow-sm aspect-[4/5] border border-zinc-100">
                  <img 
                    src="https://images.unsplash.com/photo-1588776814546-1ffcf47267a5?auto=format&fit=crop&q=80&w=600" 
                    alt="Modern dental clinic equipment" 
                    class="w-full h-full object-cover"
                    loading="lazy"
                    referrerpolicy="no-referrer"
                  />
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings Section -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-50 text-sky-700 text-xs font-semibold">
              Our Treatments
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Specialized Dental Services
            </h2>
            <p class="text-zinc-600 text-base">
              Highlighted by patients in our 5-star reviews, our core clinical treatments are performed with precision and care.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200/60 flex flex-col justify-between space-y-6 hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-sky-50 flex items-center justify-center text-sky-600">
                  <UIcon name="i-lucide-sparkles" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900">Orthodontic Treatment</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Comprehensive orthodontic care and braces options with flexible installment plans to make achieving your perfect smile easy and accessible.
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-100 flex items-center text-sm font-semibold text-sky-600">
                <span>Patient Recommended</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200/60 flex flex-col justify-between space-y-6 hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-sky-50 flex items-center justify-center text-sky-600">
                  <UIcon name="i-lucide-activity" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900">Root Canal Therapy</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Smooth, professional root canal procedures performed with extreme care and precision to eliminate pain and preserve your natural tooth structure.
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-100 flex items-center text-sm font-semibold text-sky-600">
                <span>Pain-free approach</span>
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200/60 flex flex-col justify-between space-y-6 hover:shadow-md transition-shadow">
              <div class="space-y-4">
                <div class="size-12 rounded-xl bg-sky-50 flex items-center justify-center text-sky-600">
                  <UIcon name="i-lucide-shield-check" class="size-6" />
                </div>
                <h3 class="text-xl font-bold text-zinc-900">Crowns & Scaling</h3>
                <p class="text-zinc-600 text-sm leading-relaxed">
                  Natural-looking zirconia crowns, professional teeth scaling, and thorough bite and gum health assessments for optimal oral hygiene.
                </p>
              </div>
              <div class="pt-4 border-t border-zinc-100 flex items-center text-sm font-semibold text-sky-600">
                <span>Natural & Strong</span>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-50 text-sky-700 text-xs font-semibold">
                Why Patients Trust Us
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Experience the Difference in Dental Excellence
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Our commitment is rooted in patient feedback and professional dedication. Every visit is handled with meticulous attention to detail.
              </p>
              <div class="pt-2">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-xs transition-colors">
                  Book Your Consultation
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/60 space-y-3">
                <div class="size-10 rounded-xl bg-sky-100/70 flex items-center justify-center text-sky-700">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900 text-lg">Professional Specialists</h3>
                <p class="text-sm text-zinc-600">
                  Skilled practitioners experienced in orthodontics, endodontics, and preventive dental care.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/60 space-y-3">
                <div class="size-10 rounded-xl bg-sky-100/70 flex items-center justify-center text-sky-700">
                  <UIcon name="i-lucide-credit-card" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900 text-lg">Flexible Payment Plans</h3>
                <p class="text-sm text-zinc-600">
                  Convenient installment options for orthodontic treatments making quality care accessible.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/60 space-y-3">
                <div class="size-10 rounded-xl bg-sky-100/70 flex items-center justify-center text-sky-700">
                  <UIcon name="i-lucide-heart-handshake" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900 text-lg">Patient-Centric Care</h3>
                <p class="text-sm text-zinc-600">
                  Patient reviews consistently praise our patience in listening to concerns and ensuring complete satisfaction.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-zinc-50 border border-zinc-200/60 space-y-3">
                <div class="size-10 rounded-xl bg-sky-100/70 flex items-center justify-center text-sky-700">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="font-bold text-zinc-900 text-lg">Convenient Location</h3>
                <p class="text-sm text-zinc-600">
                  Easily accessible location in Gulshan-e-Iqbal near Sir Syed University, Karachi.
                </p>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand) text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-white">
            Ready to Transform Your Smile?
          </h2>
          <p class="text-sky-100 max-w-2xl mx-auto text-base">
            Book an appointment today with our experienced dental team at {{ b?.title || 'The Dental Sphere' }}.
          </p>
          <div class="flex items-center justify-center gap-4">
            <a href="#contact" class="px-8 py-4 rounded-xl bg-white text-(--brand) font-semibold hover:bg-sky-50 transition-colors shadow-sm">
              Schedule Your Visit
            </a>
            <a v-if="b?.phone" :href="`tel:${b.phone}`" class="px-8 py-4 rounded-xl bg-sky-700 text-white font-semibold hover:bg-sky-800 transition-colors">
              Call {{ b.phone }}
            </a>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-50 text-sky-700 text-xs font-semibold">
              Patient Testimonials
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Selected Reviews from Our Patients
            </h2>
            <p class="text-zinc-600 text-base">
              Read authentic feedback from patients who experienced our dental treatments.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div 
              v-for="(review, index) in (b?.user_reviews || [])" 
              :key="review.review_id || index"
              class="bg-zinc-50 p-8 rounded-2xl border border-zinc-200/60 flex flex-col justify-between space-y-6"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="n in (review.Rating || 5)" :key="n" name="i-lucide-star" class="size-4 fill-amber-500" />
                  </div>
                  <span class="text-xs text-zinc-400">{{ review.When }}</span>
                </div>
                <p class="text-zinc-700 text-sm leading-relaxed italic">
                  "{{ review.Description || review.text_original }}"
                </p>
              </div>

              <div class="flex items-center gap-3 pt-4 border-t border-zinc-200/60">
                <img 
                  v-if="review.ProfilePicture" 
                  :src="review.ProfilePicture" 
                  :alt="review.Name" 
                  class="size-10 rounded-full object-cover"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  @error="(e: Event) => ((e.target as HTMLElement).style.display = 'none')"
                />
                <div v-else class="size-10 rounded-full bg-sky-100 text-sky-800 flex items-center justify-center font-bold text-sm">
                  {{ review.Name?.charAt(0) || 'P' }}
                </div>
                <div>
                  <span class="block font-semibold text-zinc-900 text-sm">{{ review.Name || 'Verified Patient' }}</span>
                  <span class="block text-xs text-zinc-500">Google Review</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-y border-zinc-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-50 text-sky-700 text-xs font-semibold">
              Clinic Schedule
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Opening Hours
            </h2>
            <p class="text-zinc-600 text-base">
              Plan your visit according to our weekly schedule.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-zinc-200/60 shadow-xs overflow-hidden">
            <div class="divide-y divide-zinc-100">
              <div 
                v-for="(times, day) in (b?.open_hours || {})" 
                :key="day"
                class="px-6 py-4 flex items-center justify-between text-sm"
                :class="{'bg-sky-50/50 font-semibold text-sky-900': day === todayName}"
              >
                <span class="text-zinc-800 font-medium flex items-center gap-2">
                  <span>{{ day }}</span>
                  <span v-if="day === todayName" class="text-xs px-2 py-0.5 rounded-full bg-sky-100 text-sky-700 font-normal">Today</span>
                </span>
                <span class="text-zinc-600">
                  {{ Array.isArray(times) ? times.join(', ') : times }}
                </span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-50 text-sky-700 text-xs font-semibold">
              Visit Us
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Our Location in Karachi
            </h2>
            <p class="text-zinc-600 text-base">
              {{ b?.address || 'A 352, Sardar Ali Sabri Rd, Gulshan-e-Iqbal, Karachi' }}
            </p>
          </div>

          <div class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-5 space-y-6 bg-zinc-50 p-8 rounded-2xl border border-zinc-200/60">
              <div class="space-y-4">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Address</h3>
                    <p class="text-sm text-zinc-600 mt-1">{{ b?.address || 'A 352, Sardar Ali Sabri Rd, near Sir Syed University, Block 5 Gulshan-e-Iqbal, Karachi' }}</p>
                  </div>
                </div>

                <div v-if="b?.phone" class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-sky-100 text-sky-700 flex items-center justify-center shrink-0 mt-1">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Phone</h3>
                    <a :href="`tel:${b.phone}`" class="text-sm text-sky-600 hover:underline mt-1 block">{{ b.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4 border-t border-zinc-200/60">
                <a 
                  :href="b?.link || 'https://www.google.com/maps'" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center w-full py-3 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-medium text-sm shadow-xs transition-colors"
                >
                  Open in Google Maps
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 h-[400px] rounded-2xl overflow-hidden border border-zinc-200/60 shadow-xs">
              <iframe
                v-if="b?.latitude && b?.longitude"
                :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen=""
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
                title="The Dental Sphere Map Location"
              ></iframe>
              <div v-else class="w-full h-full bg-zinc-100 flex items-center justify-center text-zinc-500">
                <span>Map location unavailable</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 lg:py-28 bg-zinc-50 border-y border-zinc-100">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-50 text-sky-700 text-xs font-semibold">
              FAQ
            </div>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </h2>
            <p class="text-zinc-600 text-base">
              Common questions about our dental clinic, treatments, and appointments.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white rounded-2xl border border-zinc-200/60 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 list-none">
                <span>What treatments does The Dental Sphere offer?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="text-zinc-600 text-sm mt-4 leading-relaxed">
                We specialize in comprehensive dental care including orthodontic treatments with flexible installment plans, root canal therapy, teeth scaling, and zirconia crowns.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200/60 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 list-none">
                <span>Are installment plans available for braces?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="text-zinc-600 text-sm mt-4 leading-relaxed">
                Yes! As highlighted by our patients, we offer convenient installment plans for braces to make orthodontic care accessible and manageable.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200/60 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 list-none">
                <span>Where is the clinic located?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="text-zinc-600 text-sm mt-4 leading-relaxed">
                We are located at A 352, Sardar Ali Sabri Rd, near Sir Syed University, Block 5 Gulshan-e-Iqbal, Karachi.
              </p>
            </details>

            <details class="group bg-white rounded-2xl border border-zinc-200/60 p-6 shadow-xs">
              <summary class="flex items-center justify-between cursor-pointer font-semibold text-zinc-900 list-none">
                <span>How can I book an appointment?</span>
                <span class="transition-transform group-open:rotate-180">
                  <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500" />
                </span>
              </summary>
              <p class="text-zinc-600 text-sm mt-4 leading-relaxed">
                You can easily book an appointment by calling us directly at {{ b?.phone || '+92 332 7135550' }} or by using our online contact form on this page.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-50 text-sky-700 text-xs font-semibold">
                Get in Touch
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Book Your Visit Today
              </h2>
              <p class="text-zinc-600 text-base leading-relaxed">
                Contact <strong class="text-zinc-900">{{ b?.title || 'The Dental Sphere' }}</strong> for inquiries, appointments, or consultation bookings.
              </p>

              <div class="space-y-4 pt-4">
                <div v-if="b?.phone" class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-sky-50 flex items-center justify-center text-sky-600 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-zinc-500 font-medium">Phone</span>
                    <a :href="`tel:${b.phone}`" class="text-base font-semibold text-zinc-800 hover:text-sky-600">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-4">
                  <div class="size-12 rounded-xl bg-sky-50 flex items-center justify-center text-sky-600 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-zinc-500 font-medium">Address</span>
                    <span class="text-sm font-semibold text-zinc-800">{{ b?.complete_address?.borough || 'Gulshan-e-Iqbal' }}, {{ b?.complete_address?.city || 'Karachi' }}</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 bg-zinc-50 p-8 rounded-2xl border border-zinc-200/60 shadow-xs">
              <form @submit.prevent="handleContactSubmit" class="space-y-6">
                
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website-input">Website</label>
                  <input id="website-input" v-model="contactForm.website" type="text" tabindex="-1" autocomplete="off" />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                  <div class="space-y-2">
                    <label for="contact-name" class="block text-sm font-semibold text-zinc-800">Your Name <span class="text-red-500">*</span></label>
                    <input 
                      id="contact-name"
                      v-model="contactForm.name"
                      type="text"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Enter your name"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-zinc-200 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-sky-500"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-email" class="block text-sm font-semibold text-zinc-800">Email Address <span class="text-red-500">*</span></label>
                    <input 
                      id="contact-email"
                      v-model="contactForm.email"
                      type="email"
                      required
                      maxlength="254"
                      autocomplete="email"
                      placeholder="your.email@example.com"
                      class="w-full px-4 py-3 rounded-xl bg-white border border-zinc-200 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-sky-500"
                    />
                  </div>
                </div>

                <div class="space-y-2">
                  <label for="contact-phone" class="block text-sm font-semibold text-zinc-800">Phone Number (Optional)</label>
                  <input 
                    id="contact-phone"
                    v-model="contactForm.phone"
                    type="tel"
                    maxlength="30"
                    autocomplete="tel"
                    placeholder="+92 XXX XXXXXXX"
                    class="w-full px-4 py-3 rounded-xl bg-white border border-zinc-200 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-sky-500"
                  />
                </div>

                <div class="space-y-2">
                  <label for="contact-message" class="block text-sm font-semibold text-zinc-800">Message / Appointment Request <span class="text-red-500">*</span></label>
                  <textarea 
                    id="contact-message"
                    v-model="contactForm.message"
                    required
                    rows="4"
                    maxlength="2000"
                    placeholder="Tell us about your dental needs or preferred appointment time..."
                    class="w-full px-4 py-3 rounded-xl bg-white border border-zinc-200 text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-sky-500"
                  ></textarea>
                </div>

                <div>
                  <button 
                    type="submit"
                    :disabled="contactStatus === 'sending'"
                    class="w-full py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-base shadow-sm transition-colors flex items-center justify-center gap-2 cursor-pointer disabled:opacity-50"
                  >
                    <span>Send Message via Email App</span>
                    <UIcon name="i-lucide-arrow-right" class="size-4" />
                  </button>
                  <p class="text-xs text-zinc-500 mt-2 text-center">
                    This form opens your email app with your message ready to send.
                  </p>
                </div>

                <div v-if="contactStatus === 'success'" class="p-4 rounded-xl bg-sky-50 border border-sky-100 text-sky-800 text-sm text-center" aria-live="polite">
                  Your email app should have opened. If it did not, contact us directly at <span class="font-semibold">{{ b?.phone || '+92 332 7135550' }}</span>.
                </div>

              </form>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
          
          <div class="space-y-4 md:col-span-2">
            <div class="flex items-center gap-3">
              <div class="size-10 rounded-xl bg-sky-600 flex items-center justify-center text-white font-bold text-xl">
                DS
              </div>
              <span class="block font-semibold text-lg text-white tracking-tight">{{ b?.title || 'The Dental Sphere' }}</span>
            </div>
            <p class="text-sm text-zinc-400 max-w-sm leading-relaxed">
              Professional dental clinic in Gulshan-e-Iqbal, Karachi. Dedicated to gentle, high-quality treatments and radiant smiles.
            </p>
          </div>

          <div class="space-y-4">
            <span class="block font-semibold text-white text-sm">Quick Links</span>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <span class="block font-semibold text-white text-sm">Contact</span>
            <ul class="space-y-2 text-sm">
              <li v-if="b?.phone"><a :href="`tel:${b.phone}`" class="hover:text-white transition-colors">{{ b.phone }}</a></li>
              <li class="text-zinc-400">{{ b?.complete_address?.borough || 'Gulshan-e-Iqbal' }}, Karachi</li>
            </ul>
          </div>

        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>© {{ currentYear }} {{ b?.title || 'The Dental Sphere' }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <span>{{ b?.category || 'Dental Clinic' }}</span>
            <span>Karachi, Pakistan</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-zinc-200 p-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3">
      <a 
        v-if="b?.phone" 
        :href="`tel:${b.phone}`"
        class="flex-1 py-3 px-4 rounded-xl bg-zinc-100 hover:bg-zinc-200 text-zinc-900 font-semibold text-sm text-center flex items-center justify-center gap-2"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-sky-600" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact"
        class="flex-1 py-3 px-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm text-center flex items-center justify-center gap-2 shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>

  </div>
</template>
