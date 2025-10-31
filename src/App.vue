<template>
  <MainNavbar :items="navItems" />
  <HeroHome />
  <FeaturedSpheres />
  <DestinationGallery />
  <JournalSection />
  <BookingCta />
  <MainFooter />
</template>

<script setup lang="ts">
import MainNavbar from '@/components/navigation/MainNavbar.vue'
import HeroHome from '@/components/sections/HeroHome.vue'
import FeaturedSpheres from '@/components/sections/FeaturedSpheres.vue'
import DestinationGallery from '@/components/sections/DestinationGallery.vue'
import JournalSection from '@/components/sections/JournalSection.vue'
import BookingCta from '@/components/sections/BookingCta.vue'
import MainFooter from '@/components/sections/MainFooter.vue'

const navItems = [
  { label: 'Featured', href: '#featured' },
  { label: 'Destination', href: '#destinations' },
  { label: 'Journal', href: '#journal' },
]
</script>