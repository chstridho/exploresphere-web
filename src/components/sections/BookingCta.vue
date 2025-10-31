<template>
    <section id="cta" class="relative bg-white">
        <!-- Gap atas biar napas dulu sebelum CTA -->
        <div class="h-[64px] md:h-[72px]"></div>

        <div class="container">
            <div class="relative overflow-hidden rounded-[20px]
                 shadow-[0_8px_30px_rgba(0,0,0,0.12)] ring-1 ring-black/5
                 w-full aspect-[16/6] md:h-[320px] lg:h-[360px]">
                <!-- BG image -->
                <img :src="ctaImage" alt="Beach shoreline from above"
                    class="absolute inset-0 h-full w-full object-cover" draggable="false" />

                <!-- Overlay gradient lembut biar teks kebaca -->
                <div class="absolute inset-0 bg-gradient-to-t from-black/35 via-black/10 to-transparent"></div>

                <!-- Copy -->
                <div class="absolute inset-0 flex items-end">
                    <div class="p-4 sm:p-6 md:p-8 lg:p-10">
                        <h3 class="text-white font-semibold tracking-[-0.015em]
                       text-[24px] sm:text-[28px] md:text-[36px] lg:text-[40px]
                       leading-tight drop-shadow">
                            Ready for your next journey?
                        </h3>

                        <div class="mt-4">
                            <a href="#" class="inline-flex items-center justify-center
                         h-10 px-5 rounded-lg text-white/95
                         border border-white/70
                         bg-white/0
                         backdrop-blur-[1px]
                         transition-all duration-200
                         hover:bg-white hover:text-neutral-900
                         active:translate-y-[1px]">
                                Book Now
                            </a>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Gap bawah sebelum footer -->
            <div class="h-[56px] md:h-[72px]"></div>
        </div>
    </section>
</template>

<script setup lang="ts">
import ctaImage from '@/assets/cta/beach.png'
</script>