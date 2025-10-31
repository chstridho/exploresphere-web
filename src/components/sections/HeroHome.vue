<template>
  <section class="relative isolate overflow-hidden min-h-[720px] -mt-20 pt-20">
    <!-- Background -->
    <img
      src="@/assets/hero.png"
      alt="Mountain landscape with hiker"
      class="absolute inset-0 h-full w-full object-cover"
    />
    <!-- Overlays untuk keterbacaan -->
    <div class="absolute inset-0 pointer-events-none">
      <div class="absolute inset-0 bg-gradient-to-b from-black/25 via-transparent to-transparent"></div>
      <div class="absolute inset-0 bg-gradient-to-t from-black/55 via-black/20 to-transparent"></div>
    </div>

    <!-- Copy -->
    <div class="relative z-20">
      <div class="container">
        <div class="max-w-[880px] pb-16 md:pb-20 lg:pb-24">
          <!-- Posisi kiri-bawah -->
          <div class="pt-28 md:pt-36 lg:pt-40 mt-[40vh] md:mt-[42vh] lg:mt-[30vh]">
            <h1
              class="text-white font-bold tracking-[-0.02em]
                     text-[44px] sm:text-[55px] md:text-55px] lg:text-[64px]
                     leading-[1.12]"
            >
              The Art Of Discovery
            </h1>
            <p class="mt-3 text-white/85 text-[19px] leading-relaxed font-normal max-w-[560px]">
              Your thrilling journey started with us.
            </p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
// no-op
</script>