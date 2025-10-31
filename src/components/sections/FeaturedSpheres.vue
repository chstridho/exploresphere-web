<template>
    <section id="featured" class="relative bg-white">
      <!-- Gap dari Hero -->
      <div class="h-[64px] md:h-[160px]"></div>
  
      <div class="container">
        <!-- Heading -->
        <div class="text-center">
          <h2 class="text-[26px] md:text-[30px] lg:text-[40px] font-bold tracking-[-0.01em] text-neutral-900">
            Featured Spheres
          </h2>
          <p class="mt-2 text-[14px] md:text-[18px] text-neutral-500">
            Discover your journey by choosing category below
          </p>
        </div>
  
        <!-- Carousel -->
        <div class="relative mt-8 md:mt-20">
          <!-- Prev -->
          <button
            type="button"
            class="absolute left-0 top-1/2 -translate-y-1/2 -translate-x-1/2 z-20 hidden sm:flex
              h-10 w-10 items-center justify-center rounded-full bg-white shadow-md ring-1 ring-black/5
              hover:bg-neutral-50 disabled:opacity-40 disabled:pointer-events-none"
            @click="scrollByCard(-1)"
            :disabled="!canScrollLeft"
            aria-label="Previous"
          >
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none">
              <path d="M15 6l-6 6 6 6" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </button>
  
          <!-- Track -->
          <div class="group relative">
            <ul
              ref="trackEl"
              class="no-scrollbar flex gap-6 overflow-x-auto scroll-smooth snap-x snap-mandatory
                     px-1 pb-2 select-none
                     [-ms-overflow-style:none] [scrollbar-width:none]"
              @scroll="onScroll"
              @pointerdown="onPointerDown"
              @pointermove="onPointerMove"
              @pointerup="onPointerUp"
              @pointercancel="onPointerUp"
              @pointerleave="onPointerUp"
              @keydown.left.prevent="scrollByCard(-1)"
              @keydown.right.prevent="scrollByCard(1)"
              tabindex="0"
            >
              <li
                v-for="item in spheres"
                :key="item.title"
                data-card
                class="snap-start shrink-0"
              >
                <article
                  class="relative overflow-hidden rounded-xl
                         w-[230px] h-[340px] sm:w-[240px] sm:h-[360px] md:w-[260px] md:h-[380px] lg:w-[280px] lg:h-[420px]
                         cursor-grab active:cursor-grabbing"
                  :aria-label="item.title"
                >
                  <img :src="item.src" :alt="item.alt" class="absolute inset-0 h-full w-full object-cover" draggable="false" />
  
                  <!-- Overlay mengikuti posisi judul -->
                  <div
                    :class="[
                      'absolute inset-0 pointer-events-none',
                      item.pos === 'top'
                        ? 'bg-gradient-to-b from-black/60 via-black/20 to-transparent'
                        : 'bg-gradient-to-t from-black/60 via-black/20 to-transparent'
                    ]"
                  ></div>
  
                  <!-- Title mengikuti posisi (atas/bawah) -->
                  <h3
                    :class="[
                      'absolute left-3 right-3 text-white drop-shadow',
                      'font-extrabold tracking-[-0.01em]',
                      'text-[20px] sm:text-[20px] leading-tight',
                      item.pos === 'top' ? 'top-4' : 'bottom-3'
                    ]"
                  >
                    <!-- Pakai <span> agar bisa pecah baris seperti desain -->
                    <span class="block">{{ item.line1 }}</span>
                    <span v-if="item.line2" class="block">{{ item.line2 }}</span>
                  </h3>
                </article>
              </li>
            </ul>
  
            <!-- Right fade hint -->
            <div class="pointer-events-none absolute right-0 top-0 h-full w-16 bg-gradient-to-l from-white to-transparent hidden md:block"></div>
          </div>
  
          <!-- Next -->
          <button
            type="button"
            class="absolute right-0 top-1/2 -translate-y-1/2 translate-x-1/2 z-20 hidden sm:flex
                   h-10 w-10 items-center justify-center rounded-full bg-white shadow-md ring-1 ring-black/5
                   hover:bg-neutral-50 disabled:opacity-40 disabled:pointer-events-none"
            @click="scrollByCard(1)"
            :disabled="!canScrollRight"
            aria-label="Next"
          >
            <svg width="18" height="18" viewBox="0 0 24 24" fill="none">
              <path d="M9 6l6 6-6 6" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </button>
        </div>
  
        <!-- Progress -->
        <div class="mt-8 md:mt-10">
          <div class="h-[2px] w-full bg-neutral-200 rounded">
            <div class="h-[2px] bg-neutral-800 rounded transition-[width] duration-200 ease-out" :style="{ width: progressWidth }" />
          </div>
        </div>
  
        <!-- Gap bawah -->
        <div class="h-16 md:h-20"></div>
      </div>
    </section>
  </template>
  
  <script setup lang="ts">
  import { ref, computed, onMounted, onBeforeUnmount } from 'vue'
  
  import beachPng from '@/assets/spheres/beach.png'
  import urbanPng from '@/assets/spheres/urban.png'
  import mountainPng from '@/assets/spheres/mountain.png'
  import culturePng from '@/assets/spheres/culture.png'
  import culinaryPng from '@/assets/spheres/culinary.png'
  
  type Pos = 'top' | 'bottom'
  type Sphere = {
    title: string
    line1: string
    line2?: string
    pos: Pos
    src: string
    alt: string
  }
  
  const spheres = ref<Sphere[]>([
    { title: 'Beach Sphere',    line1: 'Beach Sphere',               pos: 'top',    src: beachPng,    alt: 'Beach' },
    { title: 'Urban Sphere',    line1: 'Urban', line2: 'Sphere',     pos: 'bottom', src: urbanPng,    alt: 'Urban city' },
    { title: 'Mountain Sphere', line1: 'Mountain', line2: 'Sphere',  pos: 'bottom', src: mountainPng, alt: 'Mountain' },
    { title: 'Culture Sphere',  line1: 'Culture', line2: 'Sphere',   pos: 'top',    src: culturePng,  alt: 'Culture' },
    { title: 'Culinary Sphere', line1: 'Culinary', line2: 'Sphere',  pos: 'top',    src: culinaryPng, alt: 'Culinary' },
  ])
  
  const trackEl = ref<HTMLUListElement | null>(null)
  const canScrollLeft = ref(false)
  const canScrollRight = ref(true)
  const progress = ref(0)
  
  // drag-to-scroll
  let isDown = false
  let startX = 0
  let startScrollLeft = 0
  
  const getMaxScroll = () => {
    const el = trackEl.value
    if (!el) return 0
    return Math.max(0, el.scrollWidth - el.clientWidth)
  }
  
  const updateFlags = () => {
    const el = trackEl.value
    if (!el) return
    const max = getMaxScroll()
    const x = el.scrollLeft
    canScrollLeft.value = x > 0
    canScrollRight.value = x < max - 1
    progress.value = max > 0 ? x / max : 0
  }
  
  const onScroll = () => updateFlags()
  
  const onPointerDown = (e: PointerEvent) => {
    const el = trackEl.value
    if (!el) return
    isDown = true
    startX = e.clientX
    startScrollLeft = el.scrollLeft
    el.setPointerCapture(e.pointerId)
  }
  const onPointerMove = (e: PointerEvent) => {
    const el = trackEl.value
    if (!el || !isDown) return
    const dx = e.clientX - startX
    el.scrollLeft = startScrollLeft - dx
  }
  const onPointerUp = (e: PointerEvent) => {
    const el = trackEl.value
    if (!el) return
    isDown = false
    try { el.releasePointerCapture(e.pointerId) } catch {}
  }
  
  const progressWidth = computed(() => `${Math.round(progress.value * 100)}%`)
  
  const scrollByCard = (dir: number) => {
    const el = trackEl.value
    if (!el) return
    const firstCard = el.querySelector<HTMLElement>('[data-card]')
    const gap = 24 // gap-6
    const step = firstCard ? firstCard.getBoundingClientRect().width + gap : el.clientWidth * 0.8
    el.scrollBy({ left: step * dir, behavior: 'smooth' })
    setTimeout(updateFlags, 260)
  }
  
  const onResize = () => updateFlags()
  
  onMounted(() => {
    updateFlags()
    window.addEventListener('resize', onResize, { passive: true })
  })
  onBeforeUnmount(() => {
    window.removeEventListener('resize', onResize)
  })
  </script>
  
  <style scoped>
  /* Sembunyikan scrollbar webkit */
  .no-scrollbar::-webkit-scrollbar { display: none; }
  </style>