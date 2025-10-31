<template>
  <section id="destinations" class="relative bg-white">
  <!-- Hairline top (short left rule) -->
<div class="container">
</div>

    <div class="container">
      <!-- Heading -->
      <div class="text-left">
        <h2 class="text-[28px] lg:text-[32px] font-bold tracking-[-0.01em] text-neutral-900">
          Destination Gallery
        </h2>
        <p class="mt-1.5 md:mt-2 text-[14px] md:text-[15px] text-neutral-500">
          Choose your best destination around the world
        </p>
      </div>

      <!-- List destinasi -->
      <ul class="mt-8 md:mt-10 space-y-14 md:space-y-16">
        <li v-for="(d, i) in destinations" :key="d.id">
          <!-- Grid presisi: 508px + 1fr; reverse di baris ganjil -->
          <div :class="[
            'grid gap-y-10 gap-x-14 items-start',
            // mobile 1 kolom
            'grid-cols-1',
            // desktop: 508px untuk image + 1fr untuk konten
            i % 2 === 0
              ? 'md:grid-cols-[525px_1fr]'
              : 'md:grid-cols-[1fr_508px]',
          ]">
            <!-- Kolom gambar -->
            <div :class="i % 2 === 0 ? '' : 'md:order-2'">
              <!-- Paper stack (desktop) -->
              <div class="relative hidden md:block">

                <!-- Layer 1 (lebih dekat ke foto) -->
                <div class="absolute left-5 bottom-5 w-[508px] h-[350px] rounded-xl shadow-sm ring-1 ring-black/5"
                  :style="{ backgroundColor: d.paper?.color1 || '#E9EAEE' }" aria-hidden="true"></div>

                <!-- Foto (di atas layer) -->
                <figure
                  class="relative z-10 overflow-hidden rounded-xl shadow-sm ring-1 ring-black/5 w-[508px] h-[350px]">
                  <img :src="d.image" :alt="`${d.city}, ${d.country}`"
                    class="absolute inset-0 h-full w-full object-cover" draggable="false" />
                </figure>
              </div>

              <!-- Mobile image (full width, proporsional) -->
              <figure
                class="relative overflow-hidden rounded-xl shadow-sm ring-1 ring-black/5 w-full h-[220px] sm:h-[260px] md:hidden">
                <img :src="d.image" :alt="`${d.city}, ${d.country}`" class="absolute inset-0 h-full w-full object-cover"
                  draggable="false" />
              </figure>
            </div>

            <!-- Kolom konten -->
            <div :class="i % 2 === 0 ? 'md:-ml-[25px]' : 'md:order-1'">
              <!-- Title bar -->
              <div class="flex items-start gap-5">
                <!-- Icon lokasi -->
                <svg class="text-neutral-500 mt-[10px] flex-none" width="22" height="22" viewBox="0 0 25 25" fill="none"
                  aria-hidden="true">
                  <path d="M12 22s7-6.2 7-12a7 7 0 10-14 0c0 5.8 7 12 7 12z" stroke="currentColor" stroke-width="1.5" />
                  <circle cx="12" cy="10" r="2.5" stroke="currentColor" stroke-width="1.5" />
                </svg>

                <div class="flex-1 min-w-0">
                  <div class="flex items-center gap-2">
                    <h3 class="text-[25px] md:text-[25px] font-bold tracking-[-0.01em] text-neutral-900">
                      {{ d.city }}, {{ d.country }}
                    </h3>
                    <img :src="d.flag" :alt="`${d.country} flag`"
                      class="h-4 w-6 object-cover rounded-sm ring-1 ring-black/10" />
                  </div>

                  <!-- Deskripsi -->
                  <p class="mt-2 text-[14px] md:text-[17px] leading-relaxed text-neutral-500 max-w-[560px]">
                    {{ d.description }}
                  </p>

                  <!-- Tags -->
                  <div class="mt-4 flex flex-wrap gap-2">
                    <span v-for="tag in d.tags" :key="tag"
                      class="inline-flex items-center rounded-full border border-neutral-200 text-neutral-600 px-3 py-1 text-[12px] md:text-[12.5px] leading-none">
                      {{ tag }}
                    </span>
                  </div>

                  <!-- Actions + Rating (rata kiri-kanan dalam kolom konten) -->
                  <div class="mt-8 flex items-center justify-between">
                    <div class="flex gap-2">
                      <button type="button"
                        class="px-3.5 py-1.5 rounded-md border border-neutral-300 text-neutral-700 text-[13px] hover:bg-neutral-50">
                        Details
                      </button>
                      <button type="button"
                        class="px-3.5 py-1.5 rounded-md border border-neutral-300 text-neutral-700 text-[13px] hover:bg-neutral-50">
                        Visit
                      </button>
                    </div>

                    <div class="flex items-center gap-1.5">
                      <div class="flex text-amber-500" aria-hidden="true">
                        <svg v-for="n in 5" :key="n" width="16" height="16" viewBox="0 0 24 24" :fill="n <= Math.floor(d.rating) ? 'currentColor' : 'none'
                          " stroke="currentColor" stroke-width="1.5">
                          <path
                            d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z" />
                        </svg>
                        <!-- Half star jika rating .5 -->
                        <template v-if="(d.rating * 10) % 10 === 5">
                          <svg width="16" height="16" viewBox="0 0 24 24" class="-ml-4">
                            <defs>
                              <linearGradient id="half">
                                <stop offset="50%" stop-color="currentColor" />
                                <stop offset="50%" stop-color="transparent" />
                              </linearGradient>
                            </defs>
                            <path
                              d="M12 17.27L18.18 21l-1.64-7.03L22 9.24l-7.19-.61L12 2 9.19 8.63 2 9.24l5.46 4.73L5.82 21z"
                              fill="url(#half)" stroke="currentColor" stroke-width="1.5" />
                          </svg>
                        </template>
                      </div>
                      <span class="text-[13px] text-neutral-600">{{ d.rating.toFixed(1) }}/5</span>
                    </div>
                  </div>
                </div>
              </div>
            </div>
            <!-- /kolom konten -->
          </div>
        </li>
      </ul>

      <!-- Bottom spacing -->
      <div class="h-16 md:h-20"></div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from "vue";

