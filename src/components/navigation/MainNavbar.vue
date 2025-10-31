<template>
  <header
    :class="[
      'sticky top-0 z-40 transition-all duration-300',
      isScrolled ? 'bg-white shadow-sm' : 'bg-transparent',
    ]"
    aria-label="Main navigation"
  >
    <div class="container">
      <div class="flex h-20 items-center">
        <!-- Brand -->
        <a
          href="#"
          :class="[
            'text-[30px] md:text-[28px] leading-none tracking-[-0.015em] transition-colors duration-300',
            brandWeightClass,
            isScrolled ? 'text-neutral-900' : 'text-white',
          ]"
        >
          {{ brand }}
        </a>

        <!-- Menu -->
        <ul class="ml-auto hidden md:flex items-center gap-[48px]">
          <li v-for="item in items" :key="item.href">
            <a
              :href="item.href"
              :class="[
                'text-[18px] leading-none transition-colors duration-300',
                menuWeightClass,
                isScrolled
                  ? 'text-neutral-700 hover:text-neutral-900'
                  : 'text-white/90 hover:text-white',
              ]"
            >
              {{ item.label }}
            </a>
          </li>
        </ul>
      </div>
    </div>
  </header>
</template>
  
  <script setup lang="ts">
import { ref, onMounted, onBeforeUnmount, computed } from "vue";

type NavItem = { label: string; href: string };
type Weight = "normal" | "medium" | "semibold" | "bold" | "extrabold";

const props = withDefaults(
  defineProps<{
    brand?: string;
    items?: NavItem[];
    brandWeight?: Weight;
    menuWeight?: Weight;
    switchOffset?: number; // jarak scroll untuk switch background (px)
  }>(),
  {
    brand: "ExploreSphere",
    items: () => [],
    brandWeight: "bold", // logo tebal (700)
    menuWeight: "normal", // menu reguler (400)
    switchOffset: 8,
  }
);

const isScrolled = ref(false);
const onScroll = () => {
  isScrolled.value = window.scrollY > props.switchOffset;
};
onMounted(() => {
  onScroll();
  window.addEventListener("scroll", onScroll, { passive: true });
});
onBeforeUnmount(() => window.removeEventListener("scroll", onScroll));

const weightToClass = (w: Weight) =>
  ({
    normal: "font-normal",
    medium: "font-medium",
    semibold: "font-semibold",
    bold: "font-bold",
    extrabold: "font-extrabold",
  }[w]);

const brandWeightClass = computed(() => weightToClass(props.brandWeight));
const menuWeightClass = computed(() => weightToClass(props.menuWeight));
</script>