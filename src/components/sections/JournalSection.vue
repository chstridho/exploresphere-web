<template>
    <section id="journal" class="relative bg-white">
        <!-- Gap atas antara section sebelumnya dan heading Journal -->
        <div class="h-[64px] md:h-[72px]"></div>

        <div class="container">
            <!-- Heading -->
            <div class="text-center">
                <h2 class="text-[28px] lg:text-[45px] font-bold tracking-[-0.01em] text-neutral-900">
                    Explore Journal
                </h2>
                <p class="mt-2 text-[14px] md:text-[15px] text-neutral-500">
                    Know the latest article about travel
                </p>
            </div>

            <!-- Grid cards -->
            <div class="mt-8 md:mt-10 grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6 md:gap-8">
                <article v-for="post in posts" :key="post.id" class="group relative overflow-hidden rounded-xl shadow-sm ring-1 ring-black/5
         w-full bg-neutral-200
         /* Mobile pakai rasio */
         aspect-[3/4]
         /* Desktop: override pakai height tetap */
         md:h-[600px] lg:h-[540px]
         transition-all duration-300 ease-out
         hover:shadow-[0_16px_40px_rgba(0,0,0,0.25)]
         hover:translate-y-[2px] hover:scale-[0.995]
         active:translate-y-[3px] active:shadow-lg">
                    <!-- Background image -->
                    <img :src="post.image" :alt="post.title" class="absolute inset-0 h-full w-full object-cover
                     transition-transform duration-500 group-hover:scale-[1.03]" draggable="false" />

                    <!-- Overlay gradient untuk keterbacaan teks -->
                    <div class="absolute inset-0 bg-gradient-to-t from-black/70 via-black/20 to-transparent"></div>

                    <!-- Title -->
                    <div class="absolute inset-x-0 bottom-[85px] px-4">
                        <h3 class="mx-auto text-right text-white font-semibold tracking-[-0.01em]
                                    leading-[1.25] text-[18px] md:text-[28px]
                                     max-w-[50ch] md:max-w-[50ch]   /* atur lebar judul */
                                    [text-wrap:balance] drop-shadow">
                            {{ post.title }}
                        </h3>
                    </div>
                    <!-- Arrow bottom-right (PNG, tanpa background) -->
                    <a :href="post.href" class="absolute right-3 bottom-3 inline-flex h-8 w-8 items-center justify-center
         transition-transform duration-300
         group-hover:translate-x-[2px] group-hover:translate-y-[2px] group-hover:scale-110
         active:translate-x-[3px] active:translate-y-[3px]" aria-label="Read article">
                        <img :src="arrowPng" alt="" aria-hidden="true" class="w-[18px] h-[18px] object-contain select-none pointer-events-none
           drop-shadow-[0_1px_1px_rgba(0,0,0,0.6)]" />
                    </a>
                </article>
            </div>

            <!-- Bottom spacing -->
            <div class="h-16 md:h-20"></div>
        </div>
    </section>
</template>

<script setup lang="ts">
import arrowPng from '@/assets/icons/arrow-down.png'
import buddhaPng from '@/assets/journal/buddha.png'
import campervanPng from '@/assets/journal/campervan.png'
import baliPng from '@/assets/journal/bali.png'

type Post = { id: string; title: string; image: string; href: string }

const posts: Post[] = [
    {
        id: 'sgems',
        title: "5 Hidden Gems in Southeast Asia That'll Blow Your Mind",
        image: buddhaPng,
        href: '#',
    },
    {
        id: 'packing',
        title: 'The Ultimate Packing Hack Every Smart Traveler Should Know',
        image: campervanPng,
        href: '#',
    },
    {
        id: 'bali-local',
        title: "I Tried Living Like a Local in Bali – Here's What Shocked Me",
        image: baliPng,
        href: '#',
    },
]
</script>