// Aset PNG
import venicePng from "@/assets/destinations/venice.png";
import barcelonaPng from "@/assets/destinations/barcelona.png";
import lauterPng from "@/assets/destinations/lauterbrunnen.png";

import flagIT from "@/assets/flags/it.png";
import flagES from "@/assets/flags/es.png";
import flagCH from "@/assets/flags/ch.png";

type Destination = {
  id: string;
  city: string;
  country: string;
  image: string;
  flag: string;
  description: string;
  tags: string[];
  rating: number;
  paper?: { color1: string; color2: string };
};

const destinations = ref<Destination[]>([
  {
    id: "venice",
    city: "Venice",
    country: "Italy",
    image: venicePng,
    flag: flagIT,
    description:
      "Venice is an enchanting Italian city, famous for being built on a lagoon, characterized by canals, bridges, and a romantic, car-free environment.",
    tags: ["Culture", "Relax", "Romantic", "Car Free"],
    rating: 5.0,
    paper: { color1: "#ECEFF3", color2: "#E4E7EB" },
  },
  {
    id: "barcelona",
    city: "Barcelona",
    country: "Spain",
    image: barcelonaPng,
    flag: flagES,
    description:
      "Barcelona is a vibrant Mediterranean city in northeast Spain, known for its distinctive architecture and Gothic quarter, particularly the works of Antoni Gaudí.",
    tags: ["Valley", "Vibe", "Architecture", "Mediterranean"],
    rating: 4.5,
    paper: { color1: "#ECEFF3", color2: "#E4E7EB" },
  },
  {
    id: "lauterbrunnen",
    city: "Lauterbrunnen",
    country: "Switzerland",
    image: lauterPng,
    flag: flagCH,
    description:
      "Lauterbrunnen is a picturesque Swiss valley and village famed for its waterfalls and dramatic U-shaped topography, carved by glaciers.",
    tags: ["Valley", "Views", "Waterfall", "Landscape"],
    rating: 4.5,
    paper: { color1: "#ECEFF3", color2: "#E4E7EB" },
  },
]);
</script>