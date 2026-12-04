<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Gill Events",
  category: "Event management company",
  categories: ["Event management company", "Wedding planner"],
  address: "Iqbal Town, Islamabad, Pakistan",
  phone: "+92 302 5205162",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfaC_QGGR5noSOLW_OtSKGFVPOl5_8rrvkt_N-RCW2RfQ8Lscn_kmeZgv_o6z_6UjcacXyls5NITFy3EKcH-2XLU208n_kTu7CmWeEh7HfkDacVWxIazmCUOdiIf_xmZvwGK-4=w1200-k-no",
  lat: 33.6478217,
  lng: 73.1036531
}

const accentColors = {
  '--brand': '#e11d48',
  '--brand-dark': '#be123c',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

const navLinks = [
  { name: 'Home', href: '#home' },
  { name: 'Contact', href: '#contact' }
]

const isMobileMenuOpen = ref(false)

useSeoMeta({
  title: `${business.title} | ${business.category} in Islamabad`,
  description: `Professional ${business.category.toLowerCase()} and ${business.categories[1].toLowerCase()} serving Islamabad, Pakistan. Contact us at ${business.phone}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image'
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
</script>

<template>
  <div class="min-h-dvh bg-white text-stone-900" :style="accentColors">
    <header class="sticky top-0 z-50 border-b border-stone-200 bg-white/95 backdrop-blur-xs">
      <nav class="mx-auto flex max-w-7xl items-center justify-between p-4" aria-label="Global">
        <a href="#home" class="text-xl font-bold tracking-tight">{{ business.title }}</a>
        
        <div class="hidden md:flex items-center gap-6">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-(--brand-ink)">{{ link.name }}</a>
          <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="rounded-full bg-(--brand) px-4 py-2 text-sm font-semibold text-white hover:bg-(--brand-dark) motion-reduce:transition-none">Call Now</a>
        </div>

        <button class="md:hidden" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Toggle menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>

      <div v-if="isMobileMenuOpen" class="border-t border-stone-100 bg-white p-4 md:hidden">
        <div class="flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-lg font-medium" @click="isMobileMenuOpen = false">{{ link.name }}</a>
        </div>
      </div>
    </header>

    <main>
      <section id="home" class="mx-auto grid max-w-7xl gap-8 px-4 py-16 md:grid-cols-2 md:items-center md:py-24">
        <div class="space-y-6">
          <h1 class="text-5xl font-extrabold tracking-tighter text-stone-950 sm:text-6xl">{{ business.title }}</h1>
          <p class="text-xl text-stone-600">Professional {{ business.category.toLowerCase() }} and {{ business.categories[1].toLowerCase() }} serving the Islamabad area. We bring your vision to life with expert planning and execution.</p>
          <div class="flex flex-wrap gap-4">
            <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="rounded-lg bg-(--brand) px-6 py-3 font-semibold text-white hover:bg-(--brand-dark) motion-reduce:transition-none">Call Now</a>
            <a href="#contact" class="rounded-lg border border-stone-300 px-6 py-3 font-semibold hover:bg-stone-50">View Contact</a>
          </div>
        </div>
        <div class="aspect-[4/3] overflow-hidden rounded-2xl bg-stone-100">
          <img 
            :src="business.thumbnail" 
            :alt="`${business.title} – ${business.category}`" 
            class="size-full object-cover" 
            width="1200" 
            height="900" 
            loading="eager" 
            fetchpriority="high"
            referrerpolicy="no-referrer"
            @error="$event.target.parentElement.classList.add('hidden')"
          >
        </div>
      </section>

      <section id="contact" class="bg-stone-50 py-16">
        <div class="mx-auto max-w-3xl px-4 text-center">
          <h2 class="mb-12 text-3xl font-bold">Contact Us</h2>
          <div class="grid gap-8 rounded-2xl bg-white p-8 shadow-sm border border-stone-100 md:grid-cols-2">
            <div class="flex items-center gap-4">
              <div class="flex size-12 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-phone" class="size-6" />
              </div>
              <div class="text-left">
                <p class="text-sm text-stone-500">Phone</p>
                <a :href="`tel:${business.phone.replace(/\s/g, '')}`" class="font-semibold hover:text-(--brand-ink)">{{ business.phone }}</a>
              </div>
            </div>
            <div class="flex items-center gap-4">
              <div class="flex size-12 items-center justify-center rounded-full bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div class="text-left">
                <p class="text-sm text-stone-500">Location</p>
                <p class="font-semibold">{{ business.address }}</p>
              </div>
            </div>
          </div>
          
          <div class="mt-8 overflow-hidden rounded-2xl border border-stone-200">
            <iframe 
              width="100%" 
              height="400" 
              style="border:0" 
              loading="lazy" 
              referrerpolicy="no-referrer-when-downgrade"
              :src="`https://www.google.com/maps?q=${business.lat},${business.lng}&output=embed`"
              :title="`Map showing ${business.title}`"
            ></iframe>
          </div>
        </div>
      </section>
    </main>

    <footer class="border-t border-stone-200 bg-white py-12">
      <div class="mx-auto max-w-7xl px-4 text-center text-sm text-stone-500">
        <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
        <p class="mt-2">{{ business.address }} • {{ business.phone }}</p>
      </div>
    </footer>
  </div>
</template>

<style>
.scroll-smooth {
  scroll-behavior: smooth;
}
</style>